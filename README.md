# BloodTracking-Legal

Öffentliche Rechts- und Support-Seite zur iOS-App **BloodLab**.

## Zweck

Der App-Store-Review-Prozess verlangt, dass Datenschutz­erklärung,
Nutzungs­bedingungen und Support-Kontakt unter einer **öffentlich
erreichbaren URL** stehen. Weil das eigentliche Source-Repository
der App privat ist, gibt es dieses separate, rein statische Pages-Repo.

## Hosting

- GitHub Pages, Branch `main`, Root
- Theme: [`jekyll-theme-cayman`](https://github.com/pages-themes/cayman)
- Live-URL: https://sors22.github.io/BloodTracking-Legal/

## Enthaltene Dokumente

| Datei            | Pfad          | Inhalt                           |
|------------------|---------------|----------------------------------|
| `index.md`       | `/`           | Landing + Übersicht              |
| `privacy.md`     | `/privacy/`   | Datenschutz­erklärung (DSGVO)    |
| `terms.md`       | `/terms/`     | Nutzungs­bedingungen             |
| `disclaimer.md`  | `/disclaimer/`| Haftungs­ausschluss, MDR-Abgrenzung |
| `support.md`     | `/support/`   | Support, FAQ, Bug-Report         |

Die Inhalte sind 1:1-Kopien der Markdown-Dateien aus dem privaten
Haupt­repository `BloodTracking`. Bei Änderungen im Haupt­repo müssen
sie hier nachgezogen werden. Die Kopien tragen Jekyll-Frontmatter
(`layout`, `title`, `permalink`), damit sie korrekt als eigene Seiten
gerendert werden.

## Kein Code, keine App

Dieses Repo enthält **keinen** Quell­code der App, keine API-Keys,
keine Zertifikate. Nur statische Markdown-Dokumente.

## Lizenz / Rechte

Copyright © 2026 Dinesh Vasikaran. Alle Rechte vorbehalten.

Die Markdown-Dokumente selbst sind rechts­verbindliche Erklärungen
(Datenschutz, Terms, Disclaimer) und dürfen nicht verändert für
andere Projekte wieder­verwendet werden.
