# Hello World PWA – Proof of Concept

Eigenständige statische App. Kein Build, keine Bibliotheken, kein Backend.

## Lokal am Computer

Im Ordner `hello-pwa`:

```sh
python3 -m http.server 8000
```

http://localhost:8000 öffnen.

## Auf dem iPhone

1. Die Dateien aus diesem Ordner auf einem statischen HTTPS-Host veröffentlichen, möglichst auf einer eigenen Origin/Subdomain. Alternativ einen eigenen Unterordner verwenden; der Service Worker und Cache sind auf den Ordner beschränkt und der localStorage-Schlüssel ist pfadspezifisch. Eine eigene Origin garantiert eine stärkere Trennung von anderen Apps.
2. Die HTTPS-Adresse auf dem iPhone in Safari öffnen.
3. Teilen → Zum Home-Bildschirm → falls angeboten „Als Web-App öffnen“ aktivieren → Hinzufügen.
4. Die App über das neue Icon starten. Warten, bis „Offline-Cache: bereit“ angezeigt wird.
5. Name, Notiz, Schalter und Zähler ändern. App vollständig schließen und wieder über das Icon öffnen. Die Werte sollten erhalten bleiben.
6. Flugmodus einschalten (auch WLAN ausschalten), App schließen und neu starten. Die App sollte offline laden und Änderungen speichern.
7. „Lokale Daten zurücksetzen“ entfernt nur den eigenen localStorage-Eintrag.

Für einen schnellen Test ohne eigene Infrastruktur kann ein statischer HTTPS-Host wie Netlify Drop (https://app.netlify.com/drop) verwendet werden. Den entpackten Ordner mit index.html direkt darin hochladen. Anmeldung kann erforderlich sein.

Wichtig: `http://192.168.x.x:8000` vom iPhone ist kein sicherer Kontext. Für den Service Worker ist vertrauenswürdiges HTTPS nötig (localhost-Ausnahme gilt nur auf dem jeweiligen Gerät). Nicht nur index.html separat öffnen.

## Persistenz

localStorage speichert das Zustandsobjekt synchron bei jeder Änderung. Keine Übertragung an ein Backend. Safari-Tab und installierte Web-App können getrennte Speicher haben; daher Eingaben erst nach Start über das Homescreen-Icon testen. Lokale Daten sind kein Backup: Löschen von Website-/App-Daten, Deinstallation oder Speicherbereinigung kann sie entfernen.

## Dateien

- index.html: Oberfläche, CSS, Zustand, Persistenz
- manifest.webmanifest: Name, Startadresse, Standalone-Modus, Icons
- sw.js: Offline-App-Shell
- icon-*.png: Homescreen-Icons

Bei Änderungen an der App-Shell die Cache-Version in sw.js erhöhen.
