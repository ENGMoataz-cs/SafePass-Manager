# 🛡️ SafePass - Secure Password Manager

A local, secure Password Manager built with **Python**. It implements **SHA-256 Hashing** for authentication and **AES Encryption** for data storage.

## 🔑 Key Features
* **Master Password:** Protected by SHA-256 Hashing.
* **Data Encryption:** All passwords are encrypted using Fernet (AES-128).
* **Password Generator:** Built-in tool to create strong, random credentials.
* **Clipboard Security:** Secure copy-paste functionality.
* **Local Storage:** Full control over your data (saved locally in JSON).

## 🛠️ Security Architecture
1.  **Auth:** Verifies master password hash against stored hash.
2.  **Storage:** Encrypts data in RAM before writing to disk.

## 🚀 Usage
```bash
pip install flet cryptography
python safepass.py