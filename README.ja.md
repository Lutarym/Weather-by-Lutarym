# Weather by Lutarym

[English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **日本語**

![サンプルデータを使ったカードのプレビュー](docs/preview.png)

[Open-Meteo](https://open-meteo.com) の気象データを縦長の形式で表示する、Home Assistant 用の Lovelace カードです。

## 機能

- 縦長のレイアウト
- 現在の天気（気温、降水量、風）
- 3日間の予報
- すべて UI から設定可能
- ダーク/ライトテーマ
- ドイツ語、英語、フランス語、日本語に対応（Home Assistant の言語設定に従います）

## インストール

1. `dist/weather-by-lutarym.js` をダウンロードします
2. `/config/www/` に保存します
3. 設定 → ダッシュボード → リソース
4. URL: `/local/weather-by-lutarym.js` → JavaScript モジュール

## 設定

```yaml
type: custom:weather-by-lutarym
latitude: 54.0913
longitude: 10.7739
name: Bad Schwartau
```

## ライセンス

GNU General Public License v3.0 (GPL-3.0)。[LICENSE](LICENSE) を参照してください。
