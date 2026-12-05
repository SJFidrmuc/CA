# Struktura programu CertiFlow

**Stav:** návrh ke schválení (4. 12. 2026). Vychází ze struktury programu [LogicFlow Klíče](https://github.com/SJFidrmuc/LogicFlow-klice/blob/main/docs/struktura.md), ale CertiFlow je samostatný: nebere knihovny z repozitáře LogicFlow, vzhled si přebírá jako kopii.

## Části (Cargo workspace)

CertiFlow **není jeden soubor**: jádro a moduly jsou **sdílené knihovny** (Windows `.dll`, Linux `.so`, macOS `.dylib`), které používají tři samostatné spustitelné programy. Instaluje se běžným instalátorem (viz Instalace). Rozdělení na role (Autorita / RA / Klient) tím zůstává beze změny – role jsou dál v jednom grafickém programu.

**Sdílené knihovny:**

| Knihovna | Soubor (Windows / Linux / macOS) | Od verze |
| --- | --- | --- |
| jádro | `certiflow_jadro.dll` / `libcertiflow_jadro.so.0` / `libcertiflow_jadro.dylib` | 0.1 |
| razítka a OCSP | `certiflow_razitka.dll` / `.so.0` / `.dylib` | 0.3 |
| HSM (PKCS#11) | `certiflow_hsm.dll` / `.so.0` / `.dylib` – načítá se až při použití HSM | 0.5 |

- Knihovny mají **stabilní rozhraní v C** (`extern "C"`, typ crate `cdylib`) s hlavičkou `certiflow.h` generovanou nástrojem `cbindgen`. Rust totiž nemá stabilní binární rozhraní mezi verzemi překladače; rozhraní v C je stabilní a jádro tak může použít i jiný jazyk (C, C#, Python, PHP).
- Programy volají knihovny přes tenkou bezpečnou vrstvu v Rustu (`certiflow-api`). Knihovny **nejsou připojené při sestavení**, ale načítají se **až za běhu** (`libloading`): program nejdřív **ověří podpis knihovny** (viz Podpis balíčku), teprve pak ji načte. Pak porovná verzi rozhraní (`cf_verze_rozhrani()`); při chybějícím či neplatném podpisu nebo neshodě verze skončí srozumitelnou chybou a zápisem do deníku.
- Knihovny se načítají **jen z instalační složky** podle plné cesty (ochrana proti podvržení DLL; na Windows navíc `SetDefaultDllDirectories`).
- Data mimo kód: profily certifikátů (`profily/*.toml`) a jazykové soubory (Fluent, jako jazykové balíčky LogicFlow) jsou samostatné soubory instalace.

**Spustitelné programy:**

| Program | Co dělá | Od verze |
| --- | --- | --- |
| `certiflow` | příkazová řádka | 0.1 |
| `certiflowd` | démon autority bez grafiky (služba systemd / Windows / launchd), síťový přenos TLS (`rustls`) a sledování složek; menší, méně závislostí, vhodný na server a Raspberry Pi | 0.1 |
| `certiflow-gui` | grafický program „CertiFlow“ se všemi rolemi; s místním démonem mluví přes Unix socket / pojmenovanou rouru (stav, fronta ke schválení) | 0.2 |

**Crates (zdrojový kód):**

| Crate | Co dělá | Závislosti |
| --- | --- | --- |
| `certiflow-jadro` | klíče, certifikáty, profily, CRL, žádosti, PKCS#12, úložiště autority, deník; **bez grafiky a bez sítě** | RustCrypto: `ed25519-dalek`, `p256`, `p384`, `p521`, `ecdsa`, `rsa`, `x509-cert`, `der`, `spki`, `pkcs8` (šifrování PBES2 + scrypt), `pkcs12`, `sha2`, `zeroize`; `serde`, `toml` |
| `certiflow-razitka` | časová razítka RFC 3161 (`x509-tsp`, `cms`) a odpovídač OCSP (`x509-ocsp`) včetně malého serveru HTTP (od verze 0.3) | `certiflow-jadro` |
| `certiflow-hsm` | od verze 0.5: podepisovač nad PKCS#11 (`cryptoki`) – HSM, čipové karty, SoftHSM2 v testech; knihovnu výrobce načte za běhu | `certiflow-jadro`, `cryptoki` |
| `certiflow-vzhled` | motivy (tmavý, světlý, podle systému), palety, písma Ubuntu Light a Hack, společné prvky rozhraní – **kopie** `logicflow-vzhled` bez barev logických signálů | `egui` |
| `certiflow-api` | bezpečná vrstva v Rustu nad C rozhraním knihoven, načtení knihoven za běhu po ověření podpisu, kontrola verze rozhraní | `certiflow-overeni`, `libloading` |
| `certiflow-overeni` | ověření podpisů Ed25519 / Minisign (`minisign-verify`, stejně jako LogicFlow), certifikát klíče vydání, seznam odvolaných klíčů; zabudovaná veřejná část root klíče CertiFlow. **Přeloží se staticky do každého programu** – ověřovací kód nesmí být v knihovně, kterou sám ověřuje | `minisign-verify`, `sha2` |
| `certiflow-cli`, `certiflowd`, `certiflow-gui` | tři spustitelné programy (viz výše) | `certiflow-api`, GUI navíc `certiflow-vzhled`, egui / eframe |

Proč kopie vzhledu, a ne sdílená knihovna: CertiFlow má jít sestavit a vydávat nezávisle na verzích LogicFlow. Změny vzhledu v LogicFlow se do CertiFlow přenášejí ručně pull requestem.

Stejně jako LogicFlow: Rust edice 2024 (rust 1.95 nebo novější), licence MIT, `lto = "thin"`, `strip = true`.

## Moduly jádra (`certiflow-jadro`)

| Modul | Co dělá |
| --- | --- |
| `algoritmus.rs` | výčet algoritmů (Ed25519, P-256, P-384, P-521, RSA 2048/3072/4096, PKCS#1 v1.5 / PSS), vytvoření klíče, podpis, OID |
| `podepisovac.rs` | společné rozhraní pro podpis (`Podepisovac`): klíč v souboru teď, HSM / čipová karta (`certiflow-hsm`) od 0.5 bez změny zbytku jádra |
| `klic.rs` | soukromý klíč v paměti (`zeroize` po použití), načtení a uložení PKCS#8 zašifrovaného heslem, otisk klíče `CF-XXXX-XXXX-XXXX-XXXX-XXXX` (100 bitů jako v LogicFlow Klíče) a SHA-256 |
| `jmeno.rs` | rozlišovací jméno (DN) s českými poli: `organizationIdentifier` (NTRCZ-, VATCZ-), `serialNumber`, tituly, kontrola znakových sad |
| `rozsireni.rs` | rozšíření X.509 včetně QCStatements (QcCompliance, QcType, QcSSCD, QcPDS, QcCClegislation, sémantické identifikátory), otherName MPSV |
| `profil.rs` | profily certifikátů (docs/profily-certifikatu.md) jako data: povinná a volitelná pole, rozšíření, limity platnosti; kontrola žádosti proti profilu |
| `vydani.rs` | sestavení `TBSCertificate`, podpis klíčem vydávající CA, náhodné sériové číslo |
| `zadost.rs` | žádost PKCS#10: načtení, ověření podpisu (proof of possession), vytvoření |
| `ra.rs` | od 0.4: stavy žádosti (podaná → ověřená RA → schválená → vydaná / zamítnutá), podpis žádosti operátorem RA (CMS SignedData), kontrola podpisu RA autoritou, balíčky pro předání souborem |
| `odvolani.rs` | odvolání certifikátu, sestavení a podpis CRL |
| `export.rs` | PEM, DER, PKCS#12 (.p12 / .pfx) s řetězcem, PKCS#7 řetězec (.p7b) |
| `uloziste.rs` | složka autority (viz níže), databáze vydaných certifikátů, číslování CRL |
| `denik.rs` | deník operací (kdo, co, kdy, otisky; bez hesel) |
| `chyba.rs` | chyby česky i anglicky |

## Úložiště autority

Každá autorita je jedna složka:

```
moje-ca/
 ├─ autorita.toml          nastavení: název, algoritmus, profily, adresy CRL/AIA/OCSP, OID politik
 ├─ ca.crt                 certifikát autority (veřejný)
 ├─ retez.pem              řetězec až ke rootu (veřejný)
 ├─ ca.cfklic              soukromý klíč – PKCS#8 zašifrovaný heslem; u root CA jen na USB disku, ne tady
 ├─ vydane/                vydané certifikáty <sériové číslo>.crt + index.json (stav, platnost, profil)
 ├─ crl/                   vydané seznamy zneplatněných certifikátů
 └─ denik.jsonl            deník operací
```

Root CA (RSA 4096 a ECC P-521) se vytvářejí a používají offline, jen lokálně a interaktivně se signalizací a potvrzením každé operace (viz Práce s root klíčem; postup jako v LogicFlow Klíče: USB disk, dvě hesla, papírová záloha, záznam o vytvoření). Root podepíše jen podřízené CA a jejich seznam odvolání, pak se uloží. Podřízené CA (podle typu certifikátu a algoritmu, viz docs/profily-certifikatu.md, oddíl 3) mají každá svou složku; jejich klíč je v souboru, nebo od 0.5 v HSM (v `autorita.toml` je pak jen odkaz na token a štítek klíče). Pro výuku jde zvolit „cvičnou autoritu“ s klíčem v její složce.

## Grafické rozhraní (od verze 0.2)

Vzhled jako LogicFlow a LogicFlow Klíče: tmavý / světlý motiv, písmo Ubuntu Light a Hack, horní lišta s logem „CertiFlow“, nabídkami a přepínačem pracovních ploch, oblasti se záhlavím, stavový řádek, přepínač CS / EN.

- **Nabídky:** Soubor · Autority · Certifikáty · Odvolání · Razítka · Nápověda.
- **Horní lišta:** zvolená autorita, stav jejího klíče („Klíč nenačten“ / „Klíč načten“ jen během podpisu), indikátor serveru razítek a OCSP (od 0.3).
- **Pracovní plochy:**

| Pracovní plocha | Co v ní je |
| --- | --- |
| Autority | strom hierarchie (root → zprostředkující CA), vytvoření rootu a podřízené CA, podpis certifikátu CA, nastavení adres a politik |
| Žádosti | načtené žádosti PKCS#10, kontrola proti profilu, vytvoření klíče a žádosti v programu |
| Certifikáty | vydané certifikáty (platné, brzy vyprší, odvolané), detail s rozborem polí, export, prodloužení |
| Odvolání | odvolání certifikátu s důvodem a datem, vydání CRL |
| Razítka | certifikáty TSU, spuštění serveru RFC 3161, zkušební razítko a ověření (od 0.3) |
| Deník | záznam všech operací |

- **Okno Vydat certifikát:** průvodce v krocích – profil → držitel (pole podle profilu, kontrola IČO a e-mailu) → klíč (ze žádosti, nebo nový) → platnost a volby (QSCD, QWAC, S/MIME typ) → náhled certifikátu → podpis heslem → export.

## Role programu (od verze 0.4)

Víceúrovňová CA: jeden program, tři role. Roli určí nastavení nebo volba při spuštění (`certiflow --role autorita|ra|klient`); podle ní program ukáže jen příslušné pracovní plochy a nabídky.

```
Root CA (offline)
 └─ Vydávající CA ──────────── role Autorita: schválí ověřenou žádost, vydá certifikát, odvolá
      └─ Registrační autorita ─ role RA: ověří totožnost, žádost podepíše certifikátem operátora RA
           └─ Klient ─────────── role Klient: vytvoří klíč a žádost, převezme a uloží certifikát
```

| Role | Pracovní plochy | Co vzniká |
| --- | --- | --- |
| Autorita | Autority · Žádosti · Certifikáty · Odvolání · Razítka · Deník | certifikáty, CRL, certifikáty operátorů RA |
| Registrační autorita | Žádosti k ověření · Ověřené · Deník | žádost podepsaná RA (`.cfzadost`), zamítnutí s důvodem |
| Klient | Moje žádosti · Moje certifikáty | klíč (`.cfklic` / PKCS#12), žádost PKCS#10 |

Předávání jde dvěma cestami – obě má démon autority už od 0.1, od 0.4 je používají i role:

- **Šifrovaně po síti:** TLS 1.3 se vzájemným ověřením. Démon autority má certifikát služby (server), odesílatel – skript nebo pracoviště RA – certifikát služby (klient) – oba od CA infrastruktury vlastní CertiFlow (profil 4.7); démon přijme spojení jen s certifikátem z vlastní hierarchie, který není odvolaný. Od 0.4 nese obsah navíc podpis operátora RA, takže žádost je chráněná i mimo spojení.
- **Souborem:** sledovaná složka *Příchozí* (síťový disk, USB disk) a složka *Vydané*; e-mail. Funguje i bez sítě.

Tok: klient → RA žádost PKCS#10, RA → autorita žádost podepsaná RA, autorita → klient balíček s certifikátem a řetězcem. Klient soukromý klíč nikdy neposílá.

## Démon autority (od verze 0.1)

Podřízené CA mohou hned od první verze běžet na pozadí jako služba: program `certiflowd` (Linux systemd, služba Windows, macOS launchd; vhodný je vyhrazený Raspberry Pi). Instalátor službu zaregistruje a spustí pod vlastním uživatelem `certiflow`; ručně jde použít `certiflow demon instalovat`.

- **0.1:** přijímá žádosti PKCS#10 po síti (TLS se vzájemným ověřením) i ze sledované složky, zkontroluje je proti profilu a **vydá certifikát** – automaticky, nebo po ručním schválení příkazem `certiflow schvalit` (nastavení pro každou podřízenou CA a profil); vydává CRL podle plánu; přijme jen odesílatele s certifikátem služby z vlastní hierarchie.
- **0.2:** GUI ukazuje stav démona (běží / zastaven, fronta žádostí, poslední CRL) a jeho deník; schvalování ve frontě.
- **0.3:** v démonu běží i server časových razítek a OCSP.
- **0.4:** ověřuje navíc podpis a certifikát operátora RA a vyřizuje žádosti potvrzené RA.
- **0.5:** klíč v HSM (při startu se zadá jen PIN). Se softwarovým klíčem zůstává klíč odemčený v paměti po celou dobu běhu – program na to při spuštění upozorní a zapíše to do deníku.
- Root CA nikdy jako démon neběží.
- **Od 0.2** je démon k dispozici i jako obraz Docker a balíček `.spk` pro Synology (viz Instalace).

### Správa běžícího démona (od verze 0.4)

Běžícího démona jde konfigurovat za běhu, ale **jen po ověření** a jen v rozsahu, který nezasahuje do klíčů a pravidel vydávání.

**Kanály správy** (přes sledovanou složku se nekonfiguruje):
- **místní socket / pojmenovaná roura** – přístup podle uživatele a skupiny systému (skupina `certiflow-sprava`);
- **síťové spojení TLS 1.3 se vzájemným ověřením** s certifikátem správce (profil 4.8) od CA infrastruktury; démon přijme jen certifikát z vlastní hierarchie, který není odvolaný.

**Role:**

| Role | Smí |
| --- | --- |
| správce | měnit nastavení, pozastavit a obnovit vydávání, odvolat certifikát, načíst nastavení bez restartu |
| schvalovatel | jen schvalovat a zamítat žádosti ve frontě |
| auditor | jen číst stav, frontu, nastavení a deník |

**Co jde měnit za běhu:** automatické nebo ruční schvalování podle podřízené CA a profilu, limity platnosti, plán vydávání CRL, seznam důvěryhodných RA, pozastavení a obnovení vydávání, odvolání certifikátu.

**Co za běhu měnit nejde (jen lokálně a offline):** soukromé klíče, vytváření root CA a podřízených CA, změna profilů certifikátů (jsou podepsané).

**Dvojí potvrzení:** kritická změna – odvolání podřízené CA, vypnutí ručního schvalování, změna seznamu důvěryhodných RA, snížení požadavků na profil – se provede až po potvrzení **druhým správcem** (jiný certifikát, než který změnu navrhl); návrh platí omezenou dobu, pak propadne.

**Bezpečné použití změn:** nastavení se před použitím zkontroluje (schéma, meze), použije se atomicky a při chybě se vrátí předchozí stav; každá změna, návrh i potvrzení se zapíše do deníku (kdo, co, před a po, bez hesel) a jde si je zobrazit v GUI.

**Rozhraní:** příkazy `certiflow sprava …` (viz Příkazová řádka) a od 0.4 okno **Správa démona** v GUI.

## Práce s root klíčem (od verze 0.1)

Root operace – **vytvoření root klíčů, podpis certifikátu podřízené CA, vydání seznamu odvolaných CA a odvolání podřízené CA** – jdou provést dvěma cestami: **v okně aplikace** (pracovní plocha Root a vydání, od 0.2) nebo **v příkazové řádce** (`certiflow root …`, od 0.1). V obou případech platí stejná pravidla:

- **Jen lokálně a interaktivně.** Root nikdy neobslouží démon, správa démona ani síťové rozhraní. Příkazy `certiflow root …` se odmítnou, pokud nejsou spuštěné z interaktivního terminálu (vstup z roury, soubor nebo skript, proměnná prostředí ani přepínač to neobejdou) a nepřijmou heslo z argumentu ani z proměnné prostředí.
- **Aplikace práci s rootem viditelně signalizuje.** Okno: výrazně označený režim „ROOT“ (barevná lišta, stav „Root načten“ v horní liště). Příkazová řádka: výrazný nápis „ROOT KLÍČ“ před každým krokem.
- **Každou operaci je nutné potvrdit.** Před každým použitím klíče se ukáže, co přesně se podepíše nebo odvolá (typ operace, jméno, otisk klíče, algoritmus, platnost), a operace se provede až po výslovném potvrzení a zadání hesla rootu. Potvrzení se nepamatuje – platí vždy jen pro jednu operaci.
- Root klíč se načte jen na dobu operace a hned se vymaže z paměti (`zeroize`); heslo se nikam neukládá.
- Každá operace, i odmítnutá, se zapíše do deníku (bez hesel).

## Příkazová řádka

Stejné funkce jako rozhraní, pro skripty a CI; **výjimkou jsou root operace** (viz Práce s root klíčem), které se ve skriptech neprovedou:

```
certiflow root vytvorit|podepsat-podrizenou|odvolat-podrizenou|vydat-arl …   (od 0.1, jen interaktivně, každá operace potvrzena)
certiflow autorita vytvorit --podrizena …
certiflow klic vytvorit --algoritmus p256|p384|p521|ed25519|rsa3072 …
certiflow zadost vytvorit|zkontrolovat …
certiflow vydat --profil kval-podpis|kval-pecet|osobni|tls|tsu …
certiflow odvolat <sériové číslo> --duvod …
certiflow crl vydat
certiflow export --pkcs12 …
certiflow razitka server|zadost|overit …     (od 0.3)
certiflow ocsp server                         (od 0.3)
certiflow ra overit|podepsat|zamitnout|odeslat <žádost>   (od 0.4, role RA)
certiflow demon spustit|instalovat|stav      (od 0.1, podřízené CA na pozadí)
certiflow schvalit|zamitnout <žádost>       (od 0.1, ruční schválení ve frontě démona)
certiflow sprava stav|nastaveni|pozastavit|obnovit|nacist|odvolat   (od 0.4, správa běžícího démona; --demon <adresa> pro vzdálenou)
certiflow sprava navrhnout|potvrdit|zrusit <změna>                   (od 0.4, dvojí potvrzení kritických změn)
certiflow hsm seznam|vytvorit-klic …         (od 0.5, PKCS#11)
certiflow klient zadost|prevzit …             (od 0.4, role Klient)
certiflow zobrazit <soubor>                   (rozbor certifikátu, CRL, žádosti, razítka)
```

## Instalace

CertiFlow se **instaluje nativními instalátory**, protože se skládá z více souborů a registruje službu. To je rozdíl proti LogicFlow, který se jen rozbalí.

| Platforma | Instalátor | Nástroj | Služba démona | Od verze |
| --- | --- | --- | --- | --- |
| Linux x64 a Raspberry Pi (arm64) | `.deb` | `cargo-deb` | jednotka systemd `certiflowd.service` | 0.1 |
| Linux (Fedora, RHEL…) | `.rpm` | `cargo-generate-rpm` | systemd | 0.2 |
| Windows x64 a ARM64 | `.msi` | WiX (`cargo-wix`) | služba Windows | 0.2 |
| macOS ARM64 a x64 | `.pkg` | `pkgbuild` / `productbuild` | launchd (`/Library/LaunchDaemons`) | 0.2 |
| Synology DSM 7 (x64, aarch64) | `.spk` | Synology Package Toolkit / `spksrc` | služba balíčku pod uživatelem balíčku | 0.2 |
| Docker (`linux/amd64`, `linux/arm64`) | obraz OCI v `ghcr.io` | `docker buildx` | proces `certiflowd` v kontejneru | 0.2 |

- **Volitelné součásti** instalátoru: Grafický program · Příkazová řádka · Služba autority (démon) · Vývojářské soubory (`certiflow.h`, knihovny pro jiné jazyky).
- **Systémové cesty:** programy a knihovny (Windows `C:\Program Files\CertiFlow`, Linux `/usr/bin` a `/usr/lib/certiflow`, macOS `CertiFlow.app` s knihovnami ve `Frameworks`), nastavení (`%ProgramData%\CertiFlow`, `/etc/certiflow`, `/Library/Application Support/CertiFlow`), data autorit démona (`/var/lib/certiflow`); služba běží pod vlastním uživatelem `certiflow` s přístupem jen ke svým složkám.
- Odinstalace nemaže data autorit ani klíče (jen na výslovný dotaz).

### Démon na NAS a v kontejneru (od verze 0.2)

- **Požadavek na démona od 0.1:** cesty (data autorit, nastavení, sledované složky) a port jsou nastavitelné; démon běží pod neprivilegovaným uživatelem a nezávisí na systemd (ani na `sd_notify`), aby jej šlo spustit z jakéhokoli správce služeb.
- **Obraz Docker:** základ na glibc (Debian slim nebo distroless), **ne** `scratch` ani statický musl – statický musl neumí načítat sdílené knihovny, které CertiFlow načítá za běhu. Uživatel `certiflow`, svazky `/var/lib/certiflow`, `/etc/certiflow` a sledované složky Příchozí / Vydané, otevřený jen port TLS se vzájemným ověřením. Zdravotní kontrola podle stavu démona, deník i na standardní výstup. Čas se bere z hostitele (pro server razítek je potřeba NTP na hostiteli). Obraz se sestaví a publikuje ve workflow Vydání, atestace GitHubu; podpisy Minisign souborů uvnitř platí dál a ověřují se před načtením knihovny.
- **Balíček `.spk` pro Synology DSM 7:** x64 a aarch64 (starší 32bitové architektury se nepodporují). DSM 7 vyžaduje, aby balíček běžel s nižšími právy (soubor `conf/privilege`, uživatel balíčku); balíček s právy root by šel nainstalovat jen s podpisem Synology, proto jej žádáme bez nich. Instalace ručním nahráním v Centru balíčků. Sestavení proti starší glibc, než má DSM (přesná verze se ověří při realizaci).
- **Root se v obou nepoužívá:** příkazy `certiflow root …` jsou v obrazu a v balíčku zakázané při sestavení. Kontejner totiž poskytuje terminál (`docker run -it`), takže by pravidlo „jen interaktivně“ samo nestačilo.
- **Otevřená otázka (před kódem démona):** jak se démonu bez konzole předá heslo k softwarovému klíči podřízené CA. Proměnná prostředí je v Dockeru vidět v `docker inspect`, nepřichází v úvahu. Zvažované cesty: soubor jen pro čtení (Docker secrets), zadání přes správu démona po startu (od 0.4), nebo HSM (od 0.5).
- **Přenosný ZIP / tar.gz zůstává** (knihovny vedle programů): root CA běží offline z živého USB nebo na vyhrazeném Raspberry Pi, kde se nic neinstaluje.
- **Ověření:** všechny soubory balíčku jsou podepsané klíčem vydání CertiFlow (viz Podpis balíčku); instalátory i ZIP mají navíc atestaci GitHubu (`gh attestation verify`). Podpis kódu pro Windows (SmartScreen) a macOS (Gatekeeper) se doplní později; vlastní CA na to použít nejde, systémy jí nedůvěřují.

## Podpis balíčku (od verze 0.1)

Stejný typ klíčů a stejný postup jako v LogicFlow (LogicFlow Klíče), ale **vlastní klíče CertiFlow** – projekty na sobě nezávisí:

```
Root klíč CertiFlow  (Ed25519 / Minisign; offline, USB disk; veřejná část zabudovaná v programech)
 ├─ záložní root klíč (offline, jiné místo)
 └─ klíč vydání           (GitHub Secrets repozitáře CA) → podpisy všech souborů při vydání
```

- **Ve workflow Vydání** se po sestavení a před zabalením do instalátorů podepíše **každý soubor balíčku**: knihovny (`.dll` / `.so` / `.dylib`), programy, profily certifikátů (`profily/*.toml`) a jazykové soubory. Podpis leží vedle souboru (`.minisig`), navíc podepsaný soubor `SHA256SUMS`. Podepsané profily chrání i pravidla vydávání certifikátů.
- Případný pozdější podpis kódu Windows / macOS (Authenticode, Apple) soubory mění, proto proběhne **před** podpisem Minisign.
- **Certifikát klíče vydání** (`klice/vydani.cfcert`, podepsaný rootem) a **seznam odvolaných klíčů** (`klice/odvolane.json`) jsou v repozitáři a v každém balíčku. Odvolání platí od data `neplatne_od` jako v LogicFlow.
- **Při spuštění** programy ověří řetězec root → certifikát klíče vydání → podpis souboru u každé knihovny před načtením a u profilů a jazykových souborů před použitím.
- Podpis jde ověřit i bez CertiFlow: `minisign -V -m SHA256SUMS -p root.pub` (přes certifikát klíče vydání).
- **Vlastní sestavení ze zdrojového kódu** podpisy vydání nemá: buď se sestaví s vlastním root klíčem (proměnná při sestavení), nebo s volbou `vyvoj`, která povolí nepodepsané soubory a v programu ukáže „Neoficiální sestavení“ (jako LogicFlow).
- Otisk root klíče (`CF-XXXX-XXXX-XXXX-XXXX-XXXX`) se zveřejní v repozitáři, v nápovědě a na webu. Postup vytvoření klíčů bude v `docs/postup-klicu-vydani.md` podle postupu LogicFlow Klíče; první root jde vytvořit i standardním nástrojem `minisign`.

## Sestavení a kontrola

Stejné jako v LogicFlow: workflow **CI** na každé větvi (formát, clippy, kontrola komentářů cs/en, testy na 6 platformách – Windows x64 a ARM64, macOS ARM64 a x64, Linux x64, Raspberry Pi), workflow **Vydání** s tagem `vX.Y.Z` (podpis všech souborů klíčem vydání CertiFlow, instalátory `.msi`, `.deb`, `.rpm`, `.pkg`, balíček `.spk`, obraz Docker a přenosné ZIP pro všechny platformy, **atestace GitHubu**) a průběžné sestavení z `main`. Navíc testy profilů proti OpenSSL a pkilint (docs/profily-certifikatu.md, oddíl 6). Kontrola tajemství (`scripts/kontrola.py`) běží od začátku.

## Pořadí práce

1. **0.1** – workspace, `certiflow-jadro` jako sdílená knihovna s C rozhraním (`certiflow.h`), `certiflow-api` (načtení knihoven za běhu po ověření podpisu), `certiflow-overeni`, klíče CertiFlow (root, záložní root, klíč vydání) a podpis všech souborů ve workflow Vydání, programy `certiflow` (příkazová řádka) a `certiflowd` (démon), systémové cesty, instalátor `.deb` se systemd pro Linux a Raspberry Pi; v jádře (algoritmy, rozhraní podepisovače, klíče, root a podřízené CA, DN, rozšíření, profily, vydání, CRL, PKCS#10, PKCS#12, úložiště, deník), příkazová řádka, **démon autority** se šifrovaným síťovým přenosem (TLS se vzájemným ověřením, certifikáty služeb) i předáváním souborem, testy s OpenSSL a pkilint.
2. **0.2** – `certiflow-vzhled` (kopie z LogicFlow), program `certiflow-gui`, CI na 6 platformách, instalátory `.msi`, `.pkg`, `.rpm`, balíček `.spk` pro Synology a obraz Docker, a vydání.
3. **0.3** – knihovna `certiflow-razitka`: server RFC 3161 a OCSP.
4. **0.4** – víceúrovňová CA: role Autorita / Registrační autorita / Klient, stavy žádosti, podpis RA, certifikát operátora RA, démon vyřizuje žádosti potvrzené RA; **správa běžícího démona** (místní socket a mTLS, role správce / schvalovatel / auditor, certifikát správce, dvojí potvrzení kritických změn, okno Správa démona v GUI).
5. **0.5** – `certiflow-hsm` (PKCS#11: HSM, čipové karty), prohlížeč a kontrola cizích certifikátů, obnova a prodloužení, šablony profilů.
6. **0.6** – Brainpool.

---

**[en]** Structure of CertiFlow (proposal): a Cargo workspace with `certiflow-jadro` (keys, certificates, profiles, CRL, PKCS#10, PKCS#12, CA storage, log – no GUI, no network, RustCrypto only), `certiflow-razitka` (RFC 3161 time-stamping and OCSP, from 0.3), `certiflow-vzhled` (a copy of the LogicFlow look, so CertiFlow builds independently) the `certiflow-api` Rust layer and the programs `certiflow` (command line), `certiflowd` (daemon) and `certiflow-gui` (egui GUI). Two offline roots (RSA 4096, ECC P-521) certify subordinate CAs split by certificate type and algorithm. From 0.1 subordinate CAs can run as a daemon/service, exchanging requests over mutual TLS with CertiFlow's own service certificates or as files. From 0.4 the program runs in one of three roles – authority, registration authority, end-user client – and the daemon processes RA-confirmed requests. From 0.5 `certiflow-hsm` adds PKCS#11 keys (HSM, smart cards). A signer interface in the core (0.1) makes this possible without core changes. CertiFlow is not a single file: the core and modules are shared libraries (.dll / .so / .dylib) with a stable C interface (`certiflow.h`), used by three executables – `certiflow` (command line), `certiflowd` (daemon) and `certiflow-gui` (all roles). It is installed with native installers (.deb from 0.1; .msi, .pkg, .rpm from 0.2) that register the daemon service; from 0.2 the daemon is also a Synology DSM 7 package (.spk) and a Docker image (amd64 / arm64) without the root commands; a portable ZIP stays for the offline root. Every file of the package (libraries, programs, profiles, language files) is signed in the release workflow with CertiFlow's own Ed25519 / Minisign release key, certified by an offline CertiFlow root key (same key type and procedure as LogicFlow); the programs load libraries at run time only after verifying their signature, with the verifier compiled statically into each program. Each CA is one folder with its settings, certificate, encrypted key (the root key lives offline), issued certificates, CRLs and log. The GUI has workspaces Authorities · Requests · Certificates · Revocation · Time-stamps · Log and an Issue Certificate wizard. Builds and CI follow LogicFlow, plus profile tests against OpenSSL and pkilint.
