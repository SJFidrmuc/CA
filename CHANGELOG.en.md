# Changelog – CertiFlow

All notable changes to the program. Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versions follow [Semantic Versioning](https://semver.org/). Czech: [CHANGELOG.md](CHANGELOG.md).

## [Unreleased]

### Added
- Repository skeleton: README, MIT license, proposed program structure (`docs/struktura.md`) and certificate profiles (`docs/profily-certifikatu.md`), protection against committing private keys and tokens (`.gitignore`, the `scripts/kontrola.py` check in CI).

### Fixed
- The author's name in the license ("Mgr. Stanislav Jan Fidrmuc").

## Roadmap

Approximate. Dates are set by the project author.

### 0.1 – core and command line
- **Keys:** Ed25519, ECDSA P-256 / P-384 / P-521, RSA 2048 / 3072 / 4096 (PKCS#1 v1.5 and PSS); private keys only as password-encrypted PKCS#8, wiped from memory after use; fingerprint `CF-XXXX-XXXX-XXXX-XXXX-XXXX`.
- **Authorities:** root CA (offline) and intermediate CAs, any combination of algorithms in the hierarchy.
- **Certificate profiles** structured like those of Czech CAs: qualified signature (natural person), qualified seal (legal person), commercial personal / S/MIME, TLS server (DV/OV, QWAC variant), time-stamping unit (TSU) certificate.
- **Revocation** and certificate revocation lists (CRL).
- **PKCS#10 requests**, export to PEM, DER, PKCS#12 and PKCS#7; CA storage in a folder, operation log.
- **Command line** for all operations.
- **Tests:** certificates, CRLs and chains verified with OpenSSL, profiles checked with pkilint (ETSI, CA/B Forum).

### 0.2 – graphical interface
- LogicFlow look (copied as `certiflow-vzhled`): themes, top bar, status bar, CS / EN.
- Workspaces **Authorities · Requests · Certificates · Revocation · Time-stamps · Log**, **Issue certificate** wizard.
- **Builds as in LogicFlow:** CI with tests on 6 platforms (including Raspberry Pi), releases with packages and GitHub attestations, continuous builds from `main`.

### 0.3 – time-stamping and OCSP
- RFC 3161 time-stamping server with the ETSI EN 319 422 profile (variant with the qualified time-stamp qcStatement), creating and verifying time-stamps.
- OCSP responder (RFC 6960 / 5019).

### 0.4 – multi-level CA (authority / registration authority / client)
- **One program in three roles**, chosen at start or in the settings:
  - **Authority** – root and issuing CA: approving verified requests, issuing certificates, revocation;
  - **Registration authority (RA)** – verifying the applicant's identity (ID document, company ID, e-mail), checking the request against the profile, the RA operator signs the request, rejection with a reason;
  - **Client** – the end user creates a key and a PKCS#10 request, sends it to the RA, receives the certificate and stores it (PKCS#12, system store).
- **Request states:** submitted → verified by RA → approved → issued / rejected; every transition is logged.
- **RA operator signature on the request** (CMS SignedData over PKCS#10) and an **RA operator certificate profile**; the authority accepts requests only from RAs it has certified.
- **Exchange as files** (USB drive, e-mail) – works with an offline root CA; a package for the client with the certificate and chain.
- Workspaces per role (RA: Requests to verify · Verified · Log; Client: My requests · My certificates).

### 0.5 – inspecting and managing certificates
- Certificate viewer with a breakdown per ETSI EN 319 412, chain verification also for third-party certificates (e.g. PostSignum, I.CA).
- Certificate renewal and extension, expiry warnings, custom profile templates.

### 0.6 – hardware keys
- CA keys on smart cards and HSMs via PKCS#11.
- Brainpool P256r1 / P384r1 curves.

### 1.0 – stable version
- In-program help, manual, root CA creation procedure.
