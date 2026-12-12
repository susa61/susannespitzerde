# susannespitzer.de — statischer Klon

Reine HTML/CSS-Kopie der WordPress-Seite (Divi), ohne PHP, ohne Datenbank,
ohne externe Dienste. Nur statische Dateien.

## Dateien

```
index.html          Startseite (One-Pager: Hero + 14 Sektionen)
impressum.html      Impressum
datenschutz.html    Datenschutzerklärung (inkl. statischem Cookie-Report)
downloads.html      Passwortgeschützter Bereich (Formular, ohne Backend)
styles.css          komplettes Stylesheet (Desktop 1440 + 980/767/480 Breakpoints)
assets/fonts/       Open Sans 300–700, sol-pro 400–900, ETmodules (Icons)
assets/img/         alle Bilder des Originals
```

## Deployment

Ordner unverändert auf einen beliebigen Static-Host hochladen:
Netlify / Vercel / Cloudflare Pages (Drop oder Git), GitHub Pages, S3 + CDN,
oder klassisch per FTP in ein Webroot. Keine Build-Schritte, kein Server nötig.

Einstiegspunkt ist `index.html`; alle Verweise sind relativ, der Ordner kann
also auch in einem Unterverzeichnis liegen.

## Was bewusst fehlt

* Cookiebot: Banner und Einwilligungs-Logik entfernt (keine Cookies, keine
  Drittanbieter). Der Cookie-Report auf `datenschutz.html` ist statisch
  nachgebaut.
* Google Analytics / gtag, Yoast-SEO-Ausgabe, Speculation-Rules-Prefetch.
* WordPress-Formular-Handling: `downloads.html` zeigt das Passwort-Formular,
  die Prüfung müsste bei Bedarf serverseitig (oder via Netlify/Cloudflare
  Function) ergänzt werden.
* Schriftarten werden lokal ausgeliefert – keine Requests zu Google/Typekit.

## Nachgebaut mit

Layout-Messwerte (Sektions-, Reihen-, Spalten- und Modulgeometrie,
Schriftmetriken, Abstände) wurden direkt am Original bei 1440/980/768/480 px
per DevTools-Protokoll abgenommen und in `styles.css` nachgebildet.
Seitenhöhen weichen über alle vier Breiten um höchstens ±2 px vom Original ab.
