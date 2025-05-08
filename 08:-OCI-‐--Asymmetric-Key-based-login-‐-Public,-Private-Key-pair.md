# What is Asymmetric Key Cryptography?
* Asymmetric key cryptography, also called public-key cryptography, uses two keys: a public key and a private key. 
* The public key is shared openly, while the private key is kept secret by its owner. 
* The two keys are mathematically linked, but you cannot figure out the private key just by knowing the public key.

![image](https://github.com/user-attachments/assets/eae809d7-ed7a-4079-a303-a11ff4a86160)

## How Does It Work?
### Encryption Example:
If someone wants to send you a secure message, they use your public key to encrypt it. Only your private key can decrypt this message, so only you can read it, even though anyone can have your public key.
### Authentication Example:
If you want to prove your identity, you can use your private key to sign a message. Anyone with your public key can verify, that the message came from you, but only you could have created that signature, because only you have the private key.

**_Imagine a locked mailbox (common example):_**
* The public key is like the mailbox slot: Anyone can drop a letter in (encrypt a message), but only the person with the mailbox key (the private key) can open it and read the letters (decrypt the message).
* For logging in, the server is like a doorman who checks if your key fits the lock before letting you in.

## How Is This Used in Oracle Cloud Infrastructure (OCI)?
When you log in to a Linux-Server on OCI (Oracle Cloud Infrastructure), you often use an SSH-Key-Pair (public/private key) instead of a password. 
Here’s how it works: a step-by-step example.

### Key-Pair-Creation:
* You generate a key pair on your computer. This gives you two files:
1. A private key (which you keep safe on your computer).
1. A public key (which you upload to OCI when creating a virtual machine instance).

### Public Key Registration
* When you set up a new server (instance) in OCI, you provide the public key. OCI stores this public key on the server.

### Login Process:
* When you want to log in, you use SSH (a secure login program) and tell it to use your private key.
* The server checks if your private key matches the public key it has. If they match, you are allowed in - no password needed.



