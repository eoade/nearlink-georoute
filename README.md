# NearLink: Postcode Service Finder

An interactive, browser-based **Geospatial AI** web app that uses Nigeria's 11-character Digital Alphanumeric Postcode format (`postcode.gov.ng`) to match local demand with nearby service providers, delivery hubs, produce suppliers, and artisans.

## Key Features
- **Multi-City Corridors:** Switch between **Lagos**, **Abuja**, **Ibadan**, and **Port Harcourt** hubs and sample providers.
- **Interactive Origin Selection:** Choose a postcode hub from the dropdown or click anywhere on the map to set a custom origin pin.
- **Filtering & Radius Controls:** Filter by **Service Category** (*Produce Delivery*, *Logistics Hub*, *Artisan & Repairs*) and adjust the **Search Radius** (2–30 km).
- **Weighted Match Scoring:** Computes Haversine distances in real time and ranks matches (0–100) based on proximity (50%), service rating (25%), and available capacity / inverse demand load (25%).
- **Visual Routing & Load Indicators:** Draws the search radius, connects the origin to the top 3 matches, and color-codes markers by demand load.
- **Bring Your Own Data (CSV):** Upload a custom `.csv` in the browser with no backend required, download a sample CSV, or reset to built-in data.

## How It Works
1. **Distance Calculation:** Uses the Haversine formula to compute great-circle distance (in km) between the origin and each provider.
2. **Scoring Engine:** Combines normalized proximity within the active radius, rating (0–5), and current load (0–1) into a single match score.
3. **Map Rendering:** Built with **Leaflet 1.9.4** and OpenStreetMap tiles inside a single `index.html` file with zero build steps.

## CSV Format
To test your own dataset via **Upload CSV**, format your file with these headers:

```csv
name,cat,code,lat,lon,rating,load
Central Depot A,Logistics Hub,LA-IKJ-90A1B,6.608,3.358,4.8,0.32
GreenFarm Stand,Produce Delivery,LA-YAB-91C2D,6.521,3.369,4.9,0.28
```

- `load` should be a decimal between `0` (available) and `1` (peak load).

## Deploying on GitHub Pages
1. Upload `index.html` and `README.md` to the root of your repository's `main` branch.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save.

## Data Disclaimer
Built-in hubs, postcodes, coordinates, and demand loads are **synthetic sample data** created for demonstration purposes.
