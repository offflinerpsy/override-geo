# Override GEO Agency — Marketing Research & Site Blueprint
> Date: 2026-03-05
> Purpose: Research-backed strategy for site restructure
> Status: READY FOR REVIEW

---

## EXECUTIVE SUMMARY

Current site problems identified by Alex:
1. **Repetitive messaging** — every block says "AI replaces Google" 10+ times
2. **No clear funnel** — blocks don't lead to a decision, they circle the same idea
3. **Boring visual design** — flat, static, no interactivity below Block 2
4. **Single long scroll** — needs navigation/tabs, possibly multiple pages
5. **Pricing is weak** — only 2 tiers on site ($499/$999), no anchoring or decoy
6. **Chatbot services** not integrated anywhere
7. **Block 2 needs more animation** despite structural improvement

This document provides research-backed answers to each problem.

---

## 1. SITE ARCHITECTURE: Single-Page vs Multi-Page

### Research Findings

**Single-page** sites convert better for focused campaigns (3.8% median SaaS, top performers hit 8-12%). But they fatigue visitors when content repeats.

**Multi-page** sites build SEO authority and let different buyer segments self-select.

**The winning 2026 pattern: HYBRID**
- **Main landing page** = single-scroll funnel (Hero → Proof → Value → Close)
- **Service pages** = separate dedicated pages (GEO, Chatbots, Review Engine)
- **Industry pages** = niche-specific pages (Dental, Restaurant, Beauty, Legal)
- **Pricing page** = standalone with full comparison

### RECOMMENDED STRUCTURE

```
HOME (/)
├── Hero (Block 1) — killer hook ✅ KEEP
├── Proof (Block 2) — waffle data ✅ KEEP + enhance
├── Value (Block 3) — what they GET (NEW)
├── Social Proof (Block 4) — case studies/testimonials (NEW)
├── Pricing Preview (Block 5) — 3 tiers + CTA (NEW)
├── FAQ (Block 6) — 5 questions, objection handling (NEW)
└── Final CTA (Block 7)

SERVICES
├── /geo — GEO Optimization (detailed)
├── /chatbots — AI Chatbot Solutions
├── /reviews — Review Engine
└── /scanner — Free AI Scanner

INDUSTRIES
├── /dental — For Dentists
├── /restaurants — For Restaurants
├── /beauty — For Beauty & Wellness
└── /legal — For Law Firms

OTHER
├── /pricing — Full pricing comparison
├── /about — Team/credibility
└── /blog — Content marketing (later)
```

### NAVIGATION

Top nav with 4 items max:
```
[Logo]  Services ▼  Industries ▼  Pricing  [Free Scanner →]
```

"Services" dropdown: GEO Optimization | AI Chatbots | Review Engine
"Industries" dropdown: Dental | Restaurants | Beauty | Legal

This follows the 2026 best practice: "Enterprise buyers don't browse — they hunt. Don't make them work for info." Clear nav > hamburger menus.

---

## 2. PRICING TIERS: 2 vs 3

### Research Findings

**3 tiers is the universal recommendation.**

- 3 tiers leverage the "compromise effect" — customers avoid extremes and pick the middle
- Decoy effect (Dan Ariely): adding a strategically worse option makes the target tier look 75% more attractive
- One case study: reducing from 7 tiers to 3 → **31% conversion increase**
- Price anchoring: showing $1,999 first makes $999 feel like a deal (25-60% mid-tier lift)
- 2 tiers = binary choice, works for niche/simple products only

**Our current problem:** Site only shows $499 and $999. The GEO-AGENCY-PLAN has 3 paid tiers ($499/$999/$1,999) but $1,999 is hidden.

### RECOMMENDATION: Show 3 tiers on the main page

```
┌─────────────────┬──────────────────────┬──────────────────────┐
│   STARTER        │   GROWTH ★           │   DOMINATE           │
│   $499/mo        │   $999/mo            │   $1,999/mo          │
│                  │   MOST POPULAR       │   BEST VALUE/SEAT    │
│   1 location     │   1 location         │   Up to 5 locations  │
│   5 AI platforms │   5 AI platforms     │   All AI platforms   │
│   4 articles/mo  │   8 articles/mo      │   Unlimited content  │
│   Review Lite    │   Review Pro         │   Review Unlimited   │
│   Monthly report │   Weekly + strategy  │   Dedicated manager  │
│                  │   + competitor track  │   + Wikipedia/PR     │
│   [Get Started]  │   [★ Start Growing]  │   [Talk to Expert]   │
└─────────────────┴──────────────────────┴──────────────────────┘
```

**Psychology applied:**
1. **Anchoring:** $1,999 DOMINATE shown → $999 feels reasonable
2. **Center-stage:** GROWTH highlighted as "MOST POPULAR" → compromise effect
3. **Decoy elements:** DOMINATE has "up to 5 locations" — if you only have 1, GROWTH is clearly better value
4. **Social proof on CTA:** "Join 50+ businesses" (once we have clients)

### COMPARISON: Competitors

| Competitor | Lowest Tier | Mid Tier | Top Tier |
|-----------|------------|---------|---------|
| AthenaHQ | $295/mo (self-serve tool only) | — | Custom |
| Mainstreethost | $299/mo | $399/mo | $999/mo |
| WebFX | $1,500/mo+ | — | — |
| ClickReady | $1,500/mo+ | — | — |
| iPullRank | $3,000/mo+ | — | $10,000+ |
| **Override (us)** | **$499/mo** | **$999/mo** | **$1,999/mo** |

**Our pricing position:** 3-6x cheaper than full-service agencies, but 2x more than Mainstreethost (justified by Review Engine inclusion).

---

## 3. FUNNEL ARCHITECTURE: What Each Block Must Do

### The "One Message Per Block" Rule

Current problem: every block says "AI is replacing Google." This violates the fundamental funnel rule — **each block has ONE job.**

### RECOMMENDED 7-BLOCK FUNNEL

```
BLOCK 1: HOOK (Awareness)
├── Job: "Holy shit, I didn't know this was happening"
├── Message: AI assistants now recommend businesses. Yours isn't one of them.
├── Emotion: CURIOSITY + FEAR
├── CTA: Scroll down / soft "Learn more"
└── Status: ✅ DONE — keep current hero

BLOCK 2: PROOF (Data Confirmation)
├── Job: "OK this is real, the numbers prove it"
├── Message: 58% search shift, competitor visibility data
├── Emotion: URGENCY (window closing)
├── CTA: None (builds tension)
└── Status: ✅ DONE — waffle dots (enhance animations)

BLOCK 3: VALUE (What They Get)
├── Job: "Here's what we actually do to fix this"
├── Message: 3-step process (Audit → Optimize → Dominate)
├── Emotion: RELIEF + HOPE
├── Visual: Interactive process cards or tabs with icons
├── Key: Show TRANSFORMATION, not features
│   ✗ "We add schema markup"
│   ✓ "ChatGPT starts recommending you within 30 days"
└── Status: ❌ NEEDS COMPLETE REBUILD

BLOCK 4: SOCIAL PROOF (Trust)
├── Job: "Other businesses like mine succeeded with this"
├── Message: Case studies, testimonials, specific results
├── Emotion: CONFIDENCE + FOMO
├── Visual: Quote cards with business photos, metrics
├── Key: Industry-specific ("A dental clinic in Austin went from 0/5 to 4/5 AI platforms")
├── Note: We don't have real clients yet → use "projected results" or
│   show the scanner results as demo ("See what we found for [Business X]")
└── Status: ❌ NEEDS COMPLETE REBUILD

BLOCK 5: PRICING (Decision)
├── Job: "This is actually affordable — I can do this"
├── Message: 3 tiers with clear value progression
├── Emotion: RELIEF (affordable) + GREED (middle tier is a steal)
├── Visual: 3 columns, highlighted middle, comparison table
├── Key elements:
│   - Annual discount toggle
│   - "Compare all features" expandable table
│   - "vs competitors" savings callout ($3K-12K vs our $499-1,999)
│   - Risk reversal: "90-day money-back guarantee" or "cancel anytime"
└── Status: ❌ NEEDS COMPLETE REBUILD (currently only 2 tiers)

BLOCK 6: FAQ / OBJECTION HANDLING (Doubt Removal)
├── Job: "I had concerns, but they just answered them"
├── 5 questions that kill objections:
│   1. "How long until I see results?" (→ 30-60 days for first mentions)
│   2. "What if AI changes its algorithms?" (→ we monitor 24/7 and adapt)
│   3. "I already do SEO. Why do I need GEO?" (→ SEO = Google only, GEO = all AI)
│   4. "Can I cancel anytime?" (→ 90-day minimum, then monthly)
│   5. "What makes you different from SEO agencies?" (→ Review Engine)
├── Emotion: SECURITY
├── Also helps GEO: AI platforms cite FAQ content from websites
└── Status: ❌ NEEDS COMPLETE REBUILD

BLOCK 7: FINAL CTA (Close)
├── Job: "I'm in — take my info"
├── Message: "Get Your Free AI Visibility Report" (scanner as entry point)
├── Emotion: CERTAINTY + URGENCY
├── Visual: Simple form (business name, website, email) or single button
├── Key: Free scanner = low friction entry
└── Status: ❌ NEEDS COMPLETE REBUILD
```

---

## 4. BLOCK 3 DEEP DIVE: How to Show VALUE (Not Features)

### The Problem

Current "How It Works" section lists technical steps that mean nothing to a dentist:
"Schema markup... llms.txt... robots.txt optimization..."

### The Solution: Transformation Framework

Instead of features, show **before/after transformation:**

```
YOUR BUSINESS TODAY          →    YOUR BUSINESS IN 90 DAYS
─────────────────────                ─────────────────────
0 AI recommendations               4/5 AI platforms mention you
Competitors get the calls           YOU get the calls
$0 from AI-referred customers       $X,000/mo new revenue
No review strategy                  Review Engine building trust
"Best dentist near me" →            "Best dentist near me" →
  → "Not you"                         → "Dr. [Your Name]"
```

### Visual Treatment Options

**Option A: Interactive Tabs (3 steps)**
Horizontal tabs: AUDIT → OPTIMIZE → DOMINATE
Each tab reveals a card with:
- Icon + title
- 2-line description of OUTCOME (not process)
- Mini visual (e.g., score going from 12 to 87)

**Option B: Before/After Split Screen**
Left side = red/dark (current state), right side = green/bright (after Override)
Animated transition on scroll

**Option C: Process Timeline**
Vertical timeline with milestones:
Week 1-2: Audit & Discovery
Week 3-4: Technical optimization
Month 2: Content & Review Engine
Month 3: First AI mentions appear

**Recommendation: Option A (Tabs)** — most interactive, works on mobile, doesn't require scroll space.

---

## 5. BLOCK 4 DEEP DIVE: Social Proof When You Have No Clients

### The Problem

We have zero clients. Traditional testimonials aren't available.

### Creative Solutions

1. **Live Scanner Demo** — "We ran our scanner on 100 local businesses. Here's what we found:"
   - "78% have zero AI visibility"
   - "Only 3% have llms.txt deployed"
   - "The average AI Visibility Score is 14/100"
   → This IS social proof — it proves our expertise and the market gap

2. **"We Did It for Ourselves"** — Show Override's own GEO strategy results:
   - "Our agency appears in ChatGPT for 'GEO optimization agency' — because we practice what we preach"

3. **Expert Authority** — Instead of client testimonials, use:
   - Industry stats with sources (Gartner, McKinsey, etc.)
   - "As seen in" badges (if we publish articles anywhere)
   - Team credentials (if applicable)

4. **Projected Results** — "Based on our analysis of 500+ local businesses:"
   - "Businesses with GEO optimization see 4.4x higher purchase intent"
   - "AI-referred customers convert at 3x the rate of paid ads"

5. **Trust Badges** — Even without clients:
   - "Optimized for 7+ AI platforms"
   - "100+ businesses scanned"
   - "GEO-certified methodology"

---

## 6. VISUAL DESIGN: What "Beautiful Flat" Means in 2026

### Alex's Requirements
- Beautiful flat design (NOT 3D)
- Interactive elements
- More animation
- Not boring/static

### 2026 Design Trends That Match

1. **Micro-animations on scroll** — elements fade in, slide, scale on reveal
   - CTA button hover effects (pulse, color shift)
   - Feature cards that slide in staggered from sides
   - Numbers that count up on scroll entry
   - Progress bars that fill on scroll

2. **Bold typography as hero element** — oversized headlines replace hero images
   - Large serif or display fonts (like our Clash Display)
   - Kinetic type (text that animates word-by-word)
   - Generous whitespace around type

3. **Color accents on neutral base** — not monotone
   - Light base + strategic color pops
   - Highlight color for CTAs, badges, key numbers
   - Gradient accents (subtle, not 2015-style)

4. **Interactive product previews** — not static screenshots
   - Hover states that reveal information
   - Click/toggle interactions (tabs, accordions)
   - Animated data visualizations (our waffle dots are great)

5. **Card-based layouts** — modular, scannable
   - Rounded corners, subtle shadows
   - Hover lift effects
   - Color-coded by category

### AVOID
- Heavy 3D renders (Alex explicitly said no)
- Neon/dark cyberpunk aesthetic (we tried it, moving to light)
- Stock photography of smiling business people
- Generic SaaS illustration style (undraw/humaaans)
- Over-animated (every element moving = chaos)

### DESIGN SYSTEM

```
Colors:
- Background: #FFFFFF (white) or #FAFAFA (off-white)
- Text: #1A1A2E (near-black)
- Accent: #4F39F6 (purple-blue, current)
- Success: #10B981 (green — "they're recommended")
- Danger: #EF4444 (red — "you're invisible")
- Surface: #F5F5F5 (card backgrounds)

Typography:
- Headlines: Clash Display (bold, editorial)
- Body: Satoshi (clean, modern)

Spacing:
- Generous whitespace (60-100px between blocks)
- Cards: 24px padding, 16px border-radius
- Max content width: 1200px

Animation:
- GSAP ScrollTrigger for on-scroll reveals
- Duration: 0.6-0.8s for block reveals
- Easing: power2.out (smooth, not bouncy)
- Stagger: 0.1-0.15s between sibling elements
```

---

## 7. CHATBOT INTEGRATION

### How to Add Chatbots Without Diluting GEO Message

**Option 1: Separate Service Page (RECOMMENDED)**
- GEO = main focus of homepage
- Chatbots = separate page (/chatbots) accessible from nav
- On homepage: small mention in "Services" section
- Cross-sell: "Add an AI Chatbot to your GEO package for $299/mo"

**Option 2: Integrated Service Cards on Homepage**
In Block 3 (Value), show 3 service cards side by side:
```
[GEO Optimization]  [Review Engine]  [AI Chatbot]
    Primary              Primary         Add-on
```

**Option 3: Live Demo on Site**
- Put our own chatbot on the Override website
- It answers questions about GEO
- Acts as both demo AND lead capture
- "This chatbot is powered by the same AI we'll deploy for YOUR business"

**Recommendation: Option 1 + Option 3**
Separate page for service details, live chatbot on the site as demo.

---

## 8. COMPETITOR SITE ANALYSIS

### AthenaHQ (athenahq.ai) — Our Primary Inspiration

**Site structure:**
- Homepage → Pricing → Blog → Resources → Comparisons
- Clean, professional design
- Platform icon row (ChatGPT, Gemini, Claude, etc.) — WE ALREADY HAVE THIS
- Self-serve pricing: $295/mo (tool only, no service)
- Enterprise: Custom

**What they do well:**
- Clear "8 major LLMs" positioning
- Credit-based pricing is transparent
- Competitor comparison pages (vs Profound, vs Peec.ai)

**What they DON'T do (our opportunities):**
- No Review Engine (our killer differentiator)
- No industry-specific pages (dental, restaurant)
- No free scanner/audit tool on homepage
- No service component (just software)
- Enterprise-focused, NOT local business friendly

### Our Differentiation

```
ATHENAHQ: "Here's a tool to monitor AI visibility" (DIY)
OVERRIDE: "We'll make AI recommend YOUR business" (done-for-you)

ATHENAHQ: Software platform ($295-$595/mo)
OVERRIDE: Full service agency ($499-$1,999/mo)

ATHENAHQ: Generic (all businesses)
OVERRIDE: Specialized (local businesses: dental, restaurant, beauty, legal)

ATHENAHQ: No Review Engine
OVERRIDE: Review Engine = killer feature (reviews → AI recommendations)

ATHENAHQ: Self-serve dashboard
OVERRIDE: White-glove service + strategy calls
```

---

## 9. ACTION PLAN — What to Build Next

### Priority 1: Homepage Restructure (Blocks 3-7)
Keep Blocks 1-2. Rebuild everything below.

**Block 3 (Value):** 3 interactive tab cards showing transformation
**Block 4 (Proof):** Scanner demo results + authority stats
**Block 5 (Pricing):** 3 tiers with anchoring/decoy psychology
**Block 6 (FAQ):** 5 objection-killing questions
**Block 7 (CTA):** Free scanner form

### Priority 2: Navigation & Multi-Page
Add top navigation. Create skeleton pages for:
- /pricing (full comparison)
- /dental, /restaurants, /beauty, /legal (industry pages — already have landing pages?)

### Priority 3: Block 2 Enhancement
More scroll-triggered animations:
- Waffle dots: staggered diagonal wave (already good)
- Platform card: bars should animate from 0% to target width
- Counter numbers: count up animation
- Add subtle particle or dot pattern background
- More micro-interactions on hover

### Priority 4: Visual Design Overhaul
Apply new design system to all blocks:
- Generous whitespace
- Card-based layouts with hover states
- Color-coded success/danger indicators
- GSAP scroll animations for EVERY block, not just Block 2

### Priority 5: Chatbot Integration
- Live chatbot widget on Override site
- Separate /chatbots page

---

## 10. SOURCES

### Site Structure & Conversion
- [B2B SaaS Landing Page Best Practices — Flow Agency](https://www.flow-agency.com/blog/b2b-saas-landing-page-best-practices/)
- [SaaS Landing Page Trends 2026 — SaaSFrame](https://www.saasframe.io/blog/10-saas-landing-page-trends-for-2026-with-real-examples)
- [High-Converting Landing Pages — SaaS Hero](https://www.saashero.net/uncategorized/high-converting-landing-page-examples/)
- [SaaS Website Design 2026 — Stan.vision](https://www.stan.vision/journal/saas-website-design)
- [One-Page vs Multi-Page 2026 — ZozoThemes](https://zozothemes.com/one-page-vs-multi-page-websites/)
- [Conversion Framework — Webstacks](https://www.webstacks.com/blog/website-conversions-for-saas-businesses)

### Pricing Psychology
- [SaaS Pricing Tiers: 3 vs 4 — Glen Coyne](https://www.glencoyne.com/guides/saas-pricing-tiers-psychology)
- [Advanced SaaS Pricing Psychology 2026](https://ghl-services-playbooks-automation-crm-marketing.ghost.io/advanced-saas-pricing-psychology-beyond-basic-tiered-models/)
- [Decoy Pricing — Monetizely](https://www.getmonetizely.com/articles/the-art-of-decoy-pricing-how-strategic-tier-design-drives-revenue)
- [SaaS Pricing Trap — SaaStock](https://www.saastock.com/blog/the-saas-pricing-trap-when-too-many-tiers-kill-conversions/)
- [Pricing Page Psychology — Orbix](https://www.orbix.studio/blogs/saas-pricing-page-psychology-convert)

### Funnel & Objection Handling
- [SaaS Landing Page Examples — Unbounce](https://unbounce.com/conversion-rate-optimization/the-state-of-saas-landing-pages/)
- [51 High-Converting Pages — KlientBoost](https://www.klientboost.com/landing-pages/saas-landing-page/)
- [SaaS Landing Page Best Practices — Grafit](https://www.grafit.agency/blog/saas-landing-page-best-practices)
- [Best Practices — Flowjam](https://www.flowjam.com/blog/23-best-saas-landing-page-examples-that-actually-convert)

### GEO Industry & Competitors
- [GEO Agencies 2025 — eSEOspace](https://eseospace.com/blog/16-leading-geo-agencies-in-2025/)
- [AI SEO Agencies 2026 — Grow and Convert](https://www.growandconvert.com/seo/best-ai-seo-agencies/)
- [GEO Cost Breakdown — First Page Sage](https://firstpagesage.com/seo-blog/generative-engine-optimization-geo-cost-breakdown/)
- [GEO Service Pricing — Digital Agency Network](https://digitalagencynetwork.com/geo-pricing/)
- [AthenaHQ Pricing](https://www.athenahq.ai/pricing)
- [AthenaHQ Alternatives — AirOps](https://www.airops.com/blog/athenahq-alternatives)

### Visual Design
- [Emerging Web Design Trends 2026 — EnviznLabs](https://enviznlabs.com/blogs/7-emerging-web-design-trends-for-saas-in-2026-ai-layouts-glow-effects-and-beyond)
- [Best SaaS Websites 2026 — Pixeto](https://www.pixeto.co/blog/15-best-designed-saas-websites)
- [Landing Page Design Trends — Moburst](https://www.moburst.com/blog/landing-page-design-trends-2026/)
- [Best SaaS Websites — Bookmarkify](https://www.bookmarkify.io/blog/best-saas-websites-of-2025-end-of-year-showcase)

### Multi-Service & AI Agency
- [AI Agency Business Model — AI Acquisition](https://www.aiacquisition.com/blog/ai-agency-business-model)
- [Best AI Agency Website Templates — Medium](https://medium.com/@alphadesignglobal/20-best-ai-agency-website-templates-for-startups-fb1892c82944)
- [Website Agencies for AI Companies — BlenDB2B](https://www.blendb2b.com/blog/the-best-website-agencies-for-ai-companies)
