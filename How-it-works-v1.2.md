![Banner](https://github.com/user-attachments/assets/f9a2b412-1ea8-47a4-9a53-2c4a32acb5c5)

How it works – LakayShelter v1.2

This page explains how LakayShelter works under the hood and how to make the most of its features.

---

**File Structure**

On first launch, LakayShelter asks you where to store your secured files. It creates:

- `Shelter/seeds.json` (encrypted seed data)
- `Shelter/private_keys.json` (encrypted key data)
- `Shelter/password.hash` (bcrypt hash of the master password)

All files are encrypted and cannot be recovered without the correct password.

---

**Validation System**

LakayShelter v1.2 uses a completely rewritten validation engine:

- Format is auto-detected
- Feedback is clear and user-friendly
- Example: if your input is too short for a Base58 key, the app tells you why
- Leading/trailing whitespace is automatically stripped

**Security Features**

- **AES-GCM encryption (256-bit)** to encrypt private keys and seed phrases
- **Local-only operation**: No network calls, your data never leaves your machine
- **bcrypt password hashing**: Stronger than SHA-based methods
- **Lockout after 5 failed attempts**: Adds brute-force protection
- **Encrypted password storage** using a dedicated `.hash` file
- **Secure folder**: All data is stored in a local `Shelter/` directory

---

**Password Handling**

- At first launch, you set a master password
- Criteria: 8+ chars, uppercase, lowercase, number, special char
- Password is hashed with bcrypt and saved securely
- Changing password re-encrypts all data with the new key
- 5 failed logins = timeout for 5 minutes

![0-Password - Copie](https://github.com/user-attachments/assets/6415d9ec-0cae-41a3-8ea0-b25d3227d17f)

Changing the password re-encrypts all stored data.

---

**Console Interface**

You can:

- Add a new seed or private key
- View stored entries
- Delete an entry
- Change password
- Exit

![1-Menu](https://github.com/user-attachments/assets/4b856e6d-26bc-4012-8392-e2cbf2a123cf)

The interface is fully text-based and does not rely on any graphical UI.

---

**Seed & Private Key Handling**

You can securely:

- Add seed phrases or private keys
- Attach optional **labels** to each entry
- Display them on demand (decrypted in memory)
- Delete entries
- Change your main password (all data is re-encrypted)

**Supported Formats**

The following formats are validated and accepted:

- **Hexadecimal** (64 characters)
- **Base58** (Solana-style keys, 40–90 chars)
- **WIF** (Wallet Import Format): starts with `5`, `K`, or `L`
- **Compressed WIF**
- **Mini private keys** (start with `S`)
- **BIP38 encrypted keys** (start with `6P`)
- **xprv** extended private keys
- **BIP39** mnemonic phrases (12 or 24 words)

Invalid inputs will be rejected with helpful explanations.

**Label Management**

- Each seed/key can have an optional **label**
- Labels improve readability (e.g., `Seed #2 (Ledger Backup)`)
- They are shown in confirmations, deletions, and the listing interface
- Labels are preserved even when changing your main password

---

**Backup & Portability**

- Store your `Shelter/` folder on a USB or external drive
- Plug into any machine, and relaunch LakayShelter
- Works offline, with no setup required once the password is entered
- Avoids leaving any plaintext trace on disk

---

**Troubleshooting Tips**

- Make sure your input format is valid and complete
- Read the error message: it includes tips and expected formats

---

Stay sovereign. Own your keys.
