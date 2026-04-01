# Azerbaijan Website Build — Claude Code Skill

A complete Claude Code skill for building premium, tri-lingual (Azerbaijani / Russian / English) websites from scratch for Azerbaijani businesses. Built on Astro 5.x + Tailwind CSS v4, deployed to Vercel.

---

## For Claude

This is a Claude Code skill. It contains everything you need to build world-class websites for businesses in Azerbaijan. The main instructions are in `SKILL.md`. Reference files in `references/` contain detailed specs you should read before each build.

### What This Skill Does

An 8-phase pipeline that takes a business from zero to a live, deployed, tri-lingual website:

1. **Data Gathering** — Scrape their website, Instagram, Facebook, or run a structured interview if they have no online presence
2. **Brand Development** — Logo (generate via NanoBanana 2 if they don't have one), color palette, typography (must support Azerbaijani Latin Extended + Russian Cyrillic)
3. **Content Strategy** — Site architecture, page plan, image strategy, SEO keywords
4. **Image Curation** — Download real images, source from Unsplash, generate with NanoBanana 2
5. **Build** — Astro 5.x + Tailwind CSS v4 with tri-lingual routing (`/az/`, `/ru/`, `/en/`)
6. **Copy & Translation** — Write native Azerbaijani first, adapt to Russian and English
7. **QA** — Functional, visual, responsive, accessibility (WCAG AA), SEO, content — across all 3 languages
8. **Deploy** — GitHub repo + Vercel

### Quality Bar

Every site must look like a $75,000+ US agency built it. Think Apple, Stripe, Linear — not templates. The "AI Slop Test" applies: if someone would look at the site and think AI made it, redesign until they wouldn't.

---

## Installation

### Prerequisites

- [Claude Code](https://claude.ai/code) installed and working
- Node.js 18+ and npm
- Git and GitHub CLI (`gh`) authenticated
- A Vercel account (free tier works)
- (Optional) A Google Gemini API key for NanoBanana 2 logo/image generation

### Step 1: Clone This Repo

```bash
git clone https://github.com/lotfb86/azerbaijan-website-build.git
```

### Step 2: Install as a Claude Code Skill

Copy the entire skill directory into your Claude Code skills folder:

```bash
# Create the skills directory if it doesn't exist
mkdir -p ~/.claude/skills/

# Copy the skill
cp -r azerbaijan-website-build ~/.claude/skills/azerbaijan-website-build
```

That's it. Claude Code automatically detects skills in `~/.claude/skills/`. The skill will appear in your available skills list.

### Step 3: Set Up the Project Directory

Create the base directory where all Azerbaijan client projects will live:

```bash
mkdir -p ~/Azerbaijan/projects
```

Each client project will be created at `~/Azerbaijan/projects/<slug>/` when you run the skill.

### Step 4: (Optional) Set Up NanoBanana 2 API Key

If you need to generate logos or AI images for businesses that don't have their own:

1. Get a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey)
2. Set it as an environment variable:

```bash
# Add to your shell profile (~/.zshrc or ~/.bashrc)
export GEMINI_API_KEY="your-api-key-here"
```

Google provides $300 in free credits per Gmail account, which is more than enough for logo generation.

### Step 5: Verify Installation

Open Claude Code and check the skill is registered:

```
/azerbaijan-website-build
```

Or just tell Claude: "Build a website for an Azerbaijani business" — the trigger words `azerbaijan`, `az website`, or `baku` will activate the skill.

---

## Usage

### Starting a New Build

Tell Claude which business to build for and provide what you have:

**If you have a website URL:**
```
Use the azerbaijan-website-build skill to build a website for [Business Name].
Their current website is: https://example.az
Their Instagram is: @businessname
```

**If you only have social media:**
```
Use the azerbaijan-website-build skill to build a website for [Business Name].
They don't have a website. Their Instagram is: @businessname and Facebook: facebook.com/businessname
```

**If they have nothing online:**
```
Use the azerbaijan-website-build skill to build a website for [Business Name].
They have no website or social media. We need to do an interview.
```

Claude will walk through the 8 phases, pausing at checkpoints for your approval before proceeding.

### Pause Points

The skill has built-in approval checkpoints:
- After **Phase 1** (Data Gathering) — Review the Business Profile
- After **Phase 2** (Brand Development) — Review the Brand Brief and brand card
- After **Phase 3** (Content Strategy) — Review the Site Plan before building

You can provide feedback at each checkpoint and Claude will adjust.

### What Gets Created

For each client, the skill produces:

```
~/Azerbaijan/projects/<slug>/
├── BUSINESS_PROFILE.md       # Everything about the business
├── BRAND_BRIEF.md            # Logo, colors, typography, brand voice
├── SITE_PLAN.md              # Page structure, content plan, image strategy
├── COPY_CHANGES.md           # Copy audit notes
├── QA_REPORT.md              # QA findings and fixes
├── scraped/                  # Raw scraped data and assets
└── site/                     # The complete Astro project
    ├── src/
    │   ├── pages/
    │   │   ├── az/           # Azerbaijani pages
    │   │   ├── ru/           # Russian pages
    │   │   └── en/           # English pages
    │   ├── components/       # Reusable Astro components
    │   ├── content/i18n/     # Translation strings (az.json, ru.json, en.json)
    │   └── ...
    └── public/               # Static assets
```

Plus a **GitHub repo** and **live Vercel deployment**.

---

## File Reference

| File | What It Does |
|------|-------------|
| `SKILL.md` | Main skill instructions — the 8-phase pipeline |
| `references/design-rules.md` | Non-negotiable design rules (banned fonts, layout requirements, color system, animations) |
| `references/accessibility-spec.md` | WCAG AA compliance requirements and contrast minimums |
| `references/i18n-spec.md` | Complete Astro i18n routing spec — directory-based `/az/`, `/ru/`, `/en/` routing, LanguageSwitcher component code, hreflang setup, JSON string templates with real Azerbaijani and Russian translations |
| `references/interview-questionnaire.md` | 40+ structured questions for businesses with no online presence |
| `references/azerbaijani-design-guide.md` | Cultural design guide — font coverage requirements (Latin Extended + Cyrillic), image selection for Azerbaijan, color psychology, business type expectations |
| `references/nano-banana-logo.md` | Logo generation via NanoBanana 2 / Google Gemini API — API setup, prompt templates, Node.js and Python scripts |
| `scripts/contrast-check.js` | WCAG contrast ratio verification tool |

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Framework | Astro 5.x (static site generator) |
| Styling | Tailwind CSS v4 (Vite plugin) |
| Fonts | @fontsource (self-hosted, Latin Extended + Cyrillic) |
| Images | Astro `<Image>` component (WebP/AVIF optimization) |
| SEO | @astrojs/sitemap, JSON-LD, hreflang |
| i18n | Directory-based routing (`/az/`, `/ru/`, `/en/`) |
| Logo Gen | NanoBanana 2 via Google Gemini API |
| Stock Images | Unsplash (downloaded locally, never hotlinked) |
| Deploy | Vercel via GitHub |
| Package Manager | npm (not pnpm, not yarn) |

---

## Key Requirements

### Language Support
- **Primary language:** Azerbaijani (Latin script with special characters: Ə, Ğ, İ, Ö, Ü, Ç, Ş)
- **Secondary:** Russian (full Cyrillic)
- **Tertiary:** English
- Every page exists in all 3 languages
- Language switcher in the header on every page
- All fonts MUST support both Latin Extended and Cyrillic

### Design Standards
- $75K+ US agency quality — no generic templates
- WCAG AA accessibility compliance
- Mobile-first responsive design
- Lighthouse 95+ performance
- CSS-only animations (no JS animation libraries)
- Culturally appropriate imagery and tone for Azerbaijan

---

## Troubleshooting

**Skill not showing up?**
Make sure it's in `~/.claude/skills/azerbaijan-website-build/SKILL.md`. Claude Code scans this directory automatically.

**NanoBanana not working?**
Verify `GEMINI_API_KEY` is set: `echo $GEMINI_API_KEY`. The model string is `gemini-3.1-flash-image-preview` — this may change; check [Google AI docs](https://ai.google.dev/gemini-api/docs/image-generation) for the latest.

**Fonts not rendering Azerbaijani characters?**
Test with: `"Əlaqə üçün bizə zəng edin. Ğəbul saatları: Ş. 09:00-18:00"`. If any character shows as a box, the font doesn't support Azerbaijani. Use verified fonts from `references/azerbaijani-design-guide.md`.

**Vercel deployment fails?**
Run `npm run build` locally first to catch errors. Common issue: missing image files referenced in code. All images must be local files, never external URLs.
