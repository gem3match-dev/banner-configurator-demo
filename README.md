# Banner Configurator — live pricing demo

A working custom-banner ordering page. Size, material and finishing drive a real-time
price; every rate, surcharge and limit is editable from the admin panel without touching
code.

**Open `index.html`** (or use the GitHub Pages link) and type a size — the total updates on
each keystroke.

## What it demonstrates against the brief

| Requirement | Where it is |
|---|---|
| Any width/height inside defined limits | Size card, validated on input |
| Material list | Admin → Materials & price per m² |
| Finishing: hemmed edges / pole pockets | Admin → Finishing surcharges |
| Price = rate/m² × area + surcharges | Pricing engine, `quote()` |
| Every variable editable without code | Admin panel, saved and re-used |
| Instant front-end price update | No reload, recalculated on `input` |
| Validation outside allowed ranges | Inline error, add-to-cart disabled |
| Artwork upload type/size checks | Artwork card, accepts PDF/AI/EPS/PNG/JPG/TIFF |
| Responsive mobile + desktop | Single column below 860px |

## Verified arithmetic

- 2000×800 mm on 510gsm (£11.20/m²) + hemmed = **£23.92** (1.600 m² × 11.20 = 17.92, + 6.00)
- Same size with pole pockets and eyelets = **£37.27** (+9.50, +11 eyelets × 0.35)
- 1000×500 mm = **£11.60** (0.500 m² × 11.20 = 5.60, + 6.00)
- Width 100 mm → blocked, total shows — and add-to-cart is disabled
- Change the 510gsm rate to £20 in admin, return to the order page → every quote follows

## Mapping to your PHP / MySQL stack

This demo keeps state in `localStorage` so it runs from a single file. In production the same
three tables replace it, and nothing else about the arithmetic changes:

```sql
CREATE TABLE materials (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(120) NOT NULL,
  rate_per_m2 DECIMAL(10,2) NOT NULL,
  note VARCHAR(160) NULL,
  active TINYINT(1) NOT NULL DEFAULT 1
);

CREATE TABLE finishing (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(120) NOT NULL,
  surcharge DECIMAL(10,2) NOT NULL,
  basis ENUM('per item','per eyelet') NOT NULL DEFAULT 'per item',
  active TINYINT(1) NOT NULL DEFAULT 1
);

CREATE TABLE settings (
  k VARCHAR(64) PRIMARY KEY,
  v VARCHAR(255) NOT NULL
);
```

- `GET /api/config` → materials + finishing + limits, called once on page load
- `POST /api/quote` → `{w,h,material_id,finishing_ids}` → server recomputes and returns the
  same numbers, so the price shown is the price charged (never trust the browser for money)
- Admin save → one `UPDATE` per changed row; no deploy

The engine is pure arithmetic with no dependencies, so porting `quote()` to PHP is a
line-by-line translation.

## Files

- `index.html` — the whole app (order page + admin panel), no build step, no dependencies
