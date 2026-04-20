# 2FA Code Generator

A simple, standalone web page that generates TOTP (Time-based One-Time Password) codes -- a lightweight alternative to Google Authenticator.

## Features

- Enter your 2FA secret key (Base32 format) and get a live 6-digit code
- Auto-refreshing code with a 30-second countdown timer
- Click the code to copy it to clipboard
- Save multiple keys locally in your browser (localStorage)
- Clean, responsive UI that works on mobile and desktop
- No server required -- runs entirely in the browser using the Web Crypto API

## Usage

1. Open `index.html` in any modern browser
2. Paste your 2FA secret key (the Base32 string you normally scan as a QR code)
3. Click "Generate Code" to see the rolling 6-digit TOTP code
4. Optionally save the key with a label for quick access later

## How It Works

The app implements the TOTP algorithm (RFC 6238) in pure JavaScript:

1. Decodes the Base32 secret key into raw bytes
2. Calculates a time-based counter (current Unix time / 30)
3. Computes HMAC-SHA1 of the counter using the secret key (via Web Crypto API)
4. Applies dynamic truncation to extract a 6-digit code

## Security Note

Saved keys are stored in your browser's localStorage. This is convenient but means anyone with access to your browser can see them. For high-security accounts, avoid saving keys and enter them manually each time.
