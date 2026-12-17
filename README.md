# JWT Key Creator

Generate strong, random secrets for signing JSON Web Tokens: one for access
tokens, one for refresh tokens. One command, no dependencies, nothing sent
anywhere.

## Usage

Requires Node.js (any current version).

```bash
git clone https://github.com/atechwebsol01/JWT-KEY-CREATOR.git
cd JWT-KEY-CREATOR
node generate-secrets.js
```

Output:

```
JWT_ACCESS_SECRET: 3f9c1a…   (128 hex characters)
JWT_REFRESH_SECRET: b27e40…  (128 hex characters)
```

Copy both lines into your app's `.env` file, replacing the `: ` with `=`.

## How it works

Each secret is 64 bytes from Node's `crypto.randomBytes`, a cryptographically
secure random source, written as hex. That is 512 bits of entropy, more than
enough for HMAC-SHA256 (HS256) signing.

## Good practice

- Use **different** secrets for access and refresh tokens, and for each
  environment (development, staging, production).
- Keep them in `.env` or your host's secret settings. **Never commit them**:
  add `.env` to `.gitignore`.
- If a secret leaks, generate a new one and redeploy. Every token signed with
  the old secret stops being valid, so users will have to sign in again.

## License

[MIT](LICENSE)
