<img src="banner.png" alt="AirCrypto Banner" width="100%"/>

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-00D4AA?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-FF7B54?style=for-the-badge)
![Cryptography](https://img.shields.io/badge/Cryptography-AES--GCM%20%7C%20RSA--2048-58A6FF?style=for-the-badge)

**A Python command-line encryption toolkit for messages, files, and digital signatures.**

</div>

---

## What is AirCrypto?

AirCrypto is an interactive, menu-driven encryption toolkit built entirely in Python. It brings together symmetric encryption, asymmetric (public-key) encryption, digital signatures, and key management into one simple terminal interface — no complex setup, no GUI required.

Whether you need to lock down a sensitive file, exchange encrypted messages, or cryptographically prove the authenticity of a document, AirCrypto has you covered.

```
╔══════════════════════════════════════════════╗
║                  AirCrypto                   ║
╚══════════════════════════════════════════════╝

  1.  Generate Key
  2.  Encrypt / Decrypt
  3.  Sign / Verify

  0.  Exit

  Choose: _
```

<img src="menu.png" alt="AirCrypto terminal menu" width="600"/>

---

## Features

<img src="features.png" alt="AirCrypto features" width="100%"/>

| Feature | Details |
|---|---|
| 🔒 **Symmetric Encryption** | AES-256-GCM — provides confidentiality AND integrity in a single pass |
| 🔑 **Asymmetric Encryption** | RSA-2048 with OAEP padding, using hybrid encryption for large data |
| ✍️ **Digital Signatures** | RSA-PSS + SHA-256 for authenticity and non-repudiation |
| 🗝️ **Key Management** | Generate, export, and import symmetric and asymmetric key pairs |
| 💻 **CLI Interface** | Intuitive numbered menu — navigate without memorising any commands |
| 📁 **File Encryption** | Encrypt and decrypt any file type with a password (`.enc` format) |

---

## How It Works

<img src="architecture.png" alt="AirCrypto architecture diagram" width="100%"/>

**Symmetric encryption** derives a 256-bit AES key from your password using Scrypt (a memory-hard KDF), then encrypts using AES-GCM which simultaneously provides encryption and an integrity tag — all in one step.

**Asymmetric (hybrid) encryption** generates a random AES session key to encrypt your data, then wraps that AES key with the recipient's RSA public key. The result is bundled into a `.enc.json` file. Only the holder of the matching private key can decrypt it.

**Digital signatures** hash your message or file with SHA-256, then sign the hash using RSA-PSS — a modern, probabilistic scheme resistant to forgery. The signature is saved as a `.sig` file and can be verified by anyone with your public key.

---

## Requirements

- **Python 3.8 or higher**
- The `cryptography` library (installed automatically by the setup scripts)

```
cryptography
```

---

## Installation

### Windows

```bat
git clone https://github.com/your-username/AirCrypto.git
cd AirCrypto
setup.bat
```

The `setup.bat` script will check for Python, install dependencies, and launch AirCrypto automatically.

### macOS / Linux

```bash
git clone https://github.com/your-username/AirCrypto.git
cd AirCrypto
chmod +x setup.sh
./setup.sh
```

The `setup.sh` script does the same — detects your Python installation, installs the `cryptography` package, and starts the program.

### Manual (any platform)

```bash
git clone https://github.com/your-username/AirCrypto.git
cd AirCrypto
pip install -r requirements.txt
python AirCryptoPython.py
```

---

## Usage

Once launched, AirCrypto presents a numbered menu. Use the number keys to navigate — no memorising commands needed.

### Generate a Key

```
Main Menu → 1. Generate Key

  1. Symmetric Key       — generates a random 256-bit key file (.key)
  2. Asymmetric Key Pair — generates an RSA-2048 public/private key pair (.pem)
  3. Export Public Key   — copies your public key to share with others
  4. Import Peer Key     — imports a contact's public key for encryption
```

### Encrypt / Decrypt a Message

```
Main Menu → 2. Encrypt / Decrypt → Encrypt → Symmetric Message

  Password: ••••••••
  Message to encrypt: Hello, world!

  [+] Encrypted message:

      c2FsdGhlcmUhISEvdGhpcw==...
```

To decrypt, go to `Encrypt / Decrypt → Decrypt → Symmetric Message` and enter the same password.

### Encrypt / Decrypt a File

```
Main Menu → 2. Encrypt / Decrypt → Encrypt → Symmetric File

  Path to file: /path/to/secret.pdf
  Password: ••••••••
  Output path (leave blank for <file>.enc):

  [+] File encrypted → secret.pdf.enc
```

### Asymmetric Message Encryption

```
Main Menu → 2. Encrypt / Decrypt → Encrypt → Asymmetric Message

  Path to recipient's public key: keys/alice_pub.pem
  Message to encrypt: Meet me at noon

  [+] Encrypted bundle saved → message.enc.json
```

### Sign & Verify

```
# Sign a message
Main Menu → 3. Sign / Verify → Sign → Message

  Path to private key: keys/mykey.pem
  Message to sign: I approve this document.
  Output .sig file (leave blank for message.sig):

  [+] Signature saved → message.sig

# Verify
Main Menu → 3. Sign / Verify → Verify → Message Signature

  Path to public key: keys/mykey_pub.pem
  Message to verify: I approve this document.
  Path to .sig file: message.sig

  [+] Signature is VALID
```

---

## Project Structure

```
AirCrypto/
│
├── AirCryptoPython.py          # Main CLI — interactive menu
│
├── symmetric/
│   └── file_encrypt.py         # AES-GCM file encryption/decryption
│
├── asymmetric/
│   └── message_encrypt.py      # RSA-2048 hybrid message encryption
│
├── signing/
│   └── sign_verify.py          # RSA-PSS signing and verification
│
├── keys/                       # Generated keys are stored here
│
├── requirements.txt            # Python dependencies
├── setup.bat                   # Windows launcher
└── setup.sh                    # macOS / Linux launcher
```

---

## Security Notes

> AirCrypto is built as an **educational toolkit** and is not intended for production or mission-critical use.

- Private keys are stored as plain `.pem` files — consider protecting them with a passphrase if handling sensitive data.
- This is a local-only tool with no networking or key exchange protocol built in. Share public keys out-of-band.
- Password strength directly affects the security of symmetric encryption — use strong, unique passwords.

---

## Built With

- [Python](https://python.org) — core language
- [cryptography](https://cryptography.io) — AES-GCM, RSA, Scrypt, RSA-PSS

---

<div align="center">
  Made for <strong>Cryptography</strong> class &nbsp;·&nbsp; Ty &nbsp;·&nbsp; [Name 2] &nbsp;·&nbsp; [Name 3]
</div>
