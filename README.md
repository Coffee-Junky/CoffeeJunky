# Coffee Junky website

A static site: `index.html`, `menu.json`, and an `images/` folder. Upload everything to any static host (GitHub Pages, Netlify, cPanel, etc.).

## Updating menu & prices

### Option A: Google Sheets (staff edit a sheet, the site updates by itself)
1. Create a Google Sheet and import `menu-template.csv` (File › Import › Upload). Keep the header row: `category, item, description, price`.
2. Fill in the `price` column. Plain numbers like `85` show as `₺85`; anything else (`₺85`, `45 / 60`, `Ask us`) shows exactly as typed. Leave it empty to hide the price.
3. File › Share › **Publish to web** › choose the sheet tab › **Comma-separated values (.csv)** › Publish. Copy the link (it ends in `output=csv`).
4. In `index.html`, near the bottom, paste the link:
   `const GOOGLE_SHEET_CSV_URL = "https://docs.google.com/spreadsheets/d/e/.../pub?output=csv";`

Changes in the sheet show up on the site within a few minutes (Google caches published sheets for about 5 minutes).
Adding a new category in the sheet adds a new card. To give it a photo, add an entry to `CATEGORY_PHOTOS` in `index.html`.

### Option B: JSON file
Leave `GOOGLE_SHEET_CSV_URL` empty and edit `menu.json`, then re-upload it:
```json
{ "name": "Espresso", "description": "Double shot, house blend", "price": "85" }
```
A category may also carry `"photo": "images/xyz.jpg"` and `"alt": "…"`.

### Other settings (top of the script in index.html)
- `CURRENCY`: symbol added in front of plain-number prices (default `₺`; set `""` for none).

## Notes
- Opening `index.html` by double-clicking (file://) blocks loading `menu.json` in most browsers, so the page shows its built-in menu without prices. Test it on your host, or locally with `python3 -m http.server` and open http://localhost:8000.
- If the sheet or JSON can't be loaded, the page falls back to the built-in menu (no prices) instead of showing an empty section.
- Photos are from Pexels (free for commercial use, no credit required). Replace the files in `images/` with your own shop photos, keeping the same file names.
- Fill in the [PLACEHOLDERS] in `index.html`: roast date, year, story, address, hours, phone, email and social links.
