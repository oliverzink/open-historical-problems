# Proof Criteria & Research Standards

Anyone can claim an anonymous diary belongs to a plausible-sounding name. For this repository to work like a serious catalog of open historical problems, every proposed solution has to stand up to independent verification.

This document sets the bar for marking a problem **Solved**, what a `SOLUTION.md` must include, and how problems are ranked by impact.

---

## What Counts as a Proof

To move a problem from `OPEN` to `SOLVED` (whether identifying an anonymous author, naming an unknown vessel, identifying a historical culprit, or decrypting a cipher), a submission in `problems/<id>-<slug>/SOLUTION.md` must satisfy **all five** criteria:

### 1. Direct Evidence from the Primary Source (Screenshots or Verbatim Quotes + Links)
Every internal clue used in the argument must be verifiable directly against the manuscript or artifact:
- **Screenshots / image crops** saved in `problems/<id>-<slug>/evidence/` and embedded inline in `SOLUTION.md`, **and/or**
- **Exact verbatim transcriptions** quoting the original spelling, punctuation, and page/folio number.
- **Direct link** to the digitized scan, IIIF image, or catalog entry where any reader can inspect that exact page.

### 2. Independent External Corroboration (With Direct Source Links)
Internal manuscript clues alone are rarely enough. You must anchor the identification in at least **one independent external primary record** (ideally two or more):
- Official vital records, census schedules, U.S. Customs crew manifests, ship arrivals, probate files, deeds, city directories, published memoirs, contemporary newspapers, or archival cipher keys.
- Include the **exact citation** (author, title, year, volume, page/folio, record ID) and a **clickable URL** wherever an online copy exists.

### 3. Explicit Elimination of Alternatives
Showing that Candidate A *fits* is only half a proof. You must also rule out the other plausible people in the same circle:
- **Closed sets** (ship rosters, passenger lists, military companies, family households): account for every other plausible candidate—especially siblings, spouses, officers, or traveling companions—using third-person references, age/rank mismatches, or biographical conflicts.
- **Open sets** (anonymous local diaries or culprits): explain why the intersection of clues (e.g., dual memberships, exact property boundaries, provenance trail, dates) uniquely isolates one individual.

### 4. Provenance Check (When Relevant)
If a manuscript ended up in an unexpected archive (for instance, a Maine town diary sitting in a Massachusetts historical society, or a British aristocrat's diary in North Carolina), trace or note how it got there if possible. Provenance often settles the last doubt between close relatives.

### 5. Prior-Art Verification
Before claiming a new solve, search the archive catalog, call number, and candidate's name to confirm whether someone else has already published the attribution or decipherment. If an earlier attribution exists, cite it clearly instead of claiming a new discovery.

---

## Status Tiers

| Status | Meaning |
|---|---|
| `SOLVED (Proven)` | Multiple independent lines of evidence (e.g., cover initials/signatures, official records, third-person elimination of all plausible alternatives, and provenance) converge uniquely on one person, vessel, or plaintext. |
| `SOLVED (High Confidence)` | Every other member of a closed candidate set is eliminated and the remaining candidate is corroborated by independent contemporary records, even if an offline physical check (such as a handwriting comparison in an undigitized archive) remains desirable. |
| `IN_PROGRESS (<Reason>)` | Substantial primary-source narrowing, catalog date/provenance correction, or partial identification is documented in `RESEARCH.md` or `README.md` (`Blocked - Gated`, `Swapped Scans`, `Husband Proven`, `Date Corrected`, `Narrowed`), along with the exact remaining record needed to finish the proof. |
| `OPEN` | Digitized or publicly accessible problem with no known attribution or decipherment; ready for investigation. |
| `OPEN (Gated - Browser Needed)` | Digitized online behind an institutional anti-bot challenge, login wall, or interactive viewer requiring manual browser access. |

---

## Impact / Importance Scale

Every problem carries a `1–5` historical importance score in its `README.md` and in [PROBLEMS.md](./PROBLEMS.md):

- **`5/5 — Major`**: National or international diplomacy, pivotal military/political events, or major historical figures.
- **`4/5 — High`**: Wartime campaigns, major scientific/industrial archives, rare cultural or ethnographic witnesses, or significant national collections.
- **`3/5 — Notable`**: Detailed interstate travelogues, distinctive social/religious observations, double mysteries (unknown ship + author), or multi-decade commercial records.
- **`2/5 — Local`**: Community history, individual family letters, dual-voyage maritime keeper attributions, and specialist records.

---

## Submission Checklist for a `SOLUTION.md`

Before opening a pull request or marking a problem solved, verify:
- [ ] Primary-source screenshots (`evidence/`) and/or verbatim quotes included with exact folio/page numbers.
- [ ] Direct clickable URLs to both the primary manuscript and every corroborating external record.
- [ ] Explicit table or section ruling out plausible alternative candidates.
- [ ] Clear distinction between what is directly proven and any remaining minor uncertainties.
- [ ] Updated status in `problems/<id>-<slug>/README.md` and [PROBLEMS.md](./PROBLEMS.md).

---

## Useful Open Archival Sources

A few fast, open endpoints that work well for primary-source triangulation without paywalls:
- **Internet Archive IIIF & Full Text:** `https://iiif.archive.org/iiif/<id>$<page>/full/1200,/0/default.jpg` (or cropped regions via `/pct:<x>,<y>,<w>,<h>/1400,/0/default.jpg`), metadata at `https://archive.org/metadata/<id>`, and printed-book OCR at `https://archive.org/download/<id>/<id>_djvu.txt`.
- **American Offshore Whaling Crew Lists (`whalinghistory.org`):** Open search across 186,870+ crew entries via `https://whalinghistory.org/crew/crewlist-jsonp.php` (especially effective for dual-voyage logbooks, where intersecting two crew rosters immediately narrows the keeper to 1–3 names).
- **BnF Gallica IIIF:** `https://gallica.bnf.fr/iiif/ark:/12148/<ark>/f<page>/full/1200,/0/native.jpg`.
- **U.S. National Archives (NARA):** `https://catalog.archives.gov/id/<naId>`.
- **Historical Ciphers:** [`dbourdeau/cyphersolver`](https://github.com/dbourdeau/cyphersolver) and the DECODE database (`de-crypt.org`).
