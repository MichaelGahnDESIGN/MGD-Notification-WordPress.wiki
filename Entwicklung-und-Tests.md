# Entwicklung und Tests

## Lokale Prüfungen

```bash
find mgd-notification-center -name '*.php' -exec php -l {} \;
node --check mgd-notification-center/assets/frontend.js
python3 scripts/check-docs.py
python3 scripts/build-package.py
```

Die letzte Zeile erzeugt ein installierbares ZIP unter `dist/`.

## Testfälle

- Öffentliche Meldung ausgeloggt sichtbar
- Persönliche Meldung nur beim richtigen Testkonto sichtbar
- Persönliche Meldung eines anderen Kontos nicht sichtbar
- Lese-Markierung bleibt nach dem Neuladen erhalten
- Archivierte Meldung verschwindet aus der Ausgabe
- WooCommerce-Statusänderung nur bei Konto-Zuordnung
- Shortcode und automatische Platzierung erzeugen keine doppelte Glocke
