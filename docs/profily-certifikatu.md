# Profily certifikátů CertiFlow

**Stav:** návrh ke schválení (4. 12. 2026). Vzorem jsou zveřejněné certifikační politiky českých CA a normy ETSI EN 319 412 (profily certifikátů), ETSI EN 319 422 (časová razítka) a požadavky CA/Browser Forum (TLS, S/MIME). Přesné hodnoty se před implementací ověří proti aktuálním politikám a normám.

Zdroje vzorů:
- PostSignum QCA – certifikační politika pro kvalifikované certifikáty pro elektronický podpis v. 2.0 (oddíl 7.1, profil certifikátu, CRL a OCSP);
- Národní certifikační autorita (provozuje I.CA) – politika kvalifikovaných certifikátů pro elektronickou pečeť, kryptografie EC v. 1.02 (oddíl 7.1);
- PostSignum QCA – politika certifikátů TSA v. 1.6;
- ETSI EN 319 412-1 až -5, ETSI EN 319 422, RFC 5280, RFC 3739, RFC 3161, RFC 5816, RFC 8410, CA/B Forum Baseline Requirements (TLS) a S/MIME Baseline Requirements.

## 1. Algoritmy

| Algoritmus | Klíč (OID) | Podpis | Poznámka |
| --- | --- | --- | --- |
| **Ed25519** | 1.3.101.112 | Ed25519 (RFC 8410) | stejná křivka jako v LogicFlow Klíče (Minisign); u českých CA se zatím nepoužívá a běžný software pro podpis dokumentů ho v certifikátech často neumí – vhodný pro vnitřní PKI a výuku |
| **ECDSA P-256** | id-ecPublicKey + 1.2.840.10045.3.1.7 | ecdsa-with-SHA256 (1.2.840.10045.4.3.2) | koncové certifikáty (vzor: pečeť Národní CA) |
| **ECDSA P-384** | id-ecPublicKey + 1.3.132.0.34 | ecdsa-with-SHA384 (…4.3.3) | podřízené CA, TSU |
| **ECDSA P-521** | id-ecPublicKey + 1.3.132.0.35 | ecdsa-with-SHA512 (…4.3.4) | kořenová CA ECC (vzor: kořen Národní CA) |
| **RSA 2048 / 3072 / 4096** | rsaEncryption | sha256/384/512WithRSAEncryption, volitelně RSASSA-PSS | vzor: PostSignum QCA (RSA 2048 / 4096, SHA-256) |

Výchozí sada: dva kořeny – **RSA 4096** a **ECC P-521** (jako PostSignum, který má zvlášť kořen RSA a kořen ECC); podřízené CA **RSA 4096** pod kořenem RSA, **P-384** a **Ed25519** pod kořenem ECC; koncové certifikáty **RSA 2048–4096**, **P-256** nebo **Ed25519**. Technicky jde algoritmy kombinovat libovolně (kořen RSA může certifikovat CA s P-384), výchozí rozdělení ale drží v každém řetězci jednu rodinu algoritmů.

Klíč může ležet v souboru (PKCS#8 zašifrovaný heslem) nebo od verze 0.5 v HSM či na čipové kartě (PKCS#11). Ed25519 v HSM vyžaduje zařízení s PKCS#11 3.0 (mechanismus CKM_EDDSA).

Později (verze 0.6): křivky Brainpool P256r1 / P384r1, až budou knihovny RustCrypto dost vyzrálé; Ed448 podle zájmu.

## 2. Společné vlastnosti všech certifikátů

- X.509 v3 (RFC 5280), sériové číslo 16 náhodných bajtů (kladné, nejvýš 20 bajtů), čas v UTC.
- Řetězce v `UTF8String`, `countryName` a `serialNumber` v `PrintableString`.
- **AuthorityKeyIdentifier** a **SubjectKeyIdentifier** (SHA-1 z veřejného klíče podle RFC 5280, metoda 1; volitelně zkrácená SHA-256).
- **CRLDistributionPoints**: jedna až tři adresy HTTP (PostSignum i Národní CA uvádějí tři).
- **AuthorityInformationAccess**: `caIssuers` (certifikát vydávající CA) a `ocsp` (od verze 0.3).
- **CertificatePolicies** (nekritické): OID politiky autority, OID politiky ETSI nebo CA/B Forum podle profilu, CPS URI a uživatelské oznámení (např. odkaz na nařízení (EU) 910/2014).
- **OID vlastních politik:** CertiFlow potřebuje vlastní větev OID. Návrh: požádat IANA o bezplatné Private Enterprise Number (`1.3.6.1.4.1.<PEN>`) a politiky číslovat pod ním. Do té doby se v testech používá dokumentační větev `2.999` (nesmí se dostat do skutečných certifikátů).

## 3. Certifikáty autorit

**Hierarchie:**

```
CertiFlow Root CA RSA (RSA 4096, 25 let, offline)      CertiFlow Root CA ECC (P-521, 25 let, offline)
 ├─ Kvalifikovaná CA RSA                                 ├─ Kvalifikovaná CA ECC (P-384)
 ├─ Komerční CA RSA                                      ├─ Komerční CA ECC (P-384)
 ├─ TLS CA RSA                                           ├─ TLS CA ECC (P-384)
 ├─ TSA CA RSA                                           ├─ TSA CA ECC (P-384)
 └─ CA infrastruktury RSA                                ├─ CA infrastruktury ECC (P-384)
                                                         └─ Ed25519 CA (vnitřní PKI, výuka)
```

- Zakládají se jen podřízené CA, které autorita potřebuje.
- **Kvalifikovaná CA** vydává profily 4.1 a 4.2, **Komerční CA** 4.3, **TLS CA** 4.4, **TSA CA** 4.5, **CA infrastruktury** certifikáty operátorů RA (4.6), certifikáty služeb pro šifrovaný přenos (4.7) a certifikáty správců démona (4.8).
- **Kořen** podepisuje jen certifikáty podřízených CA a jejich seznam odvolání (ARL, vydání zhruba jednou ročně a při odvolání podřízené CA). Jinak se nepoužívá a je offline.
- Každá podřízená CA má v rozšíření ExtendedKeyUsage jen účely svého typu.

| Pole | Kořenová CA | Podřízená (vydávající) CA |
| --- | --- | --- |
| Subject | C, O, `organizationIdentifier` (NTRCZ-IČO), CN (např. „CertiFlow Root CA ECC“) | stejně, CN s typem, algoritmem a číslem CA (vzor „PostSignum Qualified CA 4“) |
| BasicConstraints | kritické, cA = true, bez omezení délky | kritické, cA = true, pathLenConstraint = 0 |
| KeyUsage | kritické: keyCertSign, cRLSign | kritické: keyCertSign, cRLSign (+ digitalSignature pro podpis OCSP) |
| ExtendedKeyUsage | není | volitelně omezení podle účelu; CA pro TLS **bez** clientAuth (Chrome od 15. 6. 2026 nedůvěřuje zprostředkujícím CA s clientAuth) |
| Klíč | RSA 4096 / P-521 | RSA 4096 / P-384 / Ed25519 |
| Platnost | 25 let | 10–12 let (vždy kratší než zbytek platnosti kořene) |

## 4. Profily koncových certifikátů

### 4.1 Kvalifikovaný certifikát pro elektronický podpis – fyzická osoba (ETSI EN 319 412-2)

Vzor: PostSignum QCA.

- **Subject:** C = CZ; CN = jméno a příjmení včetně titulů; givenName; surname; serialNumber = jednoznačný identifikátor osoby (formát volitelný: vlastní číslo klienta jako PostSignum „P…“, nebo sémantický identifikátor ETSI `PNOCZ-…`, `IDCCZ-…`, `PASCZ-…`); u zaměstnanců O, `organizationIdentifier` NTRCZ-IČO, OU, title; volitelně L.
- **SubjectAltName:** rfc822Name (e-mail, 1–3); volitelně otherName **identifikátor klienta MPSV** (OID 1.3.6.1.4.1.11801.2.1), který české CA uvádějí.
- **KeyUsage** (kritické): nonRepudiation, digitalSignature; keyEncipherment jen pro RSA a jen bez QSCD (jako PostSignum).
- **ExtendedKeyUsage:** emailProtection (1.3.6.1.5.5.7.3.4), podpis dokumentů Microsoft (1.3.6.1.4.1.311.10.3.12).
- **CertificatePolicies:** QCP-n (0.4.0.194112.1.0), nebo QCP-n-qscd (0.4.0.194112.1.2), když je klíč na QSCD; + vlastní politika.
- **QCStatements:** QcCompliance (0.4.0.1862.1.1); QcType esign (0.4.0.1862.1.6.1); QcPDS (0.4.0.1862.1.5) s odkazy na podmínky česky a anglicky; QcSSCD (0.4.0.1862.1.4) jen při volbě „klíč na QSCD“; volitelně sémantický identifikátor osoby (id-etsi-qcs-semanticsId-Natural, 0.4.0.194121.1.1) a QcCClegislation.
- **Platnost:** nastavitelná, výchozí 1 rok.

### 4.2 Kvalifikovaný certifikát pro elektronickou pečeť – právnická osoba (ETSI EN 319 412-3)

Vzor: Národní CA (EC) a PostSignum.

- **Subject:** C = CZ; CN = název pečeti (bez domény a IP adresy); O = název organizace; **organizationIdentifier** (2.5.4.97) ve tvaru `NTRCZ-<IČO>`, `VATCZ-<DIČ>` nebo `XX:CZ-<id>`; volitelně OU a adresa (L, street, postalCode – buď všechny, nebo žádná).
- **BasicConstraints:** cA = false.
- **KeyUsage** (kritické): digitalSignature, nonRepudiation.
- **ExtendedKeyUsage:** emailProtection; volitelně podpis dokumentů.
- **CertificatePolicies:** QCP-l (0.4.0.194112.1.1), nebo QCP-l-qscd (0.4.0.194112.1.3).
- **QCStatements:** QcCompliance; QcType eseal (0.4.0.1862.1.6.2); QcPDS; QcSSCD jen s QSCD; volitelně sémantický identifikátor právnické osoby (0.4.0.194121.1.2).
- **Algoritmus a platnost podle vzoru:** P-256, ecdsa-with-SHA256, 1095 dní.

### 4.3 Komerční osobní certifikát / e-mail (S/MIME)

Vzor: komerční certifikáty českých CA a S/MIME Baseline Requirements CA/B Forum.

- **Subject:** jako u 4.1 (fyzická osoba) nebo 4.2 (organizace), bez QcStatements.
- **SubjectAltName:** rfc822Name (povinně, profil S/MIME).
- **KeyUsage** (kritické): digitalSignature, nonRepudiation; pro šifrování keyEncipherment (RSA) nebo keyAgreement (ECC). Volba „jen podpis / jen šifrování / obojí“.
- **ExtendedKeyUsage:** emailProtection; ve variantě „víceúčelový“ i clientAuth a podpis dokumentů.
- **CertificatePolicies:** volitelně OID S/MIME BR (2.23.140.1.5.x.y podle typu ověření – mailbox, organization, sponsored, individual – a varianty strict / multipurpose / legacy), jinak NCP (0.4.0.2042.1.1).
- **Platnost:** výchozí 1 rok (S/MIME BR dovolují nejvýš 825 dní).

### 4.4 Serverový certifikát TLS (DV / OV, varianta QWAC)

Vzor: komerční serverové certifikáty, ETSI EN 319 412-4 pro QWAC.

- **Subject:** DV – jen CN (nepovinné); OV – C, O, L, CN, volitelně `organizationIdentifier`.
- **SubjectAltName** (povinné): dNSName (i zástupné `*.domena.cz`), iPAddress.
- **KeyUsage** (kritické): digitalSignature; u RSA i keyEncipherment.
- **ExtendedKeyUsage:** jen serverAuth (1.3.6.1.5.5.7.3.1).
- **CertificatePolicies:** DV 2.23.140.1.2.1 nebo OV 2.23.140.1.2.2, pro ETSI DVCP / OVCP; QWAC navíc QCP-w (0.4.0.194112.1.4).
- **QCStatements (jen QWAC):** QcCompliance, QcType web (0.4.0.1862.1.6.3), QcPDS.
- **Platnost** podle CA/B Forum (SC-081): nejvýš 200 dní od 15. 3. 2026, 100 dní od 15. 3. 2027, 47 dní od 15. 3. 2029. Program limit hlídá podle data vydání (lze vypnout pro vnitřní PKI).
- Bez Certificate Transparency (SCT) – CertiFlow není veřejně důvěryhodná CA.

### 4.5 Certifikát pro časová razítka (TSU) a časové razítko

Vzor: PostSignum TSA (certifikát pro ověření kvalifikované elektronické pečeti na kvalifikovaných časových razítkách), ETSI EN 319 422.

**Certifikát TSU:**
- **Subject:** C, O, `organizationIdentifier`, CN s označením jednotky (např. „CertiFlow TSU 1“).
- **KeyUsage** (kritické): digitalSignature, nonRepudiation.
- **ExtendedKeyUsage** (**kritické**, jediný účel): timeStamping (1.3.6.1.5.5.7.3.8) – vyžaduje RFC 3161.
- **QCStatements** (varianta „kvalifikovaná“): QcCompliance, QcType eseal.
- **Platnost:** klíč TSU razítkuje jen první část platnosti (vzor PostSignum: asi 1 rok), zbytek slouží k ověřování.

**Časové razítko (od verze 0.3):**
- Protokol RFC 3161 přes HTTP (`application/timestamp-query`), token CMS SignedData s atributem `signing-certificate-v2` (RFC 5816).
- `TSTInfo`: OID politiky razítek, otisk dat SHA-256 / 384 / 512, sériové číslo, čas, přesnost (`accuracy`), `nonce` z žádosti, `ordering` = false.
- Varianta „kvalifikované“: rozšíření `qcStatements` v `TSTInfo` s esi4-qtstStatement-1 (0.4.0.19422.1.1) podle ETSI EN 319 422.
- Zdroj času: systémové hodiny synchronizované NTP; program při startu serveru zkontroluje odchylku a stav zapíše do deníku.

### 4.6 Certifikát operátora registrační autority (od verze 0.4)

Pro roli Registrační autorita: operátor RA tímto certifikátem podepisuje ověřené žádosti (CMS SignedData nad PKCS#10).

- **Subject:** C, CN = jméno operátora, O a `organizationIdentifier` organizace RA, OU = název pracoviště RA.
- **BasicConstraints:** cA = false.
- **KeyUsage** (kritické): digitalSignature.
- **ExtendedKeyUsage:** vlastní účel „podpis žádostí RA“ (OID ve větvi CertiFlow, viz oddíl 2); bez serverAuth a clientAuth.
- **CertificatePolicies:** vlastní politika RA.
- **Platnost:** výchozí 2 roky. Autorita přijme žádost jen s platným a neodvolaným certifikátem operátora RA, který sama vydala.

### 4.7 Certifikát služby pro šifrovaný přenos (od verze 0.1)

Pro síťovou komunikaci s démonem autority (TLS se vzájemným ověřením) – od 0.1 pro skripty a jiné programy, které žádosti posílají, od 0.4 i pro pracoviště RA. Vydává CA infrastruktury; démon důvěřuje jen certifikátům z vlastní hierarchie CertiFlow.

- **Server (démon autority):** CN a SubjectAltName = dNSName nebo iPAddress serveru; KeyUsage digitalSignature (+ keyEncipherment u RSA); ExtendedKeyUsage serverAuth.
- **Klient (odesílatel žádostí – skript, pracoviště RA, případně klient):** CN = název pracoviště; KeyUsage digitalSignature; ExtendedKeyUsage clientAuth.
- **Platnost:** výchozí 1 rok, obnova z programu. Nejde o veřejné TLS, limity CA/B Forum se neuplatňují.
- Certifikát služby je oddělený od certifikátu operátora RA (4.6): jedním se šifruje spojení, druhým se podepisují žádosti.

### 4.8 Certifikát správce démona (od verze 0.4)

Pro správu běžícího démona přes síť (TLS se vzájemným ověřením). Vydává CA infrastruktury.

- **Subject:** C, CN = jméno správce, O a `organizationIdentifier` organizace, OU = role (správce / schvalovatel / auditor) – démon roli bere z **vlastního rozšíření certifikátu** (OID ve větvi CertiFlow), ne z textu jména.
- **BasicConstraints:** cA = false.
- **KeyUsage** (kritické): digitalSignature.
- **ExtendedKeyUsage:** vlastní účel „správa démona CertiFlow“ + clientAuth; bez serverAuth.
- **Platnost:** výchozí 1 rok; krátká platnost je záměr. Odvolaný certifikát démon odmítne; dvojí potvrzení vyžaduje dva různé certifikáty.
- Certifikát správce je oddělený od certifikátu služby (4.7) a certifikátu operátora RA (4.6).

## 5. CRL a OCSP

- **CRL** (verze 2): thisUpdate, nextUpdate; u položky sériové číslo, datum odvolání, CRLReason a volitelně InvalidityDate (nekritické); rozšíření AuthorityKeyIdentifier a CRLNumber. Stav certificateHold se nepoužívá (jako Národní CA). Vydání nového CRL ručně nebo plánovaně (vzor: nejméně jednou za 24 hodin).
- **OCSP** (od verze 0.3): RFC 6960 a RFC 5019 přes HTTP, vlastní certifikát odpovídače s `id-pkix-ocsp-nocheck`, na dotaz na cizí certifikát odpověď `unauthorized`.

## 6. Kontrola profilů

Každý profil má v CI testy:
- `openssl x509 -text`, `openssl verify` (řetězec), `openssl crl`, `openssl ts -verify` (razítka);
- **pkilint** (DigiCert) – kontrola podle ETSI EN 319 412 a CA/B Forum (TLS, S/MIME);
- porovnání struktury s veřejnými certifikáty českých CA (jen veřejné certifikáty, žádné osobní údaje).

---

**[en]** Certificate profiles of CertiFlow (proposal): algorithms Ed25519, ECDSA P-256/384/521 and RSA 2048–4096; CA certificates; end-entity profiles for a qualified signature of a natural person (EN 319 412-2, modelled on PostSignum QCA), a qualified seal of a legal person (EN 319 412-3, modelled on the Czech National CA), commercial personal / S/MIME, TLS server (DV/OV, QWAC per EN 319 412-4, CA/B Forum validity limits) and time-stamping (TSU certificate with critical timeStamping EKU, RFC 3161 tokens per EN 319 422); CRL and OCSP profiles; checks with OpenSSL and pkilint in CI.
