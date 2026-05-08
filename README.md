# CipherSeal

CipherSeal is a native Swift file encryption/decryption project.

Initial goal:

- Build a Swift command-line tool that encrypts and decrypts files.
- Use Apple's CryptoKit.
- Use AES-GCM authenticated encryption.
- Later wrap the crypto engine in a macOS SwiftUI drag-and-drop app.

## Roadmap

1. Swift CLI encrypt/decrypt tool
2. File format/header support
3. macOS Keychain key storage
4. SwiftUI drag-and-drop app
5. Password-based encryption mode
6. Public/private key sharing mode

## Security Notes

This project uses standard cryptographic libraries and does not implement custom encryption algorithms.
