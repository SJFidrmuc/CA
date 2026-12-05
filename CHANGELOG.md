# Přehled změn – CertiFlow

Všechny podstatné změny programu. Formát podle [Keep a Changelog](https://keepachangelog.com/cs/1.1.0/), verze podle [Semantic Versioning](https://semver.org/lang/cs/). Anglicky: [CHANGELOG.en.md](CHANGELOG.en.md).

## [Nevydáno]

### Přidáno
- Základ repozitáře: README, licence MIT, návrh struktury programu (`docs/struktura.md`) a profilů certifikátů (`docs/profily-certifikatu.md`), ochrana proti nahrání soukromých klíčů a tokenů (`.gitignore`, kontrola `scripts/kontrola.py` v CI).

### Opraveno
- Jméno autora v licenci („Mgr. Stanislav Jan Fidrmuc“).

## Plán dalších verzí

Orientační. Termíny určí autor projektu.

### 0.1 – jádro a příkazová řádka
- **Klíče:** Ed25519, ECDSA P-256 / P-384 / P-521, RSA 2048 / 3072 / 4096 (PKCS#1 v1.5 i PSS); soukromé klíče jen jako PKCS#8 zašifrovaný heslem, po použití vymazané z paměti; otisk `CF-XXXX-XXXX-XXXX-XXXX-XXXX`.
- **Rozhraní podepisovače** v jádře: klíč v souboru nyní, HSM / čipová karta (PKCS#11) později bez změny jádra.
- **Práce s root klíčem jen lokálně a interaktivně** (příkazová řádka `certiflow root …`, od 0.2 i okno aplikace): aplikace ji signalizuje, každou operaci (vytvoření, podpis podřízené CA, odvolání, ARL) je nutné potvrdit a zadat heslo; ve skriptu, z roury ani vzdáleně se root nepoužije.
- **Autority:** dvě root CA (RSA 4096 a ECC P-521, platnost 25 let, offline), které podepisují jen podřízené CA a seznam jejich odvolání; **podřízené CA podle typu certifikátu a algoritmu** (Kvalifikovaná, Komerční, TLS, TSA, CA infrastruktury; RSA nebo ECC, Ed25519 pod rootem ECC), zakládají se jen potřebné.
- **Profily certifikátů** se strukturou podle českých CA: kvalifikovaný podpis fyzické osoby, kvalifikovaná pečeť právnické osoby, komerční osobní / S/MIME, serverový TLS (DV/OV, varianta QWAC), certifikát pro časová razítka (TSU).
- **Odvolání** a seznam zneplatněných certifikátů (CRL).
- **Žádosti PKCS#10**, export PEM, DER, PKCS#12 a PKCS#7; úložiště autority ve složce, deník operací.
- **Příkazová řádka** pro všechny operace.
- **Autorita jako démon / služba** hned od startu (systemd, služba Windows, launchd): podřízené CA přijímají žádosti, vydávají certifikáty automaticky nebo po ručním schválení (nastavení pro každou CA a profil) a plánovaně vydávají CRL.
- **Dvojí přenos žádostí a certifikátů:** **šifrovaně po síti** – TLS se vzájemným ověřením, démon i odesílatel mají certifikáty služby od CA infrastruktury vlastní CertiFlow; a **souborem** (sledovaná složka Příchozí / Vydané, USB disk).
- **Sdílené knihovny místo jednoho souboru:** jádro jako `certiflow_jadro.dll` / `.so` / `.dylib` se stabilním rozhraním v C (`certiflow.h`), programy `certiflow` (příkazová řádka) a `certiflowd` (démon); knihovny se načítají za běhu jen z instalační složky.
- **Podpis balíčku:** vlastní klíče CertiFlow stejného typu jako LogicFlow (Ed25519 / Minisign) – root a záložní root offline, klíč vydání v GitHub Secrets s certifikátem od rootu; workflow Vydání podepíše všechny soubory (knihovny, programy, profily, jazykové soubory) a `SHA256SUMS`; programy podpis knihovny ověří před načtením a profily před použitím; seznam odvolaných klíčů; vlastní sestavení jako „Neoficiální sestavení“.
- **Instalátor `.deb`** pro Linux x64 a Raspberry Pi: systémové cesty, uživatel `certiflow`, služba systemd; přenosný tar.gz pro offline root.
- **Démon nezávislý na systemd:** cesty (data, nastavení, sledované složky) a port jdou nastavit, démon běží pod neprivilegovaným uživatelem a nic nepředpokládá o správci služeb – tím se připravuje běh na Synology a v kontejneru (0.2).
- **Testy:** certifikáty, CRL a řetězce ověřené OpenSSL, profily kontrolované nástrojem pkilint (ETSI, CA/B Forum).

### 0.2 – grafické rozhraní
- Program `certiflow-gui`, vzhled LogicFlow (kopie jako `certiflow-vzhled`): motivy, horní lišta, stavový řádek, CS / EN.
- Pracovní plochy **Autority · Žádosti · Certifikáty · Odvolání · Razítka · Deník**, průvodce **Vydat certifikát**; stav démona (běží / zastaven, fronta žádostí, poslední CRL) v horní liště a jeho deník.
- **Sestavení jako v LogicFlow:** CI s testy na 6 platformách (včetně Raspberry Pi), vydání s atestací GitHubu, průběžné sestavení z `main`.
- **Nativní instalátory:** `.msi` (Windows x64 a ARM64, služba Windows), `.pkg` (macOS, launchd), `.rpm` (Linux); volitelné součásti (grafický program, příkazová řádka, služba autority, vývojářské soubory); přenosný ZIP dál pro offline root; všechny soubory podepsané klíčem vydání jako od 0.1.
- **Démon na NAS a v kontejneru:**
  - **Obraz Docker** `linux/amd64` a `linux/arm64` (základ na glibc, ne statický musl – knihovny se načítají za běhu): neprivilegovaný uživatel `certiflow`, svazky pro data autorit, nastavení a sledované složky, otevřený jen port TLS se vzájemným ověřením, zdravotní kontrola, deník i na standardní výstup, příklad `compose.yaml`; publikace v `ghcr.io` z workflow Vydání s atestací GitHubu.
  - **Balíček `.spk` pro Synology DSM 7** (x64 a aarch64): běh pod uživatelem balíčku (DSM 7 vyžaduje nižší práva), skripty spuštění a zastavení, konfigurace portu a sdílené složky pro sledované složky; instalace z Centra balíčků ručním nahráním (bez podpisu Synology, protože běží bez práv root).
  - V obou **příkazy `certiflow root …` zakázané při sestavení**; root zůstává jen na offline stroji z přenosného balíčku.

### 0.3 – časová razítka a OCSP
- Knihovna `certiflow_razitka` (`.dll` / `.so` / `.dylib`).
- Server časových razítek RFC 3161 s profilem ETSI EN 319 422 (varianta s qcStatement kvalifikovaného razítka), vytvoření a ověření razítka.
- Odpovídač OCSP (RFC 6960 / 5019).

### 0.4 – víceúrovňová CA (autorita / registrační autorita / klient)
- **Jeden program ve třech rolích**, volba při spuštění nebo v nastavení:
  - **Autorita** – root a vydávající CA: schválení ověřených žádostí, vydání certifikátu, odvolání;
  - **Registrační autorita (RA)** – ověření totožnosti žadatele (doklad, IČO, e-mail), kontrola žádosti proti profilu, podpis žádosti operátorem RA, zamítnutí s důvodem;
  - **Klient** – koncový uživatel vytvoří klíč a žádost PKCS#10, odešle ji RA, převezme certifikát a uloží ho (PKCS#12, systémové úložiště).
- **Stavy žádosti:** podaná → ověřená RA → schválená → vydaná / zamítnutá; každý přechod v deníku.
- **Podpis žádosti operátorem RA** (CMS SignedData nad PKCS#10) a **profil certifikátu operátora RA**; autorita přijme jen žádosti od RA, kterým sama vydala certifikát.
- **Předávání souborem** (USB disk, e-mail) – funguje i s root CA offline; balíček pro klienta s certifikátem a řetězcem.
- Pracovní plochy podle role (RA: Žádosti k ověření · Ověřené · Deník; Klient: Moje žádosti · Moje certifikáty).
- **Démon vyřizuje žádosti potvrzené RA:** ověří podpis a certifikát operátora RA, pak vydá certifikát automaticky nebo po ručním schválení; pracoviště RA se k démonu připojuje šifrovaně po síti (vlastní certifikát služby) nebo předává žádosti souborem.

- **Správa běžícího démona po ověření:** místní socket / roura (práva systému) a síť přes TLS se vzájemným ověřením s certifikátem správce (profil 4.8); role správce / schvalovatel / auditor; změna schvalování, limitů platnosti, plánu CRL a seznamu RA, pozastavení a obnovení vydávání, odvolání certifikátu, načtení nastavení bez restartu; **dvojí potvrzení kritických změn** druhým správcem; kontrola a návrat nastavení, záznam každé změny v deníku; příkazy `certiflow sprava …` a okno Správa démona v GUI. Klíče, vytváření CA a profily se za běhu měnit nedají.

### 0.5 – HSM, kontrola a správa certifikátů
- **Klíče autorit v HSM a na čipových kartách** přes PKCS#11 (knihovna `cryptoki`): RSA, ECDSA, Ed25519 (CKM_EDDSA, PKCS#11 3.0); testy v CI se SoftHSM2; vytvoření klíče přímo v zařízení; knihovna `certiflow_hsm` se načte jen při použití HSM.
- Prohlížeč certifikátů s rozborem polí podle ETSI EN 319 412, ověření řetězce i u cizích certifikátů (např. PostSignum, I.CA).
- Obnova a prodloužení certifikátů, upozornění na blížící se konec platnosti, vlastní šablony profilů.

### 0.6 – další křivky
- Křivky Brainpool P256r1 / P384r1.

### 1.0 – stabilní verze
- Nápověda v programu, příručka, postup vytvoření root autority.
