# Phase 2b: 07K Block Sourcing

**Phase:** 2b
**System tags:** `[ADMIN]` `[MACHINING]`  
**Shop-mandatory:** No  
**Prerequisites:** Phase 1 foundation underway; car running on M52 (or at minimum MaxxECU + 8HP commissioned). 8HP variant decision locked before ordering any adapter plate.

> **Status (current):** Block sourced and in hand. Crank inspected — **confirmed cast** (counterweight parting line checked through a window in the bottom of the upper oil pan, near the oil pump, after dropping the lower steel sump). Open item: **source confirmed forged crank before block goes to Euromotive.** Target PN: `07K105101E` — used market ~$500; NOS ~$1,167 eBay (see sourcing list below), community-confirmed forged per Issam Abed VWVortex post #31. TTRS cranks (07K105101P / H) are also confirmed forged but more expensive. Do not send block to shop until forged crank is in hand.

---

## Parts

| Part | PN / Source | Cost |
| --- | --- | --- |
| 07K donor block (iron — BGP/CBUA/CEPA) | Dasparts.ca, eBay, or local salvage | ~$300–700 |
| Cam adjuster stretch bolts (TTY — order early) | `N91042802` · [FCP Euro](https://www.fcpeuro.com/products/audi-camshaft-sprocket-bolt-genuine-audi-n91042802) | $9.19/ea — order 2 |
| Alt cam adjuster bolt | `N91050202` · ECS Tuning | — |
| DomiWorks 07K→8HP adapter kit (if DomiWorks path) | VW 1.8T/1.9T → BMW 8HP N57 Kit SKU 21015002 · [domi-works.com](https://www.domi-works.com/products/vw-1-8t-1-8t-to-bmw-8hp-45-50-70-75-n47-n57-b57-b58-s58-adapter-kit) | ~$1,200–1,397 est. |
| Chatham CNC 07K→8HP custom kit (if Chatham path) | Quote required · [chathamcnc.com](https://www.chathamcnc.com/contact.html) | Quote only |
| LPS 07K titanium exhaust stud kit | [lpsfab.com](https://lpsfab.com/products/07k-titanium-exhaust-stud-kit) | TBD |
| HF 2-Ton Foldable Shop Crane | SKU 58755 · [harborfreight.com](https://www.harborfreight.com/2-ton-capacity-asme-pase-certified-foldable-shop-crane-58755.html) — **PURCHASED** | $369.99 |
| HF 1000 lb Engine Stand | SKU 59201 · [harborfreight.com](https://www.harborfreight.com/1000-lb-capacity-engine-stand-59201.html) — **PURCHASED** | $109.99 |
| S&P Automotive 07K Engine Stand Adapter | [s-pautomotive.com](https://s-pautomotive.com/product/07k-engine-stand-mount/) — **PURCHASED** | $99.00 |
| Zerust VCI Engine Storage Bag (24"×26"×46") | [Amazon](https://www.amazon.com/Zerust-Engine-Storage-Bag-24/dp/B0CJMMPGF5) | ~$35 |
| Wisedry 4×500g rechargeable silica gel packs | [Amazon](https://www.amazon.com/wisedry-Silica-Gel-Desiccant-Packs/dp/B0CKYSZ31J) | — |
| Fluid Film or CRC 3-36 (machined surface protection) | Hardware/auto store | — |
| Summit Racing foam engine storage plugs (assorted port sizes) | Summit Racing | — |
| HF Web Lifting Sling 2000 lb (×2) | SKU 71451 · [harborfreight.com](https://www.harborfreight.com/2000-lb-capacity-2-in-x-6-12-ft-web-lifting-sling-71451.html) | $9.99 ea |
| HF Load Leveler | SKU 96497 · [harborfreight.com](https://www.harborfreight.com/1-ton-capacity-engine-load-leveler-96497.html) — mandatory for car installation (see `30-07k-install.md`) | ~$30 |
| M10×1.5 DIN 580 shoulder eyebolts ×4 | McMaster-Carr `3100T12` — installation lift attachment points at T03001 holes (gearbox end) and belt-pulley-end motor mount boss | ~$8–12 ea |

---

## Tools

- Digital calipers (forged crank counterweight inspection)
- Drop wrench / ratchet for lower steel sump bolts
- Engine hoist (see above) + web slings
- Inspection light or phone flashlight (counterweight parting line inspection)
- Forklift-style pallet jack (optional — moves donor on pallet)

---

## Procedure

### 1 — Identify and source iron-block 07K donor

Target casting codes **BGP**, **CBUA**, or **CEPA** — these are the confirmed iron blocks suited for a forged build. The BGP (2007 VW Rabbit MkV 2.5L) is the most common and well-documented in the 07K Swap community. Avoid aluminum-block variants.

> ⚠️ **Pitfall:** Verify the early forged crankshaft (pre-2007 production date) before paying for any block. Later production cranks are cast, which is not safe at 9,000 RPM under boost. Do NOT rely on VIN-based parts lookup alone — parts catalog supersession artifacts have returned incorrect PN for actual installed crank (confirmed: partslink24 returned `07K105101E` for a block confirmed to have `07K105101F` stamped on the flange). **Physical inspection is the only way to confirm.**

### 2 — Verify forged crank at teardown

Only `07K105101E` is community-confirmed forged (per Issam Abed, VWVortex post #31). `07K105101F` — confirmed cast on this build (physically inspected). Other suffix variants: inspect physically; do not rely on PN alone.

**If cast: source a confirmed `07K105101E`.** Inventory is thin — this part is discontinued and sourcing requires active monitoring. Current availability (Nov 2026):
- eBay UK — AutoPartsHub.ltd (used, from VW): £1,123 + £27 shipping · [ebay.co.uk/p/1617005596](https://www.ebay.co.uk/p/1617005596) — **physically verify forged parting line before buying any used crank regardless of listed PN**
- athousakis.gr (Greece, used, journals STD, damage noted in listing photos): €175 · [athousakis.gr](https://www.athousakis.gr/en/strofalos/crankshaft-07k105101l-07ke-for-vw-12.html) — verify photos before ordering; verify still in stock
- eBay.com US: [listing 365953631003](https://www.ebay.com/itm/365953631003) — **NOS `07K105101E`, $1,057.11 + $110.23 shipping ≈ $1,167 landed, flagged "Last one"** (verified live Nov 2026). Sister listing `385346021056` (€1,129 OBO) ended — redirects to catalog page marked sold out.
- Used `101E` market: ~$500 typical (owner-sourced datapoint Nov 2026). Verify flange PN stamp **and** counterweight parting line — suffix is a part number, not a construction method; `101E`-stamped units still need physical forged confirmation.
- oemwolf.com lists $1,174 "from Germany" but the checkout link resolves to a parked Russian domain — **not purchasable, ignore**
- Prior listing (dwparts-teile, eBay UK, £943, 2 new OEM available): no longer active as of Nov 2026

> **Timing architecture follows the crank, not the block.** The crank's timing sprocket is machined into the crankshaft and cannot be swapped ([Audizine 07K turbo-swap thread](https://www.audizine.com/forum/archive/index.php/t-904241.html)). Pairing rules: an early forged `101E` requires the **early roller-chain timing set** in any block it lands in. The in-hand BGP's existing early timing components (chain, guides, tensioner, sprockets, front cover) can transfer to a replacement late block — verify tensioner/cover interface on the late casting before committing (documented precedent runs the other direction: later timing retrofitted onto early blocks for TTRS cranks). A complete early BGP/BGQ pullout avoids the question entirely — crank and timing set arrive vintage-matched.

**TTRS cranks (`07K105101P` / `07K105101H`) — confirmed forged, but non-trivial to use in a BGP build:**
- **8-bolt flywheel hub** — TTRS crank uses an 8-bolt flywheel pattern vs 6-bolt on the VW 2.5. The DomiWorks billet flexplate (SKU 21015002) is spec'd for a specific hub bolt count; confirm with DomiWorks whether their kit supports the 8-bolt hub before ordering if going TTRS crank.
- **Timing chain update required on early blocks** — per motorgeek 07K build thread ([motorgeek.com](https://www.motorgeek.com/threads/1990-cq-07k-build-and-1991-cq-restoration.204234/)): *"If you've got an early engine, you'd also have to update the timing setup to use the later TTRS crank."* BGP is an early block. This adds parts and complexity beyond the crank swap.
- **Price**: `07K105101P` ~$2,157–2,531 new (audipartsstore, shopdap, wwspares); `07K105101H` discontinued Feb 2026 per wwspares — ~€2,200 while supplies last
- **Community consensus for 500–550whp**: forged 6-bolt E-suffix with ARP fasteners is sufficient; TTRS crank is not necessary at that power level ([VWVortex turbo 07K thread](https://www.vwvortex.com/threads/turbo-07k-crankshaft-advice.9547943/), motorgeek post #4)

**Counterweight parting-line inspection — on-pallet procedure:**

The parting line sits on the **outer peripheral face** of each counterweight — radially outward from the crank axis. Axial views from the front cover, spark-plug holes, or oil-filter port do not expose this face. The dipstick port may provide line-of-sight if the crank is rotated to exactly the right orientation, but is not a reliable inspection method.

**Shortcut path confirmed in practice (~15–30 min):** Drop only the lower steel sump. There is a window in the bottom of the upper aluminum oil pan, near the oil pump, that provides direct line-of-sight to the crank counterweights. This is enough to read the parting line and confirm cast vs. forged without pulling the oil pump or upper pan. Bar the crank from the pulley end to walk counterweights through the window. If the result is unambiguous (cast seam clearly visible), stop here.

**Full procedure (required for Euromotive handoff or if window view is inconclusive):**

1. **Drop lower steel sump** — T30 bolts around the perimeter (~20) + **2 hidden bolts on the bellhousing-side face** ([Vortex "2 hidden bolts" thread](https://www.vwvortex.com/threads/oil-pan-2-hidden-bolts-help.1377803/)). On a pallet with no transmission, the 2 hidden bolts are freely accessible with a 1/4" wobble socket.
2. **Slacken the oil-pump drive chain tensioner** using locking pin T10115 (~$15 on eBay, or improvise a pin of correct diameter). This is the **lower loop** off the crank double-wheel sprocket — completely independent of the upper timing chain. Valve timing is not touched at any point.
3. **Remove the oil-pump drive chain sprocket bolt** and pull the chain off the pump sprocket. Chain stays draped on the crank sprocket.
4. **Unbolt the oil pump** body from the block and drop it out through the pan opening.
5. **Unbolt the upper aluminum sump** — perimeter bolts + interface bolts to the block. Sump pulls straight down (may need a tap with a plastic mallet at the alignment pins).
6. **Bar the crank from the pulley end** — 24mm socket on the central pulley bolt (verify size — could be 22mm on some BGP; bring both), normal rotation direction (clockwise viewed from pulley end). Walk each of the 8 counterweights past a bright light.
7. **Inspect the outer peripheral face** of each counterweight:
   - **Forged:** Wide flat band, 1/8"–1/4" (3–6 mm) across, with visible grind/trim marks where die flash was cut — unambiguous.
   - **Cast:** Thin ~1 mm scribe-line seam, no grind marks.

**Reassembly is not required before Euromotive dropoff.** Bag the oil pump, chain, tensioner, and sump halves separately and hand off with the block. Euromotive re-times the oil pump properly during longblock assembly (T03005 alignment plate on the crank snout — T03005/1 shim only applies to post-MY08 toothed-chain, not the roller-chain BGP/BGQ era). Do not attempt to reassemble without T03005 if the engine may run before shop teardown.

> ⚠️ **Pitfall:** The 6-character stamp on the crank rear face (e.g. `GGGBBG`) is the **main bearing journal classification code** (G=Gelb/yellow, B=Blau/blue, per VW color system). This is NOT a material designation and appears on all 07K cranks regardless of construction method. Do not use this to infer forged vs cast.



### 2b — Post-purchase verification for a separately-sourced forged crank

Skip if the donor-block crank is already confirmed forged. Storage: horizontal on wood blocks, Fluid Film on machined surfaces (see Storage Protocol below).

#### Crack test

Magnaflux (MPI) or Zyglo (dye penetrant) at any performance machine shop. ~$50–100. Do before Euromotive teardown labor.

#### Journal measurement

**Tool:** outside micrometer, 25–50 mm range (both mains and rods on the 07K fall in this span). Not calipers, not a dial bore gauge.

**Per journal — 6 readings:**

| Position | Rotational | Axial |
| --- | --- | --- |
| 1 | 0° (12 o'clock) | Front end (~3 mm from shoulder) |
| 2 | 0° | Rear end |
| 3 | 120° (4 o'clock) | Front end |
| 4 | 120° | Rear end |
| 5 | 240° (8 o'clock) | Front end |
| 6 | 240° | Rear end |

Repeat for all 6 mains + 5 rods. Technique reference: [Detroit Diesel MBE 900 crankshaft inspection](https://www.detroitmanuals.info/mbe-900/090206.html).

**Derived values per journal:**
- **Diameter** = average of all 6 readings
- **Out-of-round** = (max − min) of the 3 rotational readings at one axial position; check both axial positions
- **Taper** = front-end avg − rear-end avg

#### Tolerances

Get exact 07K BGP numbers from Euromotive at drop-off (Bentley/Elsawin) or the [Passat 2.5L CBTA/CBUA NHTSA-hosted factory service excerpt](https://static.nhtsa.gov/odi/tsbs/2012/MC-10157729-9999.pdf) "Crankshaft Dimensions" table at p.51.

Sanity-check numbers if the exact spec isn't in hand:
- Main journal Ø: ~53.98–54.04 mm ([2.0 16v Bentley via Vortex](https://www.vwvortex.com/threads/1992-2-0l-16v-crank-specs.1774368/); adjacent VAG NA — 07K in ballpark but not confirmed identical)
- Rod journal Ø: ~47.76–47.78 mm (same source)
- Main bearing radial clearance new: 0.01–0.04 mm ([VAG Bentley via Vortex](https://www.vwvortex.com/threads/can-somnebody-post-up-crank-rod-journal-dimensions-and-tolerances.6049303/)); wear limit 0.15 mm
- Universal VAG NA wear limits: out-of-round ≤ 0.03 mm, taper ≤ 0.03 mm per journal

#### Decision matrix

| Result | Decision |
| --- | --- |
| Ø within ±0.05 mm nominal, OOR ≤ 0.03 mm, taper ≤ 0.03 mm | Buy — standard bearings probable |
| Ø 0.05–0.20 mm below nominal, OOR/taper within spec | Buy — budget +$200–400 regrind to 0.25 mm undersize |
| OOR or taper > 0.03 mm | Buy only if price accounts for mandatory regrind |
| Ø > 0.25 mm below nominal | Marginal — verify 0.50 mm undersize bearing availability first |
| Step/groove felt by fingernail OR crack test positive | Walk |

Numbers are for buy/walk only; Euromotive re-mics at teardown. Bearings ordered per Euromotive's numbers per <ref_snippet file="/Users/wesleyc/personal/e36/e36-docs/walkthroughs/21-07k-rotating-assembly.md" lines="27-27" />.

#### Handoff

Deliver to Euromotive with: crank oiled/padded/PN-labeled, crack test sheet, mic readings notepad. Update the sourcing status block at the top of this doc with PN suffix, source, date, mileage, mic summary.

### 3 — Adapter plate decision: DomiWorks vs Chatham CNC

Get quotes from both before committing. This is a non-returnable decision.

**07K bellhousing pattern — confirmed by two sources:**  
- **VWVortex (Jan 2021):** "The 07k shares the bolt pattern of the 4 cylinder engines, so the 1.8t adapter you mentioned would work." Source: [vwvortex.com/threads/compatible-transmissions-w-07k.9460830](https://www.vwvortex.com/threads/compatible-transmissions-w-07k.9460830/)  
- **Rennlist 944 swap thread (Feb 2017):** "Yes and no. Pattern is the same, but the 07K has the timing chain housing on the back of the cylinder head that protrudes into the bellhousing space so most simple adapter plates will not work." Source: [rennlist.com — VW/Audi 07K Swap Thread, post #168](https://rennlist.com/forums/944-turbo-and-turbo-s-forum/803341-vw-audi-07k-2-5l-20v-i5-swap-thread-12.html)  
- **Audizine (Aug 2020):** "1.8T flywheels are the same bolt pattern as the 07K. 1.8T starter can be used but needs to be trimmed to fit as well as the lower timing cover." Source: [audizine.com — 07K Turbo swap any takers](https://www.audizine.com/threads/07k-turbo-swap-any-takers.904241/)
- **Rennlist 944 VW swap thread, page 7 (Jul 2015):** "the 1.8T is the same bellhousing pattern as the 07K"; the older Audi I5 pattern is different, and the 01E bellhousing needed two upper bolt holes trimmed to fit the 07K. Source: [rennlist.com — 944 VW Swap, page 7](https://rennlist.com/forums/924-931-944-951-968-forum/843979-944-vw-swap-7.html)
- **TheSamba (Nov 2024):** a builder with a 07K install states it has "the same bolt pattern as 4-cylinder in-line VW's." Source: [thesamba.com — VW/Audi 2.5 5 cylinder 07k swap](https://www.thesamba.com/vw/forum/viewtopic.php?p=10311575)
- **Counterpoint:** a 2020 TheSamba poster could not find photos or dimensions to confirm the match and says the 07K still needs grinding on the 02A/02J bellhousing to clear the timing chain housing. Source: [thesamba.com — Eurovan 5 cyl engine swap options](https://www.thesamba.com/vw/forum/archive/index.php/o-t--t-730978--.html). This is the same clearance issue as the Rennlist 2017 post above, not a pattern mismatch.
- **8HP on a 07K (Dodge unit, custom adapter by Chatham CNC):** @wingman703's Miata build uses a 07K with a Dodge 8HP70. The owner supplied Chatham with a transmission, engine block, crank, rear timing cover and starter in late November 2025 and collected the adapter in early February 2026; it was built as a side job. Chatham machined the plate from 1/2" aluminum (6 bolts to the VW timing plate, 6 to the transmission) and built a VW flexplate welded to a Dodge ring gear so the Dodge starter and converter work. The converter's snout was turned down to fit the VW crank. The Dodge bellhousing and part of the VW timing plate needed trimming for starter and converter bolt access. The owner says he paid "only a few hundred more" than an off-the-shelf BMW 8HP kit (no figure given). He also says an off-the-shelf BMW-to-07K adapter was expected "very soon" from a Scandinavian maker. Source: [miataturbo.net — Half a Lambo V10 in a Miata](https://www.miataturbo.net/build-threads-57/half-lambo-v10-miata-111109/)
- **Implication:** The 07K bolt pattern matches the 1.8T. The timing chain housing protrusion means adapter plate thickness is critical — a thin plate (15mm N57, 23mm N63) will not clear the housing. The DomiWorks VW kit's 33mm plate is almost certainly dimensioned to provide this clearance. **Confirm timing chain housing clearance explicitly with DomiWorks before ordering.**

**DomiWorks** ([domi-works.com](https://www.domi-works.com/collections/8hp-adapter-kits)):  
- 07K shares the VW 1.8T/1.9T flywheel/bellhousing bolt pattern — kit applies directly (see sources above)  
- SKU 21015002: VW 1.8T/1.9T → BMW 8HP N57 Kit  
- Includes billet SS2541 flexplate, center guide, hardware; 33 mm anodized aluminum plate (thickness likely provides timing chain housing clearance — verify with DomiWorks)  
- Fits 8HP70/75 N57 **only** — no VW→N63 or VW→Dodge variant exists in the DomiWorks catalog  
- **Requires VW longitudinal starter swap** to `068911024GX` (Bosch reman, FCP Euro, $349.99 + $50 core) — NOT the N54 starter used in Phase 1  
- Estimated ~$1,200–1,397; quote before ordering

**Chatham CNC** ([@chathamcnc](https://www.chathamcnc.com/contact.html) / mike@chathamcnc.com / 919-740-9748):  
- Custom kit: adapter plate + adapter flexplate + modified torque converter  
- Quote required — contact directly with 07K block code and 8HP variant  
- Chatham has 07K engine-side geometry from @wingman703's Dodge 8HP build — if running the Dodge 8HP unit from Phase 1, this is essentially a repeat order for Chatham (reduced engineering scope vs. a new design)  
- Key question at quote: does the kit reuse the M52/VW starter or require the VW 068911024GX?
- Chatham is a general machine shop with no-fee consults; it accepts STEP and DXF files and mills up to 25" x 11.5" x 12" ([chathamcnc.com](https://www.chathamcnc.com/)). No price is published. Pricing basis: off-the-shelf 8HP adapter kits for other engines run about $1,200–1,700 ([SLG catalog](https://www.seemslegitgarage.com/transmissionsolutioninfo/zf8hpengineadapters), [ASE K20/K24 → Dodge 8HP](https://www.autosportsengineering.com/products/ase-k20-k24-dodge-8hp-8hp70-90-conversion-kit)), and the wingman703 adapter cost a few hundred more than that.

**Other vendors that adapt 8HP to engines outside their catalog:**
- **DomiWorks:** "We are specialized in custom parts for engines and gearboxes… Need anything custom done, don't hesitate to contact us" ([8HP adapter kits](https://www.domi-works.com/collections/8hp-adapter-kits)). It scanned several Jaguar V12 variants with Mobeck and made a custom plate and converter spacer for an XJS ([Jag-lovers thread](https://forums.jag-lovers.com/t/first-in-the-world-zf8hp70-transmission-to-our-xjs/462860)). US pricing for its JZ-engine kits is $729.99 (N57), $939.99 (N63) and $1,049.99 (Dodge) ([Luxious Automotive](https://www.luxiousauto.com/products/8hp)), so an N63-pattern plate for the 07K would likely cost about $200 more than the $1,397 N57 kit, and a Dodge-pattern plate about $320 more (inference, not a quote).
- **Autosports Engineering:** an unlisted engine "is not a refusal"; it needs a high-quality 3D scan of the crank side, and has already scanned the Dodge 45/70/90 series and most BMW units ([ASE 8HP conversions](https://www.autosportsengineering.com/collections/8hp-conversions)).
- **Pure Drivetrain Solutions (PDS):** 8HP transmission, converter and adapter vendor ([site](https://www.puredrivetrainsolutions.com/)). Its SIAG-8HP "Siege" race transmission (Dec 7 2026 [announcement](https://www.instagram.com/p/DgqZ4nUAKR7/)) lists multi-engine bellhousing adapters for Coyote, B58/S58, 2JZ, LST and Viper "& more"; no 07K is named and no price is published. PDS's SIAG page (puredrivetrainsolutions.com/siag, 404 as of Dec 7 2026) previously stated that PDS would offer flywheels and adapter plates for popular engines and would make any adapter plate and flywheel for a customer's project. Quotes go through its inquiry form. **TODO: check prices** — request a 07K adapter plate and flywheel quote from PDS and confirm whether it requires buying a SIAG transmission.
- **Seems Legit Garage:** "assist with having a custom unit produced"; lists VW 1.8T/1.9TDI/2.0TDI/2.0TFSI among supported engines with N57-pattern transmissions ([SLG 8HP adapters](https://www.seemslegitgarage.com/transmissionsolutioninfo/zf8hpengineadapters)).

> ⚠️ **Pitfall:** Confirm your specific 07K block code (BGP/CBUA/CEPA) AND 8HP variant (N57 vs Dodge bellhousing pattern) with the adapter supplier in writing before ordering — hardware is non-returnable. These are NOT interchangeable.

> ⚠️ **Pitfall (DomiWorks path):** Explicitly confirm timing chain housing clearance with DomiWorks before ordering SKU 21015002. The Rennlist source above documents cracking of the timing chain housing if the adapter plate does not provide adequate clearance. The 33mm plate is the correct indicator but get written confirmation.

### 4 — Order long-lead parts at Phase 2b kickoff

These items have known lead times that will delay assembly if ordered late:

- **BBG billet valve cover + timing cover + coolant flange combo** — ~6-week lead time. Order at Phase 2b kickoff, not at assembly time. See [boostbrothersgarage.com](https://www.boostbrothersgarage.com/collections/944-07k-swap/products/07k-billet-valve-cover-upper-timing-cover-and-rear-coolant-flange-combo), $975–$1,075. Budget standalone VC alt: [Metal Geometry 07K Billet Valve Cover](https://www.metalgeomtry.com/product/07k-billet-valve-cover/) — $398, 6061 CNC, M18x1.5-AN10 crankcase port, no lead time, ships from China (DDP). No timing cover or coolant flange — standalone VC only.
- **Cam adjuster stretch bolts** (`N91042802`, $9.19 ea at FCP Euro) — currently hard to source through VW directly. Order 2. Also available through Porsche Cayenne/Panamera parts channels if backordered. Reference: [07K Hard to Find Parts Wiki](https://the07k.wiki/wiki/Hard_to_Find_Parts).
- **LPS oil pump mod send-in** — 4–8 week lead time. Drop both sump halves (see Step 2 sequence above), pull the pump, DM LPS a casting-stamp photo to confirm compatibility, then send. Per LPS video description, `07K115105Q` is their confirmed default PN; older F/G/J presumed also OK; R/T/AC/AK likely too late. If donor pump is unusable, cheapest verified source: [eBay 187826468192](https://www.ebay.com/itm/187826468192) $34 used OEM `G`. Pricing: $150 mod on your pump / $420 turnkey. Full identification, sourcing, and LPS-scope detail in `24-07k-oil-system.md` § 1 + § 1a.

### 5 — G25-660 RR hood clearance confirmation

While the M52 is still in the car, test-position the SPA MK5 manifold + G25-660 RR turbo (or a mock-up) and verify clearance to the hood line. This is a **confirmation step, not a decision point** — turbo selection is already locked. If clearance issues appear at this stage, the resolution is a bubble/vented hood, not a turbo change.

---

## Donor Strip List — In-Hand Engine (cast `101F` crank)

The in-hand engine is the parts donor and mock-up block. The replacement long block (and forged `101E` crank) is the build block.

| Part | Action | Reason |
| --- | --- | --- |
| Oil pump (+ sprocket) | **Keep — send to LPS** if the PN and casting stamp are LPS-compatible (`07K115105G`/`Q`); otherwise buy a used `G`/`Q` (~$34) | LPS mods new or used early-style pumps ($150 service); LPS has final say on PN compatibility. See `24-07k-oil-system.md` § 1 and § 1a |
| Oil-pump drive chain, tensioner, sprockets | Keep | Early roller-chain loop matches the `101E` crank |
| Timing chain, guides, tensioner, cam adjusters, front timing cover | Keep; replace chain/guides/tensioner wear items before assembly | Timing architecture follows the crank (see § 2) |
| Water pump `07K121011B` | Keep; Euromotive removes the impeller, housing stays | Housing is the coolant inlet to the block; the EWP handles pumping. Pulley bearing must spin freely. See plan Water Pump row |
| Crank/cam position sensors, coil packs | Keep | Reused by MaxxECU harness |
| Intake manifold, stock cam, valve cover, spare head | Sell | IE manifold, TTRS cam and BBG billet cover are spec'd |
| Cast crank `101F`, stock rods/pistons, stock springs/retainers/lifters, stock exhaust valves, crank pulley | Scrap or sell as a stock-rebuild lot | Replaced by SPA forged internals, Supertech valvetrain, Ferrea solid shims, TTRS/RS3 damper |
| Block | Keep as mock-up block | Test-fit mounts, adapter plate, turbo clocking, manifold clearance; rust scale and re-tapped threads are irrelevant for fit checks |
| Alternator | None on engine — buy reman or take from replacement pullout | — |

## Storage Protocol — Uninsulated Garage

*Applies to the as-received donor longblock and to the sealed build longblock returned from Euromotive.*

### Immediately on delivery (on pallet — stand not yet available)

- [ ] Leave on pallet — keeps engine off concrete; do not move without a hoist
- [ ] **Plug every port** — all 5 intake runners, all 5 exhaust ports, oil filler cap, dipstick tube, coolant inlet/outlet, all open sensor bungs. Use Summit Racing foam storage plugs sized by port diameter, or tape.
- [ ] Check oil level — if donor had oil, leave it in (protective coating). If dry or very low, add a quart of cheap motor oil to coat internals.
- [ ] **Fog the cylinders** — pull all 5 spark plugs, shoot fogging oil or motor oil from a squirt bottle into each bore, reinstall plugs.
- [ ] Coat exposed machined surfaces (flywheel mating face, head deck if exposed, any bare steel) with **Fluid Film or CRC 3-36**. WD-40 evaporates and is not suitable for storage.
- [ ] Cover with a moving blanket or breathable tarp — **not plastic** (traps condensation).

### Long-term storage (on stand — weeks to a year+)

- [ ] Mount on S&P adapter + HF 59201 stand as soon as crane is available. The S&P adapter attaches to the dedicated **side-mount bosses on the exhaust side** of the 07K block (OEM engine mount location). In RHD E36 longitudinal orientation (timing chain forward), exhaust side = driver side (right). S&P adapter fits the 2" ID HF/Pittsburgh head tube on 59201. No load leveler needed for pallet→stand.
- [ ] **Primary protection — Zerust VCI Engine Storage Bag** (24"×26"×46", Amazon ~$35): VCI chemistry built into the bag material; no secondary products required inside the bag. Rated 3–5 years in non-climate-controlled conditions. Validated at industrial scale: 2,000+ engines stored 5+ years in non-climate-controlled conditions ([Zerust case study](https://www.zerust.com/resources/case-studies/zerust-designs-a-long-term-engine-storage-system-to-protect-from-corrosion/)).
  - *If engine is already on stand (hardware passes through block, bag cannot be fully sealed):* Place Zerust ActivPak VCI emitter packets inside the sealed intake and exhaust ports; place Wisedry desiccant packs under a breathable cover over the assembly instead.
- [ ] **Supplemental — Wisedry 4×500g rechargeable silica gel packs**: place 2 packs under the cover. Microwave recharge in 10–16 min; color indicator (orange = dry, green = saturated). Recharge when green.

> **No periodic crank rotation required.** Fogging the cylinders before sealing provides the cylinder wall oil film. VCI bag or emitters handle all external surfaces. With both in place, no rotation is needed for the storage duration.

> **Skip whole-garage dehumidifiers** (Eva-Dry E-500, etc.) — these are sized for gun safes (~500 cu ft) and are ineffective under a breathable cover in an open garage. Bag the parts; do not attempt to dehumidify the space.

---

## Transport Options

### 07K Engine (~400 lbs dressed)

| Scenario | Vehicle | Method |
| --- | --- | --- |
| Either | U-Haul 15' truck | Engine seated in a tire on the truck floor. 2× ratchet straps (U-Haul 12' / 800 lb WLL, ~$7.95 ea) over it to floor D-rings. Tire cradles and prevents tipping. |

### In-Garage Lifting

- **Hoist:** HF 2-Ton Foldable Shop Crane, SKU 58755 — $369.99

**Pallet → stand (this phase):**
- **Slings:** 2× HF Web Lifting Sling 2000 lb, SKU 71451 — $9.99 ea. Basket hitch: loop under the block near each end, both sewn loop eyes on the crane hook. Adjust fore/aft to level the load. No knots, no shackles required.
- **Alternate solo technique (no second person needed):** Demonstrated on a VW engine (same application class) by Idahomecustomdesign: [youtube.com/watch?v=Y-nCDG5UJmw](https://www.youtube.com/watch?v=Y-nCDG5UJmw).
  1. Straddle the pallet with a stepladder. Route 2× ratchet straps over the ladder top, hooks down to the block (OEM lift bracket holes or around a cast boss near each end). Ratchet until the block lifts just off the pallet.
  2. Slide a floor jack under the block and position the pad on a solid casting surface. The floor jack does the actual vertical lift — the straps are now stabilizers preventing the block from tipping off the pad.
  3. Jack to stand head-tube height. Slide the stand under, engage the adapter, lower the jack.
  - **Straps:** 2× HAUL-MASTER 1000 lb. 1½ in. × 10 ft. Ratcheting Tie-Down, **SKU 61302** — $6.99 ea ([harborfreight.com](https://www.harborfreight.com/1000-lb-capacity-1-12-in-x-10-ft-ratcheting-tie-down-61302.html)). 10 ft spans the ladder and reaches the block; 1000 lb WLL gives 3:1+ margin on a 350 lb load split between two straps. S-hooks clip through lift bracket holes or around any cast boss. Do not use these straps on the crane hook — cargo tie-downs are not rated for overhead suspension.

**Stand → car (Phase 3b — `30-07k-install.md` Step 22):**
- Web slings are not suitable — angle is uncontrolled and a load leveler cannot function with them.
- Use **HF Load Leveler SKU 96497** + **M10×1.5 DIN 580 shoulder eyebolts** (McMaster `3100T12`) threaded into the T03001 holes at the gearbox/timing-chain-end face and the intake-side motor mount boss at the belt-pulley end. Test-hang 50–75 mm before committing to the bay drop.

---

## References

- [07K Hard to Find Parts Wiki](https://the07k.wiki/wiki/Hard_to_Find_Parts)
- [VWVortex — telling a forged crank from a cast](https://www.vwvortex.com/threads/telling-a-forged-crank-from-a-cast.5516409/)
- [Issam Abed (iABED) — VWVortex post #31, forged crank confirmation](https://www.vwvortex.com/threads/has-anybody-ever-seen-a-forged-crank-with-the-updated-chain-from-the-07-12.6141117/)
- [DomiWorks adapter kits](https://www.domi-works.com/collections/8hp-adapter-kits)
- [Chatham CNC contact](https://www.chathamcnc.com/contact.html) · mike@chathamcnc.com · 919-740-9748
- [Idahomecustomdesign — Putting VW engine on stand, one person (ratchet strap + ladder)](https://www.youtube.com/watch?v=Y-nCDG5UJmw)
- [E36 DIY Build Checklist — Phase 2b Sourcing & Machine Shop](../E36_DIY_Build_Checklist.md)
- [E36 9000 RPM Project Plan — Phase 2b Rotating Assembly](../E36_9000RPM_Project_Plan_Verified.md)
