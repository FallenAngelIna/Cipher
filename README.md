# Vigenere Cipher – Encryption & Decryption Tool

This project is a Python implementation of the Vigenere cipher, a classical encryption technique that uses a repeating keyword to shift letters in a message.  
It supports both encryption and decryption, handles non‑alphabetic characters, and preserves the structure of the original message.

---

## Features
- Encrypt any message using a custom key  
- Decrypt ciphertext back to the original message  
- Preserves spaces, punctuation, and symbols  
- Works entirely in lowercase for simplicity  
- Uses modular arithmetic to wrap around the alphabet  
- Clean, reusable functions for encryption and decryption  

---

## How It Works
The Vigenère cipher shifts each letter of the message by the alphabetical index of the corresponding letter in the key.

Example:  
- Message letter: `m`  
- Key letter: `p`  
- Offset: `15` (because `p` is the 16th letter)  
- New letter: shifted by +15 positions  

Decryption reverses the shift by subtracting the offset instead of adding it.

The core logic is implemented in the `vigenere()` function, which:
- Iterates through each character  
- Applies the correct shift based on the key  
- Skips non‑alphabetic characters  
- Builds the final encrypted or decrypted message  

---

## Usage

### Encrypt/Decrypt
```python
encrypt("your message here", "yourkey")
decrypt("encrypted message", "yourkey")
```

### Example
```python
from vigenere import encrypt, decrypt

ciphertext = encrypt("hello world", "python")
plaintext = decrypt(ciphertext, "python")
print(ciphertext)
print(plaintext)
```

### Notes
- The implementation preserves spaces, punctuation, and symbols.
- The cipher operates on lowercase letters and skips non-alphabetic characters.
- Use the same key for encryption and decryption.
