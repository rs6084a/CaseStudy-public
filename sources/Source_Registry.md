# Source Registry

Central registry of all source materials for the case study, with quality tier classification.

> **Note**: This file is auto-maintained by `/add-sources`. You do not need to edit it manually.
>
> If you previously used `Source_Links.md`, that file is kept for reference. This registry replaces it.

---

## Source Summary

| Tier | Count | Description |
|------|-------|-------------|
| T1 — Primary | 0 | Full-text source in `sources/` folder |
| T2 — Partial | 15 | Partial text, search-derived, or paywalled |
| T3 — Referenced | 0 | Cited but not in repo; unverified |
| **Total** | **15** | |
| *Excluded (after the freeze date)* | *9* | *Read during research; not usable in the case (see the end of this file)* |

> **Why every source is T2.** The author chose, on 2026-12-14, to store **excerpts with full
> citations** rather than full texts, because the repository will be made public at
> submission. Each file in `sources/` holds the relevant paragraphs copied verbatim from the
> captured page text, with a provenance header. **Only text inside an excerpt file can be
> quoted.** Anything else from the same article must be re-checked against the live URL
> before use. The full texts were read in full on 2026-12-14 (see
> `research-brief-2026-12-14.md`).
>
> **Freeze date: 2025-11-03.** Sources published after that date are excluded from the
> narrative to avoid hindsight bias.

### Tier Definitions

- **Tier 1 (T1)**: Full-text primary source physically present in the `sources/` folder. Can be read and quoted directly. Examples: full transcript, downloaded PDF, complete article text.
- **Tier 2 (T2)**: Partial text available — extracted quotes, search snippets, or paywalled content where only key passages were captured. Source exists but cannot be fully verified.
- **Tier 3 (T3)**: Referenced only — cited in the case but the full source is not in the repository. May be from AI general knowledge, web search results, or sources that could not be downloaded. Requires verification before publication.

### Independence Classification

Tier measures **access** (do we have the full text?). Independence measures **interest** (who made this, and what do they gain?). A full-text transcript of a vendor-sponsored podcast is T1 *and* compromised — both facts must be recorded.

- **INDEPENDENT** — No commercial, employment, or personal interest in how the subject is portrayed. Example: a staff reporter at a general-interest outlet.
- **INTERESTED** — Producer has a stake: a consultancy summarizing its own report, a vendor whose product appears, a law firm selling related counsel, a podcast episode with a sponsor in the same industry, an interviewer with a long professional relationship to the subject.
- **COMPANY** — Produced or controlled by the case subject: press releases, filings, blog posts, official bios, company-supplied roadmaps.
- **UNKNOWN** — Could not establish. Treat as INTERESTED until resolved.

Record the *specific* interest, not just the label: "INTERESTED — episode sponsored by Outshift by Cisco (AI vendor)" or "INTERESTED — McKinsey partner summarizing McKinsey's own report; 18-year colleague of the protagonist."

Note: a company-produced source can be excellent evidence *of what the company says*. The classification is not a quality judgment — it is a caution about which claims the source can settle on its own.

### Processing Status

Record how the text reached its current form. This governs whether it can support verbatim quotation:

- **VERBATIM** — Official transcript, published article text, or filing. Quotable directly.
- **EDITED** — The source states it was edited (e.g., "edited for clarity and length"). **Cannot support verbatim quotation** — use indirect speech, or quote with an explicit note that the source is an edited transcript.
- **ASR** — Machine speech-to-text with no human correction and no audio available for adjudication. Expect corrupted names and terms. Quote only with the bracket convention, and never claim verbatim accuracy.
- **EXTRACTED** — Text pulled from a PDF (layout artifacts possible, content faithful). Quotable with care.

A source that is EDITED or ASR may still be T1 for access purposes, but the case must not assert that its quotations are verbatim.

---

## Primary Interviews & Transcripts

| # | Source | Tier | Date | Speakers | Independence | Local File | Key Content |
|---|--------|------|------|----------|--------------|------------|-------------|
| S01 | Khaleej Times (Waheed Abbas): remarks at the Global Conference for Shaping Future Policies of Ports, Dubai | T2 | 2023-09-19 | Adel Al Redha; Maj. Gen. Obaid Muhair bin Suroor (GDRFA); Miguel Leitmann (Vision-Box) | INDEPENDENT of Emirates (UAE daily; no stake identified) | `transcripts/2023-09-19_khaleejtimes_alredha-ports-conference.md` | **Protagonist voice, on record:** data sharing between countries, "90 per cent automaton" (sic), limited check-in infrastructure. VERBATIM/EXTRACTED excerpt. ⚠ The "If governments exchange data…" quotation belongs to Maj. Gen. Obaid, not Al Redha. |
| S02 | Khaleej Times (Waheed Abbas): ForsaTEK 2025 fireside chat | T2 | 2025-06-23 | Adel Al Redha | INDEPENDENT of Emirates (UAE daily); the venue was an Emirates Group event | `transcripts/2025-06-23_khaleejtimes_alredha-forsatek-dwc.md` | **Protagonist voice, on record:** move to DWC in "a day or two, maximum, three days"; "The system there will be completely independent of what we have here"; the biometric "ring" vision for DWC. VERBATIM/EXTRACTED excerpt. "(DXB)" and "(Al Maktoum)" appear inside the quotation marks as printed. |
| S03 | Simple Flying (Sumit Singh): "Exclusive Interview: How Emirates Is Adapting With COVID-19" | T2 | 2020-11-06 | Adel Al Redha (interview) | INDEPENDENT (aviation news site) | `transcripts/2020-11-06_simpleflying_alredha-interview.md` | Biometric pathway revealed in Oct 2020 (facial plus iris), Vision-Box chosen after trials, staff on hand. **Mostly reporter paraphrase**; the only direct quotes are about mobile apps. No edit note found. |
| S04 | The Fintech Times (Richie Santosdiaz): interview with Al Redha on legacy systems | T2 | 2024-10-17 | Adel Al Redha (interview) | INDEPENDENT (trade publication) | `transcripts/2024-10-17_fintechtimes_alredha-interview.md` | Remit now includes IT and technology (paraphrase); replacing legacy systems (one direct quote); bespoke over off-the-shelf systems. Mostly paraphrase. |

---

## Financial Sources

| # | Source | Tier | Date | Type | Independence | Local File | Key Data |
|---|--------|------|------|------|--------------|------------|----------|
| S05 | Emirates Group 2024-25 results release (via Dubai Media Office) | T2 | 2025-05-08 | Annual results release (financial year ended 31 Mar 2025). **The full Annual Report PDF was not read.** | COMPANY | `financial/2025-05-08_emirates-group-results-2024-25.md` | Group: revenue AED 145.4bn; PBT AED 22.7bn; cash AED 53.4bn; investment AED 14.0bn. Airline: revenue AED 127.9bn; PBT AED 21.2bn; PAT AED 19.1bn; 53.7m passengers; seat factor 78.9%; 260 aircraft. First year of UAE corporate tax (9%). |

---

## News Coverage

| # | Source | Tier | Date | Publication | Author | Independence | Key Content |
|---|--------|------|------|-------------|--------|--------------|-------------|
| S06 | "Speedy, Seamless, Secure – Emirates invests in innovative facial recognition technology across Dubai International (DXB)" · `news/2025-11-03_emirates-release-biometrics-dxb.md` | T2 | 2025-11-03 | Emirates release, via Dubai Media Office | Emirates | COMPANY (includes a GDRFA statement) | **Freeze-date event.** AED 85m; 200+ cameras at T3; touchpoints; eligibility (18+, Skywards, consent); matching against the GDRFA database; Al Redha quotation ("Since 2017…"). No adoption data, no vendor, no mention of DWC. |
| S07 | "Emirates unveils first integrated 'biometric path'" · `news/2018-10-30_arabnews-sponsored_emirates-biometric-path.md` | T2 | 2018-10-30 | Arab News (**corporate and sponsored content**) | Emirates | COMPANY (sponsored) | Biometric path trials; Smart Tunnel trials from 2018-10-10; Al Redha (as EVP & COO) quotation. |
| S08 | ATM 2024: Emirates to move to DWC "in one go" · `news/2024-05-07_gulfnews_atm2024-in-one-go.md` | T2 | 2024-05-07 | Gulf News | not captured | INDEPENDENT of Emirates (UAE daily) | Sheikh Ahmed: "It will happen in one go…"; "8 to 10 years for construction". **"By 2034" is in the headline only.** |
| S09 | DWC contracts awarded · `news/2025-04-29_gulfnews_atm2025-dwc-contracts.md` | T2 | 2025-04-29 | Gulf News | not captured | INDEPENDENT of Emirates (UAE daily) | Contracts awarded; operational readiness (ORAT) programme; 12 months of staff training; reporter: "current plan is to open the new terminal in 2033". |
| S10 | DWC Phase 1 ready by 2032 · `news/2025-05-08_khaleejtimes_dwc-phase1-2032.md` | T2 | 2025-05-08 | Khaleej Times | not captured | INDEPENDENT of Emirates (UAE daily) | Phase 1 (150m capacity) by 2032 (DACC); Al Zaffin on a "borderless airport… remains to be seen". |
| S11 | "Emirates unveils $23M facial recognition deployment…" · `news/2025-11-04_biometricupdate_emirates-23m-deployment.md` | T2 | 2025-11-04 | Biometric Update | not captured | INDEPENDENT (trade press) | **One day after the freeze date** (it reports the freeze-date event): author to decide whether to use it. Supplier not named; claims expansion to "the entire facility", which is not in S06. |
| S15 | Orlando MCO biometric deployment cost $4m · `news/2019-03-12_biometricupdate_orlando-4m-deployment.md` | T2 | 2019-03-12 | Biometric Update | not captured | INDEPENDENT (figures from the airport operator) | Cost benchmark: US$4m for 30 gates plus federal inspection areas; "less than 2 seconds… 99 percent match rate" (operator's claim). |

---

## Industry & Analyst Reports

| # | Source | Tier | Date | Publisher | Independence | Local File | Key Data |
|---|--------|------|------|-----------|--------------|------------|----------|
| S12 | "UAE: Mass Surveillance Threatens Rights, COP28 Outcome" | T2 | 2023-11-30 | Human Rights Watch | INDEPENDENT of Emirates; ADVOCACY position | `reports/2023-11-30_hrw_uae-mass-surveillance-cop28.md` | Critical perspective: face and iris capture at DXB smart gates (GDRFA); Oyoon camera network. **Not about Emirates' own system.** |
| S13 | IDEMIA Public Security and GDRFA DWC MoU | T2 | 2024-12-11 | IDEMIA (vendor release) | INTERESTED (vendor announcing its own deal) | `reports/2024-12-11_idemia_gdrfa-dwc-mou.md` | GDRFA, not Emirates, partners on DWC biometrics; scope from check-in to boarding and border; airport "in five to seven years". |
| S14 | "Face the Future": SITA biometrics white paper | T2 | c. 2025-10 (PDF created 2025-10-15) | SITA (vendor) | INTERESTED (sells airport biometrics) | `reports/2025-10_sita-biometrics-white-paper.md` | Industry framing: by 2026, >50% of airports plan biometrics and 70% of airlines expect biometric ID; One ID and ICAO DTC; IATA 2023 survey: 75% prefer biometrics. |

---

## Other Sources

| # | Source | Tier | Date | Type | Independence | URL/File | Key Content |
|---|--------|------|------|------|--------------|----------|-------------|

---

## Source Credibility Notes

| Source Type | Typical Credibility | Typical Tier | Notes |
|-------------|-------------------|--------------|-------|
| SEC Filings | Highest | T1 | Legally required accuracy |
| Direct Interviews | High | T1 | First-hand accounts, verify transcript accuracy |
| Earnings Calls | High | T1-T2 | Official statements; T1 if full transcript available |
| Major Publications | Medium-High | T1-T2 | T1 if full text downloaded; T2 if paywalled |
| Company Blog/PR | Medium | T1-T2 | Self-reported; useful for quotes and dates |
| Industry Reports | Medium-High | T1-T2 | T1 if full report; T2 if excerpts only |
| Social Media | Low | T3 | Verify independently before citing |
| AI-generated claims | Unverified | T3 | Must be sourced before publication |
| Sponsored podcasts/webinars | Medium | T1-T2 | Check for a sponsor read; classify INTERESTED and name the sponsor |
| Consultancy interviews/reports | Medium-High | T1-T2 | INTERESTED when the firm summarizes its own research or sells related services |
| Vendor technical content | Medium | T2-T3 | INTERESTED by construction; useful for product facts, not for market claims |

---

---

## Excluded: published after the freeze date (2025-11-03)

These sources were read in full during research on 2026-12-14. They are **not to be used in
the case narrative**, because they post-date the freeze date. They are listed so the
exclusion is visible and reversible.

| # | Source | Date | URL | Why excluded |
|---|--------|------|-----|--------------|
| X01 | Airways: "COO Interview: Emirates' Al Redha on DAS2025 Orders" | 2025-11-23 | https://www.airwaysmag.com/new-post/coo-interview-adel-al-redha-emirates | Published 20 days after the freeze date (it describes his remit; S04 covers the IT part of it before the freeze date) |
| X02 | IATA opinion: "What's Holding Back Digital Travel?" (Louise Cairney) | 2025-11-17 | https://www.iata.org/en/pressroom/opinions/whats-holding-back-digital-travel/ | After the freeze date |
| X03 | Biometric Update: IATA DIPIP study (with AtkinsRéalis) | 2025-11-18 | https://www.biometricupdate.com/202511/iata-replace-physical-airport-barriers-with-biometric-digital-id-to-save-costs | A study published after the freeze date |
| X04 | IATA One ID programme page | accessed 2026-12-14; undated | https://www.iata.org/en/programs/passenger/one-id/ | The live page cannot be dated to before the freeze date |
| X05 | IATA One ID fact sheet (December 2026 edition) | 2026-12 | https://www.iata.org/en/iata-repository/pressroom/fact-sheets/fact-sheet-one-id | December 2026 edition. Its *historical* facts (RP1701p effective Sep 2022; RP1701o effective Oct 2023, published Jun 2024) predate the freeze date; the author decides whether they may be used as background |
| X06 | Gulf News: GDRFA Smart Gates H1 2026 statistics | 2026-07-06 | https://gulfnews.com/business/aviation/dubai-smart-gates-process-94-million-travellers-in-6-months-1.500598379 | Data from after the freeze date |
| X07 | Emirates Group 2025-26 results release | 2026-05-07 | https://mediaoffice.ae/en/news/2026/may/07-05/emirates-group-achieves-record-profit-in-2025-26 | Results after the freeze date (including the February 2026 disruption) |
| X08 | Khaleej Times: "Flydubai to lead move from DXB to DWC from early 2027" | 2026-09-10 | https://www.khaleejtimes.com/business/flydubai-to-lead-move-from-dxb-to-dwc-from-early-2027-says-dubai-airports-ceo | After the freeze date (the "staged transition" statement) |
| X09 | The National: "Al Maktoum Airport to undergo year of tests…" | 2026-11-17 | https://www.thenationalnews.com/business/aviation/2026/11/17/al-maktoum-airport-to-undergo-a-year-of-testing-before-first-passengers-arrive/ | After the freeze date (DXB as a "test" platform; parallel operation) |

**Consequence of the exclusions:** the "in one go" versus "staged" timeline conflict and the
"DXB as test bed" argument (both from 2026) are out of the case. Before the freeze date,
the only timeline tension is 2032 (Phase 1 completion) versus 2033 (a reporter's opening
estimate) versus a headline "2034", alongside Emirates' own "in one go" (2024) and
"1–3 days" (2025).

**Could not be read (not registered):** Aviation Week (login required); Aviation Business
Middle East (HTTP 403); emirates.com originals (refused automated access; the Dubai Media
Office copies were used for S05 and S06).

---

*Updated by `/add-sources`. Last updated: 2026-12-14 (Session 1). Registered by an AI
session (Claude Code) from captures it made itself. Independence and freeze-date calls are
proposals for the author to confirm.*
