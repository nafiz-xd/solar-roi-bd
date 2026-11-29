# Solar ROI Calculator — Bangladesh

How much rooftop solar costs, how much it saves, and how long it takes to pay for itself — all on one page.

**Live demo:** https://nafiz-xd.github.io/solar-roi-bd/ — no build step, `index.html` alone is the whole app.

## What's in it

- **Inputs:** roof area (sq ft) or panel capacity (kW), cost per kW, monthly electricity bill, average tariff, battery size, emergency load — all sliders + number inputs, results update live
- **Results:** monthly savings, yearly savings, payback time (years + months), 25-year total savings and net profit, yearly CO₂ reduction (tonnes + tree equivalent), load-shedding backup hours
- **Chart:** 25-year cumulative savings vs cost — payback point marked
- **Slab table:** residential tariff slabs, FAQ, and a list of all assumptions
- **Dark mode:** a separate palette, defaults to your system preference

## Calculation assumptions (all approximate)

| Assumption | Value |
|---|---|
| Peak sun hours (Dhaka) | 4.5 hours/day |
| System efficiency | 78% |
| Installed cost | ৳80,000–৳100,000 / kW |
| Roof needed | ~100 sq ft / kW |
| CO₂ factor | 0.67 kg / kWh |
| Tariff increase | 4% per year |
| Panel degradation | 0.5% per year |
| Panel lifetime | 25 years |
| Battery usable portion | 80% |

Money earned by selling extra electricity through net metering is NOT counted — the calculation is deliberately conservative.

> **Rates and prices can change — check with the supplier before buying.** No number on this page is an official rate.

## Design

- Palette: cream canvas `#FFFBEB`, dark green `#15803D / #14532D`, amber `#D97706` (from the solar/green family in UI UX Pro Max colors.csv, arranged to taste)
- Fonts: Baloo Da 2 (headings) + Hind Siliguri (body) — both support Bangla
- Signature: "A day of Dhaka sun" sun-path dial; one bright moment — the payback chart
- Shareable presets: `?kw=5&bill=6000&tariff=8.5&cost=90000&battery=5&load=400`

## Files

- `index.html` — everything inline (CSS + JS), no dependencies
- `README.md` — this file
