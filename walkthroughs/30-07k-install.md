# 07K Engine Swap — M52 Pull & 07K Drop-In

**Phase:** 3b
**System tags:** `[CHASSIS]` `[DRIVETRAIN]` `[OIL]` `[COOLANT]` `[ELECTRICAL]`  
**Shop-mandatory:** Partial (engine mount welding = shop; crane work = DIY with help)  
**Prerequisites:** Phase 2b 07K longblock complete and sealed; 8HP installed and commissioned; firewall bulkhead connector installed; 07K engine harness built and bench-tested; adapter plate on order or in hand (vendor TBD — depends on 8HP unit: DomiWorks N57, Chatham CNC N63, or other); **Scaniverse envelope scan of engine bay completed before disassembly; dedicated structured-light scanner on hand for mount-interface scans** (see `../E36_9000RPM_Project_Plan_Verified.md` → Pre-Fabrication: 3D Scanning Workflow)

---

## Overview

Mount, adapter-plate, turbo-clocking, and manifold clearance fit checks should be done on the in-hand donor block (kept as a mock-up block per `20-07k-sourcing.md` → Donor Strip List) before the sealed longblock goes into the car.

This walkthrough covers removing the M52 interim engine and installing the Phase 2b 07K longblock with all accessories mounted. The 07K swap is a single-connector engine change at the firewall bulkhead — the cabin harness, 8HP CAN harness, and body integrations are untouched. The critical sequencing constraint is: **scan before pulling the M52** — a Scaniverse envelope pass with the M52 in place gives Blender the bay clearance context the downpipe fabricator needs later, and a dedicated structured-light scan of the exposed E36 subframe mount pads (once the M52 is out) gives Fusion the mating-feature geometry for the custom 07K mount brackets.

**RHD orientation reminder:** In this RHD E36, the 07K exhaust side (SPA manifold, turbo outlet, downpipe) is on the **driver side** (right side of car looking forward). The intake side (BBG manifold, iABED oil filter housing) is on the **passenger side** (left side of car). All hose routing and clearance checks use exhaust/intake terminology — not left/right.

---

## Parts

| Part | PN / Source | Cost |
| --- | --- | --- |
| Custom E36 07K engine mounts — welded steel | Race3 / JNC (quote required) | Shop quote |
| 07K → 8HP adapter plate (TBD by 8HP unit) | N57: DomiWorks SKU 21015002 ($1,397) · N63: Chatham CNC custom (mike@chathamcnc.com / 919-740-9748) · Dodge: TBD | Quote or $1,397 |
| VW longitudinal starter | FCP Euro `068911024GX` (Bosch reman, lifetime guarantee) | $349.99 + $50 refundable core |
| S&P Ti exhaust stud kit (15× M8×1.25×40mm Ti stud + Ti nut + Ti washer, 4mm internal hex) | [s-pautomotive.com](https://s-pautomotive.com/product/titanium-m8x1-25-exhaust-studs/) — $9.05 ea × 15 | $135.75 (order Phase 2b) |
| Engine crane (rent) | Local tool rental | ~$80–120/day |
| Transmission jack | PITTSBURGH 2000 lb. Low-Profile Transmission Jack, item 70185 · [harborfreight.com](https://www.harborfreight.com/2000-lb-low-profile-transmission-jack-70185.html) | $379.99 list; $279.99 with HF coupon 33343597 through 11/30/2026 ([coupon](https://go.harborfreight.com/sku/70185/)) |
| Engine stand (own or rent) | — | — |
| HF Load Leveler | SKU 96497 · [harborfreight.com](https://www.harborfreight.com/1-ton-capacity-engine-load-leveler-96497.html) | ~$30 |
| M10×1.5 DIN 580 shoulder eyebolts ×4 | McMaster-Carr `3100T12` | ~$8–12 ea |

---

## 07K and 8HP Bellhousing Pattern

The 07K uses the VW four-cylinder (1.8T) bellhousing pattern, with one clearance issue at the rear timing cover. Neither 8HP adapter vendor lists the 07K, so the fit is not yet confirmed.

**Evidence:**

| Source | Claim |
| :---- | :---- |
| [Rennlist 07K swap thread, p.16](https://rennlist.com/forums/944-turbo-and-turbo-s-forum/803341-vw-audi-07k-2-5l-20v-i5-swap-thread-16.html) (thread author, Apr 2018) | "1.8T is the same as 07K (but different from the earlier I5's)." The 07K's cam chain housing on the back of the engine interferes with Audi dual-pattern longitudinal bellhousings (01A/01E). |
| [Audizine 07K turbo swap thread](https://www.audizine.com/threads/07k-turbo-swap-any-takers.904241/) (Aug 2020) | "1.8T flywheels are the same bolt pattern as the 07K." A 1.8T starter works if trimmed; an 01E bellhousing needs trimming for the vacuum pump hump. |
| [Fabless Manufacturing 07K swap kit](https://www.fablessmanufacturing.com/products/engine-swap-kit-vw-mk3-2-5l-07k) | Pairs the 07K with MK4 02A/02J (1.8T/2.0L) transmissions; a small amount of grinding is required where the MK4 bellhousing meets the MK5 block. |
| [JNC 0° BMW E36/E46/E34/E39 gearbox plate](https://jncswap.com/products/bmw-e36-e46-gearbox-vw-1-9-tdi-1-8t) | Lists the 07K 5-cylinder with the 1.8T and 1.9 TDI, VW engine dowel distance 306 mm. |
| [Wilkie reel (Instagram)](https://www.instagram.com/p/DhNxu_eRwXb/) | 07K on a Getrag 220 via a JNC 1.9 TDI plate cut to fit the 07K pattern, Passat 1.8T flywheel, pressure plate and starter, 228 mm BMW disc. |
| [Grassroots Motorsports — bellhousing drawings, p.3](https://grassrootsmotorsports.com/forum/grm/can-we-please-stop-posting-engine-and-transmission/116455/page3/) (Jul 2023) | "The 07K five cylinder uses the four cylinder pattern." VR6 and W8 engines are different and are not part of the 5/6/8 pattern. |
| [Grassroots Motorsports — RWD trans for a 1.8T](https://grassrootsmotorsports.com/forum/grm/rwd-trans-that-bolts-to-a-2003-18t-jetta-motor/124541/page1/) (Dec 2016) | The 07K is VW pattern and will not bolt to an Audi-pattern transmission; the Audi pattern is used on V6/V8 engines but not on VR or W engines. |
| [VW Vortex — What transmissions fit the 2.5?](https://www.vwvortex.com/threads/what-transmissions-fit-the-2-5.6144941/) (Sep 2013) | "The 2.5 uses a 4-cylinder bellhousing. Any 4-cylinder transverse tranny will bolt up." 02J uses the same pattern as 02M. |
| [TheSamba — Eurovan engine swap options](https://www.thesamba.com/vw/forum/archive/index.php/o-t--t-730978--.html) (Mar 2020) | A poster reports that Fabless Manufacturing and Kennedy Engineering document the 07K as sharing the 1.8T and 2.0 bellhousing pattern. Secondhand; the same thread notes vendor and forum claims vary. |

**Photos and write-ups of the bellhousing modification (all on Audi 01E/02J transmission bellhousings, not flat adapter plates):**
- [Project Pad — Brendan's 07K CQ rally car](https://theprojectpad.com/viewtopic.php?t=3087) (Jan 2019): photo gallery "01E Transmission Modifications / Bellhousing Mods". Shows the top of an 01E bellhousing cut away, the bellhousing outline traced in marker onto the 07K rear timing cover (stamped 07K 109 211 C), 1/8" plates TIG-welded over the resulting openings, and a test fit. The builder reports about 1.5 hours total, mostly measuring and test fitting.
- [Audizine — 2.5L I5 swap](https://www.audizine.com/threads/2-5l-i5-swap.681165/): the top two bellhousing mounting holes on the 01E are shaved off and the top of the transmission trimmed to bolt up to the 07K.
- [quattroworld — shave bellhousing to clear timing cover on 07K](https://forums.quattroworld.com/tt/msgs/299342.phtml) (2016): same pattern, bellhousing shaved to clear the timing cover.
- [Race3 07K longitudinal transmission cut template](https://www.race3.ca/product-page/01e-07k-transmission-cut-template): $88 CAD 3D-printed template to trace where to cut an 01E (B4/B5) or 0A3/02X (B6/B7) bellhousing. For Audi transmissions only.
- No photos or tutorial found for relieving a flat adapter plate (such as the JNC plate Wilkie cut) or for fitting an 8HP bellhousing to the 07K. The Fabless Manufacturing page asks customers to contact them for grinding photos.

**8HP adapter kits that exist for the 1.8T pattern (none lists the 07K):**
- Adamat ADM-VQ18T-8HP4575 — [Adamat](https://www.adamat.com.pl/en/vw-group-1-8t-2-0tfsi-1-9tdi-2-0tdi-swap-kit-adapter-plate-flywheel-bmw-zf-8hp45-8hp50-8hp70.html): €764.28 net, 37.5 mm plate, billet flywheel, 1.8T/2.0TFSI/1.9TDI/2.0TDI, crank version chosen at order (6-bolt or 8-bolt), starter Bosch 1986S00760.
- DomiWorks VW 1.8T/1.9T — [DomiWorks](https://www.domi-works.com/en-gb/products/vw-1-8t-1-8t-to-bmw-8hp-45-50-70-75-n47-n57-b57-b58-s58-adapter-kit): €1,143.95, 33 mm plate, SS2541 billet flywheel.
- Both list only the N57 bellhousing pattern (8HP70/75 N57, 8HP50/51 B58/B48, 8HP75 B57, 8HP76 S58). N63 and Dodge 8HP70 patterns are not listed. VR6 kits are separate products ([Adamat VR6/R32/R36 kit ADM-VR6-8HP4575-FP](https://www.adamat.com.pl/en/vw-audi-porsche-vr6-r32-r36-basic-swap-kit-for-bmw-zf-8hp45-8hp50-8hp70.html)) because the VR6 bellhousing pattern differs from the four-cylinder one ([VW Vortex, 1990 Golf 07K swap thread, p.7](https://www.vwvortex.com/threads/1990-golf-gl-2-5-07k-engine-swap.9407795/page-7): "the VR6 02j bell housings have a different bolt pattern compared to the 4 cyl 02j bell housing", reported secondhand; Grassroots above agrees).

**Before ordering an adapter:**
- [ ] Measure the Phase 2b 07K crank flange bolt count and rear-face dowel spacing.
- [ ] Ask Adamat and DomiWorks whether the 1.8T 8HP kit fits the 07K: crank flange (6 vs 8 bolt), dowel spacing, starter, and cam chain housing clearance against the plate thickness.
- [ ] Measure how far the 07K rear timing cover (07K 109 211 C) protrudes past the engine's rear face and compare it to the adapter plate thickness (Adamat 37.5 mm, DomiWorks 33 mm) to see whether the plate or the 8HP bellhousing needs relief; Wilkie cut his JNC plate to fit.

---

## Tools

- Engine crane + load leveler
- Transmission jack (PITTSBURGH 70185)
- Coolant drain pan (5L+)
- Oil drain pan
- Standard socket set (M8–M17), torque wrench
- Scaniverse (free, iPhone 16 Pro) — engine bay envelope scan for downpipe clearance work
- Creality Pika structured-light scanner + M4 Max MacBook Pro USB-C tether in the garage — engine mount mating-feature capture at full 0.03 mm blue-laser precision. CrealityScan 4 macOS handles capture + mesh cleanup on the MacBook; STL exports to the desktop for Fusion 360 bracket design. iPhone 16 Pro is backup tether (Wi-Fi 6, 0.08 mm) and handles Scaniverse envelope scans. See project plan → Pre-Fabrication: 3D Scanning Workflow and Build Machines & Software.
- Calipers — measure 07K exhaust-side boss hole spacing and thread spec (M10×1.5 expected) as redundancy to the structured-light scan
- Electrical connector picks (Lisle 57750) for harness disconnect
- Brady M210 wire label printer — relabel anything disconnected

---

## Procedure

### Pre-Pull: 3D Scan & Documentation

1. **Photograph all hose routing before touching anything** — every coolant line, oil line, vacuum line, and wiring loom in the engine bay. These references are invaluable when building 07K routing six months later. Use the same bay; label connections in photos.

2. **Envelope scan of engine bay with M52 in place — Scaniverse (iPhone 16 Pro LiDAR).**
   - Multiple passes from all angles; highest available resolution. Purpose is *clearance envelope* — steering rack, firewall, subframe, hood inner, brake booster. LiDAR is the correct regime for this (keep-out volume, not a mating surface).
   - Export as OBJ → Blender (downpipe routing path as Bezier curve, later — after 07K + turbo are actually installed).
   > ⚠️ **Pitfall:** Do the scan with a mostly-stock looking bay — accessories on the engine, not removed. The fabricator needs the real constraints (steering rack, firewall, subframe) relative to the engine position.

3. **Mating-feature scan of mount interfaces — Creality Pika + M4 Max MacBook Pro USB-C tether.**
   - Scan the **07K block exhaust-side mount boss area on the engine stand** in blue-laser mode at 0.03 mm accuracy (during Phase 2b or before drop-in below).
   - Once the M52 is pulled (below), scan the **E36 subframe mount pads and crossmember** in blue-laser mode at 0.03 mm accuracy — MacBook is portable to the garage, so full precision available on the chassis-bound features.
   - CrealityScan 4 macOS handles capture + mesh cleanup on the MacBook. Export STL → transfer to desktop (AirDrop / iCloud / OneDrive / USB-C) → Fusion 360 (Insert Mesh) → design custom mount brackets around real bolt-hole positions.
   - iPhone 16 Pro is backup tether (Wi-Fi 6, 0.08 mm) if MacBook is unavailable — still ~4× tighter than the bolt pattern actually requires.
   - 3D-printed PLA/PETG bracket templates are **fitment verification only — not structural.** Validate bolt hole alignment between 07K exhaust-side bosses and E36 subframe, then discard.
   - **Caliper backup measurements** (redundancy against a bad scan): 07K exhaust-side boss hole center-to-center spacing; 07K boss thread spec (expected M10×1.5 — verify with tap at teardown); E36 subframe mount pad center-to-center spacing (engine out).
   > See `../E36_9000RPM_Project_Plan_Verified.md` → Pre-Fabrication: 3D Scanning Workflow and → Build Machines & Software for full workflow.

### Cooling System Drain

4. Let engine cool completely. Remove expansion tank cap. Open drain cock at bottom of CSF radiator (or remove lower hose) and drain into pan. Disconnect heater core hoses at firewall and drain residual.
   > ⚠️ **Pitfall:** Drain coolant and oil **before** pulling. A running engine full of coolant becomes a spillage event the moment the first hose is disconnected. Coolant in the oil pan from sloppy draining contaminates the new 07K bearings.

### M52 Pull

5. Disconnect battery (negative first).

6. **Wiring disconnect sequence:**
   - Unplug the engine-side mating plug at the firewall bulkhead connector — single-connector disconnect, cabin wiring untouched.
   - Disconnect 07K alternator charge wire and D+ excite wire at the alternator (Radlok tool-free if fitted).
   - Disconnect SPAL fan harness if it routes through the engine bay (typically stays in bay).
   - Tag and bag any remaining individual connectors still on the M52 that aren't on the bulkhead plug.
   > ⚠️ **Pitfall:** Label every hose and connector as you remove it — the 07K bay will look different, and you will not remember where the M52 AC line went months later. Source: `E36_DIY_Build_Checklist.md` Phase 3b Chassis.

7. Remove air intake, intercooler piping, and BOV plumbing.

8. Disconnect remaining coolant hoses (heater lines, overflow, upper and lower radiator hoses — already drained). Plug open ports on the car side to catch drips.

9. Disconnect AC line bracket if present (electric compressor lines from Phase 3b may not be routed yet — if they are, cap carefully; R134a).

10. Drain engine oil via sump plug into drain pan.

11. Remove exhaust downpipe at manifold flange or at the turbo outlet (whichever was used for Phase 3a). Support the downpipe before unbolting — it falls.

12. Disconnect power steering hydraulic lines (if HPS pump was still on M52). Cap immediately — PS fluid is a fire hazard near hot exhaust.

13. Attach engine crane to M52 via lifting eyes. Raise just enough to unload the mounts.

14. Unbolt engine mount bolts (engine-to-mount bracket bolts). Do **not** unbolt the subframe-side brackets — those remain and the 07K mounts bolt to the same locations (or are welded custom brackets in the same zone).

15. With a second person guiding, hoist M52 clear of the engine bay. Watch the intake manifold on the firewall and the exhaust side on the steering shaft.
    > ⚠️ **Pitfall:** Reference [E36 engine removal (YouTube)](https://www.youtube.com/watch?v=kracqUH216s). The M52 lifts at an angle — raise front slightly first to clear the subframe. Solo removal is possible but a second spotter is much safer.

16. Unbolt M52 from the 8HP adapter plate and set aside on engine stand. The 8HP stays in the car.

### Engine Mount Fabrication (Shop)

**Vendor survey (no off-the-shelf E36 kit exists):** Race3's only BMW 07K kit is E30-specific ([race3.ca/07k-swap-related](https://www.race3.ca/07k-swap-related), out of stock — and it does not adapt: E36 subframe mount pads sit ~8" further rearward and ~15mm wider than E30's, so the kit's chassis tabs land wrong and only the block-side geometry would be reusable); S&P Automotive covers VW Mk1 only; Iroko Industries covers Audi B5/B6/B7 only. Custom fab is the path. Two useful leads: **Race3 advertises private-label part design, 3D scanning, and reverse engineering** ([race3.ca](https://www.race3.ca/07k-swap-related), info@race3.ca) — they already hold 07K mount geometry from the E30/Audi kits, so an E36 variant is an email quote rather than a greenfield design. **All production longitudinal kits hang the intake-side mount off the iABED housing** (Iroko's B-chassis kit lists the "IABED adapter block" as required; Race3's Audi mounts are designed around it) — the iABED housing in this build doubles as the intake-side mount boss, and the exhaust side uses the block's OEM bosses, so the custom brackets should follow the same architecture.

17. With the bay empty, take final measurements for the custom 07K engine mounts. Supply the **dedicated structured-light scan STL data** (block boss geometry + subframe pad geometry — see Pre-Pull step 3), caliper redundancy measurements, and 07K boss thread spec to Race3 / JNC (or chosen fab shop). Mounts are welded steel — **shop-mandatory**. Free reference for the fab shop: a 07K exhaust flange 3D scan, flat DXF, and dimensioned drawing are posted free on Cults3D (D1LLERMFG) — useful alongside the bay scans for manifold/downpipe work.

18. **07K exhaust-side boss spec:** expected M10×1.5 — verify with tap at teardown. Confirm boss center-to-center spacing with calipers before the fab drawing is finalized. A mount built to wrong spacing is scrap.

### 07K Preparation (Before Drop-In)

19. Install S&P Ti exhaust stud kit on the 07K head (if not done at Phase 2b). Factory studs are too short for the SPA TMW22 manifold. Do this on the stand — much easier than in the car. Each stud has a **4mm internal hex** at the head-side tip — thread by hand, snug with an Allen key to the shoulder. Anti-seize (nickel or copper) on threads. Standard install method on all quality VW/Audi stud kits (S&P, ARP, Arcane, 034Motorsport all use the same broached-tip design).

20. Mount all accessories that can go on the stand:
    - iABED longitudinal oil filter housing (already pre-installed at Phase 2b — confirm)
    - iABED baffled oil pan (already pre-installed — confirm)
    - Pierburg CWA400 mounting bracket (if pre-mounting; wire after install)
    - Alternator (bolt to 07K alternator mount bosses)
    - TTRS/RS3 damper `07K105243H` crank pulley (installed at Phase 2b)

21. **Swap starter:** Remove the Phase 1 George W. Hill adapter + N54 starter from the M52 (if reusing the adapter). Install `068911024GX` VW longitudinal starter directly to the 07K block — this is the correct starter for a longitudinal 07K; it bolts directly without the Hill adapter.
    > ⚠️ **Pitfall:** The N54 starter used in Phase 1 on the M52 is NOT the correct starter for the 07K. `068911024GX` (or OEM equivalent `068911024H`) is the VW longitudinal unit. Wrong starter = no engagement or damaged ring gear.

### 07K Drop-In

22. **Rig the 07K for installation using the load leveler — two fixed attachment points required.**

    Web slings are not suitable here. The load leveler cannot function without two fixed points along the crankshaft axis to pivot against.

    | End | Attachment | Hardware |
    | --- | --- | --- |
    | Gearbox / timing-chain end | Two M10×1.5 DIN 580 shoulder eyebolts into the T03001 bolt holes on the block's end face. These are the same three M10×1.5 threaded bosses used by the VW T03001 lateral bracket (factory stand-mount tool). Use holes 1 and 3 (the 40 Nm pair — wider spacing gives a more stable two-point hang). | McMaster `3100T12` |
    | Belt-pulley end | M10 eyebolt through the intake-side OEM motor mount boss at the front of the block, or through an upper hole in the OEM accessory bracket if still installed. Confirm a usable M10×1.5 boss is accessible here during Phase 2b teardown — if not, fabricate a simple bracket (50 mm angle iron + welded M10 nut) that picks up existing head or block bolt holes at this end. | McMaster `3100T12` |

    Attach both eyebolts to the load leveler chains (HF SKU 96497). Pre-wind the leveler adjuster toward the gearbox/timing-chain end (the heavier end with the timing chain housing) until the assembly test-hangs approximately level. Test-lift 50–75 mm off the stand, verify the angle, then adjust before committing to the bay drop.

    > ⚠️ **Pitfall:** Eyebolts must be fully threaded to the shoulder — partial engagement fails at load. Torque to 40 Nm hand-snug and verify the eye orientation is in-plane with the load leveler chain before lifting.

23. With a second person guiding, lower 07K into engine bay. Pass exhaust side (driver side) down first to clear the steering shaft and firewall.
    > ⚠️ **Pitfall:** Do not torque engine mount bolts until the engine is hanging freely at the correct height and the 8HP adapter plate is loosely mated. Torquing mounts before final positioning locks you into a misaligned drivetrain. Source: `E36_DIY_Build_Checklist.md` Phase 3b Chassis.

24. Loosely mate the 07K bellhousing face to the Chatham CNC adapter plate on the 8HP. Install bellhousing bolts finger-tight.

25. Set the engine on the custom mounts. Install mount bolts finger-tight.

26. **Align:** Verify drivetrain angle with a digital angle gauge on the bellhousing face (should match the 8HP's design angle — typically 0–1° down at the rear). Adjust load leveler until correct.

27. Torque bellhousing bolts to spec (VW standard M10 = 45–50 Nm). Then torque engine mount bolts.

28. Install the 07K alternator B+ charge wire and D+ excite wire. The alternator D+ (excite) terminal must be wired to a switched 12V source in the body harness — without it the alternator will not charge reliably from cold start. See `maxxecu-07k.wv` notes on alternator wiring.

29. Plug in the engine-side mating plug at the firewall bulkhead — single-connector re-connect. Proceed to `34-ecu-harness-final.md` for trigger offset and base map load before any start attempt.

---

## References

- `E36_DIY_Build_Checklist.md` — Phase 3b, Chassis: Engine Install (lines 632–651)
- `E36_9000RPM_Project_Plan_Verified.md` — Phase 3b Pre-Fabrication / 3D Scan Workflow
- `harnesses/maxxecu-07k.wv` — engine-side bulkhead plug pin group reference
- [E36 engine removal (YouTube)](https://www.youtube.com/watch?v=kracqUH216s)
- Chatham CNC — mike@chathamcnc.com / 919-740-9748 (07K adapter plate, N63 or custom bellhousing)
- Euromotive Autohaus — 1306 W Chester Pike, West Chester PA · (610) 416-5702
