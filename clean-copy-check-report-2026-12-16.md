# Cleaned-copy check — 2026-12-16

**Verifier:** an independent session. It did not make the cleaned copy and did not write any case documents. It ran read-only against both repositories: nothing was pushed to, rewritten on or changed in `rs6084a/CaseStudy-public`. The only write is this report, on branch `verify/clean-copy-check-2026-12-16` of the original.

**What was checked**

| | Repository | State |
|---|---|---|
| Original | `rs6084a/CaseStudy` | full clone, not shallow; 10 branches; `main` = `b45b15b3302d19fa48c8bd55414746a9d1d9aff8`; 57 distinct commits across all branches |
| Cleaned copy | `rs6084a/CaseStudy-public` | full clone, not shallow; 11 branches; `main` = `c4c9c09a75b988d8bce3cb8c844423b4e627c0f2`; 59 distinct commits across all branches |

**Frozen tree:** at the end of the run, every branch tip on both remotes (`git ls-remote`) still matched the tips fetched at the start. Nothing moved during the check.

**Method note (a defect in this check, caught and fixed):** for some of the searches, the first run used a ref pattern (`--remotes=copy`) that matched **zero** commits, so those searches showed 0 hits because nothing was searched. Every figure below comes from the corrected re-run. Each one names how many commits it covered.

---

## Results

| # | Check | Outcome |
|---|---|---|
| 1 | Full article gone from every commit | **PASSED** |
| 2 | Branches and commit counts | **PASSED** |
| 3 | Commit map: metadata and parents | **PASSED** (signatures removed, as disclosed) |
| 4 | Content: only S07 changed; retained text verbatim | **PASSED**, with one minor observation |
| 5 | Tip tree identical to original `b45b15b` | **PASSED** |
| 6 | HISTORY_REWRITE.md accuracy | **FOUND**: 1 should-fix, 3 minor |
| 7 | Both repositories private | **PASSED** |
| 8 | `sources/private/` never committed | **PASSED** |
| + | Old objects reachable on the copy's GitHub remote | **PASSED** (extra check, not in the brief) |

### 1. Full article gone — PASSED

I ran `git grep -F` over the complete tree of every commit reachable from every branch.

| String | Original (57 commits searched) | Copy (59 commits searched) |
|---|---|---|
| "The latest biometric equipment has already been installed" | 40 commits | 0 |
| "It is a world-first for passport control" | 40 commits | 0 |
| "Guided by our chairman Sheikh Ahmed" | 40 commits | 0 |

The hits in the original show that the search works. I also searched for four more phrases that appear only in the omitted S07 passages: "select check-in counters", "Emirates Lounge in Concourse B", "continuously innovates and strives" and "Guided by our chairman". Each scored 0 of 59 commits in the copy and 40 of 57 in the original.

Three other phrases from the omitted passages do still appear in the copy, but **in other source files, not in S07**:

- "chauffeur drive services" is in `sources/news/2018-10-29_gulfnews_...md`, a Gulf News report that quotes the same statement.
- "without human intervention…" and "Areas where biometric equipment are installed…" are in `sources/news/2020-10-23_emirates-release-...md`, a different press release from 2020.
- "ready to commence live trials" is in `research-brief-2026-12-14.md`.

All of these files are in the original's `main` too, and the brief leaves them alone. Both source files are labelled EXCERPT ONLY. I did not check whether they really are excerpts; that is the author's call.

Refs on the copy's remote (`git ls-remote`): only the 11 `refs/heads/*` branches plus `HEAD`. There are no tags and no `refs/pull/*`. The copy has 0 forks and 0 pull requests.

### 2. Branches — PASSED

The copy has the original's 10 branch names, plus `github-initial-readme`: one commit, `557d40a` "Initial commit" by rs6084a, sharing no history with `main` (no merge base).

| Branch | Original | Copy |
|---|---|---|
| claude/ai-usage-log | 4 | 4 |
| main | 49 | 50 (49 + the added commit `c4c9c09`) |
| verify/citation-check-2026-12-16 | 45 | 45 |
| verify/final-check-2026-12-15 | 31 | 31 |
| verify/independent-2026-12-15 | 27 | 27 |
| verify/n3-check-2026-12-15 | 32 | 32 |
| verify/reverification-2026-12-15 | 29 | 29 |
| verify/s43-check-2026-12-15 | 34 | 34 |
| verify/verify-all-2026-12-15 | 37 | 37 |
| verify/w-check-2026-12-16 | 39 | 39 |

Every copy branch tip is the map image of the matching original tip. For `main`, that is the parent of `c4c9c09`, which is `f0e923d` = map(`b45b15b`).

### 3. Commit map — PASSED

- `history-commit-map.tsv` has 57 data rows. The 57 old IDs are exactly the set of commits reachable in the original, with no duplicates. The 57 new IDs are distinct and all present in the copy.
- The only copy commits not in the map are `c4c9c09` (the added commit) and `557d40a` (GitHub's initial README).
- In all 57 pairs, the following are byte-identical: author name, author email, author date, committer name, committer email, committer date, and full message. I compared them with `--date=raw`, so time zones count. The map's `date` and `subject` columns match the original commits.
- Parent structure: in all 57 pairs, the new commit's parents equal map(the old commit's parents), in order.
- No old ID equals its new ID: all 57 changed.
- Headers: all 57 original commits carry a `gpgsig` header (56 SSH signatures, plus 1 PGP signature on `95e9d57`, GitHub's "Initial commit"). None of the 57 rewritten commits carries one. GitHub reports `f0e923d` (copy of `b45b15b`) as `verified=false, reason=unsigned`. The added commit `c4c9c09` is signed, and GitHub reports it `verified=true`. I did not check that the original signatures are valid: no allowed-signers file was configured. The check only confirms they exist.

### 4. Content — PASSED (one minor observation)

- In all 57 pairs, the tree diff (`git diff --name-only`) is either empty or exactly `sources/news/2018-10-30_arabnews-sponsored_emirates-biometric-path.md`. No other file differs in any commit.
- S07 changed in **40** commits. It is present but unchanged in 11 more, which are the post-cut-back versions. The 40 changed commits cover **4** distinct original versions, each mapped to exactly one new version:

| Original blob | Commits | New blob | Original lines / words | New lines / words |
|---|---|---|---|---|
| `eac8c43` | 1 | `dcfe9d0` | 51 / 524 | 43 / 346 |
| `b431ee3` | 36 | `67e6f29` | 52 / 540 | 44 / 362 |
| `247a6fa` | 2 | `1d87977` | 40 / 560 | 40 / 386 |
| `9cb313f` | 1 | `443be63` | 40 / 604 | 40 / 430 |

- **Retained lines.** I tested every line of each new version. Each one is either byte-identical to a line of the original version, a lone `[…]`, blank, or an original line cut short with ` […]` appended. In every version, only two lines are of the cut-short kind:
  - The Smart Tunnel line keeps its first sentence verbatim ("…was launched on Oct. 10.") and then adds ` […]`.
  - The Al-Redha line keeps "Adel Al-Redha, Emirates' executive vice president and chief operations officer, said:" verbatim and then adds ` […]`.

  The header table, Notes, the Emirates "biometric path" and face-and-iris paragraphs, and the closing GDRFA quotation are unchanged. Retained lines keep their original order. These retained passages match the current file at `b45b15b`.
- Whole paragraphs removed: "The latest biometric equipment…" and "Once its internal tests…".
  - In `247a6fa` and `9cb313f`, which had no omission marks, each was replaced by one `[…]`. The line count stays at 40.
  - In `eac8c43` and `b431ee3`, which already had `[…]` between every paragraph, each was removed together with its neighbouring separator. Adjacent marks therefore collapse into one, and there are 8 fewer lines. Collapsing them is reasonable, but it is not literally "replaced by […]".
- **Minor observation: the header notes no longer describe the rewritten content.** The brief requires the retained header lines to stay identical, so they now contradict the rewritten versions:
  - In `247a6fa` and `9cb313f`, Processing still reads "seven consecutive paragraphs; nothing omitted between them".
  - In `9cb313f`, Tier still says "this file in effect holds the full text of a short sponsored release".

  The rewritten files hold about three paragraphs with omission marks. HISTORY_REWRITE.md explains the cleanup in general terms but does not warn readers about these stale notes. Someone browsing the public history could read them as admitting that the full text is published. This does not affect copyright; it is about accuracy.

### 5. Tips — PASSED

`git diff b45b15b c4c9c09` lists exactly two files, both added: `HISTORY_REWRITE.md` and `history-commit-map.tsv`. Every other path is identical.

### 6. HISTORY_REWRITE.md — FOUND (1 should-fix, 3 minor)

Confirmed accurate:

- One file was rewritten.
- 4 historical versions, in 40 commits.
- All 57 commits on all 10 branches are kept, in the same order and parent structure.
- Messages, authors and dates are identical. Committer fields are identical too.
- Every commit is identical apart from that one file. That holds for trees; the signatures were removed, which the document discloses.
- The latest files equal `b45b15b` apart from the two added files.
- Every original commit was signed (57/57 carry `gpgsig`).
- All 57 IDs changed, including commits from before S07 existed.
- Commit IDs quoted in messages are the original IDs. Messages are byte-identical, which is consistent with `--preserve-commit-hashes`: that option stops filter-repo rewriting hash references in messages.
- `github-initial-readme` holds GitHub's README commit.

Issues:

- **Should-fix: the final line makes a claim that was not true when it was written.** It says: "This copy was checked by a separate session before any publication decision (see the `verify/` branches or the author's records)." When committed, no such check existed. The copy's `verify/` branches are the original's case-verification branches and contain nothing about this rewrite. This report sits only in the **original** repository, on `verify/clean-copy-check-2026-12-16`, and a public reader cannot see it. Change the line to name this check: its date, its outcome, and that the report is held in the private original. Or remove the line.
- **Minor: "(the date of this copy)" after `b45b15b`.** `b45b15b` is a commit, not a date. This looks like a drafting slip, for example "the state of this copy" or "as of this copy".
- **Minor: "Rewriting history cannot keep those signatures".** True of the original signatures. The rewritten commits could have been re-signed with new signatures, as `c4c9c09` was. The document could say they were not re-signed.
- **Minor: "replaced with the omission mark […]".** In two of the four versions, each removed paragraph was dropped together with an adjacent existing `[…]` rather than replaced (see check 4). The document also does not mention that the retained header notes in two versions still describe the pre-cleanup text (see check 4).
- **Not checked:** the backup bundle's SHA-256 (`86dca007…`). I do not have the bundle.

### 7. Visibility — PASSED

`gh api` returned:

- `rs6084a/CaseStudy`: `private=true`, `visibility=private`
- `rs6084a/CaseStudy-public`: `private=true`, `visibility=private`

### 8. `sources/private/` — PASSED

- `git log --all -- sources/private` returns 0 commits in both repositories. In each clone, `--all` also included the other repository's fetched refs.
- In both repositories, a scan of every path touched in every commit (`git log --all --name-only`) finds 0 paths under `sources/private`.
- The original's `.gitignore` line 60 lists `sources/private/`.

### Extra: old objects on the copy's GitHub remote — PASSED

A history rewrite can leave old objects fetchable by SHA on GitHub. I tested two objects through the GitHub API:

- **Copy:** the original `main` commit `b45b15b…` and the full-text S07 blob `b431ee3…` (in 36 commits) both return **404**. The commits endpoint answers "No commit found for SHA".
- **Original (positive control):** both objects are found (commit SHA returned; blob size 3610 bytes).

The objects are therefore not on the copy's remote under those IDs. I tested only these two objects, not all 57 commits and 4 blobs.

---

## Findings, ranked

**Critical:** none.

**Should-fix**
1. The final line of HISTORY_REWRITE.md claims a separate-session check whose evidence a public reader cannot find, and it points to the `verify/` branches, which hold no such check. Change it to name this report and where it is kept, or remove it. (Check 6)

**Minor**
2. Historical S07 header notes in `247a6fa` → `1d87977` and `9cb313f` → `443be63` still say "seven consecutive paragraphs; nothing omitted" and "in effect holds the full text". HISTORY_REWRITE.md does not warn readers that these notes describe the removed text. (Checks 4, 6)
3. "(the date of this copy)" next to a commit ID. (Check 6)
4. "cannot keep those signatures": the commits could have been re-signed; the document could simply say they were not. (Check 6)
5. "replaced with the omission mark": in two versions, removed paragraphs were collapsed into an existing mark. (Checks 4, 6)

**Out of scope, for the author's judgment:** some phrases from the same Emirates statement also appear in the Gulf News source and the research brief. A different 2020 press release shares some wording. These files are unchanged from the original's `main`, and I did not assess whether they are excerpts.

**Verdict:** as far as these eight checks (plus the object-reachability spot check) go, the cleaned copy no longer contains the full S07 article in any reachable commit. It otherwise faithfully reproduces the original's history. It is fit to be made public once the should-fix wording in HISTORY_REWRITE.md is corrected, which is a new commit on the copy that should get its own short re-check. Whether to publish remains the author's decision.
