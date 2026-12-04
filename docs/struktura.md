# Struktura programu CertiFlow

**Stav:** návrh ke schválení (4. 12. 2026). Vychází ze struktury programu [LogicFlow Klíče](https://github.com/SJFidrmuc/LogicFlow-klice/blob/main/docs/struktura.md), ale CertiFlow je samostatný: nebere knihovny z repozitáře LogicFlow, vzhled si přebírá jako kopii.

## Části (Cargo workspace)

| Crate | Co dělá | Závislosti |
| --- | --- | --- |
| `certiflow-jadro` | klíče, certifikáty, profily, CRL, žádosti, PKCS#12, úložiště autority, deník; **bez grafiky a bez sítě** | RustCrypto: `ed25519-dalek`, `p256`, `p384`, `p521`, `ecdsa`, `rsa`, `x509-cert`, `der`, `spki`, `pkcs8` (šifrování PBES2 + scrypt), `pkcs12`, `sha2`, `zeroize`; `serde`, `toml` |
| `certiflow-razitka` | časová razítka RFC 3161 (`x509-tsp`, `cms`) a odpovídač OCSP (`x509-ocsp`) včetně malého serveru HTTP (od verze 0.3) | `certiflow-jadro` |
| `certiflow-vzhled` | motivy (tmavý, světlý, podle systému), palety, písma Ubuntu Light a Hack, společné prvky rozhraní – **kopie** `logicflow-vzhled` bez barev logických signálů | `egui` |
| `certiflow` | program: grafické rozhraní (egui / eframe) a příkazová řádka | všechny výše |

Proč kopie vzhledu, a ne sdílená knihovna: CertiFlow má jít sestavit a vydávat nezávisle na verzích LogicFlow. Změny vzhledu v LogicFlow se do CertiFlow přenášejí ručně pull requestem.

Stejně jako LogicFlow: Rust edice 2024 (rust 1.95 nebo novější), licence MIT, `lto = "thin"`, `strip = true`.

## Moduly jádra (`certiflow-jadro`)

| Modul | Co dělá |
| --- | --- |
| `algoritmus.rs` | výčet algoritmů (Ed25519, P-256, P-384, P-521, RSA 2048/3072/4096, PKCS#1 v1.5 / PSS), vytvoření klíče, podpis, OID |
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
 ├─ retez.pem              řetězec až ke kořeni (veřejný)
 ├─ ca.cfklic              soukromý klíč – PKCS#8 zašifrovaný heslem; u kořenové CA jen na USB disku, ne tady
 ├─ vydane/                vydané certifikáty <sériové číslo>.crt + index.json (stav, platnost, profil)
 ├─ crl/                   vydané seznamy zneplatněných certifikátů
 └─ denik.jsonl            deník operací
```

Kořenová CA se vytváří a používá offline (postup jako v LogicFlow Klíče: USB disk, dvě hesla, papírová záloha, záznam o vytvoření). Pro výuku jde zvolit „cvičnou autoritu“ s klíčem v její složce.

## Grafické rozhraní (od verze 0.2)

Vzhled jako LogicFlow a LogicFlow Klíče: tmavý / světlý motiv, písmo Ubuntu Light a Hack, horní lišta s logem „CertiFlow“, nabídkami a přepínačem pracovních ploch, oblasti se záhlavím, stavový řádek, přepínač CS / EN.

- **Nabídky:** Soubor · Autority · Certifikáty · Odvolání · Razítka · Nápověda.
- **Horní lišta:** zvolená autorita, stav jejího klíče („Klíč nenačten“ / „Klíč načten“ jen během podpisu), indikátor serveru razítek a OCSP (od 0.3).
- **Pracovní plochy:**

| Pracovní plocha | Co v ní je |
| --- | --- |
| Autority | strom hierarchie (kořen → zprostředkující CA), vytvoření kořene a podřízené CA, podpis certifikátu CA, nastavení adres a politik |
| Žádosti | načtené žádosti PKCS#10, kontrola proti profilu, vytvoření klíče a žádosti v programu |
| Certifikáty | vydané certifikáty (platné, brzy vyprší, odvolané), detail s rozborem polí, export, prodloužení |
| Odvolání | odvolání certifikátu s důvodem a datem, vydání CRL |
| Razítka | certifikáty TSU, spuštění serveru RFC 3161, zkušební razítko a ověření (od 0.3) |
| Deník | záznam všech operací |

- **Okno Vydat certifikát:** průvodce v krocích – profil → držitel (pole podle profilu, kontrola IČO a e-mailu) → klíč (ze žádosti, nebo nový) → platnost a volby (QSCD, QWAC, S/MIME typ) → náhled certifikátu → podpis heslem → export.

## Role programu (od verze 0.4)

Víceúrovňová CA: jeden program, tři role. Roli určí nastavení nebo volba při spuštění (`certiflow --role autorita|ra|klient`); podle ní program ukáže jen příslušné pracovní plochy a nabídky.

```
Kořenová CA (offline)
 └─ Vydávající CA ──────────── role Autorita: schválí ověřenou žádost, vydá certifikát, odvolá
      └─ Registrační autorita ─ role RA: ověří totožnost, žádost podepíše certifikátem operátora RA
           └─ Klient ─────────── role Klient: vytvoří klíč a žádost, převezme a uloží certifikát
```

| Role | Pracovní plochy | Co vzniká |
| --- | --- | --- |
| Autorita | Autority · Žádosti · Certifikáty · Odvolání · Razítka · Deník | certifikáty, CRL, certifikáty operátorů RA |
| Registrační autorita | Žádosti k ověření · Ověřené · Deník | žádost podepsaná RA (`.cfzadost`), zamítnutí s důvodem |
| Klient | Moje žádosti · Moje certifikáty | klíč (`.cfklic` / PKCS#12), žádost PKCS#10 |

Předávání mezi rolemi je souborem (USB disk, e-mail): klient → RA žádost PKCS#10, RA → autorita žádost podepsaná RA, autorita → klient balíček s certifikátem a řetězcem. Proto to funguje i s kořenovou CA offline. Klient soukromý klíč nikdy neposílá.

## Příkazová řádka

Stejné funkce jako rozhraní, pro skripty a CI:

```
certiflow autorita vytvorit --koren|--podrizena …
certiflow klic vytvorit --algoritmus p256|p384|p521|ed25519|rsa3072 …
certiflow zadost vytvorit|zkontrolovat …
certiflow vydat --profil kval-podpis|kval-pecet|osobni|tls|tsu …
certiflow odvolat <sériové číslo> --duvod …
certiflow crl vydat
certiflow export --pkcs12 …
certiflow razitka server|zadost|overit …     (od 0.3)
certiflow ocsp server                         (od 0.3)
certiflow ra overit|podepsat|zamitnout <žádost>   (od 0.4, role RA)
certiflow klient zadost|prevzit …             (od 0.4, role Klient)
certiflow zobrazit <soubor>                   (rozbor certifikátu, CRL, žádosti, razítka)
```

## Sestavení a kontrola

Stejné jako v LogicFlow: workflow **CI** na každé větvi (formát, clippy, kontrola komentářů cs/en, testy na 6 platformách – Windows x64 a ARM64, macOS ARM64 a x64, Linux x64, Raspberry Pi), workflow **Vydání** s tagem `vX.Y.Z` (balíčky pro všechny platformy, **atestace GitHubu**) a průběžné sestavení z `main`. Navíc testy profilů proti OpenSSL a pkilint (docs/profily-certifikatu.md, oddíl 6). Kontrola tajemství (`scripts/kontrola.py`) běží od začátku.

## Pořadí práce

1. **0.1** – workspace, `certiflow-jadro` (algoritmy, klíče, DN, rozšíření, profily, vydání, CRL, PKCS#10, PKCS#12, úložiště, deník), příkazová řádka, testy s OpenSSL a pkilint.
2. **0.2** – `certiflow-vzhled` (kopie z LogicFlow), grafické rozhraní, CI na 6 platformách a vydání.
3. **0.3** – `certiflow-razitka`: server RFC 3161 a OCSP.
4. **0.4** – víceúrovňová CA: role Autorita / Registrační autorita / Klient, stavy žádosti, podpis RA, certifikát operátora RA, předávání souborem.
5. **0.5** – prohlížeč a kontrola cizích certifikátů, obnova a prodloužení, šablony profilů.
6. **0.6** – PKCS#11 (čipové karty, HSM), Brainpool.

---

**[en]** Structure of CertiFlow (proposal): a Cargo workspace with `certiflow-jadro` (keys, certificates, profiles, CRL, PKCS#10, PKCS#12, CA storage, log – no GUI, no network, RustCrypto only), `certiflow-razitka` (RFC 3161 time-stamping and OCSP, from 0.3), `certiflow-vzhled` (a copy of the LogicFlow look, so CertiFlow builds independently) and the `certiflow` program (egui GUI and command line). From 0.4 the program runs in one of three roles – authority, registration authority, end-user client – exchanging requests and certificates as files. Each CA is one folder with its settings, certificate, encrypted key (the root key lives offline), issued certificates, CRLs and log. The GUI has workspaces Authorities · Requests · Certificates · Revocation · Time-stamps · Log and an Issue Certificate wizard. Builds and CI follow LogicFlow, plus profile tests against OpenSSL and pkilint.
