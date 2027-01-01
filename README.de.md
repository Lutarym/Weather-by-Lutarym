# Weather by Lutarym

[English](README.md) · **Deutsch** · [Français](README.fr.md) · [日本語](README.ja.md)

![Vorschau der Karte mit Beispieldaten](docs/preview.png)

Home Assistant Lovelace Card für Wetterdaten von [Open-Meteo](https://open-meteo.com) in vertikalem Format.

## Features

- Vertikales Layout
- Aktuelle Wetterdaten (Temperatur, Niederschlag, Wind)
- 3-Tage-Vorhersage
- Vollständig UI-konfigurierbar
- Dark/Light Theme
- Deutsch, Englisch, Französisch und Japanisch, je nach Sprache in Home Assistant

## Installation

1. Lade `dist/weather-by-lutarym.js` herunter
2. Speichere in `/config/www/`
3. Settings → Dashboards → Resources
4. URL: `/local/weather-by-lutarym.js` → JavaScript Module

## Konfiguration

```yaml
type: custom:weather-by-lutarym
latitude: 54.0913
longitude: 10.7739
name: Bad Schwartau
```

## Lizenz

GNU General Public License v3.0 (GPL-3.0), siehe [LICENSE](LICENSE).
