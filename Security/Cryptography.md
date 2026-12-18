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

Symmetric encryption uses the **same key** to encrypt and decrypt data. It's very fast, which makes it ideal for encrypting large amounts of data, such as disks, files and network traffic. Common algorithms are **AES** (Advanced Encryption Standard), the most widely used, and **ChaCha20**, which performs well on devices without hardware acceleration for AES. Older algorithms such as DES and 3DES are considered insecure.

The main challenge is **key distribution**: both parties need the same secret key, so it has to be shared securely beforehand. Anyone who gets the key can read all the data.

## Asymmetric Encryption

Asymmetric encryption, also known as public-key cryptography, uses a pair of keys: one public and one private. It's the foundation of protocols such as TLS (see [Web Security](./Web%20Security.md#https)), SSH and GPG. Common algorithms are **RSA**, and **Elliptic Curve Cryptography (ECC)** algorithms such as ECDSA and Ed25519, which offer the same security as RSA with much smaller keys.

- **Private key**: kept secret by its owner. It decrypts data encrypted with the public key and creates digital signatures. For instance, a web server uses its private key to prove its identity during the TLS handshake.
- **Public key**: shared with everyone who wants to communicate securely with the owner. Data encrypted with the public key can only be decrypted with the matching private key.

Asymmetric encryption solves the key distribution problem, but it's much slower than symmetric encryption. That's why protocols like TLS use **hybrid encryption**: asymmetric cryptography is used to authenticate the server and agree on a shared secret key, and then symmetric encryption (e.g., AES) is used for the rest of the communication.

## Hashing

A hash function maps data of any size to a fixed-size value (the _hash_ or _digest_). **SHA-256** and **SHA-3** are widely used, while **MD5** and **SHA-1** are broken and should not be used for security purposes. Unlike encryption, hashing is a **one-way** operation: the original data cannot be recovered from the hash. A good cryptographic hash function is:
- **Deterministic**: the same input always produces the same hash.
- **Fast to compute**, but infeasible to reverse.
- **Collision resistant**: it's infeasible to find two different inputs with the same hash.
- **Sensitive to change**: changing a single bit of the input produces a completely different hash (_avalanche effect_).

```sh
$ echo -n "hello" | sha256sum
2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824  -
```

Hashes are used to verify the integrity of files and messages, in digital signatures, and in Git to identify commits.

### Password hashing

Passwords should be hashed, never stored in plain text or encrypted. General-purpose hash functions are designed to be fast, which makes brute force attacks easy. Passwords should instead use slow, dedicated algorithms such as **Argon2**, **bcrypt** or **scrypt**, combined with a **salt**: a random value added to each password before hashing. Salts make identical passwords produce different hashes, and make precomputed tables (_rainbow tables_) useless.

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
# List all keys
$ gpg --list-keys

# Generate a key pair without a passphrase
$ gpg --generate-key --batch <(echo 'Key-Type: 1'; echo 'Name-Real: REAL_NAME'; echo 'Name-Email: RECIPIENT'; echo '%no-protection')

# Encrypt a file with the recipient's public key
$ gpg --encrypt --output ENCRYPTED_FILE.gpg --batch --yes --recipient RECIPIENT FILE

# Decrypt a GPG file
$ gpg --decrypt --yes --output FILE ENCRYPTED_FILE.gpg

# Delete a private key
$ gpg --delete-secret-key RECIPIENT

# Delete a public key
$ gpg --delete-key RECIPIENT
```
