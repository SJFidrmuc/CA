# CertiFlow

Samostatný program pro **vlastní certifikační autoritu** v jazyce Rust. Vydává certifikáty X.509 se stejnou strukturou, jakou mají kvalifikované a komerční certifikáty českých certifikačních autorit (PostSignum, I.CA, eIdentity), a podepisuje je klíči **Ed25519**, **ECDSA** (P-256, P-384, P-521) nebo **RSA**.

Vzhled a způsob práce přebírá z programu [LogicFlow Klíče](https://github.com/SJFidrmuc/LogicFlow-klice): stejné grafické rozhraní jako [LogicFlow](https://github.com/SJFidrmuc/LogicFlow) (motivy, horní lišta, pracovní plochy, stavový řádek, CS / EN), deník operací, kořenový klíč jen offline a příkazová řádka nad stejnými funkcemi. Na LogicFlow ani na LogicFlow Klíče ale nezávisí – je to samostatný program s vlastním jádrem.

> **Stav:** návrh plánu ke schválení (4. 12. 2026). Kód vznikne až po schválení plánu. Plán je v [CHANGELOG.md](CHANGELOG.md), struktura v [docs/struktura.md](docs/struktura.md), profily certifikátů v [docs/profily-certifikatu.md](docs/profily-certifikatu.md).

## Co program bude umět

- **Klíče:** Ed25519 (RFC 8410), ECDSA P-256 / P-384 / P-521 (SHA-256 / 384 / 512), RSA 2048 / 3072 / 4096 (PKCS#1 v1.5 i RSASSA-PSS). Soukromé klíče jen zašifrované heslem.
- **Hierarchie autorit:** kořenová CA (offline) → zprostředkující CA → koncové certifikáty. Každá autorita může mít jiný algoritmus (např. kořen P-521, vydávající CA P-256 nebo RSA 4096).
- **Víceúrovňový provoz (od 0.4):** jeden program ve třech rolích – **Autorita** (kořenová a vydávající CA), **Registrační autorita** (ověří totožnost žadatele a žádost podepíše) a **Klient** (koncový uživatel si vytvoří klíč a žádost a převezme certifikát). Žádosti a certifikáty se mezi rolemi předávají souborem, takže to funguje i s kořenem offline.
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

### Kvalifikované, nebo „se strukturou kvalifikovaných“?

Certifikáty z CertiFlow budou mít **stejnou strukturu** jako kvalifikované certifikáty (stejná pole, rozšíření a QcStatements), ale **právně kvalifikované nebudou**. Kvalifikovaný certifikát smí vydat jen kvalifikovaný poskytovatel služeb vytvářejících důvěru zapsaný na důvěryhodném seznamu EU, s klíčem držitele na kvalifikovaném prostředku (QSCD). Validátory (EU DSS, Adobe Acrobat) proto certifikát z CertiFlow za kvalifikovaný neuznají. Program je určený pro výuku, vývoj a testování aplikací, které s českými certifikáty pracují, a pro vnitřní PKI organizace.

## Plán

Podrobně v [CHANGELOG.md](CHANGELOG.md) ([English](CHANGELOG.en.md)).

| Verze | Obsah | Termín (orientačně) |
| --- | --- | --- |
| 0.1 | jádro a příkazová řádka: klíče Ed25519 / ECDSA / RSA, kořenová a zprostředkující CA, pět profilů certifikátů, CRL, PKCS#10, PKCS#12, úložiště autority a deník; testy ověřené OpenSSL a kontrolou profilů pkilint | určí autor |
| 0.2 | grafické rozhraní ve vzhledu LogicFlow (pracovní plochy, okno Vydat certifikát), CI na 6 platformách, vydání s atestací GitHubu | určí autor |
| 0.3 | časová razítka (server RFC 3161, ETSI EN 319 422) a odpovídač OCSP | určí autor |
| 0.4 | víceúrovňová CA: jeden program ve třech rolích – autorita, registrační autorita (ověření totožnosti, podpis žádosti), klient koncového uživatele; stavy žádosti, certifikát operátora RA, předávání souborem | určí autor |
| 0.5 | prohlížeč a kontrola cizích certifikátů (rozbor podle ETSI, ověření řetězce), obnova a prodloužení certifikátů, šablony profilů | určí autor |
| 0.6 | klíče na čipových kartách a HSM (PKCS#11), křivky Brainpool | určí autor |
| 1.0 | stabilní verze, nápověda v programu, příručka | určí autor |

## Bezpečnost

- **Do repozitáře nikdy nepatří** soukromé klíče, hesla, soubory PKCS#12 ani tokeny. Brání tomu `.gitignore` a kontrola v CI (`scripts/kontrola.py`).
- Kořenový klíč je jen offline (USB disk), zašifrovaný heslem. Program ho načte jen na dobu podpisu a hned ho vymaže z paměti.
- Bezpečnost nestojí na utajení kódu, ale na klíčích. Repozitář je veřejný: kdokoli si může ověřit, jak se certifikáty vydávají.
- Kryptografie je z knihoven [RustCrypto](https://github.com/RustCrypto) v čistém Rustu. Knihovna `rsa` má známou časovou slabinu při dešifrování (útok Marvin, RUSTSEC-2023-0071); CertiFlow RSA jen podepisuje a kořen pracuje offline, takže se ho prakticky netýká.

## Související repozitáře

- [LogicFlow Klíče](https://github.com/SJFidrmuc/LogicFlow-klice) – program pro klíče a certifikáty LogicFlow (Ed25519, Minisign); odtud CertiFlow přebírá vzhled a způsob práce.
- [LogicFlow](https://github.com/SJFidrmuc/LogicFlow) – simulátor logických obvodů, zdroj vzhledu (`logicflow-vzhled`).

## Licence

MIT, © 2026 Mgr. Stanislav Jan Fidrmuc. Viz [LICENSE](LICENSE).

---

## English

**CertiFlow** is a standalone program for running your **own certification authority**, written in Rust. It issues X.509 certificates with the same structure as the qualified and commercial certificates of Czech CAs (PostSignum, I.CA, eIdentity), signed with **Ed25519**, **ECDSA** (P-256, P-384, P-521) or **RSA** keys. From 0.4 one program works in three roles – authority, registration authority (identity check, signs the request) and end-user client – exchanging requests and certificates as files. Its look and way of working come from LogicFlow Keys (the LogicFlow interface, workspaces, operation log, offline root key, command line), but it does not depend on LogicFlow.

Profiles: qualified signature (natural person), qualified seal (legal person), commercial personal / S/MIME, TLS server (DV/OV, QWAC variant) and time-stamping (TSU certificate, RFC 3161 server, ETSI EN 319 422). The certificates have the structure of qualified certificates but are **not legally qualified**: only a qualified trust service provider on the EU trusted list can issue those. CertiFlow is meant for teaching, development and testing of applications that work with Czech certificates, and for internal PKI.

Status: plan proposal for approval (4 December 2026); code comes after the plan is approved. License: MIT.
