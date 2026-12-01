# Problem 061: Queen Lovisa Ulrika of Sweden — Unread 1764 Royal Court Cipher (`K 259`)

| Field | Value |
|---|---|
| **Status** | `SOLVED (Proven)` — see [SOLUTION.md](./SOLUTION.md) |
| **Importance** | `4/5 — High` |
| **Why It Matters** | Secret political correspondence between Swedish envoy C. W. von Düben and Queen Lovisa Ulrika during Sweden's Age of Liberty (1764–1765). |
| **Category** | Historical Cipher |
| **Era** | January 1764 (volume spans 1764–1765) |
| **Region** | Abborfors, Finland / Stockholm, Sweden |
| **Repository** | Riksarkivet, Kungliga arkiv, Drottning Lovisa Ulrika (`SE/RA/710003/02/008/b/K 259`, images `85–89` & `118–124`) |
| **Access** | Open (Swedish Riksarkivet Digitized Scans) |
| **Primary Source** | [https://sok.riksarkivet.se/arkiv/2irhTz3D4YH9EMiS4a9pL2](https://sok.riksarkivet.se/arkiv/2irhTz3D4YH9EMiS4a9pL2) |

## Resolution Summary

- **System B (`Chiffer n:o 2`, images 118–124, Cyphersolver Entry #450):** Solved in November 2026 by **Brice Dudout** (`dbourdeau/cyphersolver`, `targets/duben1764/dudout/`).
- **System A (`Chiffer n:o 1`, images 87–89, Cyphersolver Entry #1616 — last completely unread cipher in `K 259`):** **Cracked in [SOLUTION.md](./SOLUTION.md).**
  - Images [`A0073297_00087`](https://sok.riksarkivet.se/bildvisning/A0073297_00087)–[`A0073297_00089`](https://sok.riksarkivet.se/bildvisning/A0073297_00089), previously marked *"not system A... no clear identified, unread"*, are proven to be **System A written in Swedish** with superscript umlauts (`"`) and rings (`°`) placed directly over the numeric code groups.
  - Pages `87L`–`88R` (line 12) match the Swedish clear copy *"Nyheter från Finland"* ([`A0073297_00085`](https://sok.riksarkivet.se/bildvisning/A0073297_00085)–[`00086`](https://sok.riksarkivet.se/bildvisning/A0073297_00086)) and recover the dropped name **Ehrensvärd** (`"med det i längden. Ehrenswärd, Rappe och Boije..."`) that caused a 2-name / 3-ordinal copyist error on p. 85.
  - The final **303 code groups (`88R.12b`–`89R.05`)**, which have **no surviving clear text** (p. `86R` breaks off mid-sentence with a comma), are deciphered in full for the first time — revealing Sveaborg commandant **Carl Björnberg's** outburst over the Order of the Sword, **Berndt Otto Stackelberg's** late-1763 precedent, praise of **Colonel Fredrik Carl Sinclair's** influence in Finland, and the previously unknown place-and-date signature **`Aborfors den 5 Januarii`** (5 January 1764).

See **[SOLUTION.md](./SOLUTION.md)** for the full line-by-line transcription, Swedish & English text, six cropped Riksarkivet scans in [`evidence/`](./evidence/), unmodified French `key_c02` held-out & 500-trial Monte Carlo control statistics, and independent historical corroboration.
