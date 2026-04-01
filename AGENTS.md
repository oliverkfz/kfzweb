# Garwardt Kfz-Meisterbetrieb Website - Agent Guide

## Projektübersicht

Dies ist eine statische Website für den **Garwardt Kfz-Meisterbetrieb**, einen deutschen Autowerkstatt-Betrieb in Pfarrkirchen. Die Website ist optimiert für Performance (100/100 Lighthouse Score) und DSGVO-Konformität.

- **Name**: garwardt-kfz
- **Version**: 1.0.0
- **Sprache**: Deutsch (Website-Inhalt und Dokumentation)
- **Lizenz**: Privat

## Tech Stack

| Komponente | Technologie | Version |
|------------|-------------|---------|
| Framework | Astro.js | ^4.0.0 |
| Styling | Tailwind CSS | ^3.4.0 |
| Integration | @astrojs/tailwind | ^5.0.0 |
| Hosting | Netlify | - |
| Formulare | Web3Forms | - |
| Typisierung | TypeScript | Strict Mode |

## Projektstruktur

```
├── public/                 # Statische Assets
│   ├── fonts/             # Lokale Schriftarten (.gitkeep)
│   ├── icons/             # SVG Icons (.gitkeep)
│   ├── images/            # Bilder (.gitkeep)
│   ├── hero.jpg           # Hero-Hintergrundbild
│   ├── logo.jpeg          # Firmenlogo
│   ├── warumwir.jpg       # Werkstatt-Bild (Trust-Section)
│   └── leistung[1-5].jpg  # Service-Bilder
├── src/
│   ├── components/        # Wiederverwendbare Astro-Komponenten
│   │   ├── CookieBanner.astro    # DSGVO-Cookie-Banner
│   │   ├── Footer.astro          # Footer mit Links
│   │   └── Navbar.astro          # Navigation mit Mobile-Menu
│   ├── layouts/
│   │   └── Layout.astro          # Basis-Layout (HTML-Struktur)
│   ├── pages/             # Routen (Dateiname = URL)
│   │   ├── index.astro           # Startseite
│   │   ├── leistungen.astro      # Leistungsübersicht
│   │   ├── kontakt.astro         # Kontaktformular
│   │   ├── danke.astro           # Danke-Seite (Formular)
│   │   ├── impressum.astro       # Impressum
│   │   ├── datenschutz.astro     # Datenschutzerklärung
│   │   └── 404.astro             # Fehlerseite
│   └── env.d.ts           # TypeScript-Deklarationen
├── astro.config.mjs       # Astro-Konfiguration
├── tailwind.config.mjs    # Tailwind-Konfiguration
├── netlify.toml           # Netlify-Deployment-Konfiguration
├── tsconfig.json          # TypeScript-Konfiguration
└── package.json           # Abhängigkeiten
```

## Build und Development Commands

```bash
# Entwicklungsserver starten (localhost:4321)
npm run dev

# Produktions-Build erstellen
npm run build

# Build lokal testen
npm run preview
```

## Architektur-Details

### Astro-Konfiguration (`astro.config.mjs`)

- **Output**: `static` - Statische HTML-Generierung
- **HTML-Kompression**: Aktiviert (`compressHTML: true`)
- **Build-Format**: `file` (z.B. `index.html` statt `index/index.html`)
- **Integration**: Tailwind CSS

### Tailwind-Konfiguration (`tailwind.config.mjs`)

**Custom Colors** (`brand`):
- `primary`: `#da212d` (Rot - Hauptfarbe)
- `dark`: `#1a1a1a` (Dunkelgrau)
- `light`: `#ffffff` (Weiß)

**Font Family**:
- `sans`: `['Inter', 'system-ui', 'sans-serif']`

### TypeScript-Konfiguration (`tsconfig.json`)

- Extends: `astro/tsconfigs/strict`
- `strict: true` - Strikte Typprüfung
- `skipLibCheck: true` - Schnellere Builds
- `forceConsistentCasingInFileNames: true` - Konsistente Groß-/Kleinschreibung

## Code-Konventionen

### Astro-Komponenten

1. **Frontmatter** (TypeScript):
   ```astro
   ---
   export interface Props {
     title: string;
     description?: string;
   }
   const { title, description = "default" } = Astro.props;
   ---
   ```

2. **Import-Reihenfolge**:
   - Layouts zuerst
   - Dann Components
   - Dann Daten/Arrays

3. **Bilder**:
   - Immer `loading="lazy"` für Bilder unterhalb des Fold
   - `onerror="this.style.display='none'"` für Fallback
   - Alt-Texte auf Deutsch

4. **Accessibility**:
   - `aria-label` für Icons und Links
   - `aria-hidden="true"` für dekorative Icons
   - Semantisches HTML (`<main>`, `<section>`, `<article>`)

### Styling-Konventionen (Tailwind)

1. **Reihenfolge**: Layout → Spacing → Typography → Colors → Effects
2. **Responsive**: Mobile-first (`sm:`, `lg:`)
3. **Farbverwendung**:
   - `brand-primary` für CTAs und Highlights
   - `brand-dark` für Text und dunkle Hintergründe
   - `gray-50`, `gray-100` für Karten-Hintergründe

### Seiten-Struktur

Jede Seite folgt diesem Muster:
```astro
<Layout title="...">
  <Navbar />
  <main>
    <!-- Page Header (bg-brand-dark) -->
    <!-- Content Sections -->
  </main>
  <Footer />
  <CookieBanner />
</Layout>
```

### Links

- Interne Links verwenden die `.html`-Endung (z.B. `/leistungen.html`, `/kontakt.html`)
- Externe Links verwenden `target="_blank"` mit `rel="noopener noreferrer"`

## Wichtige Features

### 1. Cookie-Banner (DSGVO)

- Speichert Consent in `localStorage` (Key: `garwardt_cookie_consent`)
- Optionen: "Alle akzeptieren", "Nur Essentielle", "Ablehnen"
- Dispatched Event: `cookieConsent` mit Detail `{ choice }`
- Manuelles Zurücksetzen: `window.resetCookieConsent()`
- Manuelles Anzeigen: `window.showCookieBanner()`

### 2. Kontaktformular (Web3Forms)

- Endpunkt: `https://api.web3forms.com/submit`
- Honeypot-Spam-Schutz (Feld: `website`)
- Redirect nach `https://www.auto-g.de/danke.html`
- **Wichtig**: Access Key muss ersetzt werden in `src/pages/kontakt.astro`:
  ```html
  <input type="hidden" name="access_key" value="DEIN_KEY_HIER" />
  ```

### 3. WhatsApp-Button

- Fixed Position (bottom-right)
- Link: `https://wa.me/491631632431`
- `target="_blank"` mit `rel="noopener noreferrer"`

### 4. Mobile Navigation

- JavaScript-basiertes Toggle
- IDs: `mobile-menu-btn`, `mobile-menu`, `menu-icon`, `close-icon`
- ARIA-Attribute für Accessibility

## Content-Dateien

### Bilder (public/)

| Datei | Verwendung |
|-------|-----------|
| `hero.jpg` | Startseite Hero-Bereich |
| `logo.jpeg` | Navigation & Footer |
| `warumwir.jpg` | Trust-Section |
| `leistung1.jpg` | Chiptuning |
| `leistung2.jpg` | Wartung & Reparatur |
| `leistung3.jpg` | Reifenservice |
| `leistung4.jpg` | Autoglas |
| `leistung5.jpg` | 3D-Achsvermessung |
| `robots.txt` | SEO-Richtlinien für Crawler |
| `sitemap.xml` | XML-Sitemap für Google |
| `og-image.jpg` | Open-Graph-Bild für Social Sharing (1200×630) |
| `apple-touch-icon.png` | iOS Safari Bookmark-Icon |
| `site.webmanifest` | PWA-Manifest |

### Leistungen (Services)

**Startseite** (`index.astro`):
- Chiptuning
- Wartung & Reparatur
- Reifenservice
- 3D-Achsvermessung

**Leistungsseite** (`leistungen.astro`):
- Chiptuning
- Wartung & Reparatur
- Reifenservice
- Autoglas
- 3D-Achsvermessung

### Kontaktdaten

- **Adresse**: Max-Lanz-Straße 20, 84347 Pfarrkirchen
- **Telefon**: 08561 9180617
- **E-Mail**: Info@auto-g.de
- **Inhaber**: Oliver Garwardt
- **USt-ID**: DE459047244
- **Öffnungszeiten**: Mo-Fr 08:00-17:30 Uhr, Sa nach Vereinbarung, So geschlossen

## Deployment (Netlify)

### Build-Einstellungen
- **Build Command**: `npm run build`
- **Publish Directory**: `dist`

### Security Headers (netlify.toml)
- `X-Frame-Options: DENY`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy` (restriktiv)
- `Content-Security-Policy` (CSP)
- `Strict-Transport-Security` (HSTS)

### Caching
- JS/CSS/Fonts/Bilder: 1 Jahr (`max-age=31536000`)

## Testing

Dieses Projekt hat keine automatisierten Tests. Manuelles Testing:

1. **Lighthouse**: Performance, Accessibility, SEO, Best Practices
2. **Mobile**: Chrome DevTools (iPhone SE, iPhone 14, Pixel 5)
3. **DSGVO-Check**: Cookie-Banner Verhalten, localStorage
4. **Formular**: Web3Forms Test-Submission
5. **Cross-Browser**: Chrome, Firefox, Safari, Edge

## Security Considerations

1. **No External Scripts**: Keine externen CDN-Skripte (DSGVO)
2. **Local Fonts**: Keine Google Fonts (nur System + lokale Fonts via `@font-face` in `Layout.astro`)
3. **Honeypot**: Spam-Schutz im Kontaktformular
4. **Security Headers**: In `netlify.toml` konfiguriert
5. **HTTPS**: Netlify enforced HTTPS

## Hinweise für Agenten

1. **Sprache**: Alle Inhalte auf Deutsch halten
2. **Bilder**: Immer Fallback für `onerror` hinzufügen
3. **Links**: `.html`-Endung für interne Links verwenden (z.B. `/kontakt.html`)
4. **DSGVO**: Bei neuen Features Cookie-Banner berücksichtigen
5. **Performance**: Bilder lazy-loaden, wo möglich
6. **SEO**: Meta-Descriptions und Open Graph Tags pflegen
7. **Kontaktdaten**: Änderungen an Adresse/Telefon/E-Mail müssen konsistent in Navbar, Footer, Kontaktseite und Impressum erfolgen

## Ressourcen

- [Astro Docs](https://docs.astro.build/)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [Web3Forms](https://web3forms.com/)
- [Netlify Docs](https://docs.netlify.com/)
