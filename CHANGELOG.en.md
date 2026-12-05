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
- **Signer interface** in the core: a key in a file now, an HSM / smart card (PKCS#11) later without changing the core.
- **Root key work only locally and interactively** (command line `certiflow root …`, from 0.2 also the application window): the application signals it, every operation (creation, signing a subordinate CA, revocation, ARL) must be confirmed with the password; the root is never used in a script, from a pipe or remotely.
- **Authorities:** two root CAs (RSA 4096 and ECC P-521, 25-year validity, offline) that sign only subordinate CAs and their revocation list; **subordinate CAs per certificate type and algorithm** (Qualified, Commercial, TLS, TSA, Infrastructure; RSA or ECC, Ed25519 under the ECC root), created only as needed.
- **Certificate profiles** structured like those of Czech CAs: qualified signature (natural person), qualified seal (legal person), commercial personal / S/MIME, TLS server (DV/OV, QWAC variant), time-stamping unit (TSU) certificate.
- **Revocation** and certificate revocation lists (CRL).
- **PKCS#10 requests**, export to PEM, DER, PKCS#12 and PKCS#7; CA storage in a folder, operation log.
- **Command line** for all operations.
- **Authority as a daemon / service** from the start (systemd, Windows service, launchd): subordinate CAs receive requests, issue certificates automatically or after manual approval (set per CA and profile) and issue CRLs on schedule.
- **Two ways to exchange requests and certificates:** **encrypted over the network** – mutual TLS, the daemon and the sender hold service certificates from CertiFlow's own infrastructure CA; and **as files** (watched Incoming / Issued folders, USB drive).
- **Shared libraries instead of a single file:** the core as `certiflow_jadro.dll` / `.so` / `.dylib` with a stable C interface (`certiflow.h`), programs `certiflow` (command line) and `certiflowd` (daemon); libraries are loaded at run time only from the installation folder.
- **Package signing:** CertiFlow's own keys of the same type as LogicFlow (Ed25519 / Minisign) – root and backup root offline, release key in GitHub Secrets with a certificate from the root; the release workflow signs all files (libraries, programs, profiles, language files) and `SHA256SUMS`; the programs verify a library's signature before loading it and profiles before using them; revocation list; own builds shown as "Unofficial build".
- **`.deb` installer** for Linux x64 and Raspberry Pi: system paths, the `certiflow` user, systemd service; a portable tar.gz for the offline root.
- **Daemon independent of systemd:** paths (data, settings, watched folders) and the port are configurable, the daemon runs as an unprivileged user and assumes nothing about the service manager – this prepares running on Synology and in a container (0.2).
- **Tests:** certificates, CRLs and chains verified with OpenSSL, profiles checked with pkilint (ETSI, CA/B Forum).

### 0.2 – graphical interface
- The `certiflow-gui` program, LogicFlow look (copied as `certiflow-vzhled`): themes, top bar, status bar, CS / EN.
- Workspaces **Authorities · Requests · Certificates · Revocation · Time-stamps · Log**, **Issue certificate** wizard; daemon status (running / stopped, request queue, last CRL) in the top bar and its log.
- **Builds as in LogicFlow:** CI with tests on 6 platforms (including Raspberry Pi), releases with GitHub attestations, continuous builds from `main`.
- **Native installers:** `.msi` (Windows x64 and ARM64, Windows service), `.pkg` (macOS, launchd), `.rpm` (Linux); optional components (GUI, command line, authority service, developer files); portable ZIP still available for the offline root; all files signed with the release key as from 0.1.
- **Daemon on a NAS and in a container:**
  - **Docker image** `linux/amd64` and `linux/arm64` (glibc base, not static musl – libraries are loaded at run time): unprivileged `certiflow` user, volumes for authority data, settings and watched folders, only the mutual-TLS port exposed, health check, log also to standard output, an example `compose.yaml`; published to `ghcr.io` from the release workflow with a GitHub attestation.
  - **Synology DSM 7 package (`.spk`)** (x64 and aarch64): runs as the package user (DSM 7 requires lowered privileges), start and stop scripts, port and shared-folder configuration for the watched folders; installed by manual upload in Package Center (not signed by Synology, because it runs without root rights).
  - In both, **the `certiflow root …` commands are disabled at build time**; the root stays on an offline machine from the portable package.

### 0.3 – time-stamping and OCSP
- The `certiflow_razitka` library (`.dll` / `.so` / `.dylib`).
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
- **The daemon processes RA-confirmed requests:** it checks the RA operator's signature and certificate, then issues the certificate automatically or after manual approval; the RA workstation connects to the daemon encrypted over the network (its own service certificate) or hands over requests as files.

- **Managing the running daemon after authentication:** local socket / pipe (system permissions) and the network over mutual TLS with an administrator certificate (profile 4.8); roles administrator / approver / auditor; changing approval mode, validity limits, CRL schedule and the RA list, pausing and resuming issuance, revoking a certificate, reloading settings without a restart; **two-person confirmation of critical changes** by a second administrator; validation and rollback of settings, every change logged; `certiflow sprava …` commands and a Daemon Management window in the GUI. Keys, creating CAs and profiles cannot be changed at run time.

### 0.5 – HSM, inspecting and managing certificates
- **CA keys in HSMs and on smart cards** via PKCS#11 (the `cryptoki` crate): RSA, ECDSA, Ed25519 (CKM_EDDSA, PKCS#11 3.0); CI tests with SoftHSM2; key generation inside the device; the `certiflow_hsm` library is loaded only when an HSM is used.
- Certificate viewer with a breakdown per ETSI EN 319 412, chain verification also for third-party certificates (e.g. PostSignum, I.CA).
- Certificate renewal and extension, expiry warnings, custom profile templates.

### 0.6 – more curves
- Brainpool P256r1 / P384r1 curves.

### 1.0 – stable version
- In-program help, manual, root CA creation procedure.
