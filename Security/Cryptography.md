<h1 align='center'>Cryptography</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

> [!NOTE]
> Work in progress.

Cryptography is the practice of protecting information so that only the intended parties can read or trust it. It provides four main guarantees:
- **Confidentiality**: only authorized parties can read the data (encryption).
- **Integrity**: the data hasn't been modified (hashing).
- **Authenticity**: the data comes from who it claims to come from (digital signatures).
- **Non-repudiation**: the sender cannot deny having sent the data (digital signatures).

## Symmetric Encryption

Symmetric encryption uses the **same key** to encrypt and decrypt data. It's very fast, which makes it ideal for encrypting large amounts of data, such as disks, files and network traffic.

The main challenge is **key distribution**: both parties need the same secret key, so it has to be shared securely beforehand. Anyone who gets the key can read all the data.

Common algorithms: **AES** (Advanced Encryption Standard), the most widely used, and **ChaCha20**, which performs well on devices without hardware acceleration for AES. Older algorithms such as DES and 3DES are considered insecure.

## Asymmetric Encryption

Asymmetric encryption, also known as public-key cryptography, uses two different keys to encrypt communications between two parties. It is the foundation of protocols such as TLS (see [Web Security](./Web%20Security.md#https)), SSH and GPG.

- **Private key**: controlled by its owner and kept, as the name suggests, private. For instance, on a website it lives on the web server and is used to decrypt information encrypted by the public key.
- **Public key**: available to everyone who wants to interact with the owner in a way that's secure. Information that's encrypted by the public key can only be decrypted by the private key.

Asymmetric encryption solves the key distribution problem, but it's much slower than symmetric encryption. That's why protocols like TLS use **hybrid encryption**: asymmetric cryptography is used to authenticate the server and agree on a shared secret key, and then symmetric encryption (e.g., AES) is used for the rest of the communication.

Common algorithms: **RSA**, and **Elliptic Curve Cryptography (ECC)** algorithms such as ECDSA and Ed25519, which offer the same security as RSA with much smaller keys.

## Hashing

A hash function maps data of any size to a fixed-size value (the _hash_ or _digest_). Unlike encryption, hashing is a **one-way** operation: the original data cannot be recovered from the hash. A good cryptographic hash function is:
- **Deterministic**: the same input always produces the same hash.
- **Fast to compute**, but infeasible to reverse.
- **Collision resistant**: it's infeasible to find two different inputs with the same hash.
- **Sensitive to change**: changing a single bit of the input produces a completely different hash (_avalanche effect_).

```sh
$ echo -n "hello" | sha256sum
2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824  -
```

Hashes are used to verify the integrity of files and messages, in digital signatures, and in Git to identify commits. **SHA-256** and **SHA-3** are widely used, while **MD5** and **SHA-1** are broken and should not be used for security purposes.

### Password hashing

Passwords should never be stored in plain text or encrypted, but hashed. Since general-purpose hash functions are designed to be fast, they make brute force attacks easy, so passwords should use slow, dedicated algorithms such as **Argon2**, **bcrypt** or **scrypt**, combined with a **salt**: a random value added to each password before hashing, so that identical passwords produce different hashes and precomputed tables (_rainbow tables_) become useless.

## Digital Signatures

A digital signature proves that a message was created by the owner of a private key and that it hasn't been modified since:
1. The sender hashes the message and uses their **private key** to generate a signature from that hash.
2. The receiver uses the sender's **public key** to verify the signature against their own hash of the message. If the verification succeeds, the message is authentic and intact.

Digital signatures are used to sign software releases, Git commits (see [Version Control](../Development/Version%20Control.md)), emails and JSON Web Tokens (JWTs).

### Certificates and PKI

A public key alone doesn't prove who it belongs to. A **digital certificate** (X.509) binds a public key to an identity, such as a domain name, and is signed by a trusted **Certificate Authority (CA)**. Browsers and operating systems ship with a list of trusted root CAs, which forms the **Public Key Infrastructure (PKI)** used by HTTPS. Let's Encrypt is a free CA that issues certificates automatically (see the [Certbot cheatsheet](./Web%20Security.md#certbot-cheatsheet)).

## GPG CLI cheatsheet

GPG (GNU Privacy Guard) is an implementation of the OpenPGP standard used to encrypt, decrypt and sign data.

```sh
$ gpg --list-keys  # List all keys
$ gpg --generate-key --batch <(echo 'Key-Type: 1'; echo 'Name-Real: REAL_NAME'; echo 'Name-Email: RECIPIENT'; echo '%no-protection')  # Generate passwordless key pair
$ gpg --encrypt --output ENCRYPTED_FILE.gpg --batch --yes --recipient RECIPIENT FILE  # Encrypt file using key
$ gpg --decrypt --yes --output FILE ENCRYPTED_FILE.gpg  # Decrypt GPG file
$ gpg --delete-secret-key RECIPIENT  # Delete private key
$ gpg --delete-key RECIPIENT  # Delete public key
```
