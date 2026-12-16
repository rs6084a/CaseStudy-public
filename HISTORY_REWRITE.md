# About this repository's history

This repository is a **cleaned copy** of the private repository `rs6084a/CaseStudy`, made on 16 December 2026 at the author's instruction. The original stays private and unchanged. It is the authoritative record, with the original commit IDs and signatures.

## Why a cleaned copy

Source S07 is a short sponsored article (Arab News, 30 October 2018, "Emirates unveils first integrated 'biometric path'", labelled corporate and sponsored content; <https://www.arabnews.com/node/1396696/corporate-news>). The author's rule is that the repository holds only verbatim **excerpts** of copyrighted sources. Earlier versions of the S07 file, however, held the whole article body. On 16 December 2026 the current file was cut back to the passages the case relies on, but the full text remained in older commits. This copy removes it from those older versions so the history can be made public.

## What changed, and nothing else

- **One file:** `sources/news/2018-10-30_arabnews-sponsored_emirates-biometric-path.md`.
- **Four historical versions** of that file, appearing in **40 commits**, were rewritten. The passages the case documents do not use were removed and marked with the omission mark […]. Where a version already had […] between every paragraph, the removed paragraph and its neighbouring mark were merged into a single […]. The attribution, URL, sponsored-content labels, retained excerpts and all other lines are unchanged.
- **Stale notes in two old versions.** Because the header lines were deliberately left as written, two rewritten versions still contain notes describing the file as it was before this clean-up: "seven consecutive paragraphs; nothing omitted between them" (two versions) and "this file in effect holds the full text of a short sponsored release" (one version). In this copy those notes are out of date. The files now hold only the excerpts.
- **All 64 commits** on all 13 branches of the original are kept, in the same order, with the same commit messages, authors and dates. Every commit's content is identical to its original except for that one file (the signatures differ; see below). The verification branches (`verify/…`) are included, with their reports unchanged.
- **The latest files are identical** to the original repository's `main` at commit `0b7544c`, apart from the two files added in this copy's last commit.
- Done with `git filter-repo` using a content callback limited to the S07 file, with `--preserve-commit-hashes` so commit messages were not altered.

## Why every commit ID is different and commits show as unsigned

- Every commit in the original was digitally signed. Rewriting a commit invalidates its original signature, and the rewritten commits were **not re-signed**. **GitHub will show them without a "Verified" badge.** This affects the signatures only; content, messages, authors and dates are as listed above.
- A commit's ID depends on its signature and on its parent's ID. So all 64 IDs changed, including commits made before S07 existed.
- **Commit IDs quoted in files and commit messages are the original IDs.** For example, the verification reports refer to `aa089a0` (the commit checked by the formal `/verify-all`). Use `history-commit-map.tsv` to translate: it lists each original ID, the new ID, the date and the subject. The original IDs can be checked directly in the private original repository.

## Checks of this copy

- A separate session checked an earlier sync of this copy (to original commit `b45b15b`) on 16 December 2026. All content checks passed: the full article was absent from every commit; branches, commit map, metadata and content matched; both repositories were private. It found one should-fix point and three minor points in an earlier version of this note, and the stale header notes described above. Its report, `clean-copy-check-report-2026-12-16.md`, is on the branch `verify/clean-copy-check-2026-12-16` in this copy.
- This note was then corrected and the copy re-synced to original commit `b5e0ee7`. A second separate session re-checked that sync on 16 December 2026: all six checks passed, the earlier points were fixed, and it found no critical or should-fix issues. Its report, `clean-copy-recheck-report-2026-12-16.md`, is on the branch `verify/clean-copy-recheck-2026-12-16` in this copy. It noted three minor points: two wording points in this note, since corrected, and that `research-brief-2026-12-14.md` quotes about 29 words of the removed passage, with attribution; whether that stays is left to the author.
- The copy was last synced to original commit `0b7544c` (the author's signed verification pledge) to include that report, the final records and the signed pledge. This last sync and the two wording corrections were checked by Claude's own scripts only, not by a separate session.

## Other notes

- GitHub's automatic first commit in this repository (a one-line README) is kept on the branch `github-initial-readme`.
- A private backup of the original, full history (git bundle, SHA-256 `86dca0075b570b44e2fddd0754115631b6c5c573f75b2de2b5dc67a144819fbf`, taken at `b45b15b`) is held by the author. The private original itself remains the complete record.
