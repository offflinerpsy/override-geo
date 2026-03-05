# Override — GEO Platform for Local Businesses

Override helps local businesses get recommended by AI search engines like ChatGPT, Gemini, and Perplexity.

When someone asks "best dentist near me" to an AI chatbot, we make sure our clients show up in the answer. That's Generative Engine Optimization (GEO) — the next evolution of SEO.

## The Problem

59% of consumers now use AI chatbots to find local businesses. Traditional SEO doesn't work here — Google rankings don't translate to AI recommendations. Most local businesses have zero visibility in AI search results.

## What Override Does

We analyze how AI engines perceive a business, then optimize their digital presence so AI platforms actively recommend them. Our clients see measurable increases in AI-driven leads within weeks.

## This Repository

This is the marketing site for Override. It includes:

- **Landing page** (`index.html`) — interactive demo showing how AI recommends businesses
- **Case studies** (`case-studies/`) — 6 client success stories across dental, restaurant, beauty, legal, real estate, and med spa industries
- **Lead capture** — smart contact form with Telegram webhook for instant lead notifications

### The Demo

The hero section features an interactive morph demo. A visitor enters their business name, and the page simulates how ChatGPT, Gemini, and Perplexity would recommend that business — using authentic platform UIs with real logos, accurate color schemes, and platform-specific response formats (including Perplexity's citation-forward design with source cards).

After seeing the demo, visitors hit "Get This Result" and a smart contact form appears with the business name pre-filled.

## Tech Stack

- Pure HTML/CSS/JS — no frameworks, no build step, zero dependencies
- Telegram Bot API for lead notifications
- Hosted on a VPS with nginx

## Project Structure

```
index.html              Main landing page (all CSS/JS inline)
img/
  chatgpt-logo.png      Official OpenAI logo
  gemini-logo.png       Official Google Gemini logo
  perplexity-logo.png   Official Perplexity logo
  perplexity-logo.svg   Perplexity vector logo
case-studies/
  index.html            Case studies listing page
  bright-smile-dental.html
  ember-oak-kitchen.html
  glow-aesthetic-studio.html
  lumiere-med-spa.html
  pinnacle-realty-group.html
  sterling-law-group.html
  faces/                AI-generated portraits for case studies
docs/
  plans/                Design documents and implementation plans
```

## Deployment

The site is a collection of static files. Deploy by copying to any web server:

```bash
scp -r ./* user@server:/var/www/html/geo/
```

No build step required. Everything runs client-side.

## Products

| Tier | Price | What's included |
|------|-------|-----------------|
| Free AI Scanner | $0 | One-time AI visibility report |
| Starter | $499/mo | Basic GEO optimization, monthly reports |
| Growth | $999/mo | Full optimization across all AI platforms |
| Dominate | $1,999/mo | Priority support, review engine, competitor tracking |

## Target Market

Local businesses in the US — dental clinics, restaurants, beauty salons, law firms, real estate agencies, med spas. These are businesses that rely on local discovery and word-of-mouth, which is rapidly shifting to AI recommendations.

## Contact

Built by Alex Yarosh — [Telegram](https://t.me/Enigma_Vista)
