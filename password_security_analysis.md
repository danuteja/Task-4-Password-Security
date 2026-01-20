# Task 4: Password Security & Authentication Analysis

## Introduction
Passwords are the most common method of authentication used in computer systems.
If passwords are weak or stored insecurely, attackers can easily compromise user accounts.
This report analyzes password hashing, cracking techniques, and secure authentication practices.

---

## What is Hashing?
Hashing is a one-way process that converts a password into a fixed-length string called a hash.
The original password cannot be recovered directly from the hash.
Websites store hashes instead of plaintext passwords to improve security.

Examples of hashing algorithms include MD5, SHA-1, and bcrypt.

---

## Hashing vs Encryption
Hashing is a one-way process and cannot be reversed.
Encryption is a two-way process and can be decrypted using a key.

Hashing is mainly used for password storage, while encryption is used for protecting sensitive data.

---

## Common Hash Types
- MD5: Fast and insecure, easily cracked
- SHA-1: Weak and deprecated
- SHA-256: Stronger but still fast
- bcrypt: Secure, slow, and salted

---

## Practical Hands-on Analysis
The practical work was performed using Kali Linux and John the Ripper.
A weak password "password123" was selected for testing purposes.
The password was hashed using the MD5 algorithm and stored in a file.
John the Ripper was used to perform a dictionary attack using the RockYou wordlist.
The password was successfully cracked.

---

## Brute Force vs Dictionary Attack
A dictionary attack uses a list of commonly used passwords.
A brute force attack tries all possible combinations.

Dictionary attacks are faster, while brute force attacks are more time-consuming.
Strong passwords help defend against both attacks.

---

## Why Weak Passwords Fail
Weak passwords are short, predictable, and commonly used.
They are easily cracked using automated tools.

---

## Importance of Multi-Factor Authentication (MFA)
Multi-Factor Authentication adds an extra layer of security.
Even if a password is compromised, MFA prevents unauthorized access.

---

## Recommendations for Strong Authentication
- Use strong and unique passwords
- Password length should be at least 12 characters
- Use secure hashing algorithms like bcrypt or Argon2
- Enable Multi-Factor Authentication
- Avoid password reuse

---

## Conclusion
This task demonstrated how weak passwords can be cracked easily.
Strong password policies and secure authentication mechanisms are essential for cybersecurity.
