# Intro

# Screenshots
## Encryption
![](http://i.imgur.com/T5OpcUf.png)

## Decryption
![](http://i.imgur.com/CfZKXSV.png)

# Features
* Encryption
    * single file
    * multiple files (will be zipped before encryption)
    * encrypt filename, encrypted file will be saved as GUID
* Decryption
* Display Password Entropy in Bits

# Specs
|            |                                 |
|------------|---------------------------------|
| Algo       | AES-256                         |
| CipherMode | CBC                             |
| Padding    | PKCS7                           |
| IV         | RNGCryptoServiceProvider        |
| HMAC       | HMACSHA512                      |
| Key Derivation | PBKDF2 (500.000 Iterations) |
