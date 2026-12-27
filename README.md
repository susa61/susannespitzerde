# susannespitzer.de — statischer Klon

Reine HTML/CSS-Kopie der WordPress-Seite (Divi), ohne PHP, ohne Datenbank,
ohne externe Dienste. Nur statische Dateien.

## Dateien

```text
index.html          Startseite (One-Pager: Hero + Sektionen)
impressum.html      Impressum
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
  Drittanbieter). Der Cookie-Report auf `datenschutz.html` ist entfernt worden.
* Google Analytics / gtag, Yoast-SEO-Ausgabe, Speculation-Rules-Prefetch.
* Frühere Seiten `downloads.html` (Passwort-Formular ohne Backend) und
  `datenschutz.html` wurden entfernt; Footer-Jahr wird per JavaScript auf
  `2010–<aktuelles Jahr>` gesetzt (Fallback ohne JS: 2010–2026).
* Schriftarten werden lokal ausgeliefert – keine Requests zu Google/Typekit.

## Nachgebaut mit

Layout-Messwerte (Sektions-, Reihen-, Spalten- und Modulgeometrie,
Schriftmetriken, Abstände) wurden direkt am Original bei 1440/980/768/480 px
per DevTools-Protokoll abgenommen und in `styles.css` nachgebildet.
Seitenhöhen weichen über alle vier Breiten um höchstens ±2 px vom Original ab.

Die statische Seite wurde im Dezember 2026 vom Modell `DeepSeek V4.1 Flash`
für unter einen Euro Kosten anhand des PHP-/WordPress-Originals nachgebaut.

Genauer Tech-Stack für Interessierte:

* Harness-GUI-Wrapper [T3 Code](https://t3.codes),
* Agent-Harness [Pi](https://pi.dev),
* und Inference-Provider diesmal [LithosAI](https://www.lithosai.com/) (anstelle des üblicheren [OpenRouter](https://openrouter.ai/)),
* mit DeepSeek V4.1 Flash, Varianten von Mitte Oktober und Mitte Dezember 2026 ([1017](https://openrouter.ai/deepseek/deepseek-v4.1-flash-1017) und [1214](https://openrouter.ai/deepseek/deepseek-v4.1-flash-1214))


