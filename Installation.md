# Installation

## Voraussetzungen

- WordPress 6.5 oder neuer
- PHP 8.1 oder neuer

## Plugin installieren

1. Lade das [aktuelle Release](https://github.com/MichaelGahnDESIGN/MGD-Notification-WordPress/releases/latest) herunter.
2. Öffne im WordPress-Backend **Plugins → Installieren → Plugin hochladen**.
3. Wähle `mgd-notification-center-0.1.0.zip` und bestätige die Installation.
4. Aktiviere **MGD Notification Center**.

Bei der Aktivierung legt WordPress die Tabellen für Meldungen und Empfänger an. Bestehende Inhalte und WooCommerce-Bestellungen werden nicht verändert.

## Erste Konfiguration

Unter **Notification Center → Einstellungen** wählst du eine schwebende Ecke, Menü, Footer oder keine automatische Ausgabe. Für Page Builder und freie Theme-Positionen nutze den Shortcode:

```text
[mgd_notification_center]
```

## Abnahme in der Testumgebung

1. Öffentliche Meldung anlegen und ausgeloggt prüfen.
2. Persönliche Meldung für eine Test-Benutzer-ID anlegen und mit diesem Konto anmelden.
3. Glocke öffnen, Meldung lesen und Seite neu laden.
4. Bei WooCommerce eine Testbestellung mit Konto-Zuordnung im Status ändern.

Vor der produktiven Installation Dateien und Datenbank sichern.
