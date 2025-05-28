![Banner](https://github.com/user-attachments/assets/f9a2b412-1ea8-47a4-9a53-2c4a32acb5c5)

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

![0-Password - Copie](https://github.com/user-attachments/assets/ef75d5d6-c2b9-4ce2-b783-2019b83e0a67)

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

![1-Menu](https://github.com/user-attachments/assets/28ef92a4-76a6-44a6-8a46-2679d808f5ce)

All interactions are command-line only. No graphical UI yet.

---

**Seed Input**

- Only basic validation is performed (e.g., minimum length)
- You are responsible for verifying the correctness of each seed or key you enter

![Add seed](https://github.com/user-attachments/assets/4a9af963-6891-4279-9f43-dee2fd293b23)

![Store](https://github.com/user-attachments/assets/29424ef5-06b2-4182-a944-f5b006afbb37)

![Delete](https://github.com/user-attachments/assets/cf927e70-1d92-423c-870c-f3785ed88547)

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