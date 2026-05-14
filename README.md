# R12 FDP Gas Station Finder
**LTFRB Regional Franchising and Regulatory Office XII**

Live tool for locating ₱10/Liter Fuel Discount Program (FDP) participating gas stations across Region XII.

## 🔗 Live URL
> Set after Vercel deployment: `https://r12-fdp-finder.vercel.app`

## 📋 Features
- **132 gas stations** — 25 participating (active FDP) + 107 on initial list
- **Interactive Leaflet map** with color-coded markers by participation status and oil company brand
- **15 LTFRB route codes** from the RFRO XII franchise registry (actual case numbers)
- **3-column layout** — Filters | Map | Station List (side-by-side on desktop)
- **Province & Municipality breakdown table** with participation % bar
- **Oil company pill filters** — Petron, Shell, SeaOil, Jetti, Flying V, Independent
- **Radius slider** — 5 to 200 km from Koronadal City reference point
- **Mobile responsive** — 3-tab switcher (Filters / Map / Stations)
- **Fully standalone** — single HTML file, no backend required

## 🗂 Station Data
| Category | Count |
|----------|-------|
| Participating (LBP-verified, FDP active) | 25 |
| Non-participating (initial list only) | 107 |
| **Total** | **132** |

**Provinces covered:** South Cotabato, North Cotabato, Sultan Kudarat, Sarangani

## 🚀 Deployment

### GitHub → Vercel (recommended)
1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) → Import Project → Select this repo
3. Click **Deploy** — no configuration needed, `vercel.json` handles everything

### Local use
Just open `index.html` in any browser. Map tiles require internet; all data and filters work offline.

## 🔄 Updating Station Data
All station data is embedded in `index.html` inside the `const S = [...]` array.

Each station record format:
```js
{
  n: "Station Name",
  a: "Full address",
  m: "MUNICIPALITY",
  p: "PROVINCE",
  o: "OIL COMPANY NAME",
  x: "Y",          // Y = participating, N = not yet
  lat: 6.5022,
  lng: 124.8419
}
```

To add a new participating station, copy an existing `x:"Y"` record, update the fields, and change `x` to `"Y"`.

## 📍 Reference Point
All distance calculations use **Koronadal City center** (lat: 6.5022, lng: 124.8419) as the reference point.

## 🏛 Issued by
LTFRB RFRO XII · Koronadal City, South Cotabato
Data source: DOE Initial List of FDP-Covered Fuel Stations · May 2026

---
*Part of the TransTech PH civic tech suite for LTFRB Region XII*
