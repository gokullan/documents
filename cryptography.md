# Cryptography

## Hashing

- `hash(message) -> digest`
- Goal of hashing is ensuring **integrity**: "Is the message unchanged?"
- Salt: Usually stored somewhere (eg. in DB)
- Pepper

### Bcrypt

- Number of rounds is specified
- Salt is stored internally?

### HMAC

- MAC => Message Authentication Code
- "Is the message from a valid sender?"

## Encryption

- Goal of encryption is ensuring **confidentiality**: "Is the message recognizable to intended recepients only?"

## Symmetric

- `encrypt(message, key) -> ciphertext`; `decrypt(ciphertext, key) -> message`
- Same key is used for encryption and decryption => sharing the key securely becomes a problem (enter Asymmetric-Enc.!)
- Example: AES (Advanced Encryption Standard)

## Asymmetric

- `encrypt(message, publicKey) -> ciphertext`; `decrypt(ciphertext, privateKey) -> message`
- These algos are slower than symmetric-encryption (why?)
- The entity doing the decoding never shares its private-key! Public-key is shared to all, so anyone can encrypt; the encrypted messages can be decrypted with the private-key counterpart ONLY.
  - Can the private-key be deduced from the public-key? NO
- Example: RSA, Diffie-Helman

## References

- [the cryptopals crypto challenges](https://cryptopals.com/)
