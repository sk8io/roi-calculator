# SK8 Integration ROI Calculator

Calculate the cost savings of using SK8's autonomous data infrastructure versus building integrations in-house.

**Live at:** [roi-calculator.sk8.ai](https://roi-calculator.sk8.ai)

## Features

- **Development Cost Analysis** - Calculate costs based on team size, salaries, and integration complexity
- **Maintenance Cost Projection** - Estimate ongoing support and maintenance burden  
- **Infrastructure Gap Assessment** - Evaluate platform capabilities you'd need to build
- **SK8 Scenario Modeling** - Compare costs with configurable SK8 pricing and efficiency gains
- **Visual Results** - Charts, tables, and key metrics for ROI, payback period, and 3-year savings
- **Email Results** - Send detailed ROI report to your inbox

## Quick Start

Simply open `public/index.html` in a browser - it's a fully self-contained single-file application.

Or run a local server:
```bash
npm start
```
Then visit http://localhost:3000

## Deployment

This is a static site. Deploy the `public/` folder to any hosting service:

### Vercel
```bash
vercel --prod
```

### Netlify
```bash
netlify deploy --prod --dir=public
```

### Manual
Point your web server to serve the `public/` directory.

## Webflow Embed

```html
<iframe 
  src="https://roi-calculator.sk8.ai" 
  style="width: 100%; height: 900px; border: none;"
  title="SK8 ROI Calculator">
</iframe>
```

## Email Configuration

To enable email sending, edit `public/index.html`:

1. Sign up for [Formspree](https://formspree.io)
2. Create a form and copy your Form ID
3. Find the `EmailModal` component's `handleSubmit` function
4. Uncomment the Formspree fetch code and add your Form ID

## Brand Colors

- Lime: `#EEFF8F`
- Mid Grey: `#A5A5A5`  
- Light Grey: `#F4F4F4`

## Tech Stack

- React 18 (CDN)
- Babel Standalone (JSX transformation)
- No build step required

---

Built by [SK8](https://sk8.ai) — Autonomous data infrastructure for SaaS
