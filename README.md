# Google Authenticator Export Decoder

A self-contained Bash script that decodes **Google Authenticator transfer/export QR codes** into readable OTP account details or a KeePassXC-compatible CSV — entirely offline.

## How it works

When you export accounts from Google Authenticator, the app generates one or more QR codes encoding an `otpauth-migration://` URI. The URI carries a Base64-encoded protobuf payload containing all your OTP secrets.

`decode` scans the QR image(s) with `zbarimg`, then uses a minimal pure-Python protobuf parser (no third-party libraries) to extract each account's name, issuer, secret, algorithm, digit count, and OTP type.

## Dependencies

| Tool      | Package                                          | Purpose                        |
|-----------|--------------------------------------------------|--------------------------------|
| `zbarimg` | `zbar-tools` (Debian/Ubuntu) / `zbar` (Homebrew) | Read QR codes from image files |
| `python3` | stdlib only                                      | Decode the protobuf payload    |

Install on Debian/Ubuntu:
```bash
sudo apt install zbar-tools
```

Install on macOS:
```bash
brew install zbar
```

## Usage

```
./decode [--csv] <image-file> [<image2> ...]
```

### Human-readable output (default)

```bash
./decode qrs/1.jpg
./decode qrs/1.jpg qrs/2.jpg qrs/3.jpg   # multiple export QRs at once
```

Example output:
```
────────────────────────────────────────────────────────────
  Google Authenticator Export  —  3 account(s)
────────────────────────────────────────────────────────────

  [1] GitHub
  Name       GitHub:alice@example.com
  Issuer     GitHub
  Secret     JBSWY3DPEHPK3PXP
  Type       TOTP   Algorithm: SHA1   Digits: 6

  [2] Google
  ...
```

### KeePassXC CSV output

```bash
./decode --csv qrs/1.jpg > export.csv
./decode --csv qrs/1.jpg qrs/2.jpg qrs/3.jpg > export.csv
```

The CSV uses KeePassXC's import format with columns:

```
Group, Title, Username, Password, URL, Notes, TOTP
```

The `TOTP` column contains a full `otpauth://` URI so KeePassXC can generate codes immediately after import.

## Security

- **Fully offline** — no network calls, no external services.
- Secrets never leave your machine.
- No third-party Python packages; only the standard library is used.

## Supported OTP types

| Type                 | Supported |
|----------------------|-----------|
| TOTP (time-based)    | ✅         |
| HOTP (counter-based) | ✅         |

Supported algorithms: `SHA1`, `SHA256`, `SHA512`, `MD5`.  
Supported digit counts: `6`, `7`, `8`.
