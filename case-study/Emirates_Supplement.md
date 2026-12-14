# Emirates at Dubai International: Technical and Industry Supplement

**Technical Supplement**
Author: Rafah Shlla · ITEC-617 Information and Technology · American University, Kogod School of Business · Fall 2026
Case date: 3 November 2025. Events after this date are not included.
Status: DRAFT, awaiting the author's review.

*This supplement explains the industry and technology behind the case. It does not repeat the narrative or answer the case question. Bracketed codes such as [S40] refer to sources in the Additional Sources document. Interpretation is marked as the supplement's own reading. Glossary definitions marked † are general definitions, not drawn from a case source.*

---

## 1. Industry Economics

Airlines earn thin margins on very large revenues. In June 2025, IATA forecast record global revenue of $979 billion for 2025 but net profit of $36.0 billion, a margin of 3.7%, and a record 4.99 billion travellers [S40]. IATA's Director General, Willie Walsh, said the profit "equates to just $7.20 per passenger per segment" [S40].

The Middle East is the exception. IATA forecast that the region's carriers would earn the strongest margin of any region, 8.7%, and "the highest net profit per passenger among the regions," while warning that aircraft delivery delays would limit capacity growth [S40]. Emirates reported an airline profit margin of 14.9% on 53.7 million passengers in 2024-25 [S05]. The hubs are large and growing: DXB handled 86.9 million passengers in 2023 [S16], and DWC is planned for 260 million a year [S10].

Biometrics is spreading across this market. In IATA's 2024 survey, 46% of passengers had used biometrics at an airport that year [S39]. SITA, a vendor, says that by 2026 "over 50% of airports plan to implement biometrics at check-in and bag drop" [S14].

**Why it matters.** In this supplement's reading, when aircraft and terminal space are scarce, moving passengers through existing buildings faster is one of the few ways to grow.

## 2. How Biometric Identity Verification Works

1. **Enrolment.** The system links a live face to a verified identity. In SITA's description, a token is created "by combining a passenger's ID, biometric, and itinerary," after the face is matched "with the stored biometrics in the official identity document (such as an ePassport)" [S14]. Emirates' 2025 process matches the customer instead against a profile held by Dubai's immigration authority, the GDRFA [S06].
2. **Liveness check.** The camera confirms that a real person is present rather than a photograph. SITA's enrolment uses "A live selfie with facial liveness detection" [S14].
3. **Matching.** *Verification* (1:1) compares a face with one stored record; *identification* (1:N) searches many records†. SITA advertises "industry-leading 1:1 accuracy" [S14]. The sources do not say which method each Emirates touchpoint uses.
4. **Use at touchpoints.** Cameras at check-in, immigration, lounges and gates confirm the match and open the way. Emirates says its cameras recognize customers "from one metre away" [S06].

Accuracy has improved but remains a question. SITA cites "a 20-fold accuracy improvement between 2014 and 2018 alone," while acknowledging concerns about "built-in biases – particularly concerning passengers of different ethnicities or ages" [S14]. These are a vendor's claims, not independent tests.

**Why it matters.** Where the identity record sits, on a passenger's phone, with an airline or with a government, determines who controls the customer relationship and what could move to a new airport.

## 3. Emirates' Technology and Government Partnerships

| Component | What the sources show | Source |
|---|---|---|
| Cameras | Over 30 in 2021; more than 200 after the 2025 investment | S38, S06 |
| Supplier | Vision-Box chosen for the 2020 path (reporter's paraphrase); no supplier named in 2025 | S03, S06 |
| Identity record | GDRFA profile; temporary profile for first-time visitors | S06 |
| Customer access | Emirates app, kiosks or desks; Skywards members aged 18+ | S06 |
| Border control | Government-run Smart Gates at Terminal 3 | S06 |
| US flights | "first airline outside America" approved by US Customs and Border Protection for biometric boarding (company claim) | S28 |
| New airport | GDRFA research and development agreement with IDEMIA for DWC; Emirates not mentioned | S13 |

**Why it matters.** In this supplement's reading, the system has two owners. Emirates controls the customer-facing layer (the app, loyalty programme, lounges and gates), while the government controls the identity records and border processing.

## 4. Integration, Interoperability and Transferability

**Integration** means connecting new technology to systems already in use; SITA notes that biometrics "needs to be integrated with existing systems, hardware and operational processes" [S14].

**Interoperability** means systems from different suppliers or organizations working together. Two industry standards aim at this: IATA's One ID and ICAO's Digital Travel Credential [S14]. In an October 2024 IATA trial between Hong Kong and Tokyo, digital credentials "integrated smoothly with existing biometric systems" at both airports [S20]. SITA says its tokens can be used at other airports "where Smart Path exists" [S14], which ties portability to one vendor's platform.

**Transferability** is the question the case leaves open. One way to analyse it is to separate the system into layers: fixed hardware such as cameras and gates; software and matching services; identity records and customer consents; and operating processes and staff skills. No source before the case date says which layers, if any, Emirates could carry to DWC [S02, S06]. This framework is the supplement's own, offered as a tool rather than a conclusion.

The only cost benchmark in the sources is Orlando: $4 million in 2019 for facial recognition at 30 international departure gates and two inspection areas [S15]. Its scope, country and date differ from Emirates', so it is not a basis for estimating Emirates' costs.

## 5. Privacy, Cybersecurity and Governance

**Where data is stored.** Emirates' model relies on a government database [S06], as does Abu Dhabi's: "we leave the data with them," its airport's technology chief said [S33]. IATA's admissibility standard takes another approach: passengers keep control and only approvals are shared, so "no large databases are being built that need protecting" [S19].

**What passengers worry about.** In IATA's 2024 survey, the leading concerns about biometrics were data breaches (58%), data being shared with other organizations (50%) and a lack of information on how data is used (43%) [S39].

**Consent and retention.** Emirates customers consent at registration [S06]. In 2021, AP reported that Emirates' privacy statement kept data "as long as it is reasonably necessary for the purposes for which it was collected" [S29].

**What the sources do not cover.** None describes Emirates' or the GDRFA's security controls, breach history or audit arrangements.

**Why it matters.** In this supplement's reading, for an opt-in service, governance is part of the product: how clearly the airline explains storage, sharing and deletion may affect how many customers register.

## 6. Glossary

- **Biometrics:** Identification by physical characteristics such as the face or iris†.
- **Enrolment:** Linking a person's biometric to a verified identity so they can use the system.
- **Verification (1:1):** Checking that a face matches one claimed identity†.
- **Identification (1:N):** Searching many records to find who a person is†.
- **Liveness detection:** Checking that the camera sees a live person, not a photo or mask†.
- **Token / digital travel ID:** A secure record linking identity, biometric and itinerary, used at each touchpoint [S14].
- **ePassport:** A passport with a chip holding the holder's photo and data, used to verify identity†.
- **One ID:** IATA's initiative for document-free, biometric-enabled travel [S19].
- **Digital Travel Credential (DTC):** ICAO's standard for a digital version of a passport [S14]†.
- **Smart Gate / Smart Tunnel:** Government-run automated immigration gates at DXB [S06, S25].
- **ORAT:** Operational Readiness and Airport Transfer, the programme to prepare people and systems for a new airport [S09]†.
- **GDRFA:** Dubai's immigration authority; also published as GDRFAD and the General Directorate of Identity and Foreigners Affairs [S06].
