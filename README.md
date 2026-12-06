# HDFC Capital Location Intelligence: report generator

This folder holds the website and the six property reports it serves.

- `index.html`: the website
- `design-system.css`: the shared visual system and responsive UI styling
- `DESIGN.md`: design tokens, component guidance, accessibility, and preservation requirements
- `reports/`: one PDF per property report

The site has to be hosted. If you double-click `index.html` on your computer, the browser won't let the page open the report PDFs.

For local review, run `python3 -m http.server 8000` from this folder and open `http://localhost:8000`. The map, address lookup, street imagery, and web fonts also need an internet connection; the registered report PDFs are served locally.

## Put it on GitHub Pages

1. Sign in at github.com and open your repository, or create a new one with **New repository**.
2. Click **Add file → Upload files**.
3. Unzip this folder on your computer. Drag in `index.html` and the whole `reports` folder, keeping the folder name, then click **Commit changes**.
4. Open **Settings → Pages**. Under **Branch**, choose `main` and `/ (root)`, then click **Save**.
5. After a minute or two, the site's address appears at the top of that page. Open it to check.

## How it finds a report

In step 2, the user searches for a property's name (for example "Rivali", "Ashok Towers" or "Najafgarh"), clicks on the map, or enters coordinates.

- The existing geographic matching engine is checked first. An in-range report of the selected property type is used.
- For other valid coordinates, demonstration mode selects a deterministic report of the same property type. The output is labeled as an illustrative sample; its contents are not verified for the selected location.
- The user's address, coordinates, and mapped boundary remain the selected property information. The source PDF itself is unchanged.
- The fallback mapping and `enabled` switch are in `PF.config.demoFallback` in `index.html`. Set `enabled: false` to return to matching-only behavior for production.

| Property type | Demonstration source report |
|---|---|
| Land Holding | Najafgarh (`najafgarh`) |
| Plot / Villa | Kalpataru (`kalpataru`) |
| Under Construction Apartment | Rivali Park (`rivali-park`) |
| Ready Apartment | Ashok Towers (`ashok-towers`) |

| Report | Matches within |
|---|---|
| Kalpataru Aria, Plot D11 (Varne, Karjat) | 600 m |
| Najafgarh, Sector 3 (Delhi) | 1.5 km |
| Nallurahalli (Whitefield, Bengaluru) | 700 m |
| Peninsula Ashok Towers, D/1807 (Parel) | 400 m |
| Rivali Park Stargaze, 1002 (Borivali East) | 400 m |
| Runwal Gardens, 3208 (Dombivli) | 400 m |

The assembled PDF keeps the cover, the contents page, the chosen sections and the data sources appendix. Page numbers are rewritten to match.

## Updating a report

If you change one of the Word reports, the PDF and the page numbers stored in `index.html` both need updating. Send the new Word file to Claude and ask for the site to be refreshed.
# landint
