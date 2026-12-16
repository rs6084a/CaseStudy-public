# Cleaned-copy re-check — 2026-12-16

**Verifier:** an independent session. It did not make the cleaned copy, did not write `HISTORY_REWRITE.md`, and did not write any case documents. It was read-only on both repositories: nothing was pushed, rewritten or changed on any existing branch or setting of `rs6084a/CaseStudy` or `rs6084a/CaseStudy-public`, and visibility was not touched. The only write is this report, on the new branch `verify/clean-copy-recheck-2026-12-16` of the original. www.emirates.com was not accessed, and no other web page was fetched either.

**Scope:** a short re-check of the copy's re-sync to original `b5e0ee7` and of the rewritten `HISTORY_REWRITE.md`. It follows the earlier check (`clean-copy-check-report-2026-12-16.md`, branch `verify/clean-copy-check-2026-12-16`), which was run at original `b45b15b`.

**What was checked**

| | Repository | State |
|---|---|---|
| Original | `rs6084a/CaseStudy` | full history (clone unshallowed, `is-shallow=false`); 12 branches; `main` = `b5e0ee74a640f48b8e8cc0515dc71a93c8e09814`; 61 distinct commits across all branches |
| Cleaned copy | `rs6084a/CaseStudy-public` | fresh full clone in a separate directory (`is-shallow=false`); 13 branches; `main` = `413ed92e6838fd3485d9bb5248c855db40493212`; 63 distinct commits across all branches |

**Frozen tree:** at the end of the run, `git ls-remote` on both remotes returned the same branch tips that were fetched at the start. Nothing moved during the check. Neither remote has refs other than `refs/heads/*` and `HEAD`.

---

## Results

| # | Check | Outcome |
|---|---|---|
| 1 | Omitted S07 text absent from every commit | **PASSED** for the S07 file (63/63 commits). Other files: see the note below |
| 2 | Branches and commit counts | **PASSED** (13/13 branches) |
| 3 | Commit map | **PASSED** (61/61 pairs, 0 mismatches) |
| 4 | Main tree equals `b5e0ee7` except the two added files | **PASSED** |
| 5 | HISTORY_REWRITE.md accuracy; four earlier points fixed | **PASSED**: all four points fixed; 2 minor wording points; 2 claims not checkable |
| 6 | Both repositories private | **PASSED** |
| + | Full-text S07 blobs fetchable on the copy's GitHub remote | **PASSED** (extra spot check: 4/4 return 404) |

### 1. Omitted S07 text — PASSED for S07; overlaps elsewhere noted

**The S07 file.** I read `sources/news/2018-10-30_arabnews-sponsored_emirates-biometric-path.md` in every commit reachable from every branch of the copy: **63 commits**. The file exists in 56 of them and is absent from 7 (6 that predate it, plus `github-initial-readme`). None of the three strings appears in any version:

| String | S07 versions searched | Hits |
|---|---|---|
| "The latest biometric equipment has already been installed" | 56 | 0 |
| "It is a world-first for passport control" | 56 | 0 |
| "Guided by our chairman Sheikh Ahmed" | 56 | 0 |

Positive control: the same strings are present in the original's full-text S07 versions (blobs `b431ee3`, `247a6fa`, `9cb313f`, `eac8c43`; see check 5).

**All files, the three strings.** `git grep -F` over every file in all 63 commits found them in **one file only**: `clean-copy-check-report-2026-12-16.md` (on `verify/clean-copy-check-2026-12-16`, 1 commit), where they appear as quoted search phrases in a table. This is the expected case named in the brief. I found no second report in the copy that quotes them. The brief said "two"; the second is presumably this report, which exists only in the original.

**All files, the whole omitted text.** I did not stop at the three strings. I took every line found in an original full-text S07 version but in no copy version (4 lines: the "latest biometric equipment" paragraph, the Smart Tunnel paragraph, the "Once its internal tests…" paragraph and the Al-Redha quotation). From those lines I built every 8-word run of words, removed the runs that the copy's S07 still contains, and kept **164**. Then I searched every file of every commit of the copy for them. There were hits in four files, all of which are also in the original's `main`, byte-identical (check 4):

| File | Commits | What overlaps | Read |
|---|---|---|---|
| `clean-copy-check-report-2026-12-16.md` | 1 | the three search phrases (about 25 words in total) | Expected |
| `research-brief-2026-12-14.md` | 57 | one quotation of about 29 words from the omitted Al-Redha passage: "…we are now satisfied with the preliminary work we have carried out and are ready to commence live trials of the world's first biometric path at Emirates Terminal 3.", attributed to the 2018 release as republished by Arab News | A short attributed quotation of the omitted passage, not a reproduction of it |
| `sources/news/2018-10-29_gulfnews_emirates-biometric-path-announced.md` (S25) | 53 | the "Once its internal tests are completed…" sentence, as Gulf News quotes it from the Emirates statement (with an added "– check-in, lounge, and boarding gate –") | A different publisher quoting the same company statement |
| `sources/news/2020-10-23_emirates-release-integrated-biometric-path.md` | 53 | the Smart Tunnel description sentence and the "Areas where biometric equipment are installed will be clearly marked" wording | A different (2020) Emirates release that reuses the wording |

None of these is the S07 article itself, and the earlier check reported the same overlaps. Two judgements belong to the author: whether the 29-word quotation in the research brief is acceptable in a public repository, and whether the two other source files really are excerpts (both are labelled EXCERPT ONLY; I did not check their length against the published articles).

### 2. Branches — PASSED

The copy has the original's **12** branch names plus `github-initial-readme`. That branch holds one commit, `557d40a` "Initial commit" by rs6084a, adding a one-line `README.md`; it shares no history with `main` (no merge base).

| Branch | Original | Copy |
|---|---|---|
| claude/ai-usage-log | 4 | 4 |
| main | 51 | 52 (51 + `413ed92`) |
| verify/citation-check-2026-12-16 | 45 | 45 |
| verify/clean-copy-check-2026-12-16 | 50 | 50 |
| verify/final-check-2026-12-15 | 31 | 31 |
| verify/final-unchecked-2026-12-16 | 50 | 50 |
| verify/independent-2026-12-15 | 27 | 27 |
| verify/n3-check-2026-12-15 | 32 | 32 |
| verify/reverification-2026-12-15 | 29 | 29 |
| verify/s43-check-2026-12-15 | 34 | 34 |
| verify/verify-all-2026-12-15 | 37 | 37 |
| verify/w-check-2026-12-16 | 39 | 39 |

Every copy branch tip is the map image of the matching original tip. For `main`, the parent of `413ed92` is map(`b5e0ee7`).

### 3. Commit map — PASSED

- `history-commit-map.tsv` has a header and **61** data rows. The old IDs are exactly the 61 commits reachable in the original, with no duplicates and none missing. The 61 new IDs are distinct and all present in the copy. The only copy commits not in the map are `413ed92` (the added note) and `557d40a` (GitHub's README).
- In all 61 pairs, these are byte-identical (compared from raw commit headers, so time zones count): author name, email and date; committer name, email and date; full message. The map's `date` (author date) and `subject` columns match the original in all 61 rows.
- Parents: in all 61 pairs, the new parents equal map(old parents), in order.
- Trees: compared with full `ls-tree -r` (mode, type, object, path). **21** pairs are identical. **40** differ in exactly one path, the S07 file. No other path differs in any commit.
- Old ID ≠ new ID in all 61 pairs.
- Signatures: all 61 original commits carry a signature header (60 SSH and 1 PGP, the PGP one on `95e9d57`, GitHub's initial commit). None of the 61 rewritten commits carries one. GitHub reports map(`b5e0ee7`) as `verified=false, reason=unsigned`. The added commit `413ed92` is signed and GitHub reports it `verified=true, reason=valid`. I did not check that the original signatures are valid, only that they exist.

### 4. Main tree — PASSED

A full `ls-tree -r` diff of original `b5e0ee7` against copy `413ed92` shows exactly two lines, both additions: `HISTORY_REWRITE.md` and `history-commit-map.tsv`. Every other path matches by mode and object.

The files named in the brief, confirmed byte-identical by object ID:

| File | Branch | Object (both repositories) |
|---|---|---|
| `exports/Shlla_Rafah_CaseStudy_Documents.pdf` | main | `3a390b79be50…` |
| `VERIFICATION_PLEDGE.md` | main | `9e944deb41c8…` |
| `clean-copy-check-report-2026-12-16.md` | verify/clean-copy-check-2026-12-16 | identical |
| `final-unchecked-report-2026-12-16.md` | verify/final-unchecked-2026-12-16 | identical |

The brief did not name "the two report files". I took them to be the two branches added since the earlier check, listed above. To cover any other reading, I compared every report and check file on every `verify/` branch tip as well: all 18 are identical (citation-check, final-check, n3-check, reverification, s43-check, w-check, independent, the verify-all log and the others). Check 3 already establishes this for every file in every commit.

### 5. HISTORY_REWRITE.md — PASSED (four earlier points fixed; 2 minor; 2 not checkable)

**Claims confirmed:**

| Claim | Evidence |
|---|---|
| Cleaned copy made 16 December 2026; original private | `413ed92` committed 2026-12-16 02:25 UTC; check 6 |
| S07 is an Arab News sponsored item, 30 Oct 2018, title and URL as given | the S07 header in the copy matches all of these |
| Current file cut back on 16 December 2026 | `27810ca` "Cut S07 back…", 2026-12-16 00:22 UTC |
| One file changed | check 3: no other path differs |
| Four historical versions in 40 commits | full-text blobs `b431ee3` (36 commits), `247a6fa` (2), `9cb313f` (1), `eac8c43` (1) map to `67e6f29`, `1d87977`, `443be63`, `dcfe9d0`. The post-cut version `2ab1ef0` is unchanged |
| Passages removed and marked […]; where […] already sat between paragraphs, merged into one | `247a6fa` and `9cb313f`: two paragraphs each replaced by one `[…]` (41 lines before and after). `eac8c43` and `b431ee3`: paragraph plus neighbouring mark removed (52→44 and 53→45 lines) |
| Attribution, URL, labels, retained excerpts and other lines unchanged | in all four pairs, every copy line is either byte-identical to an original line (24, 24, 27 and 28 lines), blank, an inserted `[…]`, or one of **two** original lines cut short with ` […]` appended (the Smart Tunnel line after its first sentence, and the Al-Redha line after "said:"). Retained lines are in their original order (checked as an ordered subsequence) |
| Stale notes: "seven consecutive paragraphs; nothing omitted between them" in two versions; "in effect holds the full text…" in one | present in `1d87977` and `443be63` (2 versions), and in `443be63` only (1 version); absent from the other two |
| All 61 commits on all 12 branches, same order, messages, authors, dates | checks 2 and 3 |
| Verification branches included, reports unchanged | check 4 |
| Latest files identical to `b5e0ee7` apart from the two added files | check 4 |
| Every original commit signed; not re-signed; no Verified badge | check 3 (61/61 signed; 0/61 rewritten signed; GitHub `unsigned`) |
| All 61 IDs changed, including pre-S07 commits | check 3 (0 unchanged; the 6 commits that predate S07 also changed) |
| IDs quoted in files and messages are original IDs; `aa089a0` is the commit checked by the formal `/verify-all` | messages byte-identical; no new ID is cited anywhere in the copy's `main` tree outside the map; `aa089a0` is in the original and the map (→ `94f70ee`), and `verify-all-2026-12-15.log` names it as "Commit verified" |
| Account of the earlier check | matches that report: all content checks PASSED; the full article absent; branches, map, metadata and content matched; both repositories private; check 6 FOUND 1 should-fix and 3 minor points on the note, plus the stale-notes observation listed separately. The report is on `verify/clean-copy-check-2026-12-16` in the copy, byte-identical |
| `github-initial-readme` holds GitHub's one-line README | check 2 |

**The four points from the earlier report:**

1. *Should-fix, the unsupported final line* — **fixed.** It now names the earlier check, its date, its outcome and where the report is, and that location is correct for the copy. It says only that this re-check was requested, with the result held by the author. That is accurate and does not claim an outcome.
2. *"(the date of this copy)"* — **fixed.** The phrase is gone. `b45b15b` and `b5e0ee7` are now called commits.
3. *"cannot keep those signatures"* — **fixed.** The note now says the rewritten commits "were not re-signed".
4. *"replaced with the omission mark"* — **fixed.** The merging of adjacent marks is now described, and the stale header notes are disclosed accurately (the earlier report's minor observation).

**Minor wording points (none is a factual error):**

- **M1.** "Every commit is identical to its original except for that one file." Signature headers also differ, so commit objects are not identical. The next section discloses this clearly, so it is not misleading in context, but "every commit's content is identical…" would be exact.
- **M2.** "The passages the case does not use were removed." I confirmed that no case document (`case-study/`) contains the removed passages. The research brief does quote about 29 words of the removed Al-Redha passage (check 1), so "the case does not use" is a fair description of the case documents but not of every file in the repository.

**Not checkable here:**

- That earlier S07 versions held "the whole article body". The original `9cb313f` header itself says "in effect holds the full text", but I did not compare it against the published article (no web access was used).
- That the copy was made with `git filter-repo --preserve-commit-hashes`, and the backup bundle's SHA-256 and the commit it was taken at. The observable results (identical messages, one-file tree changes) are consistent with the stated method.

**Not overstated:** the note claims no check result it does not have, says plainly that the original is authoritative, and says signatures are lost.

### 6. Visibility — PASSED

`gh api` returned:

- `rs6084a/CaseStudy`: `private=true`, `visibility=private`, 0 forks
- `rs6084a/CaseStudy-public`: `private=true`, `visibility=private`, 0 forks

### Extra: full-text objects on the copy's GitHub remote — PASSED

I asked the copy's GitHub API for each of the four full-text S07 blobs (`b431ee3`, `247a6fa`, `9cb313f`, `eac8c43`). All four returned **404**. Asked for commit `b5e0ee7`, it returned "No commit found". Positive control: the original's API returns all four blobs (3610, 3739, 4010 and 3505 bytes). This covers 4 blobs and 1 commit, not all 61 original commit IDs.

---

## Findings, ranked

**Critical:** none.

**Should-fix:** none.

**Minor**
1. *(Author's judgement; unchanged from the original and noted by the earlier check.)* `research-brief-2026-12-14.md` quotes about 29 words of the removed S07 Al-Redha passage, with attribution, in 57 commits of the copy. S25 (Gulf News) and the 2020 Emirates release share wording with the removed passages because they quote or reuse the same company statement. None of these reproduces the S07 article. (Check 1)
2. HISTORY_REWRITE.md: "Every commit is identical to its original except for that one file" ignores the signature headers. The next section discloses them. (Check 5, M1)
3. HISTORY_REWRITE.md: "passages the case does not use" is true of the case documents but not of the research brief. (Check 5, M2)

**Not run / not checkable:** the validity of the original signatures, the backup bundle's hash, the filter-repo invocation, and whether the original S07 held the complete published article. These are listed so that their absence is visible, not because there is doubt about them.

## Summary per check

1. **PASSED.** The three strings are absent from S07 in all 63 commits (56 versions), and appear only in the earlier check report's search table. A search for all 164 8-word runs of the removed text found overlaps only in that report, the research brief, and two other sources that quote the same Emirates statement.
2. **PASSED.** 12 + 1 branches; all counts match; copy `main` = original `main` + 1.
3. **PASSED.** 61/61 rows; metadata, messages and parents identical; 40 trees differ only in S07, 21 are identical; signatures removed, as disclosed.
4. **PASSED.** The main tree equals `b5e0ee7` plus the two added files; the PDF, `VERIFICATION_PLEDGE.md` and all report files on their branches are byte-identical.
5. **PASSED.** All four earlier points are fixed; every checkable claim holds; 2 minor wording points; 2 items not checkable.
6. **PASSED.** Both repositories are private.

**Verdict:** as far as these checks go, the copy is a faithful, S07-cleaned reproduction of the original at `b5e0ee7`, and `HISTORY_REWRITE.md` now describes it accurately. I found nothing that would block making it public. The minor points are optional, and the research-brief quotation is the author's call. Whether to publish is the author's decision.
