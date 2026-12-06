# Portable Resume

Upload a resume, review the extracted details, publish a portfolio page, and add its
QR code to Apple Wallet or Google Wallet.

## Quick start

Prerequisites: Node.js/npm, [uv](https://docs.astral.sh/uv/), and Docker Desktop.

```powershell
git clone https://github.com/umarw345-alt/DevOppers.git
Set-Location DevOppers
Copy-Item .env.example .env
New-Item -ItemType Directory -Force secrets
```

Edit `.env` and change `POSTGRES_PASSWORD` plus the password in `DATABASE_URL` and
`AUTH_INTEGRATION_DATABASE_URL`. Generate local JWT keys once:

```powershell
Set-Location backend
uv run python -c "from cryptography.hazmat.primitives.asymmetric import rsa; from cryptography.hazmat.primitives import serialization as s; k = rsa.generate_private_key(public_exponent=65537, key_size=2048); open('../secrets/jwt-private.pem','wb').write(k.private_bytes(s.Encoding.PEM, s.PrivateFormat.PKCS8, s.NoEncryption())); open('../secrets/jwt-public.pem','wb').write(k.public_key().public_bytes(s.Encoding.PEM, s.PublicFormat.SubjectPublicKeyInfo))"
Set-Location ..
```

Start PostgreSQL, run migrations, and start the API:

```powershell
docker compose up --build -d
Invoke-RestMethod http://localhost:8000/health
```

Start the Expo web client in another terminal:

```powershell
npm install
npm run web
```

Open `http://localhost:8081`. Register with email/password, or configure Google sign-in
below. The app works without optional integrations; only the affected feature returns
`503` until its credentials are present.

Stop the backend with `docker compose down`.

## Integration setup

Put server secrets in the root `.env` or ignored `secrets/`. Never commit `.env`,
private keys, certificates, or service-account JSON files.

### Resume upload with Claude

The backend sends PDF, JPG, and PNG uploads to Claude, validates the structured result,
and returns editable `Resume` data. It does not publish automatically.

1. Create a key at [Anthropic Console](https://console.anthropic.com/).
2. Add it to `.env`:

   ```env
   ANTHROPIC_API_KEY=your-key
   # Optional; defaults to Haiku 5.5 at medium effort.
   ANTHROPIC_MODEL=claude-haiku-5-5
   ANTHROPIC_EFFORT=medium
   ```

3. Restart the API:

   ```powershell
   docker compose up -d --build api
   ```

Uploads are limited to 4 MB. Each upload is a paid request and is rate-limited. The
   endpoint is `POST /resume/upload` and requires login.

### Google sign-in (OIDC)

Google sign-in is handled by FastAPI; the client never contains the Google secret.

1. In [Google Cloud Console](https://console.cloud.google.com/), create/select a
   project and configure the OAuth consent screen. Add demo accounts as test users if
   the app is still in testing.
2. Create an OAuth client ID of type **Web application** with:

   ```text
   Authorized JavaScript origin: http://localhost:8081
   Authorized redirect URI:      http://localhost:8000/v1/auth/google/callback
   ```

3. Put the client values in `.env`:

   ```env
   GOOGLE_CLIENT_ID=...
   GOOGLE_CLIENT_SECRET=...
   GOOGLE_REDIRECT_URI=http://localhost:8000/v1/auth/google/callback
   GOOGLE_FRONTEND_REDIRECT_URI=http://localhost:8081
   ```

4. Generate the OIDC transaction-signing secret and add it to `.env`:

   ```powershell
   python -c "import secrets; print(secrets.token_urlsafe(32))"
   ```

   ```env
   GOOGLE_OIDC_STATE_SECRET=the-generated-value
   ```

5. Restart the API and web app, then choose **Continue with Google**.

For deployment, register the exact HTTPS callback, such as
`https://example.com/v1/auth/google/callback`, and set
`GOOGLE_FRONTEND_REDIRECT_URI=https://example.com`. Keep client and state secrets out
of all `EXPO_PUBLIC_*` variables.

### Apple Wallet

The backend signs `GET /{slug}/pass.pkpass` with an Apple Pass Type ID certificate.

1. In the [Apple Developer portal](https://developer.apple.com/account/), create a
   **Pass Type ID**, create its certificate, and install it in macOS Keychain Access.
2. Export the certificate and private key as `secrets/pass.p12`. Download Apple's
   [WWDR G4 certificate](https://www.apple.com/certificateauthority/AppleWWDRCAG4.cer)
   as `secrets/wwdr.cer`.
3. Set the password in `.env`:

   ```env
   PASS_P12_PASSWORD=your-export-password
   ```

   `.env.example` already points `PASS_P12_PATH` and `WWDR_CERT_PATH` at these files;
   Docker mounts them automatically.
4. Restart the API and publish a portfolio:

   ```powershell
   docker compose up -d --build api
   ```

For phone testing, set `PUBLIC_BASE_URL` to a LAN address reachable by the phone, such
as `http://192.168.1.20:8000`; do not use `localhost` for the phone's QR scan.

### Google Wallet

Follow [docs/google-wallet-setup.md](docs/google-wallet-setup.md) to create the issuer,
service account, testers, and key. Local `.env` needs:

```env
GOOGLE_WALLET_ISSUER_ID=...
GOOGLE_WALLET_KEY_PATH=../secrets/google-wallet.json
```

The Google Wallet button returns `503` until these values are configured.

## Deploy to Vercel

The repository root contains one Vercel project: `main.py` loads FastAPI and
`backend/build_web.py` builds the Expo web client. PostgreSQL can be supplied by Neon
through the Vercel Marketplace.

Configure these as Vercel environment variables:

- `DATABASE_URL`
- `ANTHROPIC_API_KEY`
- `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_OIDC_STATE_SECRET`
- `GOOGLE_REDIRECT_URI=https://<site>/v1/auth/google/callback`
- `GOOGLE_FRONTEND_REDIRECT_URI=https://<site>`
- `PASS_P12_PASSWORD`, `GOOGLE_WALLET_ISSUER_ID`
- `JWT_PRIVATE_KEY_B64`, `JWT_PUBLIC_KEY_B64`, `PASS_P12_B64`, `WWDR_CERT_B64`
- `GOOGLE_WALLET_KEY_B64` for Google Wallet

Run migrations against Neon from `backend/`:

```powershell
uv run --env-file ../.env alembic upgrade head
```

Vercel limits request bodies to 4.5 MB; this project limits resume uploads to 4 MB.

## Optional native apps

Android emulator:

```powershell
$env:EXPO_PUBLIC_API_BASE_URL="http://10.0.2.2:8000"
npx expo run:android --device Medium_Phone
```

iOS requires macOS, Xcode, and CocoaPods:

```sh
bundle install
bundle exec pod install
npx expo run:ios
```

## Tests and API

```powershell
node_modules\.bin\tsc.cmd --noEmit
cmd /c npm.cmd test -- --runInBand
cmd /c npm.cmd run lint
Set-Location backend; uv run pytest; Set-Location ..
```

Run authentication integration tests only after Docker and migrations are running:

```powershell
.\scripts\test-integration.ps1
```

Useful routes:

```text
GET  /health
POST /v1/auth/register | login | refresh | logout | input
GET  /v1/auth/google/start
POST /resume/upload
POST /portfolio/preview
GET  /{slug}
GET  /{slug}/pass.pkpass
GET  /{slug}/google-wallet
GET  /docs
```

## Troubleshooting

- API unavailable: verify `docker compose ps` and `http://localhost:8000/health`.
- Google callback error: the redirect URI must exactly match Google Cloud Console and
  `.env`; restart the API after changing it.
- Wallet `503`: verify certificate/key paths, passwords, and restart the API.
- Android cannot reach the API: use `10.0.2.2`, not `localhost`.
- Port `8081` is busy: run `npx expo start --clear --port 8081`.
