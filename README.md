# Weather by Lutarym

**English** · [Deutsch](README.de.md) · [Français](README.fr.md) · [日本語](README.ja.md)

![Preview of the card with sample data](docs/preview.png)

Home Assistant Lovelace card for weather data from [Open-Meteo](https://open-meteo.com) in a vertical format.

## Features

- Vertical layout
- Current weather data (temperature, precipitation, wind)
- 3-day forecast
- Fully configurable in the UI
- Dark/light theme
- German, English, French and Japanese, following the language set in Home Assistant

## Installation

1. Download `dist/weather-by-lutarym.js`
2. Save it in `/config/www/`
3. Settings → Dashboards → Resources
4. URL: `/local/weather-by-lutarym.js` → JavaScript module

## Configuration

```yaml
type: custom:weather-by-lutarym
latitude: 54.0913
longitude: 10.7739
name: Bad Schwartau
```

## License

GNU General Public License v3.0 (GPL-3.0), see [LICENSE](LICENSE).
