# Garwardt Kfz-Meisterbetrieb Website

Eine extrem performante, DSGVO-konforme Website für den Kfz-Meisterbetrieb Garwardt.

## Tech Stack

- **Framework:** Astro.js 4.x (Static Site Generation)
- **Styling:** Tailwind CSS
- **Hosting:** Netlify
- **Formulare:** Web3Forms

## Features

- 100/100 Lighthouse Score Optimierung
- DSGVO-konformer Cookie-Banner
- Lokale Schriften (keine externen CDN-Abfragen)
- Floating WhatsApp Button
- Mobile-First Responsive Design
- Web3Forms Kontaktformular mit Honeypot

## Installation

```bash
# Dependencies installieren
npm install

# Entwicklungsserver starten
npm run dev

# Build fuer Produktion
npm run build
```

## Web3Forms Konfiguration

1. Registriere dich auf [web3forms.com](https://web3forms.com/)
2. Kopiere deinen Access Key
3. Ersetze in `src/pages/kontakt.astro`:
   ```html
   <input type="hidden" name="access_key" value="DEIN_KEY_HIER" />
   ```
4. Passe die Redirect-URL an:
   ```html
   <input type="hidden" name="redirect" value="https://DEINE-DOMAIN.de/danke.html" />
   ```

## Bilder hinzufuegen

Lege Bilder in den `public/images/` Ordner:

- `hero-bg.jpg` - Hero Hintergrundbild
- `werkstatt.jpg` - Werkstatt-Bild (Trust-Section)
- `chiptuning.webp` - Leistungen: Chiptuning
- `wartung.webp` - Leistungen: Wartung
- `reifenservice.webp` - Leistungen: Reifenservice
- `autoglas.webp` - Leistungen: Autoglas
- `achsvermessung.webp` - Leistungen: 3D-Achsvermessung

## Schriften (optional)

Fuer lokale Schriften (DSGVO-konform):
1. Lade z.B. "Inter" von [fontsource.org](https://fontsource.org/) herunter
2. Lege die `.woff2` Dateien in `public/fonts/` ab
3. Passe die `@font-face` Deklarationen in `src/layouts/Layout.astro` an

## Deployment auf Netlify

1. Verbinde dein Git-Repository mit Netlify
2. Deploy-Einstellungen:
   - Build Command: `npm run build`
   - Publish Directory: `dist`
3. Die `netlify.toml` ist bereits konfiguriert mit:
   - Security Headers
   - Asset Caching (1 Jahr)

## Projektstruktur

```
├── public/
│   ├── fonts/          # Lokale Schriften
│   ├── images/         # Bilder
│   └── icons/          # SVG Icons
├── src/
│   ├── components/     # Wiederverwendbare Komponenten
│   │   ├── Navbar.astro
│   │   ├── Footer.astro
│   │   └── CookieBanner.astro
│   ├── layouts/
│   │   └── Layout.astro
│   └── pages/
│       ├── index.astro
│       ├── leistungen.astro
│       ├── kontakt.astro
│       ├── danke.astro
│       ├── impressum.astro
│       └── datenschutz.astro
├── astro.config.mjs
├── tailwind.config.mjs
└── netlify.toml
```

## Lizenz

Privat - Garwardt Kfz-Meisterbetrieb
