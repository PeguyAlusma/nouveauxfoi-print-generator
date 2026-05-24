# Nouveauxfoi Print File Generator

A Puppeteer-based design renderer for **Nouveauxfoi** — a faith streetwear brand. Takes brand designs written in HTML/CSS, renders them via headless Chrome, and outputs print-ready transparent PNGs at 4500×5400px — exactly what Printify requires for print-on-demand garments.

No design software needed. Every piece is code.

---

## The Brand

**Nouveauxfoi** (French: "New Faith") is a premium faith streetwear brand built on three collections:

| Collection | Theme |
|-----------|-------|
| **I AM** | Identity and declaration |
| **FAVORED** | Blessing and purpose |
| **STILL** | Peace and perseverance |

**Garment palette:** Midnight Black `#0A0A0A` · Vintage White `#F5EFE0` · Sand `#C4A882` · Gold `#C9A84C`  
**Print colors:** Cream/off-white on dark · Black on light · Gold accent for 777 series  
**Fonts:** Cormorant Garamond Bold · Space Grotesk Bold · Bebas Neue

---

## How It Works

Each design is written as an HTML/CSS file using the brand's locked design system. Puppeteer renders it in a headless browser at exact Printify dimensions and exports a transparent PNG.

```
HTML/CSS Design File
        ↓
Puppeteer (headless Chrome)
        ↓
4500×5400px transparent PNG
        ↓
Upload to Printify → Map to Shopify product
```

---

## Usage

```bash
# Generate a single design
node generate.js --design="god-favored" --garment="black-tee"

# Batch generate all designs
node generate.js --all

# Preview in browser (no export)
node preview.js --design="i-am"
```

---

## Output Specs

| Property | Value |
|----------|-------|
| Width | 4500px |
| Height | 5400px |
| Format | PNG (transparent background) |
| Resolution | 300 DPI equivalent |
| Color mode | RGB |

These specs match Printify's requirements for front print placement on standard tees.

---

## Design Queue

| Design | Status |
|--------|--------|
| God Favored | Ready to generate |
| I AM | Ready to generate |
| Be Still. | Ready to generate |
| 777 | Needs redesign |
| God's Will | Needs redesign |

---

## Tech Stack

- **Renderer:** Puppeteer (headless Chrome)
- **Runtime:** Node.js
- **Fonts:** Google Fonts CDN (Cormorant Garamond, Space Grotesk, Bebas Neue)
- **POD Platform:** Printify
- **Store:** Shopify

---

## Brand Rules (Non-Negotiable)

- Max 2 colors per design
- No bright colors, no multi-color prints
- Nouveauxfoi wordmark on every piece
- Cormorant Garamond for scripture/quotes only
- Space Grotesk for brand name only

---

Built by [Peguy Alusma](https://github.com/PeguyAlusma) · [Nouveauxfoi](https://nouveauxfoi.com)
