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
