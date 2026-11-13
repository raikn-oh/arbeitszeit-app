ARBEITSZEIT – ERSTE VERSION

Inhalt:
- Ein-/Ausstempeln sowie Pause beginnen/fortsetzen
- GPS-Koordinaten beim Stempeln (wenn erlaubt)
- Manuelle Buchungen
- Wochen-/Monatsauswertung gegen 40 Stunden/Woche
- Buchungsverlauf und CSV-/JSON-Export
- Betriebsstandort und Radius speichern; Geofence-Prüfung solange App geöffnet ist

WICHTIG:
Diese Version speichert Daten lokal im Browser auf dem Gerät. Noch keine Cloud-Synchronisierung,
kein Passwortschutz und keine manipulationssichere Zeiterfassung. Bitte regelmäßig Datensicherung exportieren.
Die Geofence-Erinnerung ist auf iOS-PWAs nicht zuverlässig im Hintergrund verfügbar.

LOKAL TESTEN:
1. ZIP entpacken.
2. Im Ordner ein Terminal öffnen und starten:
   python -m http.server 8000
3. Am PC im Browser http://localhost:8000 öffnen.

AUF DEM IPHONE:
Eine PWA benötigt für GPS und Service Worker normalerweise HTTPS.
Lade den Ordner auf einen HTTPS-Webhost (z. B. eigenen Webspace) hoch.
Dann iPhone-Safari öffnen -> Teilen -> Zum Home-Bildschirm.
Standortfreigabe in iOS erlauben.

Nächste Ausbaustufen:
- sichere Anmeldung und Cloud-Synchronisierung
- Dienstplan / unterschiedliche Sollstunden je Wochentag
- Urlaub, Krankheit, Feiertage
- Korrektur- und Änderungsprotokoll
- bessere Geofence-Erinnerung über native iOS-App
