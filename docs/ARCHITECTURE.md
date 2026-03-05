# Architecture

Override's marketing site is intentionally simple — static HTML with inline CSS and JavaScript. No frameworks, no build tools, no dependencies to maintain.

## Why Static

The site is a marketing landing page. It needs to load fast, work on every device, and be easy to deploy. A framework would add complexity without adding value. The entire site is a single HTML file plus case study pages.

## Page Structure

### Landing Page (`index.html`)

One file contains everything: markup, styles, and behavior.

**Sections (top to bottom):**
1. Announcement bar — urgency hook
2. Navigation — links to all sections and case studies
3. Hero — headline + interactive morph demo
4. Data section — statistics about AI search adoption
5. How It Works — three-step process
6. Industries — dental, restaurant, beauty, legal
7. Plans — pricing tiers
8. Case studies — client results
9. FAQ — accordion
10. Footer CTA — secondary lead capture form

### Morph Demo (the hero interaction)

This is the main conversion tool. It has three states:

**State 1: Search pill**
Visitor enters a business name and clicks "Scan Now".

**State 2: AI tab panels**
The container morphs from a pill to a rectangle. Three tabs appear one by one (ChatGPT → Gemini → Perplexity), each with a typewriter animation showing how that AI platform would recommend the business.

Each panel replicates the real platform's UI:
- ChatGPT: dark background (#212121), black dot avatar, light text
- Gemini: white background, sparkle icon avatar, Google-blue highlights
- Perplexity: warm paper white (#FBFAF4), source cards on top with favicons, inline citation badges

After all three finish typing, a "Get This Result" CTA appears.

**State 3: Contact form**
Clicking the CTA morphs the tabs away and reveals a smart contact form. Email is required (for sending the free analysis). Company name is pre-filled from the search input. Name and phone are optional with friendly hints.

### Lead Flow

1. Visitor fills out the form
2. JavaScript sends a POST to the Telegram Bot API
3. Bot delivers the lead data to a Telegram group
4. If the API returns an error, the form shows an error state with a retry option
5. On success, a confirmation message appears

### Case Studies (`case-studies/`)

Six standalone pages, each telling a client's story with before/after metrics. All follow the same template with responsive layouts.

## Deployment

Files get copied to the server via SCP. The VPS runs nginx serving static files. No CI/CD pipeline — the site changes infrequently enough that manual deploys work fine.

## Assets

Logo files for ChatGPT, Gemini, and Perplexity are stored in `img/` and served locally. We don't depend on external CDNs for these — if a third-party CDN goes down, our demo still works.

Case study portraits are AI-generated and stored in `case-studies/faces/`.
