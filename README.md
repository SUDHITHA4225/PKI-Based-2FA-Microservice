\# PKI-Based 2FA Authentication Microservice



\## Overview



This project implements a secure, containerized authentication microservice using Public Key Infrastructure (PKI) and Time-based One-Time Password (TOTP) based two-factor authentication.



The system decrypts an instructor-generated encrypted seed using RSA 4096-bit encryption, generates TOTP codes, verifies submitted codes with time-window tolerance, and runs as a Dockerized application with persistent storage and a cron-based background job.



\## Core Features



\- RSA 4096-bit key generation with public exponent 65537  

\- Seed decryption using RSA/OAEP with SHA-256 and MGF1  

\- Commit hash signing using RSA-PSS with SHA-256  

\- TOTP-based 2FA generation and verification  

\- REST API with proper HTTP status codes  

\- Docker multi-stage build  

\- Persistent storage using Docker volumes  

\- Cron job execution inside container  

\- UTC timezone enforced  



\## Cryptographic Specifications



\- Key Size: 4096 bits  

\- Public Exponent: 65537  

\- Seed Decryption: RSA/OAEP using SHA-256 and MGF1  

\- Signature Algorithm: RSA-PSS with SHA-256 and maximum salt length  

\- Seed Format: 64-character hexadecimal string  

\- Key Format: PEM  



\## TOTP Configuration



\- Algorithm: SHA-1  

\- Time Period: 30 seconds  

\- Digits: 6  

\- Seed Encoding: Hex to Base32  

\- Verification Window: ±1 time period (±30 seconds)  



\## API Endpoints



\### POST /decrypt-seed



Decrypts the encrypted seed using the student private key and stores it persistently.



Request JSON:  

{ "encrypted\_seed": "BASE64\_STRING" }



Success Response (200):  

{ "status": "ok" }



Error Response (500):  

{ "error": "Decryption failed" }



\### GET /generate-2fa



Generates the current TOTP code using the stored seed.



Success Response (200):  

{ "code": "123456", "valid\_for": 30 }



Error Response (500):  

{ "error": "Seed not decrypted yet" }



\### POST /verify-2fa



Verifies the provided TOTP code with time window tolerance.



Request JSON:  

{ "code": "123456" }



Success Response (200):  

{ "valid": true }



Bad Request (400):  

{ "error": "Missing code" }



Error Response (500):  

{ "error": "Seed not decrypted yet" }



\## Docker and Containerization



The application uses a multi-stage Docker build with a minimal runtime image.  

The API server runs on port 8080.  

Cron daemon runs alongside the API server.  

Timezone is set to UTC across the container.  

Docker volumes are used to ensure persistent storage.  



\## Persistent Storage



\- /data/seed.txt stores the decrypted seed  

\- /cron/last\_code.txt stores cron-generated 2FA logs  



Both files persist across container restarts.



\## Cron Job



The cron job executes every minute.  

It reads the stored seed, generates the current TOTP code, and logs the output using UTC time.



Log format:  

YYYY-MM-DD HH:MM:SS - 2FA Code: XXXXXX



Cron configuration uses LF (Unix) line endings as required.



\## Security Notes



Private keys are never exposed outside the container.  

All inputs are validated before processing.  

Cryptographic errors are handled gracefully.  

Sensitive data is stored only in Docker volumes.  

Keys are committed only as required for academic evaluation.



\## Disclaimer



All cryptographic keys included in this repository are for academic evaluation purposes only and must not be reused for production or real-world systems.

