# sky-lign

Displays an ArUco marker that stays pointed North using the device compass. Optimised for iPhone/iPad (Safari).

## Usage

Serve the files locally, then expose them over HTTPS using a tunnel (required for iOS compass permission).

```bash
npx serve . & npx localtunnel --port 3000 --subdomain sky-lign
```

Open the printed `https://` URL in Safari on your iPhone/iPad, tap **Enable Compass**, and allow motion access.
