**How it works – LakayShelter v1.1**

LakayShelter v1.1 is a Python-based, offline key manager that encrypts and stores seed phrases and private keys locally.

---

**Security Model**

- AES-GCM 256-bit encryption for confidentiality and data integrity
- PBKDF2 with SHA-256 to derive encryption keys from the master password
- No data is stored in plain text
- Encrypted password file is generated for login verification
- Offline-only: full control and privacy

---

**Password Setup**

On first launch, if no password exists:

- You'll be asked to create a new password
- The password must meet these criteria:
  - Minimum 8 characters
  - At least one uppercase, lowercase, number, and special character
- The password is securely derived and stored (PBKDF2 + SHA256)

Changing the password re-encrypts all stored data.

---

**Folder and File Storage**

You choose the secure directory on first run. LakayShelter then creates:

- `Shelter/seeds.json` (encrypted seed data)
- `Shelter/private_keys.json` (encrypted key data)
- `Shelter/password.hash` (hashed password file)

This setup allows storing the folder on a USB key or any external device for portability.

---

**Interface and Usage**

Once authenticated, the program provides a simple console interface where you can:

- Add a new seed phrase or private key
- View stored entries (temporarily decrypted in memory)
- Delete entries
- Change your password
- Exit safely

All interactions are command-line only. No graphical UI is provided.

---

**Seed Input**

- Only basic validation is performed (e.g., minimum length)
- You are responsible for verifying the correctness of each seed or key you enter

---

**Portability and Use Case**

You can:

- Store your LakayShelter folder on an external drive
- Launch the application from any machine with Python installed
- Use it safely offline without leaving unencrypted traces
- Operate without any setup once the password is entered

**This makes it ideal for:**

- Secure cold storage
- USB-based key management
- Air-gapped setups

---

**Requirements**

- Python 3.6 or newer
- `cryptography` library (`pip install cryptography`)

---

**Installation**

1. Clone or download the repository
2. Run `pip install cryptography`
3. Launch the application via terminal (`python main.py` or similar)

---

**Troubleshooting & Support**

If you encounter an issue:

- Check the terminal error message
- Ensure your Python version is 3.6+ and requirements needed
- Contact @Lakay1733 on Telegram

---

Losing your password means losing access to your lil shelter permanently.

---

Stay sovereign. Own your keys.