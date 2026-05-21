# 🎬 Reelax — Checkout & Billing UI

A pixel-perfect, fully responsive React JS implementation of the Reelax billing/checkout Figma design.

## 🚀 Live Demo
> Deploy to Vercel: `vercel --prod` or Netlify drag-and-drop the `/dist` folder.

## 🖼️ Features
- **Navbar** — Search bar, Upgrade button, Create Campaign CTA, user avatar
- **Billing Form** — Full validation, Indian state/city dropdowns, GST/PAN optional fields
- **Order Summary** — Live price calculation, wallet balance toggle, coupon radio selector, manual coupon input, GST breakdown
- **Responsive** — Mobile-first, stacks vertically on small screens, side-by-side on desktop

## 🛠️ Tech Stack
| Tool | Purpose |
|------|---------|
| **Vite** | Fast dev server & production builds |
| **React JS** | Component-based UI architecture |
| **Tailwind CSS v3** | Utility-first styling, custom design tokens |
| **Lucide React** | Icon set matching Figma vectors |
| **Inter (Google Fonts)** | Typography matching Figma design |

## 📁 Project Structure
```
src/
├── components/
│   ├── layout/
│   │   └── Navbar.jsx          # Top navigation bar
│   ├── BillingForm.jsx         # Left panel — billing details form
│   └── OrderSummary.jsx        # Right panel — pricing & coupons
├── pages/
│   └── CheckoutPage.jsx        # Page combining both panels
├── App.jsx                     # Root component
├── main.jsx                    # React entry point
└── index.css                   # Tailwind directives + global styles
```

## ⚙️ Run Locally

```bash
git clone <your-repo-url>
cd reelax-app
npm install
npm run dev       # → http://localhost:5173
npm run build     # Production build
```

## 🎨 Design Tokens
| Token | Value | Usage |
|-------|-------|-------|
| `primary` | `#2563EB` | Buttons, links, focus rings |
| `accent` | `#F59E0B` | Upgrade badge |
| `border` | `#E5E7EB` | All borders |
| `surface` | `#F9FAFB` | Input backgrounds, hover |
| `muted` | `#6B7280` | Placeholder, secondary text |

## ✅ Assignment Checklist
- [x] Pixel-perfect Figma → React translation
- [x] Component-based architecture (atomic, DRY, reusable)
- [x] Fully responsive (mobile 320px → desktop 1440px)
- [x] Interactive state — form validation, coupon toggle, wallet apply
- [x] Clean, structured code with consistent naming
- [x] Custom Tailwind design tokens from Figma
- [x] Accessible form inputs with labels and error states
