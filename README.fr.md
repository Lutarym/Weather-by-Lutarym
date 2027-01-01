# Weather by Lutarym

[English](README.md) · [Deutsch](README.de.md) · **Français** · [日本語](README.ja.md)

![Aperçu de la carte avec des données d’exemple](docs/preview.png)

Carte Lovelace pour Home Assistant avec les données météo d’[Open-Meteo](https://open-meteo.com), au format vertical.

## Fonctions

- Disposition verticale
- Données météo actuelles (température, précipitations, vent)
- Prévisions sur 3 jours
- Entièrement configurable dans l’interface
- Thème clair/sombre
- Allemand, anglais, français et japonais, selon la langue réglée dans Home Assistant

## Installation

1. Télécharger `dist/weather-by-lutarym.js`
2. L’enregistrer dans `/config/www/`
3. Paramètres → Tableaux de bord → Ressources
4. URL : `/local/weather-by-lutarym.js` → Module JavaScript

## Configuration

```yaml
type: custom:weather-by-lutarym
latitude: 54.0913
longitude: 10.7739
name: Bad Schwartau
```

## Licence

GNU General Public License v3.0 (GPL-3.0), voir [LICENSE](LICENSE).
