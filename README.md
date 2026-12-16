# Gruppen-Zufall

Teilt Schülerinnen und Schüler per Zufall in Gruppen ein: mehrere Klassen, Gruppengröße oder Gruppenanzahl, Fehlende, Ausschluss-Sets, die in der Auslosung nicht zu sehen sind, Gruppen leeren und vor der Klasse sichtbar neu mischen, Vollbild für den Beamer.

Alle Daten bleiben im Browser des jeweiligen Geräts (localStorage). Es gibt keinen Server und keine Anmeldung.

## Auf GitHub Pages veröffentlichen

1. Auf github.com ein neues Repository anlegen, z. B. `gruppen-zufall` (öffentlich).
2. **Add file → Upload files** und alle Dateien aus diesem Ordner hochladen (nicht den Ordner selbst), dann **Commit changes**.
3. **Settings → Pages**: unter *Source* „Deploy from a branch“, Branch `main`, Ordner `/ (root)`, **Save**.
4. Nach etwa einer Minute ist die App unter `https://<dein-name>.github.io/gruppen-zufall/` erreichbar.

## Als App installieren

- **iPad/iPhone (Safari):** Teilen → „Zum Home-Bildschirm“.
- **Chrome/Edge am Rechner:** Installieren-Symbol in der Adressleiste.

Nach dem ersten Öffnen funktioniert die App auch offline.

## Daten übertragen

Die App auf GitHub hat einen eigenen Speicher, getrennt vom Claude-Artefakt und von anderen Geräten. Zum Übertragen im Bereich **Daten** „Sicherung kopieren“ bzw. „herunterladen“ und auf dem Zielgerät unter **Daten** einspielen. Sicherungen des Sitzplan-Generators lassen sich dort ebenfalls einspielen (Namen und Ausschlüsse).

## Update einspielen

Neue `index.html` hochladen und in `sw.js` die Versionsnummer in `CACHE` erhöhen (z. B. `gruppen-v2`), sonst zeigen installierte Apps eventuell noch die alte Version.
