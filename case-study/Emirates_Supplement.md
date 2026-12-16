# Emirates at Dubai International: Technical and Industry Supplement

**Technical Supplement**
Author: Rafah Shlla · ITEC-617 Information and Technology · American University, Kogod School of Business · Fall 2026
Case date: 3 November 2025. Events after this date are not included.

**AI use.** Drafted with Claude Code and revised by the author, who also used ChatGPT and Perplexity for research leads and cross-checks. Quotations and figures are cited to dated sources that the author or Claude read directly. Separate Claude Code sessions checked the package and its corrections, and the author personally checked what automated checks could not reach; see `case-study/AI_Methodology_Note.md`.

*This supplement explains the industry and technology behind the case without repeating the narrative or answering the case question. Bracketed codes such as [S40] refer to sources in the Additional Sources document. Interpretation is marked as the supplement's own reading. Technical definitions follow NIST's digital identity guidelines [S41] or the case sources cited.*

---

## 1. Industry Economics

Airlines earn thin margins on large revenues. In June 2025, IATA forecast record global revenue of $979 billion for 2025 but net profit of $36.0 billion, a margin of 3.7%, and a record 4.99 billion travellers [S40]. IATA's Director General, Willie Walsh, said the profit "equates to just $7.20 per passenger per segment" [S40].

The Middle East is the exception. IATA forecast that the region's carriers would earn the strongest margin of any region, 8.7%, and "the highest net profit per passenger among the regions," while warning that aircraft delivery delays would limit capacity growth [S40]. Emirates reported an airline profit margin of 14.9% on 53.7 million passengers in 2024-25 [S05]. The hubs are large: DXB handled 86.9 million passengers in 2023 [S16], and DWC is planned for 260 million a year [S10].

Biometrics is spreading across this market. In IATA's 2024 survey, 46% of passengers had used biometrics at an airport that year [S39].

**Why it matters.** In this supplement's reading, when aircraft and terminal space are scarce, moving passengers through existing buildings faster is one of the few ways to grow.

## 2. How Biometric Identity Verification Works

1. **Enrolment.** The system links a live face to a verified identity. In SITA's description, a token is created "by combining a passenger's ID, biometric, and itinerary," after the face is matched "with the stored biometrics in the official identity document (such as an ePassport)" [S14]. Emirates' 2025 process matches the customer instead against a profile held by Dubai's immigration authority, the GDRFA [S06].
2. **Liveness check.** The system checks that the sample is captured "from a living subject that is present at the point of capture" [S41].
3. **Matching.** *Verification* (1:1) compares a live sample with one stored reference to check a claimed identity; *identification* (1:N) searches a database to see whether a person is already in it [S41]. The sources do not say which method each Emirates touchpoint uses.
4. **Use at touchpoints.** Cameras at check-in, immigration, lounges and gates confirm the match and open the way. Emirates says its cameras recognize customers "from one metre away" [S06].

Accuracy has improved, but concerns have been raised. SITA cites "a 20-fold accuracy improvement between 2014 and 2018 alone," while acknowledging concerns about "built-in biases – particularly concerning passengers of different ethnicities or ages" [S14]. These are a vendor's claims, not independent tests.

**Why it matters.** In this supplement's reading, where the identity record sits, on a passenger's phone, with an airline or with a government, determines who controls the customer relationship and what could move to a new airport.

## 3. Emirates' Technology and Government Partnerships

| Component | What the sources show | Source |
|---|---|---|
| Cameras | Over 30 in 2021; more than 200 after the 2025 investment | S30, S31, S38, S06 |
| Supplier | Vision-Box chosen for the 2020 path (reporter's paraphrase); no supplier named in 2025 | S03, S06 |
| Identity record | GDRFA profile; temporary profile for first-time visitors | S06 |
| Customer access | Emirates app, kiosks or desks; Skywards members aged 18+ | S06 |
| Border control | Government-run Smart Gates at Terminal 3 | S06 |
| US flights | "first airline outside America" approved by US Customs and Border Protection for biometric boarding (company claim) | S28 |
| New airport | GDRFA research and development agreement with IDEMIA for DWC; Emirates not mentioned | S13 |

**Why it matters.** In this supplement's reading, the system has two owners. Emirates controls the customer-facing layer (the app, loyalty programme, lounges and gates), while the government controls the identity records and border processing.

## 4. Integration, Interoperability and Transferability

**Integration** means connecting biometrics to "existing systems, hardware and operational processes," in SITA's words [S14].

**Interoperability** means systems from different suppliers or organizations working together. Two industry initiatives aim at this: IATA's One ID and ICAO's Digital Travel Credential [S14]. IATA reported that in its October 2024 Hong Kong–Tokyo trial, digital credentials "integrated smoothly with existing biometric systems" at both airports [S20]. SITA says its tokens can be used at other airports "where Smart Path exists" [S14], tying portability to one vendor's platform.

**Transferability** is the question the case leaves open. One way to analyse it is to separate the system into layers: fixed hardware such as cameras and gates; software and matching services; identity records and customer consents; and operating processes and staff skills. No source before the case date says which layers, if any, Emirates could carry to DWC [S02, S06]. The framework is the supplement's own.

The only cost benchmark in the sources is Orlando: $4 million, reported in 2019, for facial recognition at 30 international departure gates and two federal inspection areas [S15]. Its scope, country and date differ from Emirates', so it cannot guide cost estimates.

## 5. Privacy, Cybersecurity and Governance

**Where data is stored.** Emirates' model relies on a government database [S06], as does Abu Dhabi's: "we leave the data with them," its airport's technology chief said [S33]. IATA's admissibility standard takes another approach: passengers keep control and only approvals are shared, so, in the words of IATA's Louise Cole, "no large databases are being built that need protecting" [S19].

**What passengers worry about.** In IATA's 2024 survey, the leading concerns about biometrics were data breaches (58%), data being shared with other organizations (50%) and a lack of information on how data is used (43%) [S39].

**Consent and retention.** Emirates customers consent at registration [S06]. In 2021, AP reported that Emirates' privacy statement kept data "as long as it is reasonably necessary for the purposes for which it was collected" [S29].

**What the sources do not cover.** None describes Emirates' or the GDRFA's security controls, breach history or audit arrangements.

**Why it matters.** In this supplement's reading, for an opt-in service, governance is part of the product: how clearly the airline explains storage, sharing and deletion may affect how many customers register.

## 6. Glossary

- **Biometrics:** Automated recognition of individuals based on biological and behavioural characteristics, such as facial features [S41].
- **Verification (1:1):** Comparing a biometric sample with one stored reference to check a claimed identity [S41].
- **Identification (1:N):** Searching a database of biometric records to see whether a person is already in it [S41].
- **Liveness detection:** Checking that a sample comes from a living person present at capture; a form of presentation attack detection [S41].
- **Token / digital travel ID:** A secure record linking identity, biometric and itinerary, used at each touchpoint [S14].
- **ePassport:** An official identity document with an embedded chip storing the holder's biometrics, against which a live face can be matched [S14].
- **One ID:** IATA's initiative for document-free, biometric-enabled travel [S19].
- **Digital Travel Credential (DTC):** An ICAO initiative that SITA names, with IATA's One ID, as one of "The two main global initiatives" in biometric travel [S14].
- **Smart Gate / Smart Tunnel:** Government-run automated immigration gates at DXB [S06, S25].
- **ORAT:** Operational Readiness and Airport Transfer, the programme Sheikh Ahmed described as crucial to the move to DWC [S09].
- **GDRFA:** Dubai's immigration authority; also published as GDRFAD and the General Directorate of Identity and Foreigners Affairs [S06].
