# Secure E-Commerce Application (MERN)

## Run
Needs Node 18+ and a MongoDB Atlas cluster.

    cd server && npm install && cp .env.example .env    # then edit .env
    npm run seed && npm start
    cd ../client && npm install && npm run dev          # second terminal

Open http://localhost:5173 (use localhost, not 127.0.0.1).
Generate secrets: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`

## Biometrics
- **Fingerprint / Face ID / Windows Hello:** WebAuthn passkeys. Biometric data never leaves the device. Sign in, open Account, add it. The device may also offer a PIN.
- **Camera face check:** second step after the password. Demo only: no liveness detection, and a modified client could replay a stored face descriptor. Do not rely on it in production.

## Security
| Threat | Defence |
|---|---|
| Password theft | bcrypt (cost 12) |
| Session theft | HttpOnly, SameSite=Strict cookies |
| CSRF | double-submit token |
| NoSQL injection | zod validation, Mongoose sanitizeFilter |
| XSS | React escaping; Helmet headers on the API |
| Price tampering | prices read from the database |
| Brute force | rate limit on auth routes |
| Face data leak | AES-256-GCM encryption at rest |

## Test with your tools
- OWASP ZAP / Burp: try `{"email":{"$ne":null}}` on login (expect 400), remove the CSRF header (403), call admin APIs as a customer (403).
- Wireshark: local HTTP is readable. Use HTTPS in production (set NODE_ENV=production).

## Limits
Payment is mocked. No password reset, email verification or passkey removal yet. In production, serve the client and API from one HTTPS domain and update ORIGIN and RP_ID.
