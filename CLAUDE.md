# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a brand architecture documentation repository for the FOODGRADE ecosystem. It contains no code, build system, or dependencies — only the strategic brand document in `README.md`. The document defines how the four core brand entities relate to each other and how all contributors (developers, AI assistants, marketers) should use them.

## Brand Entity Reference

| Entity | Role |
|---|---|
| **FOODGRADE** | The consumer app/product |
| **FOODGRADE.app** | The product website (conversion-focused, app download destination) |
| **FOODGRADE SYSTEMS** | The parent company and food intelligence system |
| **foodgradesystems.com** | The company, blog, and education website (authority/SEO hub) |

Core summary: **FOODGRADE.app = product destination. foodgradesystems.com = intelligence and company destination.**

## Naming Rules

Always use these exact spellings. These are locked:

- `FOODGRADE` — all caps, no hyphen, no space
- `FOODGRADE.app` — when referring to the domain/product site
- `FOODGRADE SYSTEMS` — all caps, two words
- `foodgradesystems.com` — lowercase, when referring to the domain/company site

Never use: `FOOD+GRADE`, `Food Grade`, `FoodGrade`, `FOOD GRADE`, `Foodgrade Systems`, `Food Grade Systems`.

## Developer Rules (Enforced)

These rules from `README.md` apply to all contributors and AI assistants:

1. Do not rename FOODGRADE to FOOD+GRADE.
2. Do not treat foodgradesystems.com as the app.
3. Do not treat FOODGRADE.app as the blog hub.
4. Do not mix company pages into the product landing page.
5. Do not add medical claims.
6. Do not add fear-based health copy.
7. Do not create multiple competing CTAs.
8. Do not bury the product CTA under research content.
9. Do not make the app sound like a calorie tracker.
10. Do not make FOODGRADE SYSTEMS sound like a wellness influencer brand.

## Legal and Copy Guardrails

FOODGRADE is a **label clarity tool and educational scoring system** — not a medical device, diagnostic system, glucose monitor, or allergy safety certification.

**Approved hedging language:** "may impact", "may contribute to", "likely impact", "estimated", "individual responses vary", "educational", "can help you compare"

**Never use:** "will prevent", "will reverse", "cures", "treats", "diagnoses", "safe for allergies", "guaranteed", "doctor-approved", "blood sugar safe", "clinically proven" (unless legally documented)

Required disclaimer pattern:
> FOODGRADE provides educational food-label clarity and product comparison information. It does not diagnose, treat, prevent, or cure any disease.

## Voice and Tone

**FOODGRADE (product):** Clear, calm, helpful, simple, modern, non-judgmental. Avoid: clinical, alarmist, shaming, conspiratorial, diet-culture framing.

**FOODGRADE SYSTEMS (company):** Credible, evidence-aware, educational, mission-driven. Can go deeper but must stay readable. No jargon invented to sound sophisticated.

## Site Architecture Constraints

- **FOODGRADE.app** is conversion-focused. Its CTA is "Get Early Access" (near-term) → "Download the App". Do not add a blog or research library here.
- **foodgradesystems.com** is the education and authority hub. Blog posts, ingredient explainers, research summaries, and SEO content belong here, not on FOODGRADE.app.
- Cross-linking: FOODGRADE.app links out for deeper education; foodgradesystems.com links to FOODGRADE.app when readers are ready to try the product.

## Updating This Repository

This repository holds strategic documentation. When adding or editing files:

- Maintain the locked brand names and capitalization throughout
- New strategic files (e.g. `PROJECT_VISION.md`, `CONTENT_STRATEGY.md`) should follow the same flat root-level structure
- All AI-generated copy for either site must pass the legal guardrails and developer rules above before being committed
