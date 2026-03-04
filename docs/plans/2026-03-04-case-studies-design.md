# Case Studies — Design Doc
> Date: 2026-03-04
> Project: Override GEO Agency (aggressorbulkit.online/geo/)

## Goal
Create a `/geo/case-studies/` section identical to AthenaHQ's case studies page. 6 fictional case studies for local business industries, each with its own detail page.

## Reference
- Source: https://athenahq.ai/case-studies
- Individual: https://athenahq.ai/case-studies/10x-citation-rate-rootly-geo-case-study

## Architecture
- **Listing page**: `case-studies/index.html` — 6 cards in 3×2 grid
- **Detail pages**: `case-studies/{slug}.html` — one HTML file per case study (6 total)
- **Assets**: `case-studies/faces/` — 6 AI-generated portrait images
- **Design**: Copy AthenaHQ layout/style exactly, Override branding, our color palette (purple #4F39F6)

## 6 Case Studies

| # | Industry | Company | Person | Title | Slug |
|---|----------|---------|--------|-------|------|
| 1 | Dental | Bright Smile Dental | Sarah Mitchell | Marketing Director | bright-smile-dental |
| 2 | Restaurant | Ember & Oak Kitchen | Marcus Rodriguez | Owner | ember-oak-kitchen |
| 3 | Beauty Salon | Glow Aesthetic Studio | Jessica Park | Founder & CEO | glow-aesthetic-studio |
| 4 | Legal | Sterling Law Group | David Chen | Managing Partner | sterling-law-group |
| 5 | Real Estate | Pinnacle Realty Group | Rachel Thompson | VP of Marketing | pinnacle-realty-group |
| 6 | Med Spa | Lumière Med Spa | Amanda Foster | Practice Manager | lumiere-med-spa |

## Card Structure (listing page)
Each card contains:
- Circular avatar photo (AI-generated)
- Company name (text-based logo)
- Person name + title
- Headline metric (bold, large)
- Description paragraph with bold inline stats
- 2 metric boxes at bottom
- "Read the full story" link

## Individual Page Sections (per AthenaHQ template)
1. **Hero**: Override × Company logos (purple rounded squares)
2. **Title**: "How [Company] Became [Achievement]"
3. **3 Stat Cards** (purple background): Key metrics
4. **Customer Story**: Avatar + company info + description
5. **The Shift**: Industry change narrative
6. **The Challenge**: 4 pain point cards
7. **Implementation**: 5 numbered strategy steps
8. **Implementation Snapshot**: Summary bullets
9. **Measurable Results**: 3 big animated metrics
10. **How Success Was Measured**: 3 cards (Share of Voice, Citations, Recommendation Rate)
11. **Value Was Measured Across**: Defense/Offense/Efficiency
12. **Organizational Impact**: Purple gradient section with 3 impact bullets
13. **Key Takeaways**: 5 numbered action items
14. **Quick Shoutout**: Company product description (3 columns on purple bg)
15. **Related Cases**: 3 other case study cards

## Face Generation
- Use thispersondoesnotexist.com or Generated.photos
- 6 professional headshots, diverse demographics
- Save as WebP, ~200px circular crop

## Content Approach
- All text rewritten for local business GEO context (not SaaS)
- Metrics are realistic but impressive (review-driven, AI recommendation focused)
- Pain points adapted: "patients can't find us on ChatGPT" instead of "no visibility in AI"
- Implementation steps adapted: Review optimization, Google Business Profile, Schema markup, etc.

## Navigation
- Add "Case Studies" link to main Override nav
- Each case study links to 3 related cases at bottom
- Breadcrumb: Case Studies > [Company Name]

## Deployment
- SCP to root@89.23.96.192:/var/www/antifreelance/client/geo/case-studies/
