# CLAUDE.md – HubaSeedBank Webseite

## Projektbeschreibung

Deutsche Version der HubaSeedBank-Webseite für den deutschen Markt. Die Originalseite (https://hubaseedbank.com/) ist auf Ungarisch und wird von Matécsa Zoltán betrieben – einem Pflanzenzüchter mit Universitätsabschluss und 25+ Jahren Erfahrung in der Cannabiszucht. Der Sitz ist in London, UK.

Das Projekt ist eine statische HTML/CSS/JS-Webseite (kein Framework, kein Build-System). Die Seite wurde als Partner-Projekt für den Instagram-Partner HubaSeedBank erstellt.

**GitHub-Repository:** https://github.com/kunze4-gif/HubaSeedBank-Webseite

## Ordnerstruktur

```
HubaSeedBank Webseite/
├── css/
│   └── style.css           # Einziges Stylesheet – alle Styles für alle Seiten
├── js/
│   └── main.js             # Vanilla JS – Mobile-Menü, Produktfilter, Cookie-Banner, Active-Nav
├── images/
│   ├── logo.png            # Brandlogo (hochauflösend, 630 KB)
│   └── logo.webp           # Brandlogo (komprimiert, 34 KB) – wird in HTML referenziert
├── index.html              # Startseite
├── shop.html               # Shop mit allen Produkten und Kategorie-Filter
├── ueber-uns.html          # Über uns – komplette Übersetzung der ungarischen "Bemutatkozó"-Seite
├── kontakt.html            # Kontaktseite mit Formular
├── impressum.html          # Impressum (Pflichtseite für deutschen Markt)
├── datenschutz.html        # Datenschutzerklärung (DSGVO-konform)
├── agb.html                # Allgemeine Geschäftsbedingungen
├── versand.html            # Versandinformationen
├── widerruf.html           # Widerrufsbelehrung (Pflichtseite für deutschen Markt)
├── .gitignore
└── CLAUDE.md               # Diese Datei
```

## Seiten im Detail

### index.html – Startseite
- Top-Bar mit E-Mail und Social-Links (Facebook, Instagram)
- Sticky Header mit Logo + Navigation
- Hero-Bereich mit großem Logo, Überschrift, Untertitel, CTA-Button "Zum Shop"
- Kategorien-Grid: Cannabissamen, Bekleidung, Ernährung, Kosmetik (4 Karten)
- USP-Banner: Eigene Zucht, Keimgarantie, Diskreter Versand, Gratis Samen
- Über-uns-Teaser mit Link zur Über-uns-Seite
- Newsletter-Anmeldeformular
- Footer mit Logo, Firmeninfos, Navigationslinks, Zahlungsmöglichkeiten

### shop.html – Shop
- Page Header mit Titel
- Filter-Buttons: Alle, Autoflower, Feminisiert, Regulär, CBD, Bekleidung, Ernährung
- Filter wird per JavaScript gesteuert (`data-category` Attribut auf Produktkarten)
- Produkt-Karten mit farbigen Badges (Auto=grün, Fem=gold, Reg=rot, CBD=hellgrün)
- Preise in Euro (€), umgerechnet von den Original-GBP-Preisen
- 30+ Produkte: 9 Autoflower, 3 Feminisierte, 10 Reguläre, 3 CBD, 7 Bekleidung, 1 Ernährung
- Produktbilder verlinken aktuell auf die Original-CDN-URLs (Platzhalter – müssen ersetzt werden)

### ueber-uns.html – Über uns
- Komplette Übersetzung der ungarischen Originalseite ins Deutsche
- Vorstellung des Gründers Matécsa Zoltán
- 6 Feature-Cards: Expertenwissen, Eigene Zucht, Chargencodes, Keimgarantie, Diskreter Versand, Gratis Samen
- Sortiment-Beschreibung: Autoflower, Feminisierte, Reguläre, CBD-Samen
- Qualitätsprozess und Lagerungsprotokolle

### kontakt.html – Kontakt
- 4 Kontakt-Karten: E-Mail, Telefon, Social Media, Adresse
- Kontaktformular mit: Name, E-Mail, Betreff-Dropdown, Nachricht-Textarea
- Betreff-Optionen: Bestellung, Produkte/Genetik, Versand, Rücksendung, Sonstiges

### impressum.html, datenschutz.html, agb.html, versand.html, widerruf.html
- Rechtlich notwendige Seiten für den deutschen Markt
- Impressum: Angaben nach § 5 TMG, EU-Streitschlichtung, Haftungshinweise
- Datenschutz: DSGVO-konform, Hosting bei GitHub Pages, Cookie-Hinweise, Betroffenenrechte
- AGB: Vertragsschluss, Preise in €, Zahlungsarten, Keimgarantie, Legalitätshinweis
- Versand: Diskreter Versand, 5–14 Werktage Lieferzeit, Sendungsverfolgung
- Widerruf: 14-Tage Widerrufsrecht mit Muster-Formular

## Design-Entscheidungen

### Farbpalette (abgeleitet vom Brandlogo)

Das Logo ist ein rundes Emblem: schwarzer Außenring, goldener Kreis, grünes Cannabisblatt auf goldenem Hintergrund, Text "HUBA SEED BANK" und "HUNGARIAN BREEDERS ASSOCIATION".

```css
--gold: #D4A843;        /* Primärfarbe – Überschriften, Buttons, Links, Preise, Nav-Akzent */
--gold-light: #E2C06A;  /* Hover-Farbe, Untertitel */
--gold-dark: #B8922D;   /* Dunklerer Gold-Ton */
--green: #4A9E42;       /* Sekundärfarbe – Autoflower-Badge, vom Blatt im Logo */
--green-light: #5CB85C; /* CBD-Badge */
--navy: #16163F;        /* Header-Hintergrund, Section-Hintergrund */
--black: #0B0B0B;       /* Seitenhintergrund */
--dark: #1A1A1E;        /* Dunklere Flächen */
--dark-card: #222226;   /* Karten-Hintergrund (Produkte, Features, Kategorien) */
--red-accent: #CB3522;  /* Reguläre-Samen-Badge */
--white: #FFFFFF;       /* Haupttext */
--gray: #DADADA;        /* Sekundärtext, Beschreibungen */
--gray-light: #E0E0E0;  /* Nav-Links */
```

### Schriften
- Font-Stack: `'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif`
- Kein externer Font-Import (CSP-kompatibel, keine CDN-Abhängigkeit)

### Layout-Prinzipien
- Dunkles Design durchgängig (Dark Theme) – passend zur Branche und zum Logo
- Sticky Header mit `backdrop-filter: blur(10px)` und Navy-Hintergrund
- Responsive Grid-Layouts mit `auto-fit` / `auto-fill` und `minmax()`
- Breakpoints: 768px (Tablet/Mobile), 480px (Small Mobile)
- Mobile: Hamburger-Menü mit animiertem Toggle (3 Striche → X)
- Hover-Effekte: Karten heben sich an (`translateY(-4px)`), Gold-Glow-Schatten
- Buttons: Outline-Style mit Hover-Fill-Effekt, Uppercase, Letter-Spacing

### Logo-Platzierung
- **Header:** 52×52px, rund, neben dem Text "HUBA Seed Bank"
- **Hero:** 140×140px, zentriert, mit Gold-Drop-Shadow
- **Footer:** 80×80px, über der Firmeninfo-Spalte
- Immer die WebP-Version (`images/logo.webp`) für Performance

### Produkt-Badges (farbcodiert nach Kategorie)
- Autoflower: Grün (#4A9E42) – passend zum Blatt im Logo
- Feminisiert: Gold (#D4A843) – Primärfarbe
- Regulär: Rot (#CB3522) – klare Unterscheidung
- CBD: Hellgrün (#5CB85C) – natürlich, medizinisch

### Preisgestaltung
- Alle Preise in Euro (€), umgerechnet von GBP mit gerundeten Beträgen
- Umrechnungsschlüssel (ca.): £35→€40, £45→€50, £55→€65, £65→€75, £80→€95, £95→€110
- Bekleidung: £19→€22, £19.95→€23, £24.45→€28, £26.22→€30
- Ernährung: £7.90→€9.50

## Präferenzen des Nutzers

- Kann nicht programmieren und will es nicht lernen – alles muss fertig programmiert werden
- So wenig Rückfragen wie möglich
- Brandfarben und Grunddesign der Originalseite müssen erhalten bleiben
- Zielmarkt: Deutschland
- Sprache: Deutsch
- Währung: Euro (€)
- Der Instagram-Partner HubaSeedBank hat das Projekt beauftragt

## Technische Details

- **Kein Build-System** – reine statische HTML/CSS/JS-Dateien
- **Kein Framework** – Vanilla JS, kein React/Vue/etc.
- **Bilder:** WebP bevorzugt (logo.webp = 34 KB vs logo.png = 630 KB)
- **Cookie-Banner:** Eigene Implementierung mit `localStorage` für Consent-Tracking
- **Newsletter/Kontakt-Formulare:** Aktuell nur Frontend (`alert()` bei Submit) – Backend fehlt noch
- **Produktbilder:** Verlinken auf die originale CDN von hubaseedbank.com (Platzhalter-URLs, die teilweise nicht auflösen) – müssen durch echte Bilder ersetzt werden

## Offene Punkte

- Produktbilder müssen vom Partner bereitgestellt und in `/images/` abgelegt werden
- Newsletter-Backend (z.B. Mailchimp-Integration) fehlt
- Kontaktformular-Backend (z.B. Formspree oder ähnlich) fehlt
- GitHub Pages kann aktiviert werden (Settings → Pages → Source: master) für Live-Hosting
- Shop-Funktionalität ist rein visuell – kein Warenkorb, keine echte Kaufabwicklung
- Für echten E-Commerce: WooCommerce, Shopify oder ähnliches System nötig

## Git

- **Branch:** master
- **Remote:** origin → https://github.com/kunze4-gif/HubaSeedBank-Webseite
- **User:** Sascha (kunze4@icloud.com)
- **GitHub-Account:** kunze4-gif
