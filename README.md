# Spotify Music Analysis Dashboard

Fictional 100-record Spotify-style music dataset for classroom practice, featuring South Indian artists across Tamil, Telugu, Kannada, and Malayalam industries. Includes streams, popularity, danceability, energy, and valence metrics. Built for exploring KPI cards and visual analytics in a Tableau dashboard. Not real Spotify data.

## 📂 Project Contents

| File | Description |
|---|---|
| `Spotify_Music_Analysis_Dataset.xlsx` | 100-row fictional dataset with 13 fields per track |
| `Music_Dashboard_Icon.png` | Original dashboard icon (green circle, dark sound waves) |
| `Music_Dashboard_Icon_Green.png` | Icon variant with neon green (`#00FF00`) background |
| `Music_Dashboard_Icon.pdf` | PDF version of the dashboard icon |

> 📊 The Tableau dashboard (KPI cards, charts) is built separately in Tableau Desktop/Public using this Excel file as the data source — the `.twbx` workbook is not included in this repo yet.

## 📊 Dataset Fields

- **Track ID** – unique identifier for each track
- **Track Name** – fictional track title
- **Artist** – South Indian playback artist (e.g. A.R. Rahman, Sid Sriram, Shreya Ghoshal)
- **Genre** – e.g. Kollywood Pop, Melody, Carnatic Fusion, Hip-Hop
- **Release Date / Release Year** – release date and extracted year
- **Streams** – simulated stream count
- **Popularity** – score from 20–99
- **Duration** – track length in seconds
- **Danceability / Energy / Valence** – audio feature scores (0.0–1.0)
- **Explicit** – Yes/No flag

## 📈 Dashboard KPI Cards (built in Tableau using this dataset)

Suggested KPI summary cards for the dashboard:

1. **Total Streams** – `SUM([Streams])`
2. **Number of Tracks** – `COUNTD([Track ID])`
3. **Number of Artists** – `COUNTD([Artist])`
4. **Average Popularity** – `AVG([Popularity])`

## 🎨 Color Palette

| Use | Color | Hex |
|---|---|---|
| Primary (brand) | Spotify Green | `#1DB954` |
| Secondary | Deep Teal | `#1A5276` |
| Accent 1 | Warm Orange | `#F39C12` |
| Accent 2 | Soft Purple | `#8E44AD` |
| Accent 3 | Coral Red | `#E74C3C` |
| Neutral Dark | Charcoal | `#191414` |
| Neutral Light | Off-White | `#F5F5F5` |

## ⚠️ Disclaimer

This project uses **entirely fictional data** generated for educational/classroom purposes. It is not affiliated with, endorsed by, or representative of actual Spotify streaming data. Artist names are used only as sample labels for a practice dataset.

## 🛠️ Tools Used

- **Excel** – dataset formatting and structure
- **Claude (Anthropic AI)** – generated the fictional dataset
- **Tableau** – dashboard design and KPI visualization

## 📄 License

This project is shared for educational purposes only.
