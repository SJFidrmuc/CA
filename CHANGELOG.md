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
- **Autority:** kořenová CA (offline) a zprostředkující CA, libovolná kombinace algoritmů v hierarchii.
- **Profily certifikátů** se strukturou podle českých CA: kvalifikovaný podpis fyzické osoby, kvalifikovaná pečeť právnické osoby, komerční osobní / S/MIME, serverový TLS (DV/OV, varianta QWAC), certifikát pro časová razítka (TSU).
- **Odvolání** a seznam zneplatněných certifikátů (CRL).
- **Žádosti PKCS#10**, export PEM, DER, PKCS#12 a PKCS#7; úložiště autority ve složce, deník operací.
- **Příkazová řádka** pro všechny operace.
- **Testy:** certifikáty, CRL a řetězce ověřené OpenSSL, profily kontrolované nástrojem pkilint (ETSI, CA/B Forum).

### 0.2 – grafické rozhraní
- Vzhled LogicFlow (kopie jako `certiflow-vzhled`): motivy, horní lišta, stavový řádek, CS / EN.
- Pracovní plochy **Autority · Žádosti · Certifikáty · Odvolání · Razítka · Deník**, průvodce **Vydat certifikát**.
- **Sestavení jako v LogicFlow:** CI s testy na 6 platformách (včetně Raspberry Pi), vydání s balíčky a atestací GitHubu, průběžné sestavení z `main`.

### 0.3 – časová razítka a OCSP
- Server časových razítek RFC 3161 s profilem ETSI EN 319 422 (varianta s qcStatement kvalifikovaného razítka), vytvoření a ověření razítka.
- Odpovídač OCSP (RFC 6960 / 5019).

### 0.4 – víceúrovňová CA (autorita / registrační autorita / klient)
- **Jeden program ve třech rolích**, volba při spuštění nebo v nastavení:
  - **Autorita** – kořenová a vydávající CA: schválení ověřených žádostí, vydání certifikátu, odvolání;
  - **Registrační autorita (RA)** – ověření totožnosti žadatele (doklad, IČO, e-mail), kontrola žádosti proti profilu, podpis žádosti operátorem RA, zamítnutí s důvodem;
  - **Klient** – koncový uživatel vytvoří klíč a žádost PKCS#10, odešle ji RA, převezme certifikát a uloží ho (PKCS#12, systémové úložiště).
- **Stavy žádosti:** podaná → ověřená RA → schválená → vydaná / zamítnutá; každý přechod v deníku.
- **Podpis žádosti operátorem RA** (CMS SignedData nad PKCS#10) a **profil certifikátu operátora RA**; autorita přijme jen žádosti od RA, kterým sama vydala certifikát.
- **Předávání souborem** (USB disk, e-mail) – funguje i s kořenovou CA offline; balíček pro klienta s certifikátem a řetězcem.
- Pracovní plochy podle role (RA: Žádosti k ověření · Ověřené · Deník; Klient: Moje žádosti · Moje certifikáty).

### 0.5 – kontrola a správa certifikátů
- Prohlížeč certifikátů s rozborem polí podle ETSI EN 319 412, ověření řetězce i u cizích certifikátů (např. PostSignum, I.CA).
- Obnova a prodloužení certifikátů, upozornění na blížící se konec platnosti, vlastní šablony profilů.

### 0.6 – hardwarové klíče
- Klíče autorit na čipových kartách a HSM přes PKCS#11.
- Křivky Brainpool P256r1 / P384r1.

### 1.0 – stabilní verze
- Nápověda v programu, příručka, postup vytvoření kořenové autority.
