# CertiFlow

Samostatný program pro **vlastní certifikační autoritu** v jazyce Rust. Vydává certifikáty X.509 se stejnou strukturou, jakou mají kvalifikované a komerční certifikáty českých certifikačních autorit (PostSignum, I.CA, eIdentity), a podepisuje je klíči **Ed25519**, **ECDSA** (P-256, P-384, P-521) nebo **RSA**.

Vzhled a způsob práce přebírá z programu [LogicFlow Klíče](https://github.com/SJFidrmuc/LogicFlow-klice): stejné grafické rozhraní jako [LogicFlow](https://github.com/SJFidrmuc/LogicFlow) (motivy, horní lišta, pracovní plochy, stavový řádek, CS / EN), deník operací, root klíč jen offline a příkazová řádka nad stejnými funkcemi. Na LogicFlow ani na LogicFlow Klíče ale nezávisí – je to samostatný program s vlastním jádrem.

> **Stav:** návrh plánu ke schválení (4. 12. 2026). Kód vznikne až po schválení plánu. Plán je v [CHANGELOG.md](CHANGELOG.md), struktura v [docs/struktura.md](docs/struktura.md), profily certifikátů v [docs/profily-certifikatu.md](docs/profily-certifikatu.md).

## Co program bude umět

- **Klíče:** Ed25519 (RFC 8410), ECDSA P-256 / P-384 / P-521 (SHA-256 / 384 / 512), RSA 2048 / 3072 / 4096 (PKCS#1 v1.5 i RSASSA-PSS). Soukromé klíče jen zašifrované heslem.
- **Hierarchie autorit:** dvě root CA jako u PostSignum – **RSA 4096** a **ECC P-521** – s dlouhou platností (25 let). Root podepíše jen certifikáty podřízených CA a seznam jejich odvolání (zhruba jednou ročně), jinak je offline. **Podřízené CA** jsou rozdělené podle typu certifikátu a algoritmu (např. Kvalifikovaná CA, Komerční CA, TLS CA, TSA CA, CA infrastruktury; každá ve variantě RSA nebo ECC, Ed25519 pod rootem ECC) a zakládají se jen ty potřebné. Koncové certifikáty podepisují podřízené CA na základě potvrzení registrační autority.
- **Víceúrovňový provoz (od 0.4):** jeden program ve třech rolích – **Autorita** (root a podřízené CA), **Registrační autorita** (ověří totožnost žadatele a žádost podepíše) a **Klient** (koncový uživatel si vytvoří klíč a žádost a převezme certifikát).
- **Autorita jako démon / služba (od 0.1):** podřízené CA mohou hned od první verze běžet na pozadí (systemd, služba Windows, launchd; vhodný je i vyhrazený Raspberry Pi), přijímat žádosti a vydávat certifikáty (automaticky, nebo po ručním schválení) a plánovaně vydávat CRL. Od 0.4 vyřizují i žádosti potvrzené registrační autoritou. Přenos dvojí: **šifrovaně po síti** (TLS se vzájemným ověřením certifikáty z vlastní CertiFlow) nebo **souborem** (sledovaná složka, USB disk) – to funguje i bez sítě.
- **Klíče v HSM a na čipových kartách (od 0.5):** PKCS#11 – soukromý klíč autority zařízení neopustí, démon zná jen PIN.
- **Profily certifikátů** podle norem ETSI EN 319 412 a požadavků CA/Browser Forum:

| Profil | Vzor | Hlavní znaky |
| --- | --- | --- |
| Kvalifikovaný podpis – fyzická osoba | PostSignum QCA, I.CA | QcStatements (QcCompliance, QcType esign, QcPDS, volitelně QcSSCD), politika QCP-n / QCP-n-qscd, nonRepudiation |
| Kvalifikovaná pečeť – právnická osoba | Národní CA, PostSignum | `organizationIdentifier` NTRCZ-IČO, QcType eseal, QCP-l / QCP-l-qscd |
| Komerční osobní / e-mail | komerční certifikáty CA | S/MIME, podpis dokumentů, šifrování |
| Serverový TLS | komerční DV/OV, QWAC | SAN s doménami, serverAuth, platnost podle pravidel CA/B Forum; varianta QWAC (QcType web) |
| Časová razítka | PostSignum TSA, I.CA TSA | certifikát TSU (EKU timeStamping), server RFC 3161, razítka podle ETSI EN 319 422 |

- **Odvolání:** seznam zneplatněných certifikátů (CRL), později odpovídač OCSP.
- **Žádosti:** PKCS#10 (CSR) z jiných programů, nebo vytvoření klíče přímo v CertiFlow. Export PEM, DER a PKCS#12 (.p12 / .pfx).
- **Grafické rozhraní** ve vzhledu LogicFlow a **příkazová řádka** pro skripty a CI.
- **Není to jeden soubor:** jádro a moduly jsou sdílené knihovny (`.dll` / `.so` / `.dylib`) se stabilním rozhraním v C, které používají programy `certiflow` (příkazová řádka), `certiflowd` (démon) a `certiflow-gui` (grafický program). Jádro tak může použít i jiný jazyk.
- **Podepsané soubory:** knihovny, programy, profily i jazykové soubory podepisuje workflow při vydání klíčem **Ed25519 ve formátu Minisign** (stejný typ jako LogicFlow, ale vlastní klíče CertiFlow). Programy podpis knihovny ověří **před jejím načtením**; změněná nebo cizí knihovna se nenačte.
- **Instalace nativními instalátory:** `.deb` (Linux, Raspberry Pi) od 0.1, `.msi` (Windows), `.pkg` (macOS) a `.rpm` od 0.2; instalátor zaregistruje službu démona. Přenosný ZIP zůstává pro offline root.
- **Démon na NAS a v kontejneru (od 0.2):** balíček `.spk` pro Synology DSM 7 (x64 a aarch64) a obraz Docker (`linux/amd64`, `linux/arm64`) pro Container Manager, Raspberry Pi a servery. Root se v nich nikdy nepoužívá.

### Kvalifikované, nebo „se strukturou kvalifikovaných“?

Certifikáty z CertiFlow budou mít **stejnou strukturu** jako kvalifikované certifikáty (stejná pole, rozšíření a QcStatements), ale **právně kvalifikované nebudou**. Kvalifikovaný certifikát smí vydat jen kvalifikovaný poskytovatel služeb vytvářejících důvěru zapsaný na důvěryhodném seznamu EU, s klíčem držitele na kvalifikovaném prostředku (QSCD). Validátory (EU DSS, Adobe Acrobat) proto certifikát z CertiFlow za kvalifikovaný neuznají. Program je určený pro výuku, vývoj a testování aplikací, které s českými certifikáty pracují, a pro vnitřní PKI organizace.

## Plán

Podrobně v [CHANGELOG.md](CHANGELOG.md) ([English](CHANGELOG.en.md)).

| Verze | Obsah | Termín (orientačně) |
| --- | --- | --- |
| 0.1 | jádro a příkazová řádka: klíče Ed25519 / ECDSA / RSA, rozhraní podepisovače (klíč v souboru, později HSM), root CA RSA 4096 a P-521 a podřízené CA podle typu certifikátu, pět profilů certifikátů, CRL, PKCS#10, PKCS#12, úložiště autority a deník; jádro jako sdílená knihovna s C rozhraním, programy `certiflow` a `certiflowd`, podpis všech souborů ve workflow (Ed25519 / Minisign) a jeho ověření před načtením knihovny, instalátor `.deb` (Linux, Raspberry Pi); **démon autority** (služba na pozadí, nezávislý na systemd, s nastavitelnými cestami a portem) se šifrovaným síťovým přenosem (TLS s vlastními certifikáty) i předáváním souborem; testy ověřené OpenSSL a kontrolou profilů pkilint | určí autor |
| 0.2 | grafické rozhraní ve vzhledu LogicFlow (pracovní plochy, okno Vydat certifikát), CI na 6 platformách, instalátory `.msi`, `.pkg`, `.rpm`, balíček `.spk` pro Synology DSM 7 a obraz Docker (amd64 / arm64), vydání s atestací GitHubu | určí autor |
| 0.3 | časová razítka (server RFC 3161, ETSI EN 319 422) a odpovídač OCSP | určí autor |
| 0.4 | víceúrovňová CA: jeden program ve třech rolích – autorita, registrační autorita (ověření totožnosti, podpis žádosti), klient koncového uživatele; stavy žádosti, certifikát operátora RA; démon vyřizuje žádosti potvrzené RA; **správa běžícího démona** po ověření (role, certifikát správce, dvojí potvrzení kritických změn) | určí autor |
| 0.5 | klíče autorit v HSM a na čipových kartách (PKCS#11), prohlížeč a kontrola cizích certifikátů (rozbor podle ETSI, ověření řetězce), obnova a prodloužení certifikátů, šablony profilů | určí autor |
| 0.6 | křivky Brainpool | určí autor |
| 1.0 | stabilní verze, nápověda v programu, příručka | určí autor |

## Bezpečnost

- **Do repozitáře nikdy nepatří** soukromé klíče, hesla, soubory PKCS#12 ani tokeny. Brání tomu `.gitignore` a kontrola v CI (`scripts/kontrola.py`).
- **Práce s rootem je jen interaktivní a lokální** (okno aplikace nebo terminál, nikdy démon, vzdálená správa ani skript): aplikace ji viditelně signalizuje a **každou operaci** (vytvoření, podpis podřízené CA, odvolání) je nutné potvrdit.
- V obrazu Docker a v balíčku `.spk` jsou příkazy `certiflow root …` zakázané už při sestavení (kontejner poskytuje terminál, takže by pravidlo „jen interaktivně“ samo nestačilo).
- Root klíče jsou jen offline (USB disk zašifrovaný heslem, od 0.5 i HSM nebo čipová karta). Program je načte jen na dobu podpisu a hned je vymaže z paměti. Root se používá jen k certifikaci podřízených CA a k vydání seznamu jejich odvolání.
- Démon podřízené CA drží klíč nejlépe v HSM (zadá se jen PIN). Se softwarovým klíčem zůstává klíč odemčený v paměti po celou dobu běhu – program na to upozorní.
- Root klíč pro podpis vydání (Ed25519 / Minisign) je offline jako v LogicFlow; klíč vydání je v GitHub Secrets a při úniku se odvolá. Podpis jde ověřit i bez CertiFlow příkazem `minisign -V`.
- Bezpečnost nestojí na utajení kódu, ale na klíčích. Repozitář je veřejný: kdokoli si může ověřit, jak se certifikáty vydávají.
- Kryptografie je z knihoven [RustCrypto](https://github.com/RustCrypto) v čistém Rustu. Knihovna `rsa` má známou časovou slabinu při dešifrování (útok Marvin, RUSTSEC-2023-0071); CertiFlow RSA jen podepisuje a root pracuje offline, takže se ho prakticky netýká.

## Související repozitáře

- [LogicFlow Klíče](https://github.com/SJFidrmuc/LogicFlow-klice) – program pro klíče a certifikáty LogicFlow (Ed25519, Minisign); odtud CertiFlow přebírá vzhled a způsob práce.
- [LogicFlow](https://github.com/SJFidrmuc/LogicFlow) – simulátor logických obvodů, zdroj vzhledu (`logicflow-vzhled`).

## Licence

MIT, © 2026 Mgr. Stanislav Jan Fidrmuc. Viz [LICENSE](LICENSE).

---

## English

**CertiFlow** is a standalone program for running your **own certification authority**, written in Rust. It issues X.509 certificates with the same structure as the qualified and commercial certificates of Czech CAs (PostSignum, I.CA, eIdentity), signed with **Ed25519**, **ECDSA** (P-256, P-384, P-521) or **RSA** keys. Two offline roots (RSA 4096 and ECC P-521, 25 years) certify only subordinate CAs split by certificate type and algorithm. From the first version (0.1) subordinate CAs can run as a background daemon/service, receiving requests over the network (mutual TLS with CertiFlow's own certificates) or as files. From 0.4 one program works in three roles – authority, registration authority (identity check, signs the request) and end-user client – and the daemon processes RA-confirmed requests. From 0.5 CA keys can live in an HSM or on a smart card (PKCS#11). CertiFlow is not a single file: the core and modules are shared libraries with a stable C interface, used by the `certiflow` (CLI), `certiflowd` (daemon) and `certiflow-gui` programs, installed with native installers (.deb, .msi, .pkg, .rpm); from 0.2 the daemon also comes as a Synology DSM 7 package (.spk) and a Docker image (amd64 / arm64) without the root commands; a portable ZIP remains for the offline root. All files are signed in the release workflow with CertiFlow's own Ed25519 / Minisign keys (same key type as LogicFlow) and the programs verify each library before loading it. Its look and way of working come from LogicFlow Keys (the LogicFlow interface, workspaces, operation log, offline root key, command line), but it does not depend on LogicFlow.

Profiles: qualified signature (natural person), qualified seal (legal person), commercial personal / S/MIME, TLS server (DV/OV, QWAC variant) and time-stamping (TSU certificate, RFC 3161 server, ETSI EN 319 422). The certificates have the structure of qualified certificates but are **not legally qualified**: only a qualified trust service provider on the EU trusted list can issue those. CertiFlow is meant for teaching, development and testing of applications that work with Czech certificates, and for internal PKI.

Status: plan proposal for approval (4 December 2026); code comes after the plan is approved. License: MIT.
