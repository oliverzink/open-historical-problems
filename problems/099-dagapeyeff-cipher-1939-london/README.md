# Problem 099: The D'Agapeyeff Cipher (London, 1939)

| Field | Value |
|---|---|
| **Status** | `OPEN` |
| **Importance** | `4/5 — High` |
| **Why It Matters** | Unsolved 395-digit numeric challenge cipher published in 1939 and dropped from later editions after d'Agapeyeff reportedly forgot how he encrypted it. |
| **Category** | Historical Cipher |
| **Era** | 1939 |
| **Region** | London, United Kingdom |
| **Repository** | Alexander d'Agapeyeff, *Codes and Ciphers* (1st ed., Oxford Univ. Press, 1939) |
| **Access** | Open (full 395-digit ciphertext widely published) |
| **Primary Source** | [https://en.wikipedia.org/wiki/D%27Agapeyeff_cipher](https://en.wikipedia.org/wiki/D%27Agapeyeff_cipher) |

## The Mystery

Printed at the end of the 1939 first edition of cartographer Alexander d'Agapeyeff's *Codes and Ciphers*, this 395-digit (79 five-digit groups) challenge cipher has resisted every cryptanalytic attack for over 85 years. Statistical anomalies—especially the 14×14 structure and digram distributions—suggest a polybius-square plus transposition or possible printing/encoding error, yet no valid plaintext has ever been recovered.

## Known Clues

- Exact 395-digit ciphertext begins `75628 28591 62916 48164 91748 58464 74748 28483 81638 18174 ...`.
- Odd-positioned digits come strictly from `{6, 7, 8, 9, 0}` and even-positioned digits strictly from `{1, 2, 3, 4, 5}`, producing **197 coordinate pairs** (plus 1 trailing unpaired digit, or 196 = 14×14 pairs if 3 digits are corrupt/null)—strongly pointing to a 5×5 Polybius grid (`6–0` × `1–5`) combined with columnar/grid fractionation or transposition (and possible authorial enciphering error).

## Suggested Investigation Strategy

1. Test automated hill-climbing and simulated-annealing solvers across Polybius + transposition variants, systematically allowing 1–3 single-digit typographical errors.
2. Verify any proposed plaintext against the exact methods described in d'Agapeyeff's own 1939 book.

## Verification Standard

To mark this problem **SOLVED**, follow the criteria in [METHODOLOGY.md](../../METHODOLOGY.md):
1. Primary-source screenshots (`evidence/`) and/or exact verbatim quotes with folio/page citations and clickable links.
2. Independent external primary-source corroboration with direct citations and links.
3. Explicit elimination of plausible alternative candidates (or complete, reproducible decryption across independent passages).
4. Prior-art verification confirming the solution is new or properly crediting earlier work.
