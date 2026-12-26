# Substitution Cipher

A small Python program that encrypts and decrypts messages using a randomly shuffled substitution key.

## How it works

The program makes a list of letters, digits, punctuation and the space character, then shuffles a copy of it to create the key. Each character in your message is swapped for the matching character in the key. Decryption does the reverse.

## Requirements

- Python 3
- No extra packages

## How to run

Replace `cipher.py` with your file name if it differs.

    python cipher.py

1. Enter a message to encrypt.
2. Copy the encrypted message.
3. Paste it at the decrypt prompt to get your original message back.

## Limitations

- A new key is made on every run, so a message can only be decrypted during the same run
- Only English letters, digits, punctuation and spaces work. Other characters cause an error
- This is for learning only. A substitution cipher is easy to break and must not be used to protect real data
