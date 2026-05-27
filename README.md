
# HTML Viewer

App macOS nativa per visualizzare file HTML come anteprima, costruita con Swift e WKWebView.

---

## Funzionalità

- **Pulsante "Apri file HTML"** nella schermata iniziale per aprire subito un file
- **Drag & Drop** — trascina un `.html` o `.htm` direttamente nella finestra
- **Apri con** — tasto destro su qualsiasi file HTML nel Finder → *Apri con → HTML Viewer*
- **⌘O** — dialogo di apertura file nativo
- **Navigazione** — bottoni ◀ ▶ e ↺ (visibili solo dopo aver aperto un file)
- **Rendering completo** tramite WKWebView (CSS, JavaScript, immagini locali)
- **Dark Mode** — toolbar adattiva con `NSVisualEffectView`

---

## Requisiti

| | |
|---|---|
| Sistema operativo | macOS 12 Monterey o superiore |
| Architettura | Apple Silicon (arm64) |
| Per compilare | Swift 5.9+ / Xcode Command Line Tools |

---

## Installazione

1. Apri `HTML Viewer.dmg`
2. Trascina **HTML Viewer.app** nella cartella **Applications**

---

## Tecnologie

- **Swift** — linguaggio nativo macOS, compilato con `swiftc`
- **AppKit** — finestre, toolbar, drag & drop, dialogo apertura file
- **WebKit / WKWebView** — rendering HTML/CSS/JS
- **CoreGraphics / NSBezierPath** — generazione icona vettoriale

---

## Licenza

Progetto personale — uso libero.
