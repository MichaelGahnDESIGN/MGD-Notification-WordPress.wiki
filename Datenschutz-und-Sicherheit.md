# Datenschutz und Sicherheit

## Datenminimierung

Gespeichert werden Titel, Text, Linkziel, Status, Zeitpunkte, bei persönlichen Meldungen die WordPress-Benutzer-ID sowie Lese- und Ausblendzeitpunkt. E-Mail-Adressen werden nicht in der Empfänger-Tabelle gespeichert.

## Sichtbarkeitsregeln

Die öffentliche REST-Schnittstelle liefert nur veröffentlichte öffentliche Meldungen. Persönliche Meldungen werden erst nach WordPress-Anmeldung abgefragt und serverseitig gegen die aktuelle Benutzer-ID geprüft. Fremde Meldungs-IDs geben keinen Zugriff auf Inhalte.

## Browser-Speicher und Löschung

Der Browser speichert nur IDs bereits gelesener öffentlicher Meldungen. Persönliche Meldungen und Empfängerinformationen werden dort nicht abgelegt.

Bei einer Deinstallation löscht das Plugin seine Daten nicht automatisch. So gehen Meldungen nicht versehentlich verloren. Vor einer bewussten Löschung eine Sicherung erstellen und Aufbewahrungspflichten prüfen.

Sicherheitslücken bitte über die [Security-Richtlinie](https://github.com/MichaelGahnDESIGN/MGD-Notification-WordPress/security/policy) melden. Keine Zugangsdaten oder personenbezogenen Daten in Issues veröffentlichen.
