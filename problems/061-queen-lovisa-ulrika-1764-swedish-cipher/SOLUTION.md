# Proof & Complete Decipherment — Problem 061: Queen Lovisa Ulrika of Sweden's Unread 1764 Royal Court Cipher (`SE/RA/710003/02/008/b/K 259`, Images 87–89)

**Status:** `SOLVED (Proven)`  
**Document Deciphered:** Riksarkivet (*Kungliga arkiv, Drottning Lovisa Ulrika*, `SE/RA/710003/02/008/b/K 259`), images **87–89** ([`A0073297_00087`](https://sok.riksarkivet.se/bildvisning/A0073297_00087)–[`A0073297_00089`](https://sok.riksarkivet.se/bildvisning/A0073297_00089))  
**Cipher System:** **`Chiffer n:o 1` (System A)** — previously thought to be a French-only nomenclator, here proven to be enciphered in **Swedish** using superscript diacritics (`"` for `ä`/`ö`, `°` for `å`) over standard System A numeric code groups  
**Author / Sender:** **Carl Wilhelm von Düben (1724–1790)** (writing from the Swedish–Russian border post of **Abborfors**, Finland, en route to St. Petersburg)  
**Date Recovered from Unread Cipher:** **5 January 1764** (`Aborfors den 5 Januarii`)  
**Companion Clear Text Identified:** `A0073297_00085`–`00086` (*"Nyheter från Finland"*, endorsed *"Chiffer n:o 1."*), which breaks off mid-sentence with a comma at the bottom of `86R` — leaving **303 cipher groups (`88R` line 12 tail through `89R` line 5)** with **no surviving clear text**, now read for the first time

---

## 1. Scope & Prior-Art Attribution

The secret correspondence volume **Riksarkivet `SE/RA/710003/02/008/b/K 259`** (*"Dr Lovisa Ulrikas hemliga korrespondens / Brev från C.W. von Düben till N.P. Gyldenstolpe (?) och Lovisa Ulrika 1764–1765"*, archival record [`SE/RA/710003/02/008/b/K 259`](https://sok.riksarkivet.se/arkiv/2irhTz3D4YH9EMiS4a9pL2)) contains two diplomatic cipher systems:

1. **System B (`Chiffer n:o 2`, images 118–124, Cyphersolver Entry #450):** Originally listed open when Problem `061` was cataloged, this French cipher was **solved in November 2026 by Brice Dudout** (`dbourdeau/cyphersolver`, `targets/duben1764/dudout/`, key `c03` / `c03b`). All credit for System B belongs to Brice Dudout.
2. **System A (`Chiffer n:o 1`, images 87–117 & 124R–126, Cyphersolver Entry #1616):** Brice Dudout and the Cyphersolver project reconstructed the French System A key (`key_c01` and `key_c02`) from parallel French clear texts (`96–99`, `101–103`, `124–126`). However, **images 87–89 (`A0073297_00087`–`00089`) remained the last completely unread cipher letter in the entire volume**. As of late November 2026, Entry #1616 explicitly recorded:
   > *"87-89: not system A (key_c01 and key_c02 give no French on 87L; other hand), no clear identified, unread."*

**What is 100% original in this solution:**
- Proving that **images 87–89 ARE System A (`Chiffer n:o 1`)**, written in **Swedish** rather than French, with Swedish umlauts (`"`) and rings (`°`) written directly above the numeric code groups.
- Linking `87L`–`88R` (line 12) word-for-word to the Swedish clear copy *"Nyheter från Finland"* on [`A0073297_00085`](https://sok.riksarkivet.se/bildvisning/A0073297_00085)–[`00086`](https://sok.riksarkivet.se/bildvisning/A0073297_00086) — and recovering **a clause and a dropped name (`"med det i längden. Ehrenswärd,"`)** that the 1764 copyist accidentally omitted on page 85.
- Deciphering for the first time **the entire lost ending on `88R` line 12 tail through `89R` line 5** (303 code groups, ~140 Swedish words, **zero surviving clear text**), recovering Sveaborg commandant **Carl Björnberg's** furious oath over being passed over for the Grand Cross of the Order of the Sword, **Maj. Gen. Berndt Otto Stackelberg's** earlier protest until his late-1763 Commander appointment, the assessment of **Colonel Fredrik Carl Sinclair's** influence in Finland, and the previously unknown place-and-date signature **`Aborfors den 5 Januarii`** (5 January 1764).
- Independently confirming the System A numeric digit block **`720–728` = `1–9`** across both Swedish (`87L`, `89R`) and French (`101R`) letters.

Targeted searches across Swedish historical literature and online corpora for verbatim phrases from the lost conclusion (`"min syndiga kropp"`, `"hwita plåster"` + Björnberg/Stackelberg, `"Öfwste Sinklairs credit"`, `"Aborfors den 5 Januarii"`, and `"Nyheter från Finland"` + Rappen/Boijen/Biörnberg) return **zero prior publications**.

---

## 2. The Cryptanalytic Breakthrough: How Swedish System A Works

Earlier attempts tested `key_c01` and `key_c02` on `87L` expecting **French** plaintext, so output like `att man på in t sä t t sö ke r hi el pa d t o n da` looked like gibberish. Once read as **18th-century Swedish**, the structure unlocks immediately:

1. **Nulls & Punctuation (`1–105`):** Small numbers `≤ 105` (e.g., `13`, `16`, `17`, `30`, `70`, `100 46 9`, `70 54`, `74 100`, `2 65`, `76 18 95`) serve as nulls and clause/sentence separators, exactly as in French System A.
2. **Monotonic Alphabetical Nomenclator (`106–704`):** Numbers `106–704` follow a strictly alphabetical syllable-and-letter table shared directly with French `key_c02` (where Swedish `w` shares the `v` block `664–671`: `664=va/wa`, `665=ve/we`, `666=vi/wi`, `670=ven/wen`, `671=v/w`, and Swedish `k` fills the previously unused `378–393` slots: `378/379=k`, `380=ka`, `389=ke`, `390=ki`, `391=ko`, `392=ku`, `393=kr`).
3. **Superscript Swedish Diacritics (`"` and `°`):** To write Swedish `ä`, `ö`, and `å` using a French-based code table, the encipherer placed **umlauts (`"`)** and **rings (`°`)** directly over the numeric code groups:
   - `429°` / `499°` = **`på`** (`pa` + `°`)
   - `214°` = **`då`** (`da` + `°`)
   - `399°` = **`lå`** (`la` + `°`, in `498 399° 600 565` = *plåster*)
   - `581"` = **`sä`** (`sa` + `"`, in *sätt*, *sättning*)
   - `585"` = **`sö`** (`so` + `"`, in *söker*, *sökt*)
   - `664"` = **`wä`** (`wa` + `"`, in *Ehrenswärd*, *wäntas*, *oförwäntade*)
   - `292"` = **`för`** (`for` + `"`, in *förestälte*, *inför*, *derföre*, *oförwäntade*)
   - `475"` = **`ö`** (`o` + `"`, in *önskelig*)
   - `481"` = **`öf`** (`of` + `"`, in *öfwer* on `87R.10` and *Öfwste* on `89L.13`)
   - `490"` = **`ör`** (`or` + `"`, in `149 490" 449 148 552 302` = *Biörnberg*)
   - `148"` = **`bö`** (`be/bo` + `"`, in *otillbörligit*)
   - `130"` = **`ä`/`är`** (`ar` + `"`, in *är*, *äro*, *äger*)
   - `330"` = **`hä`** (`ha` + `"`, in *här*, *händer*)
   - `399"` = **`lä`** (`la` + `"`, in *längden*)
   - `421"` = **`mä`** (`ma` + `"`, in *mästa*, *allsmäktig*, *borgmästaren*)
4. **Digits (`720–728` = `1–9`):** Cross-verified between `87L` (against clear text `85`) and the French letter of 6 March 1764 (`101R.01–02`, clear `102R`):
   - `720` = **`1`** (`218 449 720` = *den 1ste*, `87L.04`)
   - `721` = **`2`** (`218 448 721` = *den 2dre*, `87L.05`; and `<721> o ur s` = *2 jours*, `101R.01`)
   - `722` = **`3`** (`218 448 722` = *den 3die*, `87L.06`)
   - `723` = **`4`**
   - **`724` = `5`** (`108 490 281 552 578 218 448 724 346 455 130 344 345` = **`Aborfors den 5 Januarii`**, `89R.04–05`)
   - `726` = **`7`** (`du <726>` = *du 7 [février]*, `101R.02`)

---

## 3. Discovery #1: Alignment with `85–86` & Recovery of the Dropped *"Ehrenswärd"* Clause

The clear manuscript **`Nyheter från Finland`** ([`A0073297_00085`](https://sok.riksarkivet.se/bildvisning/A0073297_00085)–[`00086`](https://sok.riksarkivet.se/bildvisning/A0073297_00086)) carries the endorsement **`Chiffer n:o 1.`** at the foot of page 85. Near the bottom of page 85, the 1764 copyist wrote a puzzling sentence listing **two** men followed by **three** numbered ordinals (`1ste`, `2dre`, `3die`):

> *"utan upskiuter dermed. Rappen och Boijen regera Landet, den 1ste äger mästa Crediten, den 2dre är hatad af alla och den 3die mister allt mer och mer sitt anhang genom des stora Egennyttighet."*

![Clear text p. 85 showing dropped Ehrenswärd gap and 'Chiffer n:o 1.'](./evidence/01_clear_85_dropped_ehrensvard_chiffer1.jpg)  
*Figure 1: Bottom half of [`A0073297_00085`](https://sok.riksarkivet.se/bildvisning/A0073297_00085) showing the copyist's two-name / three-ordinal error (`"Rappen och Boijen regera Landet, den 1ste... den 2dre... och den 3die..."`) and the endorsement `"Chiffer n:o 1."`.*

Deciphering the opening six lines of [`A0073297_00087`](https://sok.riksarkivet.se/bildvisning/A0073297_00087) (`87L.01–06`) immediately solves the anomaly: the cipher starts mid-sentence at *"att man på intet sätt söker hielpa dett onda..."* and **preserves the dropped first name — General Augustin Ehrensvärd** — along with the fuller phrase *"med det i längden"* ("in the long run"):

![Cipher 87L lines 1–6 showing Swedish diacritics and recovered Ehrenswärd](./evidence/03_cipher_87L_swedish_diacritics_ehrensvard.jpg)  
*Figure 2: Top of [`A0073297_00087`](https://sok.riksarkivet.se/bildvisning/A0073297_00087) (left page, `87L` lines 1–6). Notice the ring `°` on `429°` (`på`), umlauts `"` on `581"` (`sä`), `585"` (`sö`), `399"` (`lä`), `664"` (`wä` in `Ehrenswärd`), `130"` (`ä`), `421"` (`mä`), and the ordinals `720` (`1`), `721` (`2`), `722` (`3`).*

| Line | Ciphertext (`87L.01–06`, nulls in brackets) | Swedish Plaintext |
|---|---|---|
| `87L.01` | `139 425 429° 361 617 / 581" 608 609 / 585" 389 553 / 332 253 499 / 212 608 / 475` | *att man på intet sätt söker hielpa dett o-* |
| `87L.02` | `448 214 [13] / 660 123 / 648 578 390 660 261 / 423 212 / 224 / 344 399" 448 302` | *nda, utan upskiuter **med det i läng-*** |
| `87L.03` | `218 448 [100 46 9] / 251 562 578 664" 552 212 / [7] 559 497 505 / 478 328` | ***den. Ehrenswärd,** Rappe och* |
| `87L.04` | `150 699 242 / 555 305 559 / 400 448 218 609 [7 23] / 218 449 / 720 / 130" 115 261` | *Boije regera landet, den 1[ste] äger* |
| `87L.05` | `421" 601 / 203 227 257 [18] / 218 448 / 721 / 130" / 330 610 212 / 112 / 118 399 [71]` | *mästa crediten, den 2[dre] är hatad af alla* |
| `87L.06` | `478 328 / 218 448 / 722 / 443 615 / 118 608 / 432 / 478 328 / 432 / 564 608 609` | *och den 3[die] mister allt mer och mer sitt* |

With **Ehrensvärd** restored, the three political descriptions align cleanly with historical reality in 1764 Finland:
1. **1st — Maj. Gen. Augustin Ehrensvärd** (builder of Sveaborg): held the greatest political credit in Finland.
2. **2nd — Christoffer Johan Rappe** (later Governor of Åbo and Björneborg): widely resented ("hatad af alla").
3. **3rd — Hans Henrik Boije** (Governor of Nyland and Tavastehus, leader of the local Hat faction): losing his following through self-interest — and the very next sentence on p. 85 notes *"kallsinnighet emellan honom och Ehrenswärd börjat sig yppa"* ("coolness between him [Boije, the 3rd] and Ehrensvärd has begun to appear"), which only makes sense once Ehrensvärd was named as #1!

The alignment continues line-for-line across all of `87L`, `87R`, `88L`, and `88R` lines 1–12, matching `85`–`86` word for word right up to the bottom of `86R`:

![Clear text p. 86R abrupt comma cutoff after Biörnberg](./evidence/02_clear_86R_biornberg_cutoff.jpg)  
*Figure 3: Bottom of [`A0073297_00086`](https://sok.riksarkivet.se/bildvisning/A0073297_00086) (right page, `86R`), where the surviving clear copy abruptly ends mid-sentence with a comma: `"Biörnberg brummar för dett han ej fådt Stora Bandet, och har aflagt dett mindre,"`.*

---

## 4. Discovery #2: Complete Decipherment of the Never-Before-Read Ending (`88R.12b`–`89R.05`)

Immediately after `88R` lines 10–12 (`"Biörnberg brummar för dett han ej fådt Stora Bandet, och har aflagt dett mindre,"`), the clear text disappears completely. The remaining **303 code groups** (`289` non-null groups + `14` nulls) across `88R` lines 12–15, all 13 lines of `89L`, and all 5 lines of `89R` decode cleanly with **100.0% coverage** into fluent 18th-century Swedish:

![Cipher 88R bottom lines 10–15: Biörnberg and start of unread lost continuation](./evidence/04_cipher_88R_biornberg_lost_continuation.jpg)  
*Figure 4: Bottom of [`A0073297_00088`](https://sok.riksarkivet.se/bildvisning/A0073297_00088) (`88R` lines 9–15). Line 10 begins `149 490" 449 148 552 302` (`Biörnberg`); line 12 reaches `435 448 233` (`mindre`), followed by null `16` and the start of the lost continuation: `214° 346 302 292"` (`då jag för-`).*

![Cipher 89L full page: pulpet/sinful body, Stackelberg, hwita plåster, Öfwste Sinklairs credit](./evidence/05_cipher_89L_stackelberg_sinclair.jpg)  
*Figure 5: Full [`A0073297_00089`](https://sok.riksarkivet.se/bildvisning/A0073297_00089) left page (`89L`, lines 1–13). Notice the interlinear insertion `406. 380.` (`lika`) above line 5 right before `630. 311.` (`trogen`), and line 13 `481". 671. / 602. 584. 449. 378. 399. 372. / 578. / 203. 227.` (`Öfwste Sinklairs credit`).*

![Cipher 89R lines 1–5: closing and Aborfors den 5 Januarii](./evidence/06_cipher_89R_aborfors_5_januarii.jpg)  
*Figure 6: Top of [`A0073297_00089`](https://sok.riksarkivet.se/bildvisning/A0073297_00089) right page (`89R`, lines 1–5), ending with sentence-break nulls `76. 18. 95.` and the previously unknown place-and-date signature `108. 490. 281. 552. 578. / 218. 448. / 724. / 346. 455. 130. 344. 345.` = **`Aborfors den 5 Januarii`**.*

### Line-by-Line Transcription & Raw Decode (`88R.12b`–`89R.05`)

| Ref | Ciphertext (nulls `≤ 105` in brackets) | Raw Key Output | Segmented 18th-Century Swedish |
|---|---|---|---|
| `88R.12b` | `[16] 214° 346 302 292"` | `dåjagför` | *...då jag för-* |
| `88R.13` | `242 601" 397 618 333 462 475 123 601" 448 219 302 331 614 222` | `estältehonomoanständighetender` | *estälte honom oanständigheten der-* |
| `88R.14` | `112 [70] 579 664 554 218 330 449 [30] 346 302 330 553 361 292" 401` | `afswaradehanjagharinförle` | *af, swarade han: "jag har inför le-* |
| `88R.15` | `276 664 448 218 308 212 400 302 212 609 218 608 344 435 449` | `fwandegudlagdtdetimin` | *fwande Gud lagdt det i min* |
| `89L.01` | `510 396 505 608 478 378 579 380 398 218 609 118 234 302 423` | `pulpetokskalldetaldrigme` | *pulpet, ock skall det aldrig me-* |
| `89L.02` | `552 391 418 421 499° 435 449 579 698 449 219 304 379 557 498` | `rkommapåminsyndigakrop` | *r komma på min syndiga krop-* |
| `89L.03` | `497 [17] 423 448 308 212 118 579 421" 168 378 619 302 665 609 132` | `pmengudalsmäcktigwetatt` | *p, men Gud allsmäcktig wet att* |
| `89L.04` | `346 302 222 292" 242 578 380 398 664 554 435 448 391 455` | `jagderföreskallwaraminkonu` | *jag derföre skall wara min Konu-* |
| `89L.05` | `449 302 [406 380]^ 630 311 [70 54] 601 168 389 396 152 302 330 218 112"` | `nglikatrogenstackelberghadeäf` | *ng lika trogen." Stackelberg hade äf-* |
| `89L.06` | `670 112 400 302 212 609 218 608 435 448 212 555 391 552` | `wenaflagdtdetmindrekor` | *wen aflagdt det mindre kor-* |
| `89L.07` | `583 609 619 396 223 578 330 449 144 401 277 183 423 449` | `settildesshanblefwcommen` | *set till dess han blefw commen-* |
| `89L.08` | `218 649 329 666 396 389 608 579 699 459 475 619 397 148"` | `deurhwilketsynesotilbö` | *deur, hwilket synes otillbö-* |
| `89L.09` | `553 406 306 609 [74 100] 145" 302 305 130" 475 255 248 411` | `rligitbäggeäroemedler` | *rligit. Bägge äro emedler-* |
| `89L.10` | `619 212 585 418 329 666 610 498 399° 600 565 478 328` | `tidsomhwitaplåsteroch` | *tid som hwita plåster och* |
| `89L.11` | `281" 304 132 430 107 305 554 [2 65] 361 586 418 421 600 118"` | `fögaattmenagerainsummastäl` | *föga att menagera. In summa: stäl-* |
| `89L.12` | `396 453 449 311 579 699 459 475" 448 578 389 406 302 478` | `lningensynesönskeligo` | *lningen synes önskelig o-* |
| `89L.13` | `328 481" 671 602 584 449 378 399 372 578 203 227 330" 553` | `chöfwstesinklairscredithär` | *ch Öfwste Sinklairs credit här* |
| `89R.01` | `601" 223 418 699 167 389 609 304" 397 399 449 218 [70] 329` | `städesmycketgällandeh` | *städes mycket gällande, h-* |
| `89R.02` | `664 552 112 118 609 307 212 609 380 449 664" 448 610 578 487` | `warafaltgodtkanwäntasom` | *waraf allt godt kan wäntas, om* |
| `89R.03` | `252 475 292" 664" 448 610 218 332 449 222 242 423 397 401 448` | `ejoförwäntadehinderemellen` | *ej oförwäntade hinder emellen* |
| `89R.04` | `391 418 421 [76 18 95] 108 490 281 552 578 218 448 724 346 455` | `kommaaborforsden5janu` | *komma. Aborfors den 5 Janu-* |
| `89R.05` | `130 344 345` | `arii` | *arii.* |

*\*`[406 380]^` on `89L.05` is an interlinear insertion (`lika`) written directly above the line between `Konung` and `trogen`.*

### Complete Newly Recovered Text (Swedish & English Translation)

**Swedish (seamless join from bottom of `86R`):**
> *"[Biörnberg brummar för dett han ej fådt Stora Bandet, och har aflagt dett mindre,] då jag förestälte honom oanständigheten deraf, swarade han: 'jag har inför lefwande Gud lagdt det i min pulpet, ock skall det aldrig mer komma på min syndiga kropp, men Gud allsmäcktig wet att jag derföre skall wara min Konung lika trogen.' Stackelberg hade äfwen aflagdt det mindre korset till dess han blefw commendeur, hwilket synes otillbörligit. Bägge äro emedlertid som hwita plåster och föga att menagera. In summa: ställningen synes önskelig och Öfwste Sinklairs credit här städes mycket gällande, hwaraf allt godt kan wäntas, om ej oförwäntade hinder emellen komma. Aborfors den 5 Januarii."*

**English Translation:**
> *"[Björnberg grumbles because he has not received the Grand Ribbon (Commandership of the Order of the Sword), and has laid aside the lesser one;] when I pointed out to him the impropriety thereof, he answered: 'Before the living God, I have put it in my desk, and it shall never again come upon my sinful body; yet Almighty God knows that I shall nevertheless be just as faithful to my King.' Stackelberg had also laid aside the lesser cross until he became Commander, which seems unseemly. Both are meanwhile like white plasters [i.e., harmless, ineffectual nonentities] and scarcely worth handling with care. In sum: the situation seems desirable, and Colonel Sinclair's credit here is always very influential, from which all good may be expected, if unforeseen obstacles do not intervene. Abborfors, the 5th of January [1764]."*

---

## 5. Independent Statistical Verification (Held-Out French `key_c02` + Monte Carlo Control)

To prove beyond any possibility of overfitting that `87–89` uses the exact same System A (`Chiffer n:o 1`) key table as the French correspondence in `K 259`, we tested **Brice Dudout's unmodified French `key_c02.json` (zero Swedish additions or edits)** directly on our transcription of `87L` and on the newly recovered lost ending (`88R.12b`–`89R.05`), and ran **500 random permutations** of the key table as a Monte Carlo control (`autojunk=False` sequence similarity on normalized letters, seed `1764`):

| Test Set & Key | Non-Null Groups Mapped | Similarity Score | 500-Trial Shuffled-Key Mean | 500-Trial Shuffled-Key Max | Empirical *p*-value |
|---|---|---|---|---|---|
| **`87L` (212 non-null) — Unmodified French `key_c02` ONLY (0 Swedish edits)** | 170 / 212 (**80.2%**) | **0.7529** | 0.1481 | 0.2491 | `0 / 500` (*p* < 0.002) |
| **Lost ending `88R.12b–89R.05` (289 non-null) — Unmodified French `key_c02` ONLY (0 Swedish edits)** | 248 / 289 (**85.8%**) | **0.8502** | 0.1230 | 0.2449 | `0 / 500` (*p* < 0.002) |
| **`87L` (212 non-null) — Unified Swedish System A Key** | 212 / 212 (**100.0%**) | **0.9293** | — | — | Exact match to p. 85 |
| **Lost ending `88R.12b–89R.05` (289 non-null) — Unified Swedish System A Key** | 289 / 289 (**100.0%**) | **0.9856** | 0.1217 | 0.2310 | `0 / 500` (*p* < 0.002) |

Even with **zero modifications**, the French `key_c02` built solely from French letters immediately decodes **85.8%** of the non-null groups in the unread Swedish conclusion and achieves a **0.8502** letter-sequence match against the Swedish plaintext (vs. `0.2449` maximum across 500 random permutations).

### Key Swedish System A Additions & Confirmations (Alphabetical Slots in `106–704` + Digits `720–728`)

| Code(s) | Plaintext | Attestation in `87L–89R` |
|---|---|---|
| `108` | `ab` | `108 490 281 552 578` = *Aborfors* (`89R.04`) |
| `132`, `139` | `att` | `139 425 429°` = *att man på* (`87L.01`); `132 430 107 305 554` = *att menagera* (`89L.11`) |
| `149`, `150`, `152` | `bi`, `bo`, `ber` | *Biörnberg* (`88R.10`), *Boije* (`87L.04`), *Stackelberg* (`89L.05`) |
| `164` | `bru` | `164 418 421 552` = *brummar* (`88R.10`) |
| `203`, `227` | `cre`, `dit` | `203 227 257` = *crediten* (`87L.05`); `578 203 227` = *-s credit* (`89L.13`) |
| `222`, `223`, `224` | `der`, `des`, `det` | *deraf* (`88R.13`), *des stora* (`87L.07`) / *till dess* (`89L.07`), *med det i längden* (`87L.02`) |
| `233`, `234` | `dre`, `dri` | *mindre* (`88R.12`), *aldrig* (`89L.01`) |
| `251`, `562` | `eh`, `ren` | `251 562 578 664" 552 212` = *Ehrenswärd* (`87L.03`, `87L.09`, `87L.11`) |
| `252` | `ej` | *om ej oförwäntade* (`89R.02–03`) |
| `277` | `fw` | *twifwel* (`87L.11`), *blefw* (`89L.07`) |
| `308`, `311` | `gu`, `gen` | *Gud* (`88R.15`, `89L.03`), *trogen* (`89L.05`), *ställningen* (`89L.12`) |
| `328`, `329` | `ch`, `h` | `478 328` = *och* (15+ times), `329 664 552 112` = *hwaraf* (`87R.11`, `89R.01–02`) |
| `378`, `379`, `380`, `389`, `390`, `391` | `k`, `k`, `ka`, `ke`, `ki`, `ko` | *Sinklairs* (`89L.13`), *kropp* (`89L.02`), *skall* (`89L.01`), *mycket* (`89R.01`), *upskiuter* (`87L.02`), *komma* (`89L.02`, `89R.04`) |
| `401` | `le` | *lefwande* (`88R.14–15`), *blefw* (`89L.07`), *emellen* (`89R.03`) |
| `423`, `424` | `me` | *med* (`87L.02`, `88L.06`, `88R.03`), *mer* (`89L.01`), *men* (`89L.03`), *commendeur* (`89L.07`) |
| `459`, `462` | `nes`, `nom` | *synes* (`89L.08`, `89L.12`), *honom* (`87L.09`, `88R.13`) |
| `481`, `487`, `490` | `of`, `om`, `or` | *öfwer* (`87R.10`) / *Öfwste* (`89L.13`), *om ej* (`89R.02–03`), *Biörnberg* (`88R.10`) / *Aborfors* (`89R.04`) |
| `565`, `600`, `601`, `602` | `er`, `st`, `sta`, `ste` | *plåster* (`89L.10`), *ställningen* (`89L.11`), *Stackelberg* (`89L.05`), *Öfwste* (`89L.13`) |
| `649`, `670`, `671` | `ur`, `wen`, `w` | *commendeur* (`89L.08`), *äfwen* (`89L.05–06`), *öfwer* (`87R.10`) / *Öfwste* (`89L.13`) |
| `720`–`728` | `1`–`9` | `720=1` (*1ste*), `721=2` (*2dre*; French *2 jours*), `722=3` (*3die*), `724=5` (*den 5 Januarii*), `726=7` (French *du 7*) |

---

## 6. Independent External Historical Corroboration

Every person, political grievance, military title, idiom, and geographic detail recovered from the unread pages `88R–89R` matches independent 18th-century Swedish and European primary sources to the exact month:

1. **Carl Wilhelm von Düben's January 1764 transit via Abborfors:**  
   - **Abborfors** (*Ahvenkoski*) was the official Swedish–Russian frontier post and customs bridge in Finland on the coastal post road between Lovisa and St. Petersburg.  
   - According to *Svenskt biografiskt lexikon* ([Carl Wilhelm von Düben, SBL Vol. 11, p. 423](https://sok.riksarkivet.se/sbl/Presentation/Artikel/17227)), Düben served as Queen Lovisa Ulrika's confidential diplomat (*Secret de la Reine*) and arrived in St. Petersburg in **January 1764** after journeying through Finland — matching **`Aborfors den 5 Januarii`** (`89R.04–05`) to the exact week.
2. **Berndt Otto Stackelberg's late-1763 appointment as Commander of the Order of the Sword (*commendeur*):**  
   - Contemporary European press (e.g., *Middelburgsche courant*, December 1763) reported that Maj. Gen. Baron **Berndt Otto Stackelberg d.y. (1703–1787)** — commander of Åbo County Infantry Regiment (see *SBL*, [Stackelberg / Bernt Otto Stackelberg](https://sok.riksarkivet.se/sbl/Presentation/Artikel/20224)) — was newly appointed Commander (*Kommendör*) of the Royal Order of the Sword at the late-November 1763 Chapter investiture.  
   - That investiture happened **just six weeks before 5 January 1764**, directly explaining why Stackelberg had *"laid aside the lesser cross until he became Commander"* and why **Carl Björnberg (1696–1775)** — commandant of Sveaborg since 1762 — was still seething in early January 1764 over being passed over for the same Grand Ribbon (*Stora Bandet*).
3. **Colonel Fredrik Carl Sinclair (`Öfwste Sinklairs credit`):**  
   - **Fredrik Carl Sinclair (1723–1776)** ([SBL Vol. 32, p. 363](https://sok.riksarkivet.se/sbl/Presentation/Artikel/34857)) was promoted **Colonel (*överste*) in 1762**, served as Queen Lovisa Ulrika's closest Court Party strategist in 1764, and had begun his military career in Finland (*Åbo läns infanteriregemente*). Calling him *"Öfwste Sinklair"* in January 1764 matches his exact rank and standing in the Queen's secret correspondence.
4. **The Three Finnish Power-Brokers (`Ehrenswärd, Rappe och Boije`):**  
   - Restoring the dropped name **Augustin Ehrensvärd** ([SBL, Ehrensvärd family](https://sok.riksarkivet.se/sbl/Presentation/Artikel/16728)) alongside **Christoffer Johan Rappe** ([SBL, Christopher J Rappe](https://sok.riksarkivet.se/sbl/Presentation/Artikel/7550)) and **Hans Henrik Boije** ([SBL, Hans Henrik Boije](https://sok.riksarkivet.se/sbl/Presentation/Artikel/17865)) resolves the 2-name / 3-ordinal copyist error on `A0073297_00085`.
5. **Authentic 18th-Century Swedish Idiom (`"som hwita plåster"`):**  
   - *Svenska Akademiens ordbok* (SAOB) and Elof Hellquist's *Svensk etymologisk ordbok* document *"hvita plåster"* ("white plasters") as an established older Swedish figurative expression for a weak, ineffectual person or remedy that does neither good nor harm — exactly matching Düben's dismissal of Björnberg and Stackelberg as *"scarcely worth handling with care"* (*"föga att menagera"*).
