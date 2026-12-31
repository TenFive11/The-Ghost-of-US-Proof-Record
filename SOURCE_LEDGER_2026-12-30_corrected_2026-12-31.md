# Pre-Release Citation & Verification Source Ledger

> **Corrected public copy, December 31, 2026.** This copy sits beside the original `SOURCE_LEDGER_2026-12-30.md`, which is kept unchanged. In this copy the book's pen-name byline is replaced with a neutral description, and pen-name account references are removed. All hashes and proof references are unchanged.

**Date:** December 30, 2026 (America/New_York / EST)
**Works Covered:**
- *The Ghost of US* (Reader's Edition EPUB — Author: the author's pen name; Subtitle: `We Come Apart: Secondary Worlds, Unbundling, and the American Counter-Myth`)
- *The Ghost of US: The Record (Public Copy, 2026-12-28)* (EPUB, Markdown, PDF — Zenodo Record 12)
- *The Ghost of US (Reader's Edition): Bitcoin Timestamp Proof Record* (Proof-only — Zenodo Record 13; no book text included)

---

## 1. Converged Quorum Citation Fixes (Sentence-Level Ledger)

### 1.1 Jack Kerouac's 1940 Columbia Football Injury
- **Location:** *The Ghost of US* (`EPUB/text/sec060.xhtml`, body & `note-46-3`). *(Not present in the public Record excerpt.)*
- **Previous text:** "In the fall of 1940, in a freshman game against Princeton, Kerouac broke his right tibia.†"
- **Corrected text:** "In the fall of 1940, on 18 October, in a freshman game against St. Benedict’s Prep, Kerouac broke his leg."
- **Verified sources (HTTP 200):**
  - *Columbia Daily Spectator* (Oct. 8, 2023): https://www.columbiaspectator.com/sports/2023/10/08/before-the-beats-jack-kerouacs-time-on-the-columbia-football-team
  - *The New Yorker* (2012): https://www.newyorker.com/news/sporting-scene/football-and-the-fall-of-jack-kerouac
  - Columbia University Libraries, *Roar, Lion, Roar: Jack Kerouac*: https://exhibitions.library.columbia.edu/exhibits/show/roar-lion-roar/people/1940/kerouac

### 1.2 First Sturgis Motorcycle Rally (1938) — Attributed Source Conflict
- **Locations:** *The Ghost of US* (`EPUB/text/sec059.xhtml`); *The Record* EPUB (`EPUB/text/ch058.xhtml`); *The Record* Public Markdown & PDF. *(Archival checklist quotation in `ch080.xhtml` preserved as historical record.)*
- **Previous text:** "begun at Sturgis in 1938 with nineteen racers and about eighty people watching,†"
- **Corrected text:** "begun at Sturgis in 1938 (accounts differ: the City of Sturgis rally history records nine racers and about two hundred spectators, while other accounts cite nineteen racers and about eighty watching),"
- **Verified source (HTTP 200):**
  - City of Sturgis Motorcycle Rally History: https://www.sturgismotorcyclerally.com/history/

### 1.3 Mohandas Gandhi's Arrival in Champaran & the Champaran Agrarian Act
- **Locations:** *The Ghost of US* (`EPUB/text/sec043.xhtml`, body & `note-32-7`); *The Record* EPUB (`EPUB/text/ch045.xhtml`, body & `fn2`); *The Record* Public Markdown & PDF.
- **Previous text:** "On 17 April 1917 Mohandas Gandhi arrived in Champaran.†" and "Champaran Agrarian Act of 1917"
- **Corrected text:** "On 15 April 1917 Mohandas Gandhi arrived in Motihari, in Champaran." and "Champaran Agrarian Act of 1918", with note citing Bihar and Orissa Act 1 of 1918 and noting the secondary account's 17 April / 1917 dating.
- **Verified sources (HTTP 200):**
  - Indian Culture Portal, Government of India (*Champaran Satyagraha and Champaran Agrarian Act*): https://www.indianculture.gov.in/digital-district-repository/district-repository/champaran-satyagraha-and-champaran-agrarian-act
  - Gandhi Research Foundation (*Champaran Satyagraha*, secondary account noted in footnote): https://www.mkgandhi.org/articles/champaran-satyagraha.php

### 1.4 Joseph-Marie Jacquard's Loom & Punched-Card Attachment
- **Locations:** *The Ghost of US* (`EPUB/text/sec065.xhtml`, `EPUB/text/sec085.xhtml` `errata-n23`); *The Record* EPUB (`EPUB/text/ch064.xhtml`, `EPUB/text/ch111.xhtml` `errata-n23`); *The Record* Public Markdown & PDF. *(Historical erratum quotation in `ch112.xhtml` preserved verbatim.)*
- **Previous text (body):** "Joseph-Marie Jacquard, who had worked as a drawboy himself, made his attachment public in 1802.†"
- **Corrected text (body):** "Joseph-Marie Jacquard demonstrated his loom in 1801, and his card attachment was in commercial use by 1804." (drops unverified drawboy clause and aligns with the Record's own erratum dates).
- **Previous text (`n23`):** "Jacquard’s cards, made public in 1802 (Gross, 2015), are a way of controlling a loom, and a twill needs none."
- **Corrected text (`n23`):** "Jacquard demonstrated his loom in 1801 and his card attachment was in commercial use by 1804 (Computer History Museum, n.d.; Science Museum Group, n.d.; Gross, 2015 gives 1802), a way of controlling a loom, and a twill needs none."
- **Verified sources (HTTP 200):**
  - Computer History Museum (*1801: Punched cards control Jacquard loom*): https://www.computerhistory.org/storageengine/punched-cards-control-jacquard-loom/

---

## 2. Heir-Code Privacy Verification

- Zero heir names or initials appear in any public EPUB, public Record Markdown/PDF, KDP listing/checklist, or Zenodo 12/13 metadata. Public references use numeric heir codes (`15 18 11` / `6 18`). (Occurrences of *Finnegans Wake* refer exclusively to James Joyce's 1939 novel.)

## 3. Founding Charter Numbering Erratum (F-10)

- Staged in `02_02_madison_refutation/ERRATUM_FOUNDING_CHARTER_F10.md` (and the GitHub repo `Madison-Refutation`) documenting the §6.3 (`v0.5.1` → `v0.5.2`) and §3.2 (`§3.2.7` before `§3.2.2`) numbering discrepancies while keeping the certified PDF byte-identical.

## 4. Historical Anchor Preservation (November 18 & November 20, 2026)

- The **November 18, 2026 locked Review Edition** SHA-256 hashes recorded inside *The Record* (`88bf00bbe676e21f3a21fb0d846f4c18b23623c8e4f28ad3ce7ccba98a41d2bc` Markdown; `50132fefa73d1561f674d1d27103ad43d4ba2893e08365fb7a0b7ca951d1793d` PDF) are preserved unchanged as historical anchors.
- The **November 20, 2026 pre-release proof** hashes and confirmed Bitcoin OpenTimestamps proofs in Zenodo Record 13 (`SHA256SUMS.txt` and its `.ots` proofs, confirmed in Bitcoin blocks 982103, 982104, 982122, 982123, 982146) are preserved unchanged alongside the fresh December 30, 2026 final release EPUB proof.

## 5. Pre-Publish Link & Copy Verification Notes

- All 10 previously flagged dead reference URLs (F1–F10) are replaced with verified HTTP-200 live URLs, DOIs, or `web.archive.org` snapshots (including Seidel 1981 `10.2307/461912`).
- Private Patreon link removed from release copy; zero Threadless, `tripledogdare-llc.com`, or pen-name social account links in any staged release file.
- *The Record* EPUB copyright page correctly titles the work `The Ghost of US: The Record` / `Public Copy (prepared 28 December 2026)`.
- The Colorado Sun URL (`https://coloradosun.com/2022/04/01/rainbow-gathering-colorad-grand-county-arapaho/`) is verified NOT a typo — `colorad-` is The Colorado Sun's live published URL slug.
