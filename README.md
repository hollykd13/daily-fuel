# Daily Fuel
Free dependency-free PWA starter. No backend, accounts or external requests. LocalStorage saves automatically; export backups regularly. System light/dark theme. Automatic OCR is not implemented; photo preview and manual entry are available.

## Run locally
Run `python -m http.server 8000` in this folder, then open http://localhost:8000. Service workers require localhost or HTTPS.

## Free deployment
Create a public GitHub repository, upload the contents of this folder to its root, then Settings > Pages > Deploy from a branch > main / (root). Open the published HTTPS URL in Chrome on Android and use the menu > Install app or Add to Home screen. Do not upload personal backup files. Import your private backup in Settings after installation. Offline access requires a successful first online load.

## Verification
JavaScript syntax checked. Browser interaction, installation, offline behavior and Android compatibility still need testing. This starter uses plain JavaScript rather than React, and localStorage rather than IndexedDB, to avoid build dependencies. No automated OCR yet.
