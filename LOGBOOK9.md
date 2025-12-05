# Task 1 - Frequency Analysis

- Executed the Python script to obtain frequency analysis.

```bash
$ ./freq.py
```
- We first analyzed the most common characters and character sequences in the `ciphertext.txt`. Then we discovered that 'ytn' corresponded to 'THE'.

- With 'T', 'H', and 'E' correctly mapped, we re-examined the partially decrypted text for new patterns. We found out that the sequence 'THvT' strongly suggested the word 'THAT' and 'vT' suggested 'AT', therefore 'v' was concluded to correspond to 'A'. Separately, the two-character sequence 'xu' was identified. Since 'ON' is one of the most frequent two-letter words in English and provided grammatical sense within the context, we confirmed the mapping: 'x' to 'O' and 'u' to 'N'.

- We continued the process of guessing remaining unknown character mappings and verifying the results against the emerging plaintext structure. Each successful mapping provided more context, which, in turn, facilitated the discovery of subsequent letters until the complete decrypted text was achieved.

![Image 1](/assets/LOGBOOK9/9_letters_guess.png)

- Final substitution command:
```bash
$ tr 'abcdefghijklmnopqrstuvwxyz' 'CFMYPVBRLQXWIEJDSGKHNAZOTU' < ciphertext.txt > out.txt
```

# Task 2 - Encryption using Different Ciphers and Modes

- Created a file 'plaintext.txt' with 1000 bytes.

![Image 2](/assets/LOGBOOK9/9_create_file.png)

- We encrypted the previously created file on each mode using flag `-e`.

![Image 3](/assets/LOGBOOK9/9_encrypt.png)

- Decrypted the encrypted data on each mode using flag `-d` to check if decrypted text matches the original one.

![Image 4](/assets/LOGBOOK9/9_decrypt.png)

- Since after executing `diff plaintext.txt out_[mode].txt` for each decrypted data nothing was displayed, we can conclude that encryption worked because original and decrypted files have the same content. 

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

- Bless editor was installed.

![Image 5](/assets/LOGBOOK9/9_bless_install.png)

- For all files named `cipher_[mode].bin`, a specific byte was targeted for alteration. We searched for the byte at `Offset 0xf9`. This position corresponds to the 250th byte (since indexing is 0 to 249), which was chosen based on the group number (Group 5: 50×5=250). This byte was then intentionally corrupted.

- The corrupted ciphertexts were decrypted for each mode, and the resulting corrupted plaintext files were compared against the original plaintext to analyze the propagation of the error.

- The byte at 0xf9 in `cipher_ecb.bin` was changed from `0E` to `0D` and saved.

![Image 6](/assets/LOGBOOK9/9_ecb_bless_before.png)

![Image 7](/assets/LOGBOOK9/9_ecb_bless_after.png)

- in AES-128-ECB mode, corrupting a single byte within an encrypted block affects the corresponding entire plaintext block.

- The corruption of a single byte resulted in the loss of 16 bytes of information in the plaintext, corresponding to the size of the affected AES block.

![Image 8](/assets/LOGBOOK9/9_ecb_diff.png)

- The byte at 0xf9 in `cipher_cbc.bin` was changed from `CE` to `CA` and saved.

![Image 9](/assets/LOGBOOK9/9_cbc_bless_before.png)

![Image 10](/assets/LOGBOOK9/9_cbc_bless_after.png)

- in AES-128-CBC mode, corrupting a byte at the encrypted block afects two plaintext blocks. The first one is completly corrupted because the entire block is used as input for the decryption. In the subsequent block only one byte is currupted because the error is propagated through XOR.

- The corruption of a single byte resulted in the loss of 17 bytes of information in the plaintext (16 bytes for the completely corrupted block plus 1 byte for the error).

![Image 11](/assets/LOGBOOK9/9_cbc_diff.png)

- The byte at 0xf9 in `cipher_ctr.bin` was changed from `E3` to `E5` and saved.

![Image 13](/assets/LOGBOOK9/9_ctr_bless_before.png)

![Image 14](/assets/LOGBOOK9/9_ctr_bless_after.png)

- in AES-128-CTR mode, corrupting a single byte in the ciphertext only affects the single corresponding byte in the plaintext. This is because the decryption process involves a simple byte-to-byte XOR operation between the ciphertext and the unique keystream generated for that position, and the error does not propagate to the keystream or any other blocks.

- The corruption of a single byte resulted in the loss of only 1 byte of information in the plaintext.

![Image 15](/assets/LOGBOOK9/9_ctr_diff.png)
