# Source Registry

Central registry of all source materials for the case study, with quality tier classification.

> **Note**: This file is auto-maintained by `/add-sources`. You do not need to edit it manually.
>
> If you previously used `Source_Links.md`, that file is kept for reference. This registry replaces it.

---

## Source Summary

| Tier | Count | Description |
|------|-------|-------------|
| T1 — Primary | 4 | Full text held **privately** by the author (`sources/private/`, git-ignored); public excerpt in repo (S01, S02, S05, S06) |
| T2 — Partial | 38 | Verbatim excerpts with full citations in the public repo |
| T3 — Referenced | 0 | Cited but not in repo; unverified |
| **Total eligible** | **42** | |
| *Excluded* | *14* | *X01–X14: after the freeze date, undated, or unverifiable (see the end of this file)* |

> **Storage policy (author decisions, 2026-12-14).** Public repository: **verbatim excerpts,
> citations, dates and URLs** only. The two official Emirates releases (S05, S06) are also
> kept **in full in `sources/private/`**, which is git-ignored, for private verification
> (option A). The protagonist's two on-record appearances (S01, S02) are kept there too
> (author decision, 2026-12-14; no waiver). **Only text inside an excerpt file, or the private full texts, can be
> quoted.**
>
> **Freeze date: 2025-11-03.** Nothing published after that date enters the narrative.
>
> **Coverage type** (author decision 2): each news item is assessed individually.
> **ORIGINAL** means the outlet reported, interviewed or added context itself.
> **RESTATES/REPRODUCES** means it mainly repeats an official release or statement; these
> are flagged and **not counted as independent coverage**.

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

| # | Source | Tier | Date | Speakers | Independence · Coverage | Local File | Key Content |
|---|--------|------|------|----------|------------------------|------------|-------------|
| S01 | Khaleej Times (Waheed Abbas): Global Conference for Shaping Future Policies of Ports, Dubai | **T1 (private full text)** | 2023-09-19 | Adel Al Redha; Maj. Gen. Obaid Muhair bin Suroor (GDRFA); Miguel Leitmann (Vision-Box) | INDEPENDENT · **ORIGINAL** (reporter at a public conference, several speakers) | `transcripts/2023-09-19_khaleejtimes_alredha-ports-conference.md` (+ private full text) | **Protagonist voice:** data sharing between countries; "90 per cent automaton" (sic); limited check-in infrastructure. ⚠ "If governments exchange data…" is Maj. Gen. Obaid's quotation, not Al Redha's. |
| S02 | Khaleej Times (Waheed Abbas): ForsaTEK 2025 fireside chat | **T1 (private full text)** | 2025-06-23 | Adel Al Redha | INDEPENDENT · **ORIGINAL** (live event; the venue was hosted by Emirates Group) | `transcripts/2025-06-23_khaleejtimes_alredha-forsatek-dwc.md` (+ private full text) | **Protagonist voice:** DWC move in "a day or two, maximum, three days"; "The system there will be completely independent of what we have here"; the biometric "ring" vision. |
| S03 | Simple Flying (Sumit Singh): "Exclusive Interview: How Emirates Is Adapting With COVID-19" | T2 | 2020-11-06 | Adel Al Redha | INDEPENDENT · **ORIGINAL** interview | `transcripts/2020-11-06_simpleflying_alredha-interview.md` | Biometric pathway revealed Oct 2020; Vision-Box; mostly paraphrase (direct quotes only about mobile apps). |
| S04 | The Fintech Times (Richie Santosdiaz): legacy systems interview | T2 | 2024-10-17 | Adel Al Redha | INDEPENDENT · **ORIGINAL** interview | `transcripts/2024-10-17_fintechtimes_alredha-interview.md` | Remit includes IT and technology (paraphrase); replacing legacy systems (one direct quote). |

---

## Financial Sources

| # | Source | Tier | Date | Type | Independence | Local File | Key Data |
|---|--------|------|------|------|--------------|------------|----------|
| S05 | Emirates Group 2024-25 results release (via Dubai Media Office) | **T1 (private full text)** | 2025-05-08 | Results release; **the full Annual Report PDF was not read** | COMPANY | `financial/2025-05-08_emirates-group-results-2024-25.md` (+ private full text) | Group revenue AED 145.4bn; PBT AED 22.7bn; investment AED 14.0bn. Airline revenue AED 127.9bn; PBT AED 21.2bn; 53.7m passengers; 260 aircraft. First corporate-tax year (9%). |

---

## News Coverage

| # | Source | Tier | Date | Publication | Author | Independence · Coverage | Key Content |
|---|--------|------|------|-------------|--------|------------------------|-------------|
| S06 | "Speedy, Seamless, Secure…" · `news/2025-11-03_emirates-release-biometrics-dxb.md` (+ private full text) | **T1 (private full text)** | 2025-11-03 | Emirates release via Dubai Media Office | Emirates | COMPANY · company release | **Freeze-date event.** AED 85m; 200+ cameras; touchpoints; eligibility; GDRFA matching; Al Redha quotation. No adoption data, no vendor, no mention of DWC. |
| S07 | "Emirates unveils first integrated 'biometric path'" · `news/2018-10-30_arabnews-sponsored_emirates-biometric-path.md` | T2 | 2018-10-30 | Arab News | Emirates | COMPANY · ⚑ **REPRODUCES a press release** (corporate and sponsored content) | Biometric path trials; Smart Tunnel trials from 2018-10-10; Al Redha (EVP & COO) quotation. |
| S08 | ATM 2024: "in one go" · `news/2024-05-07_gulfnews_atm2024-in-one-go.md` | T2 | 2024-05-07 | Gulf News | not captured | INDEPENDENT · **ORIGINAL** (remarks to reporters) | Sheikh Ahmed: "It will happen in one go…"; "8 to 10 years for construction". "By 2034" is in the headline only. |
| S09 | DWC contracts awarded · `news/2025-04-29_gulfnews_atm2025-dwc-contracts.md` | T2 | 2025-04-29 | Gulf News | not captured | INDEPENDENT · **ORIGINAL** ("confirmed to Gulf News") | Contracts awarded; ORAT programme; 12 months of staff training; reporter: terminal opening planned for 2033. |
| S10 | DWC Phase 1 by 2032 · `news/2025-05-08_khaleejtimes_dwc-phase1-2032.md` | T2 | 2025-05-08 | Khaleej Times | not captured | INDEPENDENT · **ORIGINAL** (remarks at The Airport Show) | Phase 1 (150m capacity) by 2032 (DACC); "borderless airport… remains to be seen". |
| S15 | Orlando MCO deployment cost $4m · `news/2019-03-12_biometricupdate_orlando-4m-deployment.md` | T2 | 2019-03-12 | Biometric Update | not captured | INDEPENDENT · ⚑ **RESTATES** an airport-operator article | Benchmark: US$4m for 30 gates plus federal inspection areas (operator's figures). |
| S16 | AP: Dubai to move its airport to a $35B facility within 10 years · `news/2024-04-28_ap-voa_dubai-airport-move-35bn.md` | T2 | 2024-04-28 | Associated Press (via VOA) | AP | INDEPENDENT · **ORIGINAL** (international wire; adds context) | **International coverage** of the DWC decision: "within the next 10 years"; ~$35bn; DXB traffic history; capacity constraints; earlier moves halted by the 2009 crisis. |
| S17 | Al Jazeera: $35bn terminal · `news/2024-04-29_aljazeera_dubai-35bn-terminal.md` | T2 | 2024-04-29 | Al Jazeera | staff | INDEPENDENT · ⚑ **largely RESTATES** official statements | Official announcement wording; Dubai Airports statement. |
| S18 | Skift: Dubai begins work on the world's largest airport · `news/2024-04-28_skift_dubai-worlds-largest-airport.md` | T2 | 2024-04-28 | Skift | Peden Doma Bhutia | INDEPENDENT · ⚑ **RESTATES** the government announcement | "Within the next 10 years"; AED 128bn ($35bn); 260m capacity. |
| S21 | KT: Together initiative, two T3 projects (facial recognition + UAE Wallet; smart gates) · `news/2017-06-27_khaleejtimes_together-initiative-t3.md` | T2 | 2017-06-27 | Khaleej Times | "External Author" | COMPANY/GOVERNMENT · ⚑ **REPRODUCES** a joint release | Earliest dated Emirates–GDRFA biometric project; Al Redha (then EVP & COO) quotation on investing in equipment, training and processes. |
| S22 | GN: "Smart tunnels" at GITEX · `news/2017-10-08_gulfnews_smart-tunnel-gitex.md` | T2 | 2017-10-08 | Gulf News | Ali Al Shouk | INDEPENDENT · **ORIGINAL** (official "told Gulf News") | Maj. Khalid Al Felasi (GDRFA): "within 15 seconds" (a demonstration target); "co-ordinating with Emirates". |
| S23 | GN: 20 more smart gates; 127 at DXB · `news/2018-02-07_gulfnews_dxb-smart-gates-127.md` | T2 | 2018-02-07 | Gulf News | not captured | INDEPENDENT · ⚑ **RESTATES** operator announcement | Airport-wide smart gates: "10-15 seconds"; only 17% uptake (Dubai Airports' Ibbitson). Not Emirates-specific. |
| S24 | BU: Dubai airport debuts smart tunnels · `news/2018-10-11_biometricupdate_smart-tunnel-debut.md` | T2 | 2018-10-11 | Biometric Update | not captured | INDEPENDENT · ⚑ **RESTATES** AP | Smart Tunnel trial launch; al-Marri: "in development for four years". |
| S25 | GN: Emirates to introduce facial, iris recognition · `news/2018-10-29_gulfnews_emirates-biometric-path-announced.md` | T2 | 2018-10-29 | Gulf News | Cleofe Maceda | INDEPENDENT · ⚑ **RESTATES** Emirates statement | Biometric path announced; "All biometric data will be stored with GDRFA… asked for their consent." |
| S26 | GN: 10.7 million used smart gates in 2018 · `news/2018-12-25_gulfnews_smart-gates-10-7m.md` | T2 | 2018-12-25 | Gulf News | Ali Al Shouk | INDEPENDENT · reports official statement (coverage type UNCLEAR) | GDRFA: 10,684,980 users, 122 gates, 22.3% of passengers; target 45%. Airport-wide, not Emirates enrolment. |
| S27 | GN: Emirates US CBP biometric boarding · `news/2019-09-21_gulfnews_cbp-biometric-boarding.md` | T2 | 2019-09-21 | Gulf News | not captured | INDEPENDENT · ⚑ **RESTATES** Emirates announcement | First airline outside the US with CBP approval; "two seconds or less"; Emirates "does not store any biometric records" (CBP model). |
| S28 | Emirates release: integrated biometric path launched · `news/2020-10-23_emirates-release-integrated-biometric-path.md` | T2 | 2020-10-23 | Emirates via Dubai Media Office | Emirates | COMPANY · company release | Face + iris; touchpoints; Al Redha (COO) quotation on health and safety. |
| S29 | AP: At Dubai airport, travelers' eyes become their passports · `news/2021-03-07_ap-voa_dubai-airport-iris-passports.md` | T2 | 2021-03-07 | AP (via VOA) | Associated Press | INDEPENDENT · **ORIGINAL** (international) | Iris rollout to all passengers (Feb 2021); privacy and surveillance concerns; Emirates privacy-statement retention wording; outside expert. |
| S30 | KT: Emirates summer 2021 traffic and biometric usage · `news/2021-09-06_khaleejtimes_emirates-summer-biometric-usage.md` | T2 | 2021-09-06 | Khaleej Times | Team KT | INDEPENDENT · ⚑ **RESTATES** Emirates release | **Only pre-freeze usage figures:** 58,000+ lounge, 380,000 boarding (cumulative); 30+ cameras; testing "in 2019". |
| S31 | Simple Flying: same release · `news/2021-09-06_simpleflying_emirates-summer-biometric-usage.md` | T2 | 2021-09-06 | Simple Flying | staff ("linnea") | INDEPENDENT · ⚑ **RESTATES** Emirates release | Second copy: "over 58,000" lounge, "over 380,000" boarding "to date". |
| S32 | Emirates–GDRFA biometric data agreement · `news/2022-11-15_emirates-gdrfa-biometric-agreement.md` | T2 | 2022-11-15 | Emirates/GDRFA via Dubai Media Office | Emirates and GDRFA | COMPANY/GOVERNMENT · release | Signed by Al Marri and Al Redha; GDRFA "pre-populated biometric database"; consent for international visitors from 2023. |
| S33 | The National: Abu Dhabi Terminal A biometrics · `news/2023-11-28_thenational_abu-dhabi-terminal-a-biometrics.md` | T2 | 2023-11-28 | The National | Deena Kamel | INDEPENDENT · **ORIGINAL** (media tour) | Competitor benchmark: 30 s bag drop, 10 s immigration, 3 s boarding (Abu Dhabi Airports' claims); auto-enrolment. |
| S34 | The National: Abu Dhabi "smart travel", no prior registration · `news/2024-07-21_thenational_abu-dhabi-smart-travel.md` | T2 | 2024-07-21 | The National | Fareed Rahman | INDEPENDENT · ⚑ **RESTATES** government announcement (S42) | ICP data; no prior registration; 25 s to 7 s (ICP claim). |
| S35 | BU: SITA–Hamad International MoU · `news/2017-10-05_biometricupdate_sita-hamad-mou.md` | T2 | 2017-10-05 | Biometric Update | Justin Lee | INDEPENDENT · ⚑ **RESTATES** SITA/HIA announcement | Doha benchmark: 2016 biometric exit pilot; airport-led model. |
| S36 | KT: UAE airports biometrics and passenger demand · `news/2025-10-07_khaleejtimes_uae-airports-biometrics-sita-survey.md` | T2 | 2025-10-07 | Khaleej Times | Sahim Salim | INDEPENDENT · **ORIGINAL** feature (uses SITA/IATA survey data) | DXB Red Carpet corridor ("six seconds"); Zayed 25 s to 7 s; SITA and IATA passenger-attitude statistics. **Note (2026-12-14):** its "86%" description does not match IATA's own 2024 highlights (S39, p. 13: "86% of passengers like to obtain a visa before traveling"). |
| S37 | GN: Emirates Dh85m biometrics (same day as S06) · `news/2025-11-03_gulfnews_emirates-biometrics-dh85m.md` | T2 | 2025-11-03 | Gulf News | Anupam Varma | INDEPENDENT outlet · ⚑ **REPRODUCES** S06 | Second copy of S06 (registration rules; temporary GDRFAD profile). Not independent confirmation. |
| S38 | Emirates release: "Emirates carried 15.8 million passengers as the largest international airline in 2020" (original of S30/S31) · `news/2021-09-06_emirates-release-airport-innovations-original.md` | T2 | 2021-09-06 | Emirates | Company | COMPANY · ORIGINAL | Added 2026-12-14 from the **author's screenshot** (emirates.com refuses automated access); transcribed by the AI from the image. Headline disputed between AI tools (2026-12-15), then **confirmed by the author's own screenshot** (main heading "Emirates carried 15.8 million…"; subheading "Its airport innovations…"); see `verification-corrections-2026-12-15.md`. Settles 380,000 = "customers" who "used biometric gates to board"; 568,000 = self-service kiosks, not biometrics. |
| S39 | IATA Global Passenger Survey 2024 Highlights, pp. 14–15 · `reports/2024-10_iata_global-passenger-survey-2024-highlights.md` | T2 | 2024-10 (PDF created 2024-10-30) | IATA | IATA | INTERESTED (industry body) · ORIGINAL | Located by the author's ChatGPT research; fetched and verified by this session. 73% want biometrics instead of passports and boarding passes; 58% name data breaches as a concern; 46% used biometrics; N = 13,487. Primary source replacing the secondary 86% figure (S36) in the Main Case. |
| S40 | IATA press release: 2025 industry financial outlook (2 Jun 2025) · `reports/2025-06-02_iata_industry-outlook-2025.md` | T2 | 2025-06-02 | IATA | Willie Walsh (quoted) | INTERESTED (industry body) · ORIGINAL | For the Technical Supplement: 2025 forecasts of revenue $979bn, net profit $36.0bn, 3.7% margin, $7.20 per passenger, 4.99bn travellers; Middle East 8.7% margin, highest per-passenger profit, capacity limited by aircraft delivery delays. Forecasts, not results. |
| S41 | NIST SP 800-63A-4, Digital Identity Guidelines: Identity Proofing and Enrollment · `reports/2025_nist_sp800-63a-4_identity-proofing.md` | T2 | 2025 (author: July 2025; page build 2025-08-26) | NIST | NIST | **INDEPENDENT** · ORIGINAL (U.S. federal standard) | Located by the author's ChatGPT research; fetched and verified by this session. Definitions only: biometrics, 1:1 comparison, 1:N search, liveness detection as a subset of PAD. Written for U.S. credential service providers, not airports. |
| S42 | Abu Dhabi Media Office: "Abu Dhabi Airports and ICP partner to launch the world's first-of-its-kind Smart Travel project" · `news/2024-07-21_abudhabi-mediaoffice_icp-smart-travel.md` | T2 | 2024-07-21 | Abu Dhabi Media Office | Abu Dhabi government | COMPANY/GOVERNMENT · ORIGINAL release (S34 restates it) | Added 2026-12-15 (located by the author's ChatGPT research; fetched and verified by Claude). Full name of the ICP: "Federal Authority for Identity, Citizenship, Customs, and Port Security"; three-phase rollout; 25 s to 7 s (ICP official's claim); biometrics in the new terminal at Zayed International from Nov 2023. |
| S43 | Frost & Sullivan (Shantanu Gangakhedkar): "Future of Airports and Growth Opportunities - Sustainability & Digitization", white paper for Airport Show 2023 · `reports/2023-05_frostsullivan_future-of-airports-whitepaper.md` | T2 | 2023 (PDF created 2023-05-02) | Airport Show website (Frost & Sullivan) | Shantanu Gangakhedkar | INTERESTED (analyst content produced for Airport Show 2023, a supplier trade show; the firm sells growth consulting) · ORIGINAL | Added 2026-12-15 (located by the author's ChatGPT research; fetched and read in full by Claude). The only analyst-firm source. Names Dubai and Abu Dhabi among airports deploying iris and facial recognition (p. 5); for airport digitization, "Cost remains the major concern followed by the life span of the technologies deployed" (p. 13). General; no Emirates or adoption data. |

---

## Industry & Analyst Reports

| # | Source | Tier | Date | Publisher | Independence | Local File | Key Data |
|---|--------|------|------|-----------|--------------|------------|----------|
| S12 | "UAE: Mass Surveillance Threatens Rights, COP28 Outcome" | T2 | 2023-11-30 | Human Rights Watch | INDEPENDENT (advocacy position) · **ORIGINAL** | `reports/2023-11-30_hrw_uae-mass-surveillance-cop28.md` | Critical view: face and iris capture at DXB smart gates (GDRFA); Oyoon camera network. Not about Emirates' own system. |
| S13 | IDEMIA Public Security and GDRFA DWC MoU | T2 | 2024-12-11 | IDEMIA | INTERESTED (vendor's own deal) | `reports/2024-12-11_idemia_gdrfa-dwc-mou.md` | GDRFA, not Emirates, partners on DWC biometrics; "five to seven years". |
| S14 | SITA biometrics white paper | T2 | c. 2025-10 | SITA | INTERESTED (sells airport biometrics) | `reports/2025-10_sita-biometrics-white-paper.md` | By 2026, >50% of airports and 70% of airlines plan biometrics (SITA); One ID and ICAO DTC; IATA 2023 survey 75%. Excerpts added 2026-12-14 for the Supplement: enrolment token, 1:1 matching, liveness, interoperability claim, algorithm-bias concern. |
| S19 | IATA press release: Recommended Practice on Digitalization of Admissibility | T2 | 2022-12-06 | IATA | INTERESTED (trade association promoting its standard; Emirates is a member) | `reports/2022-12-06_iata_digitalization-of-admissibility.md` | **Verified historical standard:** RP on Digitalization of Admissibility *released* Dec 2022 under One ID; passenger data control; interoperable with ICAO DTC; manual opt-out kept. |
| S20 | IATA press release: "Fully Digital Travel Experience Closer to Reality" (Hong Kong–Tokyo proof of concept) | T2 | 2024-10-30 | IATA | INTERESTED (as S19) | `reports/2024-10-30_iata_digital-identity-poc.md` | "One ID standards already in place" (Oct 2024); interoperability across wallets and issuers; manual processing retained. |

**IATA dates excluded as unsupported (author decision 4):** "RP 1701p effective September
2022" and "RP 1701o Contactless Travel effective October 2023, published June 2024". Both
appear only in the December 2026 fact sheet (X05). No IATA source published between 2022
and 3 Nov 2025 that states them was found, so neither may be used.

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

## Excluded (not for the case narrative)

| # | Source | Date | URL | Why excluded |
|---|--------|------|-----|--------------|
| X01 | Airways: "COO Interview: Emirates' Al Redha on DAS2025 Orders" | 2025-11-23 | https://www.airwaysmag.com/new-post/coo-interview-adel-al-redha-emirates | After the freeze date |
| X02 | IATA opinion: "What's Holding Back Digital Travel?" (Louise Cairney) | 2025-11-17 | https://www.iata.org/en/pressroom/opinions/whats-holding-back-digital-travel/ | After the freeze date |
| X03 | Biometric Update: IATA DIPIP study (with AtkinsRéalis) | 2025-11-18 | https://www.biometricupdate.com/202511/iata-replace-physical-airport-barriers-with-biometric-digital-id-to-save-costs | After the freeze date |
| X04 | IATA One ID programme page | accessed 2026-12-14; undated | https://www.iata.org/en/programs/passenger/one-id/ | Cannot be dated to before the freeze date |
| X05 | IATA One ID fact sheet (December 2026 edition) | 2026-12 | https://www.iata.org/en/iata-repository/pressroom/fact-sheets/fact-sheet-one-id | After the freeze date. Its RP effective dates are unsupported by any pre-freeze source and are **excluded** (author decision 4) |
| X06 | Gulf News: GDRFA Smart Gates H1 2026 statistics | 2026-07-06 | https://gulfnews.com/business/aviation/dubai-smart-gates-process-94-million-travellers-in-6-months-1.500598379 | After the freeze date |
| X07 | Emirates Group 2025-26 results release | 2026-05-07 | https://mediaoffice.ae/en/news/2026/may/07-05/emirates-group-achieves-record-profit-in-2025-26 | After the freeze date |
| X08 | Khaleej Times: "Flydubai to lead move from DXB to DWC from early 2027" | 2026-09-10 | https://www.khaleejtimes.com/business/flydubai-to-lead-move-from-dxb-to-dwc-from-early-2027-says-dubai-airports-ceo | After the freeze date |
| X09 | The National: "Al Maktoum Airport to undergo year of tests…" | 2026-11-17 | https://www.thenationalnews.com/business/aviation/2026/11/17/al-maktoum-airport-to-undergo-a-year-of-testing-before-first-passengers-arrive/ | After the freeze date |
| X10 | Biometric Update: "Emirates unveils $23M facial recognition deployment…" (formerly S11) · `news/2025-11-04_biometricupdate_emirates-23m-deployment.md` | 2025-11-04 | https://www.biometricupdate.com/202511/emirates-unveils-23m-facial-recognition-deployment-with-200-cameras-at-dubai-intl | **After the freeze date (author decision 3).** It also largely restates S06 and adds an unsupported "entire facility" claim. The file is kept for the record only. |
| X11 | Aerostack enrolment tracker (cited in the author's evidence table, row 1) | 2026-10-16 | not read | After the freeze date |
| X12 | ADHRB report on the UAE PDPL (evidence table, row 24) | c. 2025-11 (date unconfirmed) | not read | Possibly after the freeze date; could not be found or dated |
| X13 | Emirates biometrics web page and FAQ (evidence table, rows 15 and 22) | live page; undated | emirates.com (refused automated access) | Cannot be dated to before the freeze date. The registration and GDRFAD-profile details are in the dated 3 Nov 2025 release instead (S06, S37). |
| X14 | Evidence table, section 4: SITA/HIA "Fast Pass" (2026); BU, Airport Technology and Aerospace Global News on the AED 85m launch (4–6 Nov 2025); GDRFA Red Carpet statistics (2026); AGBI Etihad timings (2026) | 2025-11-04 to 2026 | not read | After the freeze date (as the author's table states) |

**Could not be read (not registered):** Aviation Week (login required); Aviation Business
Middle East (HTTP 403); CNBC (HTTP 403); emirates.com originals (refused automated access).
**International coverage searched for but not found before the freeze date:** Reuters,
Bloomberg, the FT, the BBC or CNN reporting specifically on **Emirates' biometric
programme**. The international items found (S16–S18) cover the DWC decision, not biometrics.


**Evidence-table sources not registered (could not be reached or found; 2026-12-14, second session pass):**
Gulf Business 2018 (row 2; the "seven to 10 seconds" wording is unverified; S26 used instead);
Dubai Airports release, 7 Feb 2018 (row 7; S23 used); Business Traveller, 29 Oct 2018 (row 9;
S25 used); Future Travel Experience, Jul 2017 and Nov 2022 (rows 10 and 12; S21 and S32 used);
Khaleej Times, 3 Nov 2025, Sahim Salim (row 4; S37 used); Reuters, 28 Apr 2024 (row 16; S16
used); Etihad release, Nov 2024, and Abu Dhabi Media Office, Jul 2024 (row 26; S33 and S34
used); SITA Smart Path PDF, 2020 (row 27; S35 used). **Not found at all, so not usable:**
Zawya roundtable quotation (row 18, undated); the Khaleej Times paraphrase "helped the airline
optimise its operations…" (row 19); Wired Middle East (row 23, undated). **Derivative, not
registered:** ProPrivacy (row 21; repeats AP, S29).
---

*Updated by `/add-sources`. Last updated: 2026-12-15 (S42 added after independent verification, finding F13). Previously: 2026-12-14 (Session 1, third pass: S21–S37 and X11–X14 added after the author's evidence table was cross-checked).*

*Earlier note: second pass. Registered by
an AI session (Claude Code) from captures it made itself. S11 was renumbered X10; IDs S12–S20
are unchanged.*
