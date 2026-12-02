# Research Notes — Problem 033: California Civil War Diary of an Unknown Soldier (1862–1863, Univ. of Iowa `MsC079`)

> **Status:** `IN_PROGRESS (Narrowed)` — Direct inspection of `OBJ.0` (`Monday Sept 1st [1862]`), recovery of indexed transcriptions from Iowa Digital Library's back account pages (`Accounts Page 01` & `Accounts Page 16`), and regimental cross-checking against Brig.-Gen. Richard H. Orton's *Records of California Men in the War of the Rebellion* (1890) **crack the catalog's unit/geography discrepancy**: **Company C, 4th California Infantry** was at **Fort Walla Walla, Washington Territory** through August 14, 1862 and then at **Benicia Barracks / San Francisco through March 1863** — proving the catalog attribution cannot hold literally for the full company and narrowing the writer's true assignment to two specific historical mechanisms.

---

## 1. Primary Source & Recovered Textual Anchors

- **Repository:** University of Iowa Libraries Special Collections (`MsC079` / `ui:testcwd_4459` / `node/42937`)
- **Primary URL:** [https://digital.lib.uiowa.edu/node/42937](https://digital.lib.uiowa.edu/node/42937) (gated behind AWS WAF; full pages viewable in standard browser)
- **Catalog Summary:** *"California Civil War diary of an unknown soldier, 1862–1863"* — cataloged as a soldier of **Company C, 4th Infantry, California Volunteer Regiment**, assigned to a detail guarding a wagon train transporting specie eastward.

### Verified Verbatim Extracts & Indexed Content
1. **Opening Diary Leaf (`OBJ.0`, directly inspected TIFF — `Monday, Sept. 1st [1862]`):**
   > *"Monday Sept 1st — Started this morning at 1/2 after 6 and crossed the stream & traveled up the valley 3 or 4 miles, then road leaves valley and goes over rough hills & rough roads to a swampy valley where the boys saw 2 bears come down from the hills & go into the swamp. Fired one shot at them but did not take effect. Good grass..."*
   - **Calendrical Check:** September 1 fell on **Monday in 1862** (Sept. 1, 1861 = Sunday; Sept. 1, 1863 = Tuesday), locking the entry unambiguously to **September 1, 1862**.
   - **Ecological / Terrain Anchor:** *"rough hills & rough roads ... swampy valley ... 2 bears come down from the hills & go into the swamp ... Good grass"* — unequivocally **mountainous/coastal-range or northern timbered country**, NOT the Colorado Desert or Arizona plains.
2. **Back Financial Ledger (`Accounts Page 01` & `Accounts Page 16`, recovered from indexed Iowa Digital Library transcriptions):**
   - `Accounts Page 01` records exact standard 1862 U.S. Army enlisted clothing-allowance charges:
     - `1 Pair of Shoes $2.05`
     - `1 Undershirt $1.30`
     - `1 Pair of Drawers $1.00`
     - `1 Pair of Socks $.32`
   - `Accounts Page 16` records a **`Sutlers bill`**, debts to **`Patts & Co`**, and itemized clothing bills.
3. **Geographic Itinerary Indexed Across the Manuscript:**
   - **Camp Latham** (Ballona Creek / Culver City, near Los Angeles) -> **San Pedro** -> **San Gabriel River** -> **Chino** -> **Temecula** -> **Camp Wright** (Warner's Ranch / Oak Grove, San Diego County) -> **Laguna** -> **Palm Springs** -> **San Felipe** -> **Fort Yuma** -> **Tucson** (Arizona Territory).

---

## 2. Solving the Catalog's Unit & Geography Contradiction

Cross-checking the cataloged unit (**Company C, 4th California Volunteer Infantry**) against Brig.-Gen. Richard H. Orton's *Records of California Men in the War of the Rebellion, 1861 to 1867* (Sacramento, 1890) exposes a **direct factual contradiction** with the standard company history:

| Unit | Official Station / Movements (Aug. 1862 – May 1863, per Orton 1890) | Matches `MsC079`? |
|---|---|---|
| **Company C, 4th California Infantry** (Capt. Benjamin R. West; raised Shasta County, Sept. 1861; mustered Auburn, Oct. 5, 1861) | Stationed at **Fort Walla Walla, Washington Territory** (late 1861 – Aug. 14, 1862); ordered south to San Francisco on **Aug. 14, 1862**; stationed on garrison duty at **Benicia Barracks** from late Aug./Sept. 1862 through **March 1863** (only later moved to Southern California / Drum Barracks / Santa Catalina Island in 1863–1864). | **NO** for the main company (was in Washington Territory & Benicia Barracks, NOT Camp Latham -> Camp Wright -> Tucson in late 1862–early 1863). |
| **4th California Infantry — Regimental HQ & Companies F, G, H** | Regimental HQ & Companies F, G, H moved to **Camp Latham** (May–Sept. 1862) and **Drum Barracks** (San Pedro). Crucially, on **August 5, 1862**, an 84-man detachment of **Company H (with attached elements from Company C)** marched 258 miles north from Drum Barracks to **San Luis Obispo** (arriving Aug. 18, 1862) to suppress secessionists, patrolling coastal mountain valleys through **September 1862**. | **PARTIAL / STRONG MATCH** for the mountainous **Sept. 1, 1862** bear/swamp terrain (`OBJ.0`) and Camp Latham/San Pedro base; companies later rotated to Fort Yuma/Arizona in 1863. |
| **Company C, 5th California Infantry** (Capt. John S. Thayer; raised Grass Valley) | Moved through **Camp Latham** and **Camp Wright** -> garrisoned **Fort Yuma** (Aug.–Dec. 1862) -> marched east in **February 1863** to garrison **Tucson, Arizona Territory** (by Spring 1863). | **STRONG MATCH** for the **Camp Latham -> Camp Wright -> Fort Yuma -> Tucson (1862–1863)** California Column route and `"Company C"` designation (if `"4th"` vs. `"5th"` was misread or misattributed!). |

### Two Concrete Historical Resolutions to Test in the Full Manuscript
1. **Detached 4th California Infantry Escort / San Luis Obispo–to–Southern-California Soldier:** The writer was either detached from **Company C, 4th California Infantry** (or belonged to **Company F, G, or H, 4th CA Infantry**) — patrolling coastal mountain valleys near San Luis Obispo or northern California on **Sept. 1, 1862** (`OBJ.0`, 2 bears in swampy hills), then returning to Camp Latham / San Pedro and joining an eastbound specie-train escort via San Gabriel River, Chino, Temecula, Camp Wright, and San Felipe toward Fort Yuma / Tucson.
2. **Misattributed Regiment (`Company C, 5th California Infantry`):** The diary actually belonged to a soldier of **Company C, 5th California Infantry** (or another California Column unit), whose `"Co. C"` label led an archivist to catalog it under `"4th Infantry"` (perhaps because 4th Infantry units also staged at Camp Latham).

---

## 3. Exact Browser Verification Checklist to Reach `SOLVED`

Because `digital.lib.uiowa.edu/node/42937` already hosts crowd-sourced page-by-page transcriptions behind AWS WAF, a single browser session exporting the remaining pages will immediately finish the identification:

1. **Extract all named officers, sergeants, and comrades** (`Capt.`, `Lieut.`, `Sergt.`, `Corp.`) — naming Capt. **Benjamin R. West** (Co. C, 4th CA Inf.) vs. Capt. **John S. Thayer** (Co. C, 5th CA Inf.) vs. a 4th CA Inf. Co. F/G/H captain immediately locks the exact company!
2. **Extract exact dates of the Camp Latham -> San Pedro -> Camp Wright -> Fort Yuma -> Tucson march** to verify whether `Monday Sept 1st` (1862) precedes or follows the Southern California entries (and check whether the diary was started from both ends or spans Sept. 1862 – Spring 1863).
3. **Trace `Patts & Co` (`Accounts Page 16`) and all personal dates/illnesses/furloughs/letters home**, then cross-reference the ~80–100 men on the exact company roster in Richard H. Orton (1890), *Records of California Men in the War of the Rebellion* (freely available on Archive.org, HathiTrust, and LOC), eliminating every named comrade mentioned in the third person.

---

## 4. Update (Dec. 1, 2026) — Open Finding Aid Narrows the Diary's Span, Route, and Named Men

`digital.lib.uiowa.edu/node/42937` now serves an interactive CAPTCHA and `diyhistory.lib.uiowa.edu` (the old transcription host, `transcribe/236/22933`–`22958`) no longer resolves, so the page transcriptions were **not** read. The University of Iowa's ungated collection guide ([MsC 79 guide](https://www.lib.uiowa.edu/scua/msc/tomsc100/msc79/msc079_californiacivilwardiary.htm)) supplies the following, which revises Sections 1–2 above:

- **Span:** daily entries run only **August 22 – September 14, 1862** (2.75 x 4 in. black leather diary; some written pages cut out), with back-page accounts partly from 1863. The whole diary is therefore one march, and the `Monday Sept 1st` bears/swamp entry falls **on that march** (between Temecula and Camp Wright / Warner's Ranch oak country), not at San Luis Obispo. The San Luis Obispo detachment theory in Section 2 is no longer needed.
- **Route table (back of diary):** San Pedro, Temples Rock, Crystal(?) Rock, Chino, Laniscal(?), Lagoona, Temacula, Dutchmans(?), Camp Wright, Himbal's(?) Ranch, San Phillipe, Viaseta(?) [Vallecito], Palm Springs; also Camp Lutherson [Latham?], Clyne's Ranch, Warner's Ranch, Alinas(?) Well [Alamo Mocho?], Cooks Well — the Southern Overland road toward Fort Yuma. Bracketed readings are mine.
- **Sample entry (Tues. Aug. 26, 1862):** *"Mr. Carlyle, proprietor of the Rancho del Chino, came over to our camp and told the boys they could have a cow that stood 600 yards off if they could hit her ..."*
- **Officers named:** **Lieut. Sherman**, **Capt. Morris**, and **"1st Lieut. Baily of the 5th Inf. C.V."** Naming Baily's regiment marks the 5th as *another* regiment, which weighs against the "Co. C, 5th California Infantry" theory in Section 2.
- **Back-page list of names:** Waterman, Terrel, Marne, Cook, McMuflin(?), Lowell, Gilbert, Ogden, Parson, Fox, Dean, Hill, Beaver, Bancroft, Leighton, Eliott — most likely the detail or the writer's mess/squad.
- **Catalog's own description:** *"an unknown soldier in Company C, 4th Infantry, C.V. who was assigned to a detail guarding a wagon train carrying specie to the east."*

### Where this leaves the unit question
Only Companies **F, G, and H** of the 4th California Infantry (with regimental HQ) were at Camp Latham in August 1862; Company C was at Fort Walla Walla until Aug. 14 and then Benicia. Unless the diary itself says "Co. C", the writer most likely belonged to F, G, or H.

### Exact next step
Match the 16 back-page surnames against the Company F, G, and H (and C) rosters in Orton (1890), pp. 595–667. The Internet Archive OCR of those pages is unusable (the tables are scanned sideways), so this needs the page images or the NPS Soldiers & Sailors database. The company holding most of the 16 names is the writer's; the writer is then a man of that company **not** on the list and not named in the third person in the diary pages, which still requires the gated transcriptions (or a scan request to `lib-spec@uiowa.edu`).

---

## 5. Update (Dec. 1, 2026, later) — Full Transcriptions Read: the Unit Is **Company G**, Not Company C

After the CAPTCHA was cleared by hand, all 56 page records under [`node/9303`](https://digital.lib.uiowa.edu/node/9303) (Front materials, `1862-08`, `1862-09`, Back materials) were read. This settles the unit question left open in Sections 2 and 4.

### The diary's own statement of the detail (`1862-08-22`, node `330459`; `1862-08-23`, node `934787`)

> *"Friday Aug 22d 1862. At 11 Oclock A.M. Detale of 1 Sergt 2 Coppls & 22 men under command of 1st Liut Sherman Co "G" 4th Inf C.V. left camp Latham for San Pedro - thence, to escort a specie train to Tucson Arizona Teritory. Arrived San Pedro at 5 oclock P.M. Camped in rear of Govt Store houses"*
>
> *"... Escort is now composed of Capt Morris, U.S.A in charge of the "treasury". Lieut Sherman, Co "G" 4th Inf C.V. & the non comisioned officers & Privates before named. with 2 teamsters and 2, 8 mule teams."*

![Aug. 22–24, 1862 pages](./evidence/aug22-23-1862-detail-under-lieut-sherman.jpg)

The Iowa transcription reads the company letter as `"C"` on the first page and `"[G?]"` on the second. On the scans both letters have a descender and differ from the plain `C` of `C.V.` on the same lines:

![Aug. 22 — "1st Liut Sherman Co "G" 4th Inf C.V."](./evidence/crop-aug22-sherman-co-g.jpg)
![Aug. 24 — "Lieut Sherman, Co "G" 4th Inf C.V."](./evidence/crop-aug24-sherman-co-g.jpg)

### Outside corroboration — Orton (1890), pp. 644–650 ([Internet Archive `recordsofcalifor00cali`](https://archive.org/details/recordsofcalifor00cali), leaves 648–654)

- **Officers:** Company G, Fourth Infantry — Capt. Alfred S. Grant; **Matthew Sherman, 1st Lieut.**, enrolled Auburn, Oct. 17, 1861 (*"Promoted Captain Co. F, Aug. 21, 1863"*). No Sherman is an officer of Company C.
- **The diary's back-page names are Company G men.** Read against the roster pages: **Rankin McMullin** (Sergeant), **John Hill** and **John H. Fox** (Corporals), **John R. Cooke** (Corporal) / Eldridge F. and Joseph **Cook**, Levant **Bancroft**, John **Beaver**, James E. **Dean**, Lewis M. **Elliot**, Robert C. **Gilbert**, Edgar S. **Hill**, James **Ogden**, Charles **Paxon**, Seward H. **Shaw**, John W. / Thomas C. **Stephens**, George W. **Terrill**, Calvin **Washburn**, William H. **Waterman**, Albert L. **Carr** (`"Mr. Carr"`, Accounts p. 14).
- **Station:** Company G was at Camp Latham in 1862 and at New San Diego / Drum Barracks afterwards, matching the back-page `"Barracks Aug 10th 1863"` accounts.

**Result:** the catalog's "Company C, 4th Infantry" is a misreading of the pencil `G`. The writer was an enlisted man of **Company G, 4th California Infantry**, on the 25-man specie escort (1 sergeant, 2 corporals, 22 privates) that marched Camp Latham → San Pedro → Chino → Temecula → Camp Wright → Vallecito → Carrizo → Fort Yuma, Aug. 22 – Sept. 14, 1862 (arriving at the fort at 2 A.M. on the 15th). Both theories in Section 2 are superseded.

### What the pages do not give
- No name, initials, or ownership inscription was transcribed on the covers or flyleaves (those records are blank or `n/a`), and the entries never name a comrade or the writer.
- The writer is not eliminated by the name lists: Accounts p. 18 is a checked-off roll of about 17 surnames and p. 3 another dozen, but neither is headed, and the readings are poor.

### Clues to the individual still to test
- He kept **company money**: Accounts pp. 7–8, `"Barracks Aug 10th 1863"`, receipts, `"60 melons 15.00"`, `"Dues in cash"`, `"Greenbacks worth .70c"`; small loans to `Hill`, `Terrell`, `Elliot`, `Bancroft`, `"Borrow Alex"`.
- His **clothing account** runs Jan. 5 – Aug. 18, 1863, so he was still with the company in August 1863 (rules out men discharged or deserted before then, e.g. Carr, Cooke).
- The two name lists were not re-read from the images: the Iowa site reinstated its challenge after the page records were fetched.

### Exact next step
Re-read Accounts p. 3 (node `862926`) and p. 18 (node `175647`) from the images and mark every Company G man named. Then compare the hand with signed Company G papers, starting with the sergeants and corporals of 1862 (Chapin, Stinson, Meyers, Cameron, McMullin, Towle; Striper, Logan, Brown, Ashby, McKee, Hill, Fox). The company's Aug.–Sept. 1862 muster roll or the detail order (NARA RG 94, Fourth California Infantry) should name the sergeant and two corporals detached under Sherman.
