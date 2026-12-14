# S41 — NIST Special Publication 800-63A (revision 4; page title "NIST Special Publication 800-63A")

| Field | Value |
|---|---|
| Registry ID | S41 |
| Publisher | National Institute of Standards and Technology (NIST), U.S. Department of Commerce |
| Author / speaker | NIST (Digital Identity Guidelines, revision 4) |
| Published | 2025 (final revision 4; the author's research dates it July 2025). The HTML page read carries a build timestamp of 26 Aug 2025 and cites the 2025 SP 800-63-4 suite. Pre-freeze either way |
| URL (read) | https://pages.nist.gov/800-63-4/sp800-63a.html |
| Accessed | 2026-12-14 |
| Type | Government technical standard (guideline) |
| Retrieval | Located by the author's ChatGPT research; fetched with curl by this session (after the author allowed pages.nist.gov); text extracted from HTML by script; lines below copied from the extracted text without alteration |
| Processing | VERBATIM published text, EXTRACTED — **EXCERPT ONLY** |
| Tier | **T2** |
| Coverage type | ORIGINAL — standards text |
| Independence | INDEPENDENT of Emirates, the GDRFA and biometric vendors (U.S. federal standards body) |
| Freeze date (2025-11-03) | Pre-freeze |

## Notes for use

- Used only for **definitions** in the Technical Supplement glossary. The guideline is written for U.S. credential service providers (CSPs) doing digital identity proofing, not for airports, so do not cite its performance thresholds as airport requirements.
- It defines 1:1 as a "comparison" and describes 1:N as a "search … against a database"; it treats liveness detection as a subset of presentation attack detection (PAD).

## Excerpts

Biometrics refers to the automated recognition of individuals based on their biological and behavioral characteristics, such as facial features, fingerprints, voice patterns, keystroke patterns, angle of holding a smart phone, screen pressure, typing speed, mouse movements, or gait.

[…]

CSPs SHALL meet the following performance thresholds if one-to-one (1:1) comparison algorithms are used for verification against a claimed identity:

[…]

A 1:N search of an applicant’s collected biometric characteristics against a database is done to determine whether the applicant is already present in the database, possibly under a different name.

[…]

(Glossary) one-to-one (1:1) comparison — The process in which a biometric sample from an individual is compared to a biometric reference to produce a comparison score.

[…]

(Glossary) presentation attack detection (PAD) — Automated determination of a presentation attack . A subset of presentation attack determination methods (i.e., liveness detection) involves the measurement and analysis of anatomical characteristics or voluntary or involuntary reactions to determine whether a biometric sample is being captured from a living subject that is present at the point of capture.

[…]

CSPs SHALL store a record of the subscriber’s consent for biometric use and associate it with the subscriber’s account.
