ARBEITSZEIT – VERSION 3

Funktionen:
- Ein-/Ausstempeln sowie Pause beginnen/fortsetzen
- GPS-Koordinaten beim Stempeln (wenn erlaubt)
- Manuelle Buchungen
- Abwesenheiten: Erholungsurlaub, Krankheit, Sonderurlaub, unbezahlter Urlaub,
  Feiertag und sonstige bezahlte Abwesenheit
- Bezahlte Abwesenheiten werden an Werktagen mit der täglichen Sollzeit angerechnet;
  unbezahlte Abwesenheit wird nicht gutgeschrieben
- Urlaubskonto mit einstellbarem Jahresanspruch
- Monatsauswertung mit Jahres- und Monatsauswahl, Tagesliste und Balkengrafik
- Jahresübersicht nach Monaten
- Buchungsverlauf und mehrteiliger Excel-/JSON-Export inklusive Auswertungen und Abwesenheiten
- Betriebsstandort und Radius speichern; Geofence-Prüfung solange App geöffnet ist

WICHTIGE HINWEISE:
- Bestehende Stempelbuchungen und Einstellungen aus Version 1 bleiben erhalten.
- Abwesenheiten werden separat lokal auf diesem Gerät gespeichert.
- Die Sollzeit wird derzeit gleichmäßig auf Montag bis Freitag verteilt (z. B. 8 Std./Tag
  bei 40 Wochenstunden). Individuelle Wochenpläne und Feiertagskalender sind noch nicht
  hinterlegt. Feiertage bitte bei Bedarf manuell als Abwesenheit eintragen.
- Abwesenheiten werden derzeit als ganztägige Zeiträume erfasst; halbe Tage sind noch
  nicht unterstützt.
- Die App speichert Daten lokal im Browser auf dem Gerät. Es gibt keine Cloud-Synchronisierung,
  keinen Passwortschutz und keine manipulationssichere Zeiterfassung. Bitte regelmäßig
  eine JSON-Datensicherung exportieren.
- Die Geofence-Erinnerung ist auf iOS-PWAs nicht zuverlässig im Hintergrund verfügbar.

AUF DEM IPHONE:
Wenn die aktualisierte Version nach dem Hochladen nicht erscheint, Safari vollständig
schließen und die App erneut öffnen. Die App verwendet einen aktualisierten Cache-Namen.

DATENSCHUTZ:
Die GitHub-Pages-Dateien sind öffentlich erreichbar. Arbeitszeit- und Abwesenheitsdaten
werden nicht zu GitHub hochgeladen, sondern nur lokal im Browser gespeichert.


Version 3: Das Urlaubskonto kann einen manuell bestätigten aktuellen Resturlaub mit Stichtag speichern. Der Excel-Export erstellt eine formatierte Excel-Arbeitsmappe im .xlsx-Format mit Monatsübersicht, Jahresübersicht, Tagesdetails, Abwesenheiten, Stempelzeiten und Urlaubskonto.


VERSION 3 – NEU:
- Aktuell verbleibender Resturlaub kann manuell mit Stichtag hinterlegt werden. Beim ersten Start nach dem Update werden vorläufig 11 Tage (Stand heute) eingetragen, entsprechend deiner Schätzung. Bitte unter Einstellungen prüfen und bei Bedarf anpassen.
- Der Excel-Export erstellt eine echte formatierte Excel-Arbeitsmappe (.xlsx) mit sechs Tabellenblättern: Monatsübersicht, Jahresübersicht, Tagesdetails, Abwesenheiten, Stempelzeiten und Urlaubskonto. Die Stunden, Abwesenheiten und Salden werden vor dem Export berechnet.

UPDATE:
Bitte alle sechs Dateien aus dem ZIP direkt in das Hauptverzeichnis des GitHub-Repositorys hochladen und gleichnamige Dateien ersetzen. Danach den Commit speichern. Arbeitszeitdaten bleiben im lokalen Speicher des iPhones; sie werden durch das Ersetzen der Web-App-Dateien nicht gelöscht. Vor größeren Änderungen trotzdem regelmäßig über Datensicherung eine JSON-Datei exportieren.

Version 3.1: Halbe Abwesenheitstage über Dauer je Arbeitstag erfassen. Bei mehreren Tagen gilt die Auswahl je Arbeitstag.
