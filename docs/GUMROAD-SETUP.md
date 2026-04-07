# Gumroad Store Setup Guide

**This is the ONLY step that requires your direct involvement. Everything else is already built.**

---

## 1. Create Your Gumroad Account (5 min)

1. Go to https://gumroad.com
2. Sign up with your email
3. Connect your bank account (for payouts — they deposit weekly)
4. Username: Pick something like `royai` or `aistore` or whatever you want

## 2. Create Products

For each template, create a Gumroad product:

### Product: Restaurant AI Assistant
- **Name:** Restaurant AI Assistant — 24/7 Customer Messaging Bot
- **Price:** $149
- **Description:** (paste from the product listing docs below)
- **Files to upload:** Zip the `templates/restaurant/` folder as `restaurant-ai-assistant.zip`
- **Thumbnail:** Use an emoji 🍽️ or create a simple image
- **URL slug:** `restaurant-ai-assistant`

### Product: Real Estate AI Assistant
- **Name:** Real Estate AI Assistant — Property Inquiries & Showings on Autopilot
- **Price:** $179
- **URL slug:** `realestate-ai-assistant`

### Product: Retail AI Assistant
- **Name:** Retail AI Assistant — Product Info, Bookings & Customer Support
- **Price:** $129
- **URL slug:** `retail-ai-assistant`

### Product: Professional Services AI Assistant
- **Name:** Professional Services AI Assistant — Appointments & Client Intake
- **Price:** $179
- **URL slug:** `professional-services-ai-assistant`

### Product: Contractor / Home Services AI Assistant
- **Name:** Contractor AI Assistant — Service Requests, Emergencies & Estimates
- **Price:** $149
- **URL slug:** `contractor-ai-assistant`

### Product: Complete Bundle
- **Name:** All 5 AI Assistant Templates Bundle (with Resale Rights)
- **Price:** $349 (position as "save $334 vs buying individually")
- **URL slug:** `ai-assistant-bundle`

## 3. Update Landing Page

In `landing/index.html`, replace:
- `YOUR_GUMROAD_RESTAURANT_URL` → your actual Gumroad product URL
- `YOUR_GUMROAD_REALESTATE_URL` → etc...
- Same for all 6 products

## 4. Publish

Upload the landing page to any hosting:
- **GitHub Pages:** Free, push to a repo, enable Pages
- **Netlify:** Free, drag-and-drop the `landing/` folder
- **Vercel:** Free, connect repo
- **Or just use Gumroad's built-in landing page** (skip the custom HTML entirely)

## 5. Drive Traffic

- Post about it on Twitter/X, LinkedIn, Reddit (r/smallbusiness, r/entrepreneur)
- Share case studies (your own agent running = proof it works)
- SEO: write blog posts about "AI receptionist for restaurants" etc.
- Partnerships: offer the bundle free to 3 business owners in exchange for testimonials

---

## Revenue Projections

| Product | Price | Sales/Month to hit $2,000 |
|---|---|---|
| Individual templates | $129-$179 | ~12-16 sales |
| Bundle only | $349 | ~6 sales |
| Mix (realistic) | avg $175 | ~12 sales |

Each sale = $140-$320 in your pocket after Gumroad's 10% fee. The templates cost $0 to deliver. There's no inventory, no ongoing cost to you, and no fulfillment work.

**Gumroad fee:** 10% of each sale
**API cost per customer:** $0 (they buy their own API key)
**Your cost per sale:** $0
**Your profit per sale:** 90% of the sale price
