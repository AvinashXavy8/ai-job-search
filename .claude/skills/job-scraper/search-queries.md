# Search Queries for Job Scraper

<!-- Populated by /setup on 2026-12-18 for Avinash Xavy. Re-run /setup --section search to change. -->

## Installed portal CLIs (primary for `/scrape`)

`/scrape` discovers every portal skill under `.agents/skills/*/SKILL.md` and runs its CLI first. None ship with AI Job Search: copy the ones for your market from [community-portals](https://github.com/ai-job-search-dev/community-portals) (e.g. `linkedin-search`, `freehire-search` under `portals/global/`), or build one with `/add-portal`. You do **not** need a matching `site:` line below for those CLIs to run.

The `site:` query templates in this file are the **WebSearch fallback** — for portals without a CLI, company career pages, or when a CLI fails.

**Language scope:** write every query category in every language listed in your CLAUDE.md Languages table (typically 1-2, sometimes more). A posting requiring a language you have *not* declared, as a job condition, is excluded before scoring; a posting requiring a *higher level* than you declared in a language you *do* work in is flagged for your own judgment, not excluded — see `04-job-evaluation.md`'s Language Gate, the single source of truth for this rule. Translate each category's keywords rather than machine-translating word-for-word (e.g. "Frontend Developer" -> "Desarrollador Frontend", not a literal word-for-word translation) if you work in more than one language.

## Search Sites

Primary (no portal CLIs installed yet; see community-portals for `portals/global/linkedin-search` and country boards):
- **linkedin.com/jobs** - main source across all target markets (Germany, Netherlands, Denmark, Sweden, UAE; then Australia, New Zealand, UK)
- **bayt.com** / **naukrigulf.com** - UAE and GCC
- **stepstone.de** / **arbeitsagentur.de** - Germany (English-language postings only)
- **jobnet.dk** / **workindenmark.dk** - Denmark
- **arbetsformedlingen.se** (Platsbanken) / **jobs.workinsweden.com** - Sweden
- **seek.com.au** - Australia
- **seek.co.nz** - New Zealand
- **findajob.dwp.gov.uk** / **indeed.co.uk** - UK
- **materials-jobs.com**, **iom3.org** jobs, **twi-global.com** careers - industry boards (optional)

Secondary (company career pages via Google):
- Testing labs: Element, Intertek, TÜV SÜD/Rheinland/Nord, SGS, Bureau Veritas, Applus+, TWI, Kiwa
- Energy and cables: ADNOC, NKT, Ørsted, Equinor, NOV, Siemens Energy, Vestas, Aker Solutions
- Metals and manufacturing: casting foundries, steel and aluminium producers, automotive suppliers

## Query Categories

Queries are grouped by priority. All queries are in English only (his only professional working language for these markets). Combine each query with a target-market location where the site supports it.

**Organize by function, not job title.** The same underlying work carries different titles across companies and markets.

### Priority 1: Metallurgical / materials testing (laboratory)

These match his strongest and most desired career direction.

#### Plain terms (portal CLIs)

```
Metallurgist
Materials Engineer
Materials Testing Engineer
Laboratory Engineer metallurgy
Failure Analysis Engineer
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "Metallurgist" (Dubai OR "Abu Dhabi" OR Germany OR Netherlands OR Denmark OR Sweden)
site:linkedin.com/jobs "Materials Engineer" "visa sponsorship"
site:bayt.com "Metallurgist" UAE
site:seek.com.au "Metallurgist" OR "Materials Engineer"
site:seek.co.nz "Metallurgist" OR "Materials Engineer"
"Materials Testing" "ISO/IEC 17025" Metallurgist job
```

### Priority 2: Corrosion and welding qualification

These match his domain expertise.

#### Plain terms (portal CLIs)

```
Materials and Corrosion Engineer
Corrosion Engineer
Welding Engineer
Weld Qualification Engineer
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "Materials & Corrosion Engineer" (UAE OR Qatar OR Saudi)
site:linkedin.com/jobs "Corrosion Engineer" offshore wind
site:linkedin.com/jobs "Welding Engineer" "ASME IX" OR "ISO 15614"
site:bayt.com "Corrosion Engineer" UAE
```

### Priority 3: QA/QC and process engineering (materials)

Adjacent roles he could move into.

#### Plain terms (portal CLIs)

```
QA/QC Engineer materials
Quality Engineer metallurgy
Foundry Engineer
Process Engineer casting
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "Quality Engineer" metallurgy (Germany OR Netherlands OR Denmark OR Sweden)
site:linkedin.com/jobs "Foundry Engineer" OR "Casting Engineer"
site:bayt.com "QA/QC Engineer" materials UAE
```

### Priority 4: Laboratory leadership and digital lab roles

Wider net, slightly above or beside his current level.

#### Plain terms (portal CLIs)

```
Laboratory Supervisor metallurgy
Technical Manager laboratory ISO 17025
Materials Scientist
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "Laboratory Supervisor" metallurgical
site:linkedin.com/jobs "Technical Manager" "ISO 17025" laboratory
site:linkedin.com/jobs "Materials Scientist" metals
```

## Location Filter

He is open to international relocation, so "commute distance" is replaced by market tiers. Always apply the Eligibility Gate (visa sponsorship) first.
- Ideal: Germany, Netherlands, Denmark, Sweden (EU, sponsorship routes exist), and UAE (Dubai, Abu Dhabi, Sharjah) for a clear pay rise
- Second choice: Australia, New Zealand, United Kingdom (each only with employer visa sponsorship)
- Third choice: Saudi Arabia, Qatar, Oman
- Borderline: other EU countries with a non-English working language; Canada (often requires local work rights)
- Too far / skip: roles that require citizenship or security clearance, Switzerland (permit quotas), roles requiring German/Swedish/Danish/Dutch fluency

## Language Filter

Your working languages and levels are in CLAUDE.md's Languages table. When filtering scraped results, apply `04-job-evaluation.md`'s Language Gate: a posting requiring a language you haven't declared at all is excluded; a posting requiring a higher level than you declared in a language you do work in is not excluded, flag it clearly instead (see `job-scraper/SKILL.md`'s Step 3 "Quick Fit Assessment" for how the flag surfaces in `/scrape` output). Postings simply *written* in a language you don't work in, that don't require it on the job, are fine.

## Date Filter

Only include jobs posted within the last 14 days, matching `/scrape` Step 1b.3: use a supported recency filter or filter the returned publication dates client-side. A future application deadline does not bypass this discovery window; `/rank` handles deadline expiry and urgency separately after discovery. If a posting date cannot be determined, include it but flag as "date unknown".

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape [focus_area]" -> relevant category queries + custom focus-specific queries
