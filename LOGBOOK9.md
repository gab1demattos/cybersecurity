# Task 1 - Frequency Analysis

- Executed the Python script to obtain frequency analysis.
```bash
$ ./freq.py
```

- Substitution command:
```bash
$ tr 'abcdefghijklmnopqrstuvwxyz' 'CFMYPVBRLQXWIEJDSGKHNAZOTU' < ciphertext.txt > out.txt
```

# Task 2 - Encryption using Different Ciphers and Modes

- Created a file 'plaintext.txt' with 1000 bytes.

```bash
$ yes "Secret Data Block. " | head -c 1000 > plaintext.txt
```

- We encrypted the previously created file on each mode using flag `-e`.

```bash
$ openssl enc -aes-128-ecb -e -in plaintext.txt -out cipher_ecb.bin -K 00112233445566778889aabbccddeeff

$ openssl enc -aes-128-cbc -e -in plaintext.txt -out cipher_cbc.bin -K 00112233445566778889aabbccddeeff -iv 0102030405060708

$ openssl enc -aes-128-ctr -e -in plaintext.txt -out cipher_ctr.bin -K 00112233445566778889aabbccddeeff -iv 0102030405060708
```

- Decrypted the encrypted data on each mode using flag `-d` to check if decrypted text matches the original one.

```bash
$ openssl enc -aes-128-ecb -d -in cipher_ecb.bin -out out_ecb.txt -K 00112233445566778889aabbooddeeff
$ diff plaintext.txt out_ecb.txt

$ openssl enc -aes-128-cbc -d -in cipher_cbc.bin -out out_cbc.txt -K 00112233445566778889aabbccddeeff -iv 0102030405060708
$ diff plaintext.txt out_cbc.txt

$ openssl enc -aes-128-ctr -d -in cipher_ctr.bin -out out_ctr.txt -K 00112233445566778889aabbccddeeff -iv 0102030405060708
$ diff plaintext.txt out_ctr.txt
```

- Since after executing `diff plaintext.txt out_[mode].txt` for each decrypted data, we can conclude that encryption worked.

### Ao cifrar, que flags teve que especificar? Qual a diferença entre estes diversos modos?

- When encrypting data flags `-e` (encrypt), `-in` (input file), `-out` (output file), `-K` (key) and `-iv` (except for -aes-128-ecb mode) were used.

- ECB (Electronic Codebook): It encrypts each block of plaintext independently. Identical blocks of plaintext result in identical blocks of ciphertext, allowing for pattern analysis.

- CBC (Cipher Block Chaining): Each block of plaintext is XORed with the previous ciphertext block before being encrypted. This "chains" the blocks, introducing dependence and masking repeating patterns.

- CTR (Counter): Instead of encrypting the plaintext directly, the algorithm encrypts a counter (combined with the IV) and then XORs the result (the keystream) with the plaintext.

### Ao decifrar, que flags teve que especificar? Qual a diferença principal entre aes-128-ctr e os restantes modos?

- When decrypting the flags used were `-d` (decrypt), `-in` (input file), `-out` (output file), `-K` (key) and `-iv` (except for -aes-128-ecb mode).

- CBC and ECB both use the block decryption function of the AES algorithm to decrypt (reverse the encryption operation).

- CTR does not use the AES decryption function for decryption. The decryption process is exactly the same as the encryption process: the IV and counter are encrypted using the block encryption function, generating the keystream, which is then XORed with the ciphertext to recover the plaintext.

# Task 5 - Error Propagation (Corrupted Cipher Tex)