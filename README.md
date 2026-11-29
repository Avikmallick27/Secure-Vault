# SECURE VAULT

**Your Files. Your Keys. Your Control.**

Universal File Encryption, Private Storage & Restoration System

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Status: Under Development](https://img.shields.io/badge/Status-Under%20Development-orange.svg)](#development-roadmap)
[![Crypto: AES-256-GCM](https://img.shields.io/badge/Encryption-AES--256--GCM-informational.svg)](#cryptographic-architecture)
[![Platform: Local-First Web](https://img.shields.io/badge/Architecture-Local--First-lightgrey.svg)](#project-overview)

> **Important Status Notice:** AVIK Secure Vault is currently under active development. Modules, features, and security controls described in this documentation represent the target architecture and specification unless explicitly marked as implemented and verified in the repository. No security claim is made until the implementation has been completed, tested, and independently reviewed.

---

## Visual Placeholders

The following image paths are planned for repository visual assets (`assets/images/banner.png`, `assets/images/dashboard.png`, `assets/images/encryption.png`, and `assets/images/vault.png`). **These image files do not exist yet in the repository** and are listed below as placeholders until actual screenshots and graphics are created and committed.

| Placeholder Path | Intended Subject | Status |
| :--- | :--- | :--- |
| `assets/images/banner.png` | Project banner for AVIK Secure Vault | Planned placeholder (not yet committed) |
| `assets/images/dashboard.png` | Main vault and file-processing dashboard view | Planned placeholder (not yet committed) |
| `assets/images/encryption.png` | File encryption and restoration workflow view | Planned placeholder (not yet committed) |
| `assets/images/vault.png` | Private encrypted file vault management view | Planned placeholder (not yet committed) |

---

## Project Overview

**AVIK Secure Vault** (`Secure-Vault`) is an open-source, local-first file encryption, private storage, and restoration system created by **Avik Mallick**. It is designed to protect digital files using authenticated encryption (AES-256-GCM) and a configurable custom container extension without requiring an external cloud server or a password-based authentication flow.

Rather than relying on a file's extension to decide whether it can be processed, the system is designed to operate on raw binary file bytes (`ArrayBuffer` / `Uint8Array`), preserve original filenames, extensions, and relevant metadata inside an authenticated container structure, and restore the original file cleanly upon successful decryption and integrity verification.

### Main Objectives

- Encrypt diverse digital file formats using authenticated encryption.
- Restore encrypted containers back to their original files, names, and extensions.
- Support a configurable custom encrypted-file extension (defaulting to `.x9n4k7v2q8m5`).
- Process files locally on the user's device without external server uploads.
- Store original filename and extension data inside authenticated encrypted metadata.
- Detect modified, corrupted, truncated, or unauthenticated container data and reject restoration on failure.
- Provide a private local vault interface for organizing encrypted items and settings.
- Provide a controlled Developer Security Lab for defensive testing of container, key, nonce, and restoration behavior.

---

## Features

The table below distinguishes between **Planned** features under active specification/development and **Implemented** capabilities. Because the repository is in early development, features are planned unless explicitly verified in code.

| Feature | Status | Description |
| :--- | :--- | :--- |
| Universal File Import | Planned | Import files across categories by reading raw binary bytes rather than filtering strictly by extension. |
| Folder Import | Planned | Batch-process files across directory trees while preserving relative/original file metadata. |
| File Encryption | Planned | Encrypt file payloads using AES-256-GCM with unique nonces and authenticated metadata. |
| File Decryption | Planned | Verify container headers and authentication tags before restoring plaintext bytes. |
| Custom Extension | Planned | Configure the output encrypted-file extension (default: `.x9n4k7v2q8m5`) in settings. |
| Original Metadata | Planned | Preserve original filename, extension, and file details inside authenticated container data. |
| Private Vault | Planned | Manage encrypted file records and local vault state in browser storage (`IndexedDB`). |
| File Integrity | Planned | Detect bit flips, truncation, tampering, wrong keys, or malformed container headers. |
| Local Processing | Planned | Execute cryptographic operations locally in the browser without sending files to a remote server. |
| File Restoration | Planned | Reconstruct the original file with its original name and extension after verification passes. |
| Security Lab | Planned | Controlled defensive test suite for headers, tags, keys, tampering, nonces, metadata, and recovery. |
| Responsive Interface | Planned | Adapt layout and controls across desktop and mobile viewports. |
| Offline Support (PWA) | Planned | Cache static application assets via a Service Worker and `manifest.json` for offline use. |

---

## Supported File Categories

Because AVIK Secure Vault is designed to read raw binary data rather than depend on file extensions, it targets any readable file subject to browser/OS permissions, available memory, and file size limits:

| Category | Target Formats / Examples |
| :--- | :--- |
| **Images** | `JPG`, `JPEG`, `PNG`, `GIF`, `SVG`, `WEBP` |
| **Documents** | `PDF`, `DOC`, `DOCX`, `TXT`, `XLSX`, `PPTX` |
| **Audio** | `MP3`, `WAV`, `FLAC`, `AAC` |
| **Video** | `MP4`, `MKV`, `AVI`, `MOV` |
| **Archives** | `ZIP`, `RAR`, `7Z`, `TAR` |
| **Applications & Installers** | `APK`, `EXE`, `MSI` |
| **Programming Source Files** | `C`, `C++`, `Python`, `Java`, `JavaScript`, `HTML`, `CSS` |
| **Disk, System & Binary Files** | `ISO`, `BIN`, `DAT`, and other accessible raw binary files |

---

## System Architecture

AVIK Secure Vault is planned as a modular client-side architecture separating UI controls, file ingestion and analysis, cryptographic processing, container serialization, key/nonce management, local persistence, and defensive testing.

### Overall System Architecture


```mermaid

flowchart TD
    UI[User Interface] --> FIM[File Import Manager]
    FIM --> FA[File Analyzer]
    FA --> EE[Encryption Engine]
    FA --> DE[Decryption Engine]
    EE --> MM[Metadata Manager]
    MM --> ECB[Encrypted Container Builder]
    ECB --> PVS[Private Vault Storage]
    PVS --> CR[Container Reader]
    CR --> DE
    DE --> AIV[Authentication and Integrity Verification]
    AIV --> MR[Metadata Restoration]
    MR --> OFO[Original File Output]
    KM[Key Manager] --> EE
    KM --> DE
    SM[Settings Manager] --> CE[Custom Extension]
    SM --> SC[Storage Config]
    SM --> SECC[Security Config]
    DSL[Developer Security Lab] --> IT[Integrity Testing]
    DSL --> CV[Container Validation]
    DSL --> RT[Restoration Testing]

File Encryption Workflow
flowchart TD
    A[Select Original File] --> B[Read Raw Binary Data]
    B --> C[Generate Fresh 96-Bit Nonce]
    C --> D[Retrieve 256-Bit Encryption Key]
    D --> E[Encrypt File Data with AES-256-GCM]
    E --> F[Encrypt or Authenticate Original Metadata]
    F --> G[Assemble Encrypted Container]
    G --> H[Apply Custom Extension e.g. .x9n4k7v2q8m5]
    H --> I[Save Encrypted File and Update Vault]

File Decryption Workflow
flowchart TD
    A[Select Encrypted File] --> B[Read Container Bytes]
    B --> C[Validate Header, Version and Algorithm ID]
    C --> D[Retrieve Decryption Key]
    D --> E[Verify Authentication Tag and Decrypt]
    E --> F{Authentication Valid?}
    F -->|No| G[Reject File and Report Failure]
    F -->|Yes| H[Restore Authenticated Metadata]
    H --> I[Restore Original Filename and Extension]
    I --> J[Output Restored Original File]

Key-Management Workflow
flowchart TD
    K0[Passwordless Key Architecture] --> K1[Generate 256-Bit Key via CSPRNG / Web Crypto API]
    K1 --> K2[Store Key in Local Key Storage e.g. IndexedDB]
    K1 --> K3[Optional Exportable Backup Copy]
    K2 --> K4[Provide Key for Encrypt / Decrypt Engine]
    K3 --> K5{Key Lost Without Valid Backup?}
    K5 -->|Yes| K6[Permanent Unrecoverability Warning]
    K5 -->|No| K7[Restore Key Backup for Decryption]

Encrypted Container Architecture
flowchart LR
    subgraph Container[AVIK Secure Vault Container]
        H1[Magic Signature] --> H2[Container Version]
        H2 --> H3[Algorithm Identifier AES-256-GCM]
        H3 --> H4[Nonce Metadata / Chunk Info]
        H4 --> H5[Encrypted Metadata Block]
        H5 --> H6[Encrypted File Payload / Chunks]
        H6 --> H7[GCM Authentication Tag]
    end

Project Module Relationships
flowchart TD
    APP[js/app.js] --> IMP[js/file-import.js & js/folder-import.js]
    IMP --> ANA[js/file-analyzer.js]
    ANA --> ENC[js/encryption.js]
    ANA --> DEC[js/decryption.js]
    ENC --> CNT[js/container.js & js/metadata.js]
    DEC --> CNT
    DEC --> INT[js/integrity.js]
    ENC --> SEC[security/crypto-engine.js, nonce-manager.js, key-storage.js]
    DEC --> SEC
    CNT --> DB[database/indexeddb.js & js/storage.js]
    APP --> SET[js/settings.js & js/vault-manager.js]

Encrypted Container Structure
The encrypted container format is designed to encapsulate identification, versioning, cryptographic parameters, protected metadata, ciphertext, and authentication tags in a structured layout (exact byte offsets and binary framing are finalized during container implementation):
 * Magic Signature: Identifies the file as an AVIK Secure Vault container.
 * Container Version: Supports format validation and controlled future schema upgrades.
 * Algorithm Identifier: Identifies the authenticated cipher suite (planned: AES-256-GCM).
 * Nonce Information: Stores the unique 96-bit nonce (or per-chunk nonce/sequence parameters for large files).
 * Encrypted Metadata: Stores original filename, original extension, file metadata, and structural context under encryption and/or Additional Authenticated Data (AAD).
 * Encrypted File Content: Stores the encrypted payload bytes (either as a single payload or ordered authenticated chunks for large files).
 * Authentication Tag: Provides cryptographic integrity and authenticity verification so altered or forged data is rejected prior to restoration.
Cryptographic Architecture
The planned cryptographic design centers on AES-256-GCM accessed through the browser's Web Crypto API:
| Parameter / Component | Planned Specification | Security Role |
|---|---|---|
| Cipher & Mode | AES-256-GCM | Provides authenticated encryption (confidentiality + integrity) in one mode. |
| Key Length | 256 bits | High symmetric key strength for AES. |
| Nonce Size | 96 bits (12 bytes) | Standard nonce length for GCM; must be unique per encryption under the same key. |
| Randomness Source | Cryptographically secure RNG (crypto.getRandomValues / Web Crypto) | Generates unpredictable nonces and key material. |
| Large-File Strategy | Authenticated chunk-based encryption | Processes large files in chunks with unique nonces per chunk and authenticated chunk index/ordering metadata. |
| Metadata Protection | Authenticated metadata | Binds original filename, extension, and container fields to the authenticated state. |
Critical Cryptographic Rules
 * No nonce reuse under the same key: Reusing a 96-bit nonce with the same AES-256-GCM key can severely degrade confidentiality and authenticity. A fresh nonce must be generated for every encryption operation (and every chunk in chunked mode).
 * No password-based interface: AVIK Secure Vault does not use a password-based encryption interface, password recovery, password brute-force, or dictionary-attack features.
 * No security claims before review: Do not treat this specification or unreviewed code as proven secure. Security requires complete implementation, thorough testing, and independent cryptographic review.
Key-Management Architecture
AVIK Secure Vault uses a passwordless key-management architecture:
 * Key Generation: 256-bit cryptographic keys are generated using a cryptographically secure random generator via the Web Crypto API rather than derived from user passwords.
 * Key Storage: Keys are managed through a dedicated key/storage layer (security/key-storage.js, js/key-manager.js, and database/indexeddb.js), considering Web Crypto non-extractable keys where appropriate for browser storage. Hardware-backed key protection (such as Android Keystore in a future native Android wrapper) is not automatically guaranteed by a browser-only context alone.
 * Key Backup & Loss Warning: If you lose your encryption key and do not have a valid backup, your encrypted files may become permanently unrecoverable. There is no password reset or backdoor recovery mechanism. Users should maintain safe, separate key backups and never commit keys or secrets to source control.
Custom Extension Configuration
By default, encrypted files use the custom extension:
.x9n4k7v2q8m5

Users will be able to configure a custom extension in application settings.
Filename Examples
| Original File | Encrypted File (Default Extension) | Restored After Decryption |
|---|---|---|
| photo.jpg | photo.x9n4k7v2q8m5 | photo.jpg |
| document.pdf | document.x9n4k7v2q8m5 | document.pdf |
| video.mp4 | video.x9n4k7v2q8m5 | video.mp4 |
| archive.zip | archive.x9n4k7v2q8m5 | archive.zip |
> Security Note: A custom file extension is only an organizational and file-association convenience. It does not provide cryptographic protection. Actual security depends on AES-256-GCM, proper key management, strict nonce uniqueness, and authentication tag verification.
> 
Complete Project Directory Structure
The directory tree below reflects the proposed repository layout. Files and folders are added as modules are implemented—do not assume a file is already implemented unless present and verified in the repository.
Secure-Vault/
├── index.html
├── README.md
├── LICENSE
├── .gitignore
├── CONTRIBUTING.md
├── SECURITY.md
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── manifest.json
├── service-worker.js
├── assets/
│   ├── images/
│   │   ├── banner.png          # Planned placeholder
│   │   ├── dashboard.png       # Planned placeholder
│   │   ├── encryption.png      # Planned placeholder
│   │   └── vault.png           # Planned placeholder
│   ├── icons/
│   └── fonts/
├── css/
│   ├── style.css
│   ├── dashboard.css
│   ├── vault.css
│   └── responsive.css
├── js/
│   ├── app.js
│   ├── file-import.js
│   ├── folder-import.js
│   ├── file-analyzer.js
│   ├── encryption.js
│   ├── decryption.js
│   ├── container.js
│   ├── metadata.js
│   ├── key-manager.js
│   ├── vault-manager.js
│   ├── file-preview.js
│   ├── integrity.js
│   ├── settings.js
│   └── storage.js
├── security/
│   ├── crypto-engine.js
│   ├── key-storage.js
│   ├── nonce-manager.js
│   └── security-test.js
├── database/
│   └── indexeddb.js
├── python/
│   ├── processor.py
│   ├── file-analyzer.py
│   └── integrity-test.py
├── tests/
│   ├── encryption.test.js
│   ├── decryption.test.js
│   ├── container.test.js
│   ├── integrity.test.js
│   └── restoration.test.js
├── launchers/
│   ├── start.sh
│   ├── start.bat
│   └── start.ps1
└── docs/
    ├── ARCHITECTURE.md
    ├── ENCRYPTION-FORMAT.md
    ├── SECURITY-DESIGN.md
    └── DEVELOPMENT.md

Technology Stack
The baseline application is designed to run as a static HTML5, CSS3, and JavaScript (ES6+) web application without requiring a compilation step or a backend server:
| Technology | Role in AVIK Secure Vault |
|---|---|
| HTML5 | Application markup and semantic structure. |
| CSS3 | Styling, layout, vault views, and responsive design. |
| JavaScript (ES6+) | Core client-side application logic, UI state, and workflow coordination. |
| Web Crypto API | Browser cryptographic primitives, CSPRNG, and key handling. |
| AES-256-GCM | Authenticated encryption algorithm for payloads and metadata protection. |
| IndexedDB | Local client-side database for vault records, settings, and key/storage metadata. |
| File API | Reading user-selected files as binary blobs/buffers and triggering downloads. |
| File System Access API | Enhanced local file/folder selection and writing where supported by the browser. |
| Service Workers | Asset caching for offline availability. |
| PWA (manifest.json) | Installable Progressive Web App support. |
| Optional Python | Optional helper/tooling (python/); not required for the core browser encryption engine. Note that python -m http.server only serves static files and does not execute Python backend code. |
| Optional WebAssembly | Optional future performance optimization for heavy binary or chunked workloads. |
Installation and Execution Instructions
Requirements
 * Git (to clone the repository)
 * Python 3 (to run a simple local static HTTP server)
 * A modern web browser (with Web Crypto API support)
 * A code editor (optional, for development)
Clone the Repository
git clone [https://github.com/Avikmallick27/Secure-Vault.git](https://github.com/Avikmallick27/Secure-Vault.git)
cd Secure-Vault

Android (Termux)
pkg update && pkg upgrade -y
pkg install git python -y
termux-setup-storage
git clone [https://github.com/Avikmallick27/Secure-Vault.git](https://github.com/Avikmallick27/Secure-Vault.git)
cd Secure-Vault
python -m http.server 5000 --bind 127.0.0.1

Open in your browser:
[http://127.0.0.1:5000](http://127.0.0.1:5000)

Stop the server with CTRL + C.
Windows CMD
cd C:\Secure-Vault
py -m http.server 5000 --bind 127.0.0.1

Open in your browser:
http://localhost:5000

Windows PowerShell
cd C:\Secure-Vault
python -m http.server 5000 --bind 127.0.0.1

Open in your browser:
http://localhost:5000

Linux
cd Secure-Vault
python3 -m http.server 5000 --bind 127.0.0.1

Open in your browser:
http://localhost:5000

macOS
cd Secure-Vault
python3 -m http.server 5000 --bind 127.0.0.1

Open in your browser:
http://localhost:5000

Port Customization and Local Binding Notes
The default port is 5000. You can select another port such as 3000, 5000, 8000, 8080, or 9000:
python -m http.server 3000 --bind 127.0.0.1
python -m http.server 5000 --bind 127.0.0.1
python -m http.server 8000 --bind 127.0.0.1
python -m http.server 8080 --bind 127.0.0.1
python -m http.server 9000 --bind 127.0.0.1

Corresponding browser URLs:
 * http://127.0.0.1:3000 or http://localhost:3000
 * http://127.0.0.1:5000 or http://localhost:5000
 * http://127.0.0.1:8000 or http://localhost:8000
 * http://127.0.0.1:8080 or http://localhost:8080
 * http://127.0.0.1:9000 or http://localhost:9000
Localhost, Secure Contexts, and Network Exposure
 * Loopback binding (127.0.0.1): Binding to 127.0.0.1 restricts connections to the local machine rather than listening on all network interfaces (0.0.0.0). Avoid exposing a local development server to untrusted or public networks without proper security controls.
 * Web Crypto API & Secure Contexts: Modern browsers expose window.crypto.subtle in secure contexts (https:// or http://localhost / http://127.0.0.1). If you access a static site over plain http:// from a non-localhost IP address, Web Crypto APIs may be restricted by the browser.
 * Static Server Only: python -m http.server serves static files over HTTP; it does not run server-side Python application logic.
Building and Development Instructions
 * Set up the project folder and static files (index.html, css/, js/, security/, database/).
 * Implement the Web Crypto API encryption/decryption engine, nonce handling, container builder/parser, metadata handler, key manager, and IndexedDB vault storage.
 * Serve the project locally using a static HTTP server (such as Python's http.server) and test workflows end-to-end.
 * Optional future tooling—such as Vite, TypeScript, WebAssembly, Capacitor (for Android packaging), or optional Python scripts—is not required for the baseline static HTML/CSS/JS build.
Developer Security Lab
The Developer Security Lab is a dedicated, controlled testing environment for validating AVIK Secure Vault's own cryptographic, container, and restoration logic using synthetic or non-sensitive test artifacts—never modifying or damaging a user's real original files. It does not include password cracking, brute-force, or dictionary-attack modules.
Planned defensive test checks include:
 * Container header validation: Reject malformed magic bytes, unsupported versions, or invalid header fields.
 * Authentication-tag validation: Reject containers whose GCM authentication tag is missing, altered, or invalid.
 * Wrong-key rejection: Ensure decryption fails cleanly when attempted with a different key.
 * File tampering detection: Detect modifications to encrypted payload bytes, chunk order, or authenticated metadata.
 * Nonce uniqueness testing: Verify fresh nonce generation and guard against nonce reuse under the same key.
 * Metadata integrity: Confirm tampered or unauthenticated metadata is detected and never trusted blindly.
 * File restoration accuracy: Verify byte-for-byte payload recovery and exact filename/extension restoration on valid containers.
 * Corrupted container detection: Detect truncated, zero-filled, or corrupted container files without crashing or writing bad output.
 * Key backup validation: Verify backup export/import and recovery flows under controlled test conditions.
Privacy and Security Principles
 * Local-first processing: Files are processed locally on the user's device without unnecessary external uploads.
 * No hardcoded keys: Cryptographic keys are never embedded in source code.
 * No automatic deletion of original files: Original files are not automatically deleted during encryption.
 * Authenticated encryption & integrity-first restoration: Data is authenticated before restoration; failed authentication rejects the file with clear error reporting.
 * No false guarantees: No guarantee of recovery is made if keys are lost without a valid backup, and no claim of complete security is made prior to independent review.
Copyright and Ownership
Copyright © 2026 Avik Mallick
 * Original code, documentation, and creative work created for AVIK Secure Vault remain the copyright property of their respective authors/copyright holders.
 * Publishing the repository as open source does not transfer copyright ownership to third parties who view, fork, or modify the project.
 * Project branding, the name AVIK Secure Vault, and any original logos or visual marks are not automatically granted as unrestricted trademarks under the MIT License.
 * Third-party libraries, dependencies, and external contributions remain governed by their respective licenses and ownership terms.
MIT License Explanation
This project is licensed under the MIT License. See the LICENSE file for the full legal text.
For the LICENSE file, use the following copyright line:
Copyright (c) 2026 Avik Mallick

Subject to the terms and conditions of the MIT License, users are permitted to:
 * Use, copy, modify, merge, publish, distribute, sublicense, and fork the software.
 * Use the software for commercial or non-commercial purposes.
Redistributions or substantial portions of the software must retain the original copyright notice and the MIT License permission notice. The software is provided "as is", without warranty of any kind.
Contribution Guidelines
Contributions, bug reports, documentation improvements, and security feedback are welcome:
 * Review the repository structure and existing documentation before making changes.
 * Follow project coding conventions and keep modules clear and maintainable.
 * Test your changes thoroughly before opening a Pull Request.
 * Never commit encryption keys, secrets, credentials, or private user files to the repository.
 * Document security-relevant changes clearly and submit issues or Pull Requests via GitHub.
Development Roadmap
 * [ ] Initial dashboard
 * [ ] File import system
 * [ ] Universal binary file reader
 * [ ] AES-256-GCM encryption
 * [ ] AES-256-GCM decryption
 * [ ] Custom encrypted-file extension (.x9n4k7v2q8m5 default, configurable)
 * [ ] Encrypted metadata
 * [ ] Secure key management
 * [ ] Private local vault
 * [ ] File integrity verification
 * [ ] Original file restoration
 * [ ] Folder encryption and restoration
 * [ ] Large-file chunk processing
 * [ ] Developer Security Lab
 * [ ] PWA support
 * [ ] Android application packaging
 * [ ] Independent security review
Author Information
 * Author: Avik Mallick
 * Profile: Biomedical Engineering Student | Developer | Independent Project Researcher
 * GitHub: @Avikmallick27
 * Repository: https://github.com/Avikmallick27/Secure-Vault
Final Project Statement
AVIK Secure Vault — Your Files. Your Keys. Your Control.
Copyright © 2026 Avik Mallick • Open Source • MIT License

