# Case Studies Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a `/geo/case-studies/` section with 6 fictional case study pages for Override GEO Agency, copying AthenaHQ's design/layout exactly.

**Architecture:** Static HTML/CSS — one listing page (`case-studies/index.html`) + 6 individual case study pages (one `.html` file each). Shared CSS via `<style>` inline. All files self-contained, deployed via SCP.

**Tech Stack:** HTML5, CSS3, vanilla JS (for animations). No build tools. AI-generated faces via thispersondoesnotexist.com.

**Source reference:** https://athenahq.ai/case-studies (listing) and https://athenahq.ai/case-studies/10x-citation-rate-rootly-geo-case-study (individual)

**Server:** `root@89.23.96.192:/var/www/antifreelance/client/geo/case-studies/`

---

## Task 1: Generate Face Images

**Files:**
- Create: `case-studies/faces/sarah-mitchell.webp`
- Create: `case-studies/faces/marcus-rodriguez.webp`
- Create: `case-studies/faces/jessica-park.webp`
- Create: `case-studies/faces/david-chen.webp`
- Create: `case-studies/faces/rachel-thompson.webp`
- Create: `case-studies/faces/amanda-foster.webp`

**Step 1:** Navigate to thispersondoesnotexist.com 6 times, save faces
**Step 2:** Convert to WebP, resize to 200x200px circular crop
**Step 3:** Save to `case-studies/faces/` directory

**Personas:**
1. Sarah Mitchell — woman, ~35, professional, dental marketing director
2. Marcus Rodriguez — man, ~40, latino, restaurant owner
3. Jessica Park — woman, ~30, asian, beauty salon founder
4. David Chen — man, ~45, asian, lawyer/managing partner
5. Rachel Thompson — woman, ~38, professional, real estate VP
6. Amanda Foster — woman, ~32, professional, med spa manager

---

## Task 2: Build Case Studies Listing Page (`case-studies/index.html`)

**Files:**
- Create: `case-studies/index.html`

**Step 1:** Create directory structure on local machine

```bash
mkdir -p /Users/alexyarosh/Documents/geo-site/case-studies/faces
```

**Step 2:** Build the listing page with these sections:

### HTML Structure:
```
<!DOCTYPE html>
<html lang="en">
<head> (meta, title "Case Studies | Override", fonts, styles)
<body class="is-sub">
  <nav> (Override nav — same as main page)
  <main>
    <section class="sub-page-hero">
      <h1>Case Studies</h1>
      <p>Discover how Override is helping local businesses dominate AI search recommendations</p>
    </section>
    <section class="case-studies-grid">
      <div class="case-study-items">
        <!-- 6x case-study-item cards -->
      </div>
    </section>
  </main>
  <footer> (same as main page)
</body>
```

### Card HTML Structure (repeat 6x):
```html
<a class="case-study-item" href="bright-smile-dental.html">
  <div class="case-study-testimony-profile">
    <div class="cstp-visual">
      <img src="faces/sarah-mitchell.webp" alt="Sarah Mitchell" width="48" height="48">
    </div>
    <div class="cstp-infos">
      <div class="case-study-item-logo">Bright Smile Dental</div>
      <p class="cstp-infos-author">Sarah Mitchell, Marketing Director</p>
    </div>
  </div>
  <div class="csi-main">
    <h3 class="case-study-item-headline">12x More AI Recommendations in 45 Days</h3>
    <p class="case-study-item-blurb">Bright Smile Dental went from invisible to <strong>12x citation growth</strong> and <strong>+340% patient inquiries</strong> from AI platforms. Override made them the #1 recommended dentist in Austin.</p>
  </div>
  <div class="case-study-item-metrics">
    <div class="case-study-item-metric">
      <h4 class="csim-metric">12x</h4>
      <p class="cism-label">AI citation rate growth in 45 days</p>
    </div>
    <div class="case-study-item-metric">
      <h4 class="csim-metric">+340%</h4>
      <p class="cism-label">Patient inquiries from AI search</p>
    </div>
  </div>
  <div class="case-study-item-cta">Read the full story</div>
</a>
```

### CSS — Key Classes (mirror AthenaHQ):
- `.sub-page-hero` — centered text, large h1
- `.case-study-items` — CSS grid, 3 columns, gap 24px
- `.case-study-item` — white card, rounded corners, padding, hover shadow
- `.case-study-testimony-profile` — flex, avatar + name
- `.cstp-visual img` — 48px circle
- `.case-study-item-headline` — large bold serif
- `.case-study-item-blurb` — gray body text, bold metrics inline
- `.case-study-item-metrics` — flex row, 2 metric boxes
- `.csim-metric` — large bold number
- `.case-study-item-cta` — purple bordered pill button

**Step 3:** Commit listing page

```bash
git add case-studies/index.html
git commit -m "feat: add case studies listing page with 6 cards"
```

---

## Task 3: Build Case Study Template — Bright Smile Dental (first page)

**Files:**
- Create: `case-studies/bright-smile-dental.html`

This is the TEMPLATE page. Build it fully for Dental, then clone for other 5.

### Full Section Structure (16 sections matching AthenaHQ):

**Section 0: Hero** (`.case-study-details-page`)
```html
<section class="case-study-details-page">
  <div class="case-study-hero-logos">
    <div class="cs-logo-box"><span class="cs-logo-icon">◆</span><span>Override</span></div>
    <span class="cs-logo-x">×</span>
    <div class="cs-logo-box"><span class="cs-logo-icon">🦷</span><span>Bright Smile Dental</span></div>
  </div>
  <p class="cs-subtitle">How Bright Smile Dental Became</p>
  <h1>The #1 AI-Recommended Dental Practice in Austin, Texas</h1>
  <div class="cs-hero-metrics">
    <div class="cs-hero-metric purple-bg"><h2>12<sub>x</sub></h2><p>AI Citation Rate Growth</p></div>
    <div class="cs-hero-metric purple-bg"><h2>+340<sub>%</sub></h2><p>Patient Inquiries from AI</p></div>
    <div class="cs-hero-metric purple-bg"><h2>45<sub>days</sub></h2><p>Time to #1 Recommendation</p></div>
  </div>
</section>
```

**Section 1: Customer Story**
- Avatar + company name + role
- Company description (dental practice, 3 locations, Austin TX)
- "Strong Reputation" badge — trusted by 2,500+ patients
- "Google 4.9★" badge

**Section 2: The Shift**
- "Patient Discovery Shifted" — patients now ask ChatGPT "best dentist near me"
- `from search→click to ask→decide`
- 3 bullets: could rank on Google but absent in AI, competitors appeared, no measurement

**Section 3: The Challenge**
- 4 cards: No AI Visibility, No Control Over AI Answers, Invisible in "Best Dentist" Prompts, Competitors Recommended by Default

**Section 4: Implementation** (5 numbered steps)
- Title: "Implementation: Review-First, Local GEO Strategy"
- #1 AI Visibility Audit — scanned ChatGPT, Perplexity, Gemini for dental prompts
- #2 Review Engine Activation — generated 47 patient reviews with GEO keywords
- #3 Schema & Structured Data — LocalBusiness, FAQ, AggregateRating markup
- #4 Weekly GEO Optimization — Review → Identify Gaps → Fix → Measure
- #5 Prompt Coverage Expansion — expanded from "best dentist Austin" to 30+ variations

**Section 5: Implementation Snapshot**
- Small marketing team, no technical expertise needed
- Action Center prioritized fixes automatically
- Weekly review cadence

**Section 6: Measurable Results**
- 3 big purple metrics: 12x citation growth, 3% → 38% recommendation rate, +340% patient inquiries
- 3 supporting bullets

**Section 7: How Success Was Measured**
- 3 cards: AI Visibility Score, Patient Attribution, Competitor Displacement

**Section 8: Value Was Measured Across**
- Defense: Preventing competitors from being recommended
- Offense: Winning "best dentist" prompts
- Efficiency: Faster iteration, review-driven

**Section 9: Organizational Impact**
- Purple gradient block
- 3 bullets: AI became #1 patient acquisition channel, reviews aligned with AI prompts, small team achieved massive leverage

**Section 10: Key Takeaways** (5 items)
- #1 Start with Reviews, Not Content
- #2 Prioritize Local "Best [Service]" Prompts
- #3 Optimize for Recommendation, Not Traffic
- #4 Treat AI Search as a Patient Funnel
- #5 Measure Weekly, Expand Monthly

**Section 11: Closing Statement**
- "AI search is no longer experimental. It is how patients find, compare, and choose their dentist."

**Section 12: Quick Shoutout** (3 columns, purple bg)
- Company description, product features, why it matters

**Section 13: Product Screenshots** (optional — skip for local businesses, or show Google Business Profile + review screenshots)

**Section 14: Related Cases** (3 other case study cards)

**Section 15: Footer**

**Step 1:** Build full HTML with all sections and inline CSS
**Step 2:** Commit

```bash
git add case-studies/bright-smile-dental.html
git commit -m "feat: add Bright Smile Dental case study page (template)"
```

---

## Task 4: Create Remaining 5 Case Study Pages

Clone `bright-smile-dental.html` and replace content for each industry:

**Files:**
- Create: `case-studies/ember-oak-kitchen.html`
- Create: `case-studies/glow-aesthetic-studio.html`
- Create: `case-studies/sterling-law-group.html`
- Create: `case-studies/pinnacle-realty-group.html`
- Create: `case-studies/lumiere-med-spa.html`

### Content for each (key differentiators):

**Ember & Oak Kitchen (Restaurant)**
- Headline: 8x Increase in AI-Referred Reservations
- Metrics: 8x reservation growth, 2,400% ROI, 60 days to #1
- Challenge: "best restaurant" prompts showed competitors
- Implementation: Review Engine + Menu schema + Local events content
- Quote from Marcus Rodriguez, Owner

**Glow Aesthetic Studio (Beauty)**
- Headline: 340% Growth in AI Visibility in 60 Days
- Metrics: 340% visibility lift, 23x citation rate, $89k equivalent media value
- Challenge: invisible in "best facial near me" prompts
- Implementation: Before/after content, review harvesting, treatment schema

**Sterling Law Group (Legal)**
- Headline: #1 AI Recommendation for Personal Injury in Chicago
- Metrics: #1 position, 28 new cases/month from AI, 1,200% ROI
- Challenge: AI recommended larger firms
- Implementation: Case result schema, expertise content, client review optimization

**Pinnacle Realty Group (Real Estate)**
- Headline: 5x More Leads from AI Search in 90 Days
- Metrics: 5x lead growth, 41% of new leads from AI, $2.1M in closed deals attributed
- Challenge: AI didn't recommend local realtors
- Implementation: Market report content, listing schema, neighborhood expertise content

**Lumière Med Spa (Med Spa)**
- Headline: 15x Review-Driven AI Citation Growth
- Metrics: 15x citations, 92 new reviews in 60 days, 4.9→#1 recommended
- Challenge: patients asking "best botox near me" got competitor recommendations
- Implementation: Treatment schema, review engine with procedure keywords, before/after

**Step 1:** Create each file by modifying template
**Step 2:** Commit all 5

```bash
git add case-studies/*.html
git commit -m "feat: add 5 remaining case study pages"
```

---

## Task 5: Add Navigation Link to Main Override Page

**Files:**
- Modify: `index.html` (main Override landing page)

**Step 1:** Add "Case Studies" link to nav between existing items
**Step 2:** Commit

```bash
git add index.html
git commit -m "feat: add Case Studies link to main nav"
```

---

## Task 6: Deploy to Server

**Step 1:** Create directory on server

```bash
ssh root@89.23.96.192 "mkdir -p /var/www/antifreelance/client/geo/case-studies/faces"
```

**Step 2:** Upload all files

```bash
scp -r case-studies/* root@89.23.96.192:/var/www/antifreelance/client/geo/case-studies/
scp index.html root@89.23.96.192:/var/www/antifreelance/client/geo/index.html
```

**Step 3:** Verify in browser — check listing page + all 6 individual pages
**Step 4:** Final commit

```bash
git add -A && git commit -m "deploy: case studies section complete"
```

---

## Task 7: Visual QA & Polish

**Step 1:** Open listing page in browser, verify:
- All 6 cards render correctly
- Photos load
- Links work to individual pages
- Responsive on mobile

**Step 2:** Open each individual page, verify:
- All 15 sections render
- Purple stats visible
- Related cases link correctly
- Breadcrumb works

**Step 3:** Fix any visual issues found

---

## Data Reference — All 6 Case Studies

### 1. Bright Smile Dental
- **Person:** Sarah Mitchell, Marketing Director
- **Headline:** 12x More AI Recommendations in 45 Days
- **Card blurb:** Override made them the #1 recommended dentist in Austin with 12x citation growth and +340% patient inquiries
- **Card metrics:** 12x (AI citation growth) | +340% (Patient inquiries from AI)
- **Hero metrics:** 12x citation growth | +340% patient inquiries | 45 days to #1
- **Results metrics:** 12x mention rate | 3%→38% recommendation rate | +340% patient inquiries

### 2. Ember & Oak Kitchen
- **Person:** Marcus Rodriguez, Owner
- **Headline:** 8x Increase in AI-Referred Reservations
- **Card blurb:** Ember & Oak saw 8x growth in AI-referred diners and became ChatGPT's #1 recommended restaurant in Dallas
- **Card metrics:** 8x (AI-referred reservations) | 2,400% (ROI in 90 days)
- **Hero metrics:** 8x reservation growth | 2,400% ROI | #1 recommended
- **Results metrics:** 8x reservations | 5%→42% AI share of voice | $156k equivalent media value

### 3. Glow Aesthetic Studio
- **Person:** Jessica Park, Founder & CEO
- **Headline:** 340% Growth in AI Visibility in 60 Days
- **Card blurb:** Glow grew AI visibility from 2.1% to 9.2% in 60 days with 23x citation rate driven by review-first strategy
- **Card metrics:** 23x (Citation rate growth) | $89k (Equivalent media value)
- **Hero metrics:** 340% visibility lift | 23x citation rate | $89k media value
- **Results metrics:** 2.1%→9.2% share of voice | 23x citations | 60 days to results

### 4. Sterling Law Group
- **Person:** David Chen, Managing Partner
- **Headline:** #1 AI Recommendation for Personal Injury in Chicago
- **Card blurb:** Sterling moved from invisible to #1 in AI Search for personal injury, generating 28 new cases/month with 1,200% ROI
- **Card metrics:** #1 (AI Search position) | 1,200% (ROI)
- **Hero metrics:** #1 position | 28 cases/month from AI | 1,200% ROI
- **Results metrics:** 0→#1 position | 28 new cases/month | $340k attributed revenue

### 5. Pinnacle Realty Group
- **Person:** Rachel Thompson, VP of Marketing
- **Headline:** 5x More Leads from AI Search in 90 Days
- **Card blurb:** Pinnacle saw 5x lead growth and $2.1M in closed deals attributed to AI search after implementing Override
- **Card metrics:** 5x (Lead growth) | $2.1M (Attributed deals)
- **Hero metrics:** 5x lead growth | 41% leads from AI | $2.1M in deals
- **Results metrics:** 5x leads | 41% attribution | 90 days to results

### 6. Lumière Med Spa
- **Person:** Amanda Foster, Practice Manager
- **Headline:** 15x Review-Driven AI Citation Growth
- **Card blurb:** Lumière generated 92 new reviews in 60 days, driving 15x AI citation growth and becoming the #1 recommended med spa
- **Card metrics:** 15x (Citation growth) | 92 (New reviews in 60 days)
- **Hero metrics:** 15x citations | 92 reviews generated | #1 recommended
- **Results metrics:** 15x citation growth | 4.9★ maintained | 92 new GEO-optimized reviews
