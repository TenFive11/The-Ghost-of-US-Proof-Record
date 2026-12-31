# The Ghost of US: Bitcoin Timestamp Proof Record

> **Corrected public copy, December 31, 2026.** This copy sits beside the original `README.md`, which is kept unchanged. In this copy the book's pen-name byline is replaced with a neutral description, and pen-name account references are removed. All hashes and proof references are unchanged.

**Author:** Joshua Endsley Klein (ORCID 0009-0005-3361-6930)

## What it is

This archive is the proof record for The Ghost of US (Reader's Edition, pre-release proof of November 20, 2026). It holds the SHA-256 hash list of the stamped book files and their Bitcoin OpenTimestamps proofs. No book text is included, because the book is sold commercially.

## How to read it

`SHA256SUMS.txt` lists the SHA-256 of each stamped book file. `SHA256SUMS_corrected_2026-12-31.txt` is a corrected copy of that list in which one bundle is listed under a neutral file name. `PROOFS.md` lists each proof file and its Bitcoin block.

## Contents

- `LICENSE.md`
- `SHA256SUMS.txt`
- `SHA256SUMS_CURRENT_RELEASE_2026-12-30.txt`
- `SOURCE_LEDGER_2026-12-30.md`
- `proofs/PROOFS.md`
- `proofs/SHA256SUMS.txt.ots.base64`
- `proofs/The_Ghost_of_US_Readers_Edition_extracted_text.txt.ots.base64`
- `proofs/The_Ghost_of_US_Readers_Edition_pre-release_proof_2026-11-20.pdf.ots.base64`
- `proofs/ghost_of_us_contrast_analysis.md.ots.base64`

## License

**Research / Proof-Only Public Release (No Commercial License).**

This repository contains only SHA-256 checksums, provenance records, and Bitcoin OpenTimestamps proofs for *The Ghost of US*. **No book text is included.** *The Ghost of US* is All Rights Reserved by Joshua Endsley Klein. See `LICENSE.md`.

- **Contact:** `joshua.endsley.klein@gmail.com` (replies not guaranteed)
- **Author & Publications:** Joshua Endsley Klein — [joshuaendsleyklein.substack.com](https://joshuaendsleyklein.substack.com) | ORCID [0009-0005-3361-6930](https://orcid.org/0009-0005-3361-6930)

## Proof

SHA-256 of the stamped files, with the Bitcoin blocks that confirm each stamp:

| Stamped file | SHA-256 | Bitcoin blocks |
| --- | --- | --- |
| `SHA256SUMS.txt` | `d6ce7d79fe6b442b0c09bd5da83617f122d23d754119f41c2f5b3dceefd09ff4` | 982122, 982123, 982146 |
| `The_Ghost_of_US_Readers_Edition_extracted_text.txt` | `ee5ddf90f48123ee17e39d21590bd5e1c59f62a5e119b772064582c89573b17e` | 982103, 982104, 982146 |
| `The_Ghost_of_US_Readers_Edition_pre-release_proof_2026-11-20.pdf` | `6fe1b8f6254626b0fd3b31e254d000454ffe8219e9b12af389be6afdc3636fe9` | 982103, 982104, 982146 |
| `ghost_of_us_contrast_analysis.md` | `2de26e2178857d951735e9de08540b46406683246222b00349c68f80d3a0e54f` | 982103, 982104, 982146 |

The Bitcoin OpenTimestamps proof files (`.ots`) are in `proofs/` as Base64 text copies. `proofs/PROOFS.md` explains how to restore and verify them.

## Previous Reader's Edition EPUB after subtitle change — December 30, 2026

Subtitle: **We Come Apart: Secondary Worlds, Unbundling, and the American Counter-Myth**.

This is an additional proof-only record. The November 20, 2026 proofs above remain unchanged. No book text is included.

| Stamped file | SHA-256 | Proof file | Bitcoin blocks |
| --- | --- | --- | --- |
| `The_Ghost_of_US_Readers_Edition.epub` | `810bc9fe5beeced6bc482b60409a8a97195bdd0e9a779c889bd6305f8de926cf` | `proofs/The_Ghost_of_US_Readers_Edition.epub.2026-12-30_subtitle.ots.base64` | Pending Bitcoin confirmation (fresh stamp Dec 30, 2026 9:57 AM ET) |

SHA-256 of the decoded `.ots` proof: `c55025a5264712dec2c463bde7c62a811650e362b75ad89b9ae63f361aab1cac`.

## Previous Reader's Edition EPUB after byline change — December 30, 2026

Author: **the author's pen name**. Subtitle: **We Come Apart: Secondary Worlds, Unbundling, and the American Counter-Myth**.

This is an additional proof-only record. Earlier proofs remain preserved. No book text is included.

| Stamped file | SHA-256 | Proof file | Bitcoin blocks |
| --- | --- | --- | --- |
| `The_Ghost_of_US_Readers_Edition.epub` | `3252361c4cc01dcff3b72246ab8cfab5d169755229bac8e942e81b70f1fce0c6` | `proofs/The_Ghost_of_US_Readers_Edition.epub.ots.base64` | Pending Bitcoin confirmation (fresh stamp Dec 30, 2026 10:09 AM ET) |

SHA-256 of the decoded `.ots` proof: `001a898d44c770a91f6a650e7acd4e67c860334d9ab895ca589d88cd2c91c26c`.

## Previous Reader's Edition EPUB after final audit pass — December 30, 2026

Author: **the author's pen name**. Subtitle: **We Come Apart: Secondary Worlds, Unbundling, and the American Counter-Myth**.

This is an additional proof-only record of the final release EPUB after the citation corrections (Kerouac, Sturgis as an attributed source conflict, Gandhi/Champaran, Jacquard). Earlier proofs, including the November 20, 2026 proofs above, remain preserved. No book text is included.

| Stamped file | SHA-256 | Proof file | Bitcoin blocks |
| --- | --- | --- | --- |
| `The_Ghost_of_US_Readers_Edition.epub` | `03545d474711e9bc986373f276988dd3c93f9eb45467ecf99e595af039aff5ce` | `proofs/The_Ghost_of_US_Readers_Edition.epub.2026-12-30_final_audit.ots.base64` | Pending Bitcoin confirmation (fresh stamp Dec 30, 2026, final audit pass) |
| `The_Record_Public_Copy.epub` | `e297542e0481281e707c0af4e8eedabfdea5df922fd1f9b1b0b36c5bf2ff5a16` | listed in `SHA256SUMS_2026-12-30_before_title_byline.txt` | Pending Bitcoin confirmation (fresh stamp Dec 30, 2026, final audit pass) |
| `SHA256SUMS_2026-12-30_before_title_byline.txt` | `fac0b87884a318ed6fe79da8036320b501e22b6f456a15f93350e171a7031542` | `proofs/SHA256SUMS_2026-12-30_before_title_byline.txt.ots.base64` | Pending Bitcoin confirmation (fresh stamp Dec 30, 2026, final audit pass) |

SHA-256 of the decoded final-audit EPUB `.ots` proof: `120ac52022780f8f4b30cda8ef1600b380166f5da65ed7b56d35dd8c2016f804`.

## Final Reader's Edition EPUB — December 30, 2026

The printed title page and the EPUB metadata now both credit **the author's pen name**. Earlier proofs remain preserved. This final EPUB's proof is `proofs/The_Ghost_of_US_Readers_Edition.epub.2026-12-30_final.ots.base64`. No book text is included.

| Stamped file | SHA-256 |
| --- | --- |
| `The_Ghost_of_US_Readers_Edition.epub` | `bb7e257d99335983d2109d1620b5dcefb848ad6f123f21754e7f27eb079743a8` |
| `The_Record_Public_Copy.epub` | `e297542e0481281e707c0af4e8eedabfdea5df922fd1f9b1b0b36c5bf2ff5a16` |
| `SHA256SUMS_CURRENT_RELEASE_2026-12-30.txt` | `18f07900b1c18cff79417f031ed0e6b0a2bdc751134aa0ee9038c9d36b2b87e3` |

Fresh proofs are pending Bitcoin confirmation.

## Zenodo

Zenodo DOI: [10.5281/zenodo.25803077](https://doi.org/10.5281/zenodo.25803077)
