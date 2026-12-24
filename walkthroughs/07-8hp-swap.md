# 8HP70 Transmission Swap

**Phase:** 1  
**System tags:** `[DRIVETRAIN]` `[ECU]` `[ELECTRICAL]`  
**Shop-mandatory:** No (full DIY — bench flash and in-car mechanical installation)  
**Prerequisites:** MaxxECU installed, EWS2 bypassed, and M52 running on MaxxECU with Getrag still in place (see `11-ecu-chassis-wiring.md`). Rear subframe reinforcement and subframe reinstall complete. Driveshaft measurement taken and order placed before trans goes in.

---

## Controller Selection — Decision Deferred to Build Start (May 2027)

Four controller products exist for controlling the ZF 8HP from an aftermarket ECU. All support GEN1 8HP45/70/90 unless noted.

| Approach | Product | Architecture | Status |
| --- | --- | --- | --- |
| **MaxxECU native (current plan)** | MaxxECU RACE / RACE H2O | Reflashes OEM TCU via ACDP-2; CAN control from MaxxECU. No separate TCU hardware. | Available — beta since May 2024. GEN1 8HP45/70/90 only. |
| **TurboLamik** | TurboLamik TCU 2.0 | Replaces OEM TCM PCB entirely; direct solenoid control; works with any ECU. | Available since 2014. GEN2 (8HP50/75) support available. |
| **Haltech Ti8HP** | Ti8HP + Nexus R3 | Same philosophy as MaxxECU (reflashes OEM TCU + CAN); built into Haltech ecosystem — no ACDP-2 needed. Pre-terminated harness included. | Q1 2027 — SEMA 2026 preview only. GEN1 at launch, GEN2 later. |
| **Ecumaster EMU 8HP** | EMU BLACK or EMU PRO | Same philosophy as MaxxECU — reflashes OEM TCU + CAN control from the EMU, no separate controller. Self-service TCU unlock/flash via Ecumaster USBtoCAN + free 8HP Toolkit app. | Early Access Nov 2026 — application-gated for experienced EMU users; full release TBD. BMW-sourced units only at launch: 8HP50 (GEN2) + 8HP70 (GEN1). |

**MaxxECU path (current plan):** ACDP-2 rental (~$200/week from Seems Legit Garage, plus a $425 refundable deposit) is the one extra step — bench flash only, no car required. Full feature set including shift points 1,500–9,000 RPM, virtual clutch, rev-match. Single ECU for engine and transmission. Ref: [MaxxECU GEN1 8HP feature page](https://www.maxxecu.com/features/8hp_gearbox).

> **TODO — recheck cheaper ACDP-2 rental stock before Phase 1:** [LSE90](https://lse90.com/products/maxxecu-8hpxx-tcu-programming-tool-rental-acdp-2-module-package-zf-8hp-transmission) ($500 upfront, $375 refunded, prepaid UPS both ways, about $105 net) was out of stock on Dec 16 2026 and may be temporary. Seems Legit Garage ($200/week + $425 refundable deposit) is the in-stock stateside rental. MaxxECU's own store no longer lists a rental (it says "Talk to your dealer"). Fallbacks: [Dark Arts Performance](https://www.darkartsperformance.com/services/maxxecu-8hp-flashing) flash service $360; MaxxECU store "8HP GEN1 firmware flash" $414.69 (mail-in TCU, 1–2 weeks).

**TurboLamik:** Physically replaces the OEM TCM PCB (solder work required inside mechatronics). Full direct solenoid control — no OEM firmware limits, no CAN dependency for shift logic. Works with MaxxECU, Haltech, or any ECU. TurboLamik is mandatory if the final transmission unit is GEN2 (8HP50/75). Ref: [Latimer Technologies — TurboLamik vs MaxxECU vs CANTCU comparison](https://latimerxtech.com/blog/turbolamik-vs-maxxecu-vs-cantcu-8hp-controller-comparison/) · [8HPtheWorld — GEN1/GEN2 decision table](https://www.8hptheworld.com/maxxecu-vs-haltech-turbolamik-8hp-canada).

**Haltech Ti8HP:** Previewed at SEMA 2026, targeting Q1 2027. Requires Haltech Nexus R3 ECU ($2,585). No ACDP-2 needed — OEM TCU reflash happens through Haltech's system. Pre-terminated harness plugs directly into Haltech terminated harnesses. Launch features: torque table, shift load correction, upshift torque reduction, downshift throttle opening. Haltech lists transbrake and mappable shift points as planned at release (gear limits, skip shift, and converter lockup conditions too; clutch control is not supported), while the reseller [Racing Solutions](https://racingsolutions.com.au/blogs/tech-guides/haltech-ti8hp-zf-8hp-nexus-ecu) says custom shift points are not available at launch. **Virtual/simulated clutch: not at launch and no firm commitment — Haltech Instagram (Nov 2026) characterized it as "hopeful" post-release only.** M50/M52 terminated engine harness for Nexus R3 available via Tuned by Shawn (~$1,662.50, 60-day lead). Total Haltech path ~$4,500 vs ~$3,360 MaxxECU RACE path. **For 07K path: MaxxECU only** — no documented Haltech 07K builds exist in the community. Ref: [Haltech Ti8HP press release](https://www.haltech.com/news-events/haltech-is-previewing-the-ti8hp-at-sema-2026/) · [Tuned by Shawn M50/M52 harness for Nexus R3](https://www.tunedbyshawn.com/product-page/haltech-bmw-e36-obd1-harness-conversion).

**Ecumaster EMU 8HP:** Announced Nov 2026 — Early Access program open but application-gated for experienced EMU users; full release TBD, so firmware is not obtainable on demand today. Same TCU-reflash + CAN architecture as MaxxECU, with self-service unlock/flash via Ecumaster USBtoCAN (~$146–169) + free 8HP Toolkit Windows app — no ACDP-2, no emailing support for firmware files; the USBtoCAN doubles as the PMU16 config tool already needed in Phase 3b. Launch support is BMW-sourced units only (8HP50 GEN2, 8HP70 GEN1 — covers the N63 8HP70Z, not the Dodge Ram unit). Available at launch: BMW F-series shifter or EMU-emulated paddles/buttons/sequential lever (DCTShifter wires to EMU switch inputs the same way). Custom shift points and virtual clutch are listed as "Coming soon" on [ecumaster.com/products/8hp](https://www.ecumaster.com/products/8hp/), not at launch. Transbrake appears on the [ecumasterusa.com beta page](https://ecumasterusa.com/pages/zf-8hp) (closed beta from late Nov 2026, full release TBD) but not the global product page — unconfirmed. Planned next units: 8HP45 and 8HP75; Ecumaster's [Dec 2026 reel](https://www.instagram.com/p/Dg7xOX1htZH/) mentions another 8HP version in development (no details) — check whether it covers the Dodge unit. Wiring is the same five-circuit TCU interface (KL30 / KL15 / GND / CAN H/L, KL30-before-KL15 sequencing is a ZF requirement either way) but no pre-terminated trans harness exists — DIY from the donor pigtail. EMU Black has a single CAN 2.0B bus (TCU shares it with PMU16/dash); EMU PRO has two. No Ecumaster M52 terminated harness — the official M50 PNP adapter is pinned for Motronic 3.3.1, not the M52's MS41; third-party MS41 PNP adapters exist (PNPECU €510, Ecumaster AU AU$495, ShopECU £285) reusing the stock engine loom, with the same M50 VANOS / M54 cam-sensor swap required. Adapt-Lab sells an off-the-shelf E36 EMU Black bracket ($119.95) that fits the OEM DME pocket — eliminates the custom plate the RACE H2O needs (see `11-ecu-chassis-wiring.md` Step 1). Unpublished as of Nov 2026: pricing/license fee, TCU CAN bitrate, RPM ceiling, flash reversibility, non-BMW donor support. Ref: [ecumaster.com/products/8hp](https://www.ecumaster.com/products/8hp/) · [ecumasterusa.com 8HP beta page](https://ecumasterusa.com/pages/zf-8hp) · [Ecumaster community official 8HP thread](https://community.ecumaster.com/t/zf-8hp-official-thread-questions-success-failures/6517).

**Key deciding factors (May 2027):** Which 8HP unit is in hand (GEN1 → MaxxECU or Haltech; GEN2 → TurboLamik); whether Ti8HP is shipping and reviews are positive; whether MaxxECU GEN2 SPORT has a terminated M50 harness (see `11-ecu-chassis-wiring.md`); whether Ecumaster 8HP has reached full release with confirmed transbrake, published pricing, and a terminated trans harness.

---

## Path Ranking

| Option | Path | Unit | Notes |
| --- | --- | --- | --- |
| 1 | BMW 8HP70Z N63 (RWD), MaxxECU native, DomiWorks N63 adapter kit | 1a–1c (see "Alternate donor" below) | Parts for this path are marked "BMW N63 path" in the table below. |
| 2 (backup) | Dodge RWD Charger/Challenger Scat Pack 6.4L 8HP70, SLG M5x→Dodge adapter kit | 2a–2c (see "Backup donor" below) | Parts marked "Dodge path". No AWD→RWD adapter needed for an RWD car unit. |
| 3 (do nothing) | Ram 1500 4WD 8HP70 already in hand | FB-R1 | Needs the DomiWorks AWD→RWD adapter (SKU 22005004). |

## Parts

| Part | PN / Source | Cost |
| --- | --- | --- |
| ZF 8HP70 (Dodge RAM 1500 unit, in hand) | FB-R1 — 2014 Ram 1500 4x4 8HP70, GEN1 confirmed (STUECKL 1087), TCU inferred `1034420288` / Bosch `0260550074` | $700 delivered |
| Yanhua ACDP-2 TCU flash tool | [MaxxECU store](https://maxxecu.com/store/gearbox/tools/yanhua-acdp-2-8hpxx-tcu-tool-package) | Rent ~$200/week + $425 refundable deposit ([Seems Legit Garage](https://www.seemslegitgarage.com/product-page/maxxecu-flasher-tool)) / Buy ~$737.80 |
| Dodge TMU (remove from case) | Mopar `52014750AD` — discard after removal | — |
| M10×1.0 threaded caps (plug exposed ATF ports ×2) | Hardware supply | ~$5 |
| HPR × Improved Racing TCH-102-T2 Thermostatic Cooler Adapter | [HPR Tuning](https://hpr-tuning.com/products/dodge-ram-thermostatic-transmission-cooler-adapter) (SKU: `HPR-THERMO-TCA-RAM`) | ~$300 |
| HPR Setrab 8HP ATF cooler kit (Setrab 625 cooler + lines) | [HPR Tuning](https://hpr-tuning.com) | See HPR listing |
| ZF LifeGuard Fluid 8 (`S671 090 312`) | BMW/ZF dealer or online | ~$15–18/qt × ~9.5 qt |
| N54 8-bolt automatic flexplate — **N57 path only** | BMW PN `11227553157` ([ECS Tuning ES#20413](https://www.ecstuning.com/b-genuine-bmw-parts/flexplate/11227553157/)) | ~$80–150 used / ~$810 new — **not needed for N63 path** (DomiWorks kit includes billet 4340 flywheel) |
| Flexplate bolts — **BMW 8HP path only** | BMW PN `11227522125` | — |
| George W. Hill M5x Starter Adapter — **BMW N57/N63 path only** | [Hill Performance](https://www.hillperformance.com/products/starter-adapter) | $160 |
| N54 starter — **BMW N57/N63 path only** | BMW PN `12412354701` | — |
| SLG BMW Starter Adapter + M52 starter (in hand) — **Dodge path** | [SLG](https://www.seemslegitgarage.com/product-page/bmw-starter-adapter) | $100 — positions M52 starter through Dodge bellhousing |
| Adapter plate — **BMW N63 path** | [DomiWorks M5x/S5x → 8HP70/75/90/95 N63/N74 Adapter Kit](https://www.domi-works.com/products/bmw-m5x-s5x-standard-tilt-to-bmw-8hp-70-75-90-95-n63-n74) | **$1,310** — includes 23mm dual-pattern adapter plate, billet 4340 flywheel, N63/N74 TC mount, and all hardware. No separate flexplate required. (Verified domi-works.com Nov 2026.) |
| Adapter plate — **BMW N57 path** | [PMC Motorsport M5x→N57](https://pmcmotorsport-shop.com/product-eng-2998-Gearbox-Adapter-Plate-BMW-M50-M52-M54-S50-S52-S54-BMW-ZF-8HP-8HP70-8HP50-GS6-53DZ.html) | ~$350 — plate + bolts only; source N54 flexplate `11227553157` separately (~$80–150 used) |
| Adapter plate — **Dodge path** | [SLG BMW M5X/S5X to Dodge 8HP Adapter Kit](https://www.seemslegitgarage.com/product-page/bmw-m5x-to-dodge-8hp) — Chatham CNC (mike@chathamcnc.com / 919-740-9748) remains a custom alternative | $1,575 — includes billet adapter plate, billet aluminum flywheel with steel ring gear, and all hardware. Plate engraved "Challenger/Charger/Hellcat" but fits RAM 1500 HEMI unit: RAM HEMI and Challenger/Charger both use the Dodge smallblock bellhousing pattern per DomiWorks 3D-scan data — [domi-works.com/pages/dodge-8hp-transmission-identification](https://www.domi-works.com/pages/dodge-8hp-transmission-identification). ⚠️ RAM 1500 Ecodiesel uses a different (Ecodiesel-specific) bellhousing pattern and is NOT compatible. ⚠️ E36 tunnel clearance unconfirmed: SLG tested on E46 and noted "some banging on the tunnel"; verify E36 fitment at mock-up after TMU delete. |
| DomiWorks Dodge 8HP70/75 RAM 1500 AWD→RWD Adapter Kit | [DomiWorks direct](https://www.domi-works.com/products/dodge-8hp70-75-ram-1500-and-ram-ecodiesel-awd-to-rwd-conversion-adapter-kit-1350) (SKU 22005004) | ~$1,069 |
| Guru Autowerks Adjustable Dodge 8HP Mount (BMW-style) | [SLG "E8X/E9X for Dodge 8HP Ram/Charg..."](https://www.seemslegitgarage.com/product-page/adjustable-universal-dodge-8hp-transmission-mount) or [Guru E9x/E8x direct](https://www.guruautowerks.com/product-page/ls-8hp70-75-upbrkt-bmw-e9x-e8x) | $240–$250 (+$50 Energy Bushing) |
| SLG E36/Z3 8HP Crossmember | [SLG](https://www.seemslegitgarage.com/product-page/e36-dct-crossmember) or [HPR direct](https://hpr-tuning.com) | $205 |
| SLG Custom 1-Piece Aluminum Driveshaft | [Seems Legit Garage](https://www.seemslegitgarage.com/product-page/single-piece-driveshaft) | $1,350 |
| SPICER #3-2-119 yoke — **Dodge AWD + DomiWorks path (this build)** | Included with DomiWorks SKU 22005004 output flange | Included |
| ~~OEM Dodge output flange — **Dodge 2WD "Truck" path only**~~ | ~~PN `68417910AA`~~ | ~~—~~ **NOT APPLICABLE — this build uses the 4WD DomiWorks kit (SKU 22005004) which includes the SPICER #3-2-119 yoke; the 2WD OEM flange is not needed** |
| SLG 8HP Park-Lock Kit — manual park release without engine/hydraulic power | **Dodge unit (in hand):** [SLG Dodge 8HP Park-Lock Kit](https://www.seemslegitgarage.com/product-page/dodge-8hp-park-release-kit) — Standard or GT handle, from $200. **BMW unit (if switching to N63):** [SLG BMW 8HP Park-Lock Kit](https://www.seemslegitgarage.com/product-page/bmw-park-lock-kit) — GT handle sold out as of Oct 2026; Standard may be available; check back-in-stock. GT variant adds a locking arm that positively holds the release position (useful for trailer loading, alignment, tow-off-track without an assistant holding the handle). Both kits: 6061 aluminum transmission-side components, black anodized; steel zinc-coated cable stay. | From $200 (Dodge) |
| DCT Shifter E36 *(order at 8HP commissioning — not needed before swap)* | [dctshifter.com](https://dctshifter.com/) — 270GT Aluminum / 290GTE Carbon / 390GT | $454 |
| MaxxECU 8HP GEN1 CAN harness #2287 | [MaxxECU store](https://www.maxxecu.com/store/gearbox/8hp/maxxecu-8hp-gen1-cable-harness) / [LPS](https://lpsfab.com/products/maxxecu-8hp-gen1-cable-harness-bmw-8hp-shifter) | ~$368.61 |
| Pre-flashed MaxxECU TCU — only if the donor TCU ID is not on the MaxxECU list (GEN1 8HP45 / 8HP70 only) | [Rocket Speed Shop](https://rocketspeedshop.com/products/8hp45-8hp70-tcu-with-maxxecu-binary-5-flash) (used Bosch `0260550074`, Binary 5, 2 in stock Dec 23 2026) · [Zed Performance](https://shop.zedperformance.co.uk/maxxecu-8HP45-8HP70-tcu-control-unit) £259.99 · [PVE](https://www.p-v-e.co.uk/product/maxxecu-preflashed-tcu/) £298.80. Rocket's photo shows the connector sleeve and its stainless clip attached; confirm they are included. Swapping the TCU means removing the mechatronic from the case, then the TCM from the valve body ([ZF ServiceLine 8HP45](https://avtgr.ru/upload/iblock/cd0/xoacsmmx6fj0xvjjv1ldw6m6r8aul5sa/8HP45.pdf), [Sonnax Zip Kit instructions](https://d2q1ebiag300ih.cloudfront.net/uploads/part/4590/ZF8-ZIP-IN.pdf?v=1702921063515)); reassemble with the seal kit in the next row. Before refitting the pan, terminal tip to sleeve end should measure about 37 mm; a badly seated or aged sleeve causes intermittent communication faults and leaks ([NZ Wiring](https://nzwiring.com/gearbox-conversions/8hp-conversion/8hp-troubleshooting/), [Gearbox Insider](https://gearboxinsider.com/blog/zf-8hp-mechatronic-sleeve-leak/)). | $382 |
| ZF mechatronic seal kit — needed whenever the mechatronic comes out (guiding sleeve, adapter and double ring gaskets, sealing tube) | `1087.298.412` (8HP45/70) or `1087.298.413` (HIS) ([ZF Aftermarket](https://aftermarket.zf.com/media/master/downloads/zfa_transmissions_seal_kits_flyer_en.pdf)) · [eBay #840185469899](https://www.ebay.com/itm/840185469899) | ~$42–$59 |
| Mail-in TCU flash (alternative to ACDP-2 rental) — supported TCU IDs only | [Nalu Performance](https://naluperformance.com/products/8hp-mechatronics-firmware-flashing-service) — no warranty, no refunds, shipping both ways at your cost | $150 |
| ISO mini relay (reverse light) | Bosch `0 332 209 150` or equivalent — 12V coil, ≥10A contact | — |
| 1N4007 flyback diode (×2: relay coil + VANOS solenoid) | Electronics supply | < $1 |

### Alternate donor: BMW 8HP70Z N63 (RWD) — current candidates

Prices and stock checked Dec 23 2026. For this path use the DomiWorks N63 adapter kit, the Hill starter adapter (or SLG starter adapter), an N54-pattern flexplate only if the kit does not include the flywheel, and a 96 mm or 110 mm output flange matched to the donor (see Parts above).

| Rank | Seller / stock | Donor | Miles | Price | Contact | Confirm before buying |
| --- | --- | --- | ---: | ---: | --- | --- |
| 1a | Chuck's Auto Parts Solutions, Douglassville PA · `C26J58` · [part page](https://www.chucksparts.com/parts/BMW/BMW_550I/C26J58/2015/TRANSMISSION+_TRANSAXLE/1003804623?tag=1003804623) | 2015 BMW 550i RWD, VIN `WBAKN9C54FD961348`, BMW PN `24008605570` | 94,000 | $425 In Stock (eBay [#820347522167](https://www.ebay.com/itm/820347522167) $760.85, free freight) | 484-925-0904 / 484-925-1099 | Unit on shelf, pickup, torque converter included, ZF tag, casting number, barcode sticker |
| 1b | Orthodox Auto Parts, Philadelphia PA · `6F0012` (car-part.com) | 2015 BMW 550i 4.4L AT, tested | 118,000 | $420.25 | 215-344-8299 / 215-867-2888 | RWD (`GA8HP70Z`, not `X`), torque converter, ZF tag, casting number, barcode sticker, VIN |
| 1c | Orthodox Auto Parts, Philadelphia PA · `6F2318` (car-part.com) | 2015 BMW 650i 4.4L AT, tested | 85,000 | $420.25 | 215-344-8299 / 215-867-2888 | Same as 1b; MaxxECU lists the 2013 F13 650 as NOT SUPPORTED, so confirm the VIN and build date |

ZF tag second digit group on `1087 0xx xxx`: `014` = 8HP70 HIS (start-stop, a good sign for MaxxECU support); `010` = non-start-stop; `020` / `024` = X (AWD, transfer case) — avoid ([Transmida](https://www.transmida.lt/en/automatic-transmission-parts/zf-2/8hp70-8hp70x-ga8hp70h-ga8hp70z-his)). The Bosch TCU ID cannot be read before purchase; confirm it with the ACDP-2 identification read before any flash.

### Backup donor: Dodge RWD 8HP70 (Charger/Challenger Scat Pack 6.4L) — current candidates

Facebook Marketplace, Philadelphia PA, checked Dec 23 2026. Use the SLG M5x→Dodge adapter kit, SLG starter adapter and Guru Dodge mount (Dodge path parts above). The 6.4L is an 8HP70 ([ATSG](https://atsg.gzdiagnostics.com/BOOKS/ZF8HP45-55-70.pdf)).

| Rank | Seller | Donor | Miles | Price | Listing | Confirm before buying |
| --- | --- | --- | ---: | ---: | --- | --- |
| 2a | Lilt Oz (21 ratings, joined 2015) | 2017 Scat Pack 6.4L | 30,000, with torque converter | $600 OBO | [FB listing](https://www.facebook.com/marketplace/item/1078218008409598/) | VIN, ZF tag, casting number, RWD with no transfer case |
| 2b | Jay Douglas (6 ratings, joined 2012) | Scat Pack 6.4L (year not stated) | 40,000 | $600 (was $750) | [FB listing](https://www.facebook.com/marketplace/item/1320107936868832/) | Year, VIN, torque converter, ZF tag, RWD |
| 2c | Lilt Oz | Charger Scat Pack 6.4L | 73,000, with torque converter | $1,000 OBO | [FB listing](https://www.facebook.com/marketplace/item/1025691176914459/) | Same as 2a |

The listings do not show a VIN. The VIN gives year, model, engine and drive, which are the keys on the MaxxECU list: Dodge Charger 2018 (8HP70) and Challenger Hellcat 2016 (8HP90) are TCU ID `1034420267`, Dodge RAM Classic 5.7 2020 RWD and Dodge Charger 2021 are `1034420288`, both supported ([MaxxECU hardware identifier](https://www.maxxecu.com/webhelp/advanced-8hp-hardware_identifier.html)). Confirm the actual ID with the ACDP-2 read before any flash.

---

## Tools

- [PITTSBURGH 2000 lb. Low-Profile Transmission Jack, item 70185](https://www.harborfreight.com/2000-lb-low-profile-transmission-jack-70185.html) (mandatory — 8HP is significantly heavier than the Getrag; do not attempt without one). 7-1/16 in. to 31 in. lift, saddle tilt 30° forward / 10° back / 12° side ([manual](https://manuals.harborfreight.com/manuals/70000-70999/70185-193175491763.pdf)). Use the safety strap or load-restraint device on the unit.
- Flywheel lock tool (for manual flywheel removal — do not substitute a screwdriver)
- Torque wrench covering 6, 44, and 55 lb-ft ranges
- Metric socket set and breaker bar
- Yanhua ACDP-2 with AC adapter (bench flash — supplies 12V to TCU without the car)
- iOS device or PC for ACDP-2 Mini app (iOS recommended; Android has documented folder-permission issues) / PC software at [acdpmaster.com](https://www.acdpmaster.com/en/download.html)
- Wire crimpers, heat gun, 18 AWG wire for DCT Shifter and reverse light relay wiring

---

## Reference: 8HP Dimensions, Weight, and Durability Upgrade

**Length and weight vs a Nissan CD009 (350Z 6-speed manual).** Measured and weighed on camera in [@d_p_u_k's CD009 vs 8HP reel](https://www.instagram.com/p/DhDLVNwiZWR/):

| | ZF 8HP | Nissan CD009 |
| --- | --- | --- |
| Bellhousing face to start of output flange | **685 mm** | 740 mm |
| Weight | **88 kg (~194 lb) with torque converter** | 62 kg (~137 lb) |
| Overdrive | Double (0.667 top gear) | Single |

- The 8HP is 55 mm shorter than the CD009 but 26 kg heavier, so the transmission jack and two-person lift in the procedure are not optional.
- The 685 mm figure runs from the unit's own bellhousing face to the flange. It varies with the donor and the hardware on the unit: BMW and Dodge cases and bellhousings differ, this build's Dodge Ram AWD unit adds the DomiWorks AWD→RWD adapter at the output, and the engine-side adapter plate or Ultim8HP interface adds length at the front. The Dodge unit's TMU adds lateral width until it is deleted (Pre-Swap step 4). Measure the finished stack (plate + case + AWD→RWD adapter) before sizing the driveshaft.

**Optional durability upgrade: Pure Drivetrain Solutions (PDS) ZF 8HP70 build.** This is a rebuild service on your own unit, not a new transmission. Prices are from the resellers [Speed Logic](https://speedlogicauto.com/products/zf-8hp70-stage-2-transmission-rebuild) and [Rockford Speed](https://www.rockfordspeed.com/products/zf-8hp70-transmission-upgrade); PDS publishes no rated torque capacity or lead time.

| Stage | Price |
| --- | --- |
| Stage 1 | $5,999 |
| Stage 2 (billet super alloy hub drives, upgraded clutches and steels throughout, heat-treated hard-anodized baskets, upgraded valve body seals, modified cog drives/shafts for lubrication) | $9,999 |
| Stage 3 | $14,999 |
| High-stall race torque converter add-on (Stage 2) | +$1,750 sending your core / +$2,250 buying a core |

- Not included: freight both ways and the core. The Dodge 8HP70 already in hand ($700) can serve as the core.
- Field evidence: [KIES Motorsports](https://www.instagram.com/p/Dg-MwbsuXMA/) reports a G80 M3 on a PDS Stage 2 transmission and converter, and says another Stage 2 car has held 1,000 hp with many track passes since 2022-2023 ([full video](https://youtu.be/5Am3dl913Zc)). That is the shop's claim, not a published rating.

---

## Procedure

### Pre-Swap (Bench)

1. **Send Binary5 pre-confirmation email to MaxxECU before renting ACDP-2.**  
   Email `support@maxxecu.com`: *"We need Binary5 (MAPS 004) for virtual clutch / analog pedal position support. TCU is Dodge 8HP70, CPU `1034420288` / Bosch `0260550074`. Please confirm Binary5 is available for this TCU before we proceed."*  
   Binary5 is labeled "BETA 1" and is distributed manually — MaxxECU sends firmware files per-customer after receiving your TCU binary dump. If only Binary4 is available for this unit, virtual clutch is unavailable; DCT Shifter still functions in digital (binary) mode, and C2 AIN 5 wiring for clutch position is not needed.

2. **Bench flash via Yanhua ACDP-2 — no car required.**  
   The ACDP-2 AC adapter supplies 12V directly to the TCU via the mechatronic connector. Two sessions: (1) read TCU ID + binary dump → email dump + screenshot to `support@maxxecu.com`, stating trans origin (2014 Ram 1500 8HP70 Dodge); (2) receive firmware files from MaxxECU, then flash. Confirm exact TCU hardware ID via ACDP-2 read before any flash — verify against [MaxxECU hardware identifier page](https://www.maxxecu.com/webhelp/advanced-8hp-hardware_identifier.html).  
   > ⚠️ **Pitfall:** The flash must be completed before CAN control will function. After flash, TCU firmware is MaxxECU-only and cannot be used with the OE Dodge ECU. Rent the ACDP-2 if possible — single use in this build.

3. **Pan drop and ATF inspection (bench).**  
   Drop all 13 pan bolts and remove the plastic Dodge pan. Do not rely on the drain plug alone (M18×1.0, 8mm hex, 8 Nm) — pan drop gives access to the magnet and filter. Inspect pan magnet: fine black/gray metallic paste = normal wear ✅; bronze/copper-colored flakes = clutch friction material degradation ⚠️; aluminum shavings = case/planetary wear ⚠️. Inspect drained fluid in a white container: dark brown or burnt smell = stressed history. Drain and replace regardless of history.  
   > ⚠️ **Pitfall:** Chrysler quick-lube shops routinely top Dodge 8HP70s with ATF+4 — it is the wrong fluid. ATF+4 has incompatible friction modifiers that cause clutch micro-slipping and accelerated pack wear. Replace with **ZF LifeGuard Fluid 8 (`S671 090 312`)** only. Per FCA service manual: "NOT compatible with ATF+4 or any other current FCA US LLC transmission fluid."

4. **TMU delete — bench job before installation.**  
   The Dodge Transmission Management Unit (TMU, Mopar `52014750AD`) is bolted to the left side of the case (passenger side in RHD E36). It uses Ram 1500 coolant routing that does not exist in the E36 chassis and will not fit the E36 tunnel (~228mm case + ~60–80mm TMU lateral protrusion vs ~256mm inner tunnel width). BMW 8HP70 units never have this component — it is absent from all BMW-sourced swap photos. Remove 4 bolts; TMU separates into two pieces: coolant heater body + cast aluminum manifold (houses TBV + cooler line ports). Remove both as a unit from the case. Reference: [RevMax delete manual](https://manuals.plus/m/d0ce99a6bd3cd18188a5abebed567d585dc6320d60b1577f57e77db30a5fd270) · [RamForum TBV assembly diagram](https://www.ramforum.com/threads/8hp70-thermostatic-valve.109089/).  
   > ⚠️ **Pitfall:** Do this on the bench before the transmission goes near the car. The same job in-car is significantly harder. The TMU has coolant hose connections — cap the two coolant fittings with rubber caps if storing the TMU-on unit temporarily.

5. **Plug exposed ATF case ports immediately after TMU removal.**  
   Two threaded ATF ports are now exposed in the case (cooler-in and cooler-out). Thread M10×1.0 caps into both — do not leave open during storage or transport.

6. **Install HPR × Improved Racing TCH-102-T2 Thermostatic Cooler Adapter.**  
   Bolt-on to the two exposed Dodge case ports. Kit includes both 17mm and 18.5mm O-ring sleeve adapters for the case ports. Built-in thermostat: bypasses the cooler until 160°F, fully open at 181°F — eliminates rough cold shifting from overcooling and allows the transmission to reach operating temp quickly. Outputs: -8AN male. Route AN lines to the Setrab 625 cooler.

7. **Reinstall pan and bench pre-fill.**  
   Install new filter, reinstall pan. Tip transmission on its side. Open fill plug (right rear of case, M18×1.5, 8mm hex, 35 Nm). Pour in ~9L ZF LifeGuard Fluid 8. Reinstall plug. Add ~0.5L extra above 9L to account for cooler and line volume once installed in car. **Never start the engine with no ATF — mechatronic solenoids are ATF-lubricated and a dry start destroys them immediately.**

---

### Getrag Removal

8. **Support the engine before Getrag removal.**  
   Place a floor jack with a wood block under the oil pan to prevent the rear of the engine from dropping when the transmission is removed.

9. **Disconnect the driveshaft at the differential end first, not the trans end.**

10. **Remove the crossmember and lower the Getrag on a transmission jack.**  
    > ⚠️ **Pitfall:** Use the transmission jack — the Getrag is heavy and awkward to lower alone. The 8HP is significantly heavier than the Getrag. Two people minimum for the 8HP installation step.

---

### Flexplate Swap

11. **Install flywheel lock tool. Do not use a screwdriver in the ring gear.**  
    > ⚠️ **Pitfall:** A flywheel lock tool is required to hold the crank from rotating while breaking loose the flywheel bolts. Using a screwdriver in the ring gear damages teeth that are needed for the starter. Torque the new flexplate bolts to spec with thread locker.

12. **Remove manual flywheel. Install automatic flexplate — path-dependent:**
    - **BMW N57 path:** N54 8-bolt automatic flexplate PN `11227553157`, bolts PN `11227522125`. Apply thread locker. Torque to BMW factory spec.
    - **BMW N63 path (current):** DomiWorks billet 4340 flywheel included in M5x→N63 adapter kit — install per DomiWorks instructions. No OEM flexplate purchase required.
    - **Dodge path:** Flexplate PN must be confirmed with Chatham CNC before ordering — do not assume the BMW N54 flexplate PN applies to the Dodge bellhousing. Confirm PN with Chatham CNC adapter supplier as part of the custom adapter engagement.

---

### Starter Adapter

13. **Install starter adapter — path-dependent:**
    - **Dodge path:** [SLG BMW Starter Adapter](https://www.seemslegitgarage.com/product-page/bmw-starter-adapter) ($100) — positions the M52 starter (in hand) correctly through the Dodge bellhousing. The SLG M5x→Dodge adapter kit billet flywheel includes the steel ring gear; no separate ring gear sourcing needed. ⚠️ SLG's kit is validated on Challenger/Charger; DomiWorks confirms RAM HEMI shares the same smallblock bellhousing pattern, but the Hellcat has a unique starter location — call SLG (631) 905-9675 to confirm the starter pocket geometry is identical on the RAM 1500 HEMI unit before ordering.
    - **BMW N57/N63 path:** George W. Hill M5x Starter Adapter ([Hill Performance](https://www.hillperformance.com/products/starter-adapter), $160) + N54 starter PN `12412354701`. Reference [adapter demo video](https://youtu.be/bWVo-TpdQCQ). Do not use the Hill Performance adapter with the Dodge bellhousing — geometry is BMW-specific.

---

### Adapter Plate Installation

14. **Install engine→8HP adapter plate — path-dependent. Confirm path before ordering.**

    | Path | Adapter | Cost |
    | --- | --- | --- |
    | **Dodge** | [SLG BMW M5X/S5X to Dodge 8HP Adapter Kit](https://www.seemslegitgarage.com/product-page/bmw-m5x-to-dodge-8hp) | $1,575 — includes billet adapter plate + billet aluminum flywheel with steel ring gear + all hardware. Chatham CNC (mike@chathamcnc.com / 919-740-9748) is a custom alternative. Plate engraved "Challenger/Charger/Hellcat" — RAM 1500 HEMI fits (same Dodge smallblock bellhousing pattern). RAM Ecodiesel does NOT fit (different bellhousing). Source: [DomiWorks Dodge ID](https://www.domi-works.com/pages/dodge-8hp-transmission-identification) |
    | **BMW N63** | [DomiWorks M5x/S5x → 8HP70/75/90/95 N63/N74 Adapter Kit](https://www.domi-works.com/products/bmw-m5x-s5x-standard-tilt-to-bmw-8hp-70-75-90-95-n63-n74) | **$1,310** — includes adapter plate, billet flywheel, N63/N74 TC mount, all hardware |
    | **BMW N57** | [PMC Motorsport M5x→N57](https://pmcmotorsport-shop.com/product-eng-2998-Gearbox-Adapter-Plate-BMW-M50-M52-M54-S50-S52-S54-BMW-ZF-8HP-8HP70-8HP50-GS6-53DZ.html) | ~$350 |
| **Ultim8HP bellhousing (primary option once available)** | [DomiWorks Ultim8HP](https://ultim8hp.domi-works.com/) — U8Core (fits 8HP70/75/76) + BMW M5x/S5x engine interface. Replaces the 8HP bellhousing instead of adding a plate; one core works with any 8HP70/75/76 regardless of donor engine. | M5x interface: $2,100 billet (Jan 2027), $1,650 hybrid (Jan 2027). Core: $995 billet (in stock), $495 cast (Jan 2027). The page does not say whether the interface price includes the Core. Prices excl. VAT, dates preliminary. Source: [variants page](https://ultim8hp.domi-works.com/variants.html) |

    > ⚠️ **Pitfall:** Do NOT order PMC or DomiWorks M5x adapters for the Dodge unit — those are BMW-bellhousing-specific (N57 and N63 patterns respectively). The Dodge 8HP70 has a different bellhousing face.

    > **Ultim8HP and the 07K phase:** Because the Core is generic and only the engine interface is engine-specific, the M52 phase and the 07K phase would reuse the Core and swap the interface. Ultim8HP lists no VW 1.8T/07K interface (only the M5x/S5x, Toyota, LS, Coyote, Mazda, Nissan, Honda, Ford, Volvo and similar; Barra and BMW M10/M30/S38 are planned). Ask DomiWorks for a VW interface instead of stacking an M5x→07K adapter behind an M5x bellhousing, which would add length in a tunnel that is already tight. DomiWorks already sells a [VW 1.8T/1.9T → 8HP N57 adapter kit](https://www.domi-works.com/en-gb/products/vw-1-8t-1-8t-to-bmw-8hp-45-50-70-75-n47-n57-b57-b58-s58-adapter-kit) (33 mm plate + billet flywheel); the listing names 1.8T/1.9T only and never says 07K. Forum and vendor evidence says the 07K shares the 1.8T bellhousing pattern, with clearance needed at the rear timing cover; confirm the fit with DomiWorks (evidence and checklist in `30-07k-install.md` → 07K and 8HP Bellhousing Pattern). Whether it fits the Dodge 8HP70 unit in hand is not stated on the site; confirm with DomiWorks. Reel comments: [DomiWorks reel](https://www.instagram.com/reels/Dgh3mVqMOe1/).

    > ⚠️ **Tunnel clearance:** SLG's own testing on a turbo M52 E46 required "some banging on the tunnel." E36 tunnel dimensions are tighter than E46 — verify fitment at mock-up after TMU delete before final trim. Source: [SLG product page](https://www.seemslegitgarage.com/product-page/bmw-m5x-to-dodge-8hp)

---

### DomiWorks AWD→RWD Adapter

15. **Install DomiWorks AWD→RWD adapter (bench job — specific to the Dodge AWD unit in hand).**  
    Product: [DomiWorks Dodge 8HP70/75 RAM 1500 AWD→RWD Conversion Adapter Kit](https://www.domi-works.com/products/dodge-8hp70-75-ram-1500-and-ram-ecodiesel-awd-to-rwd-conversion-adapter-kit-1350) (SKU 22005004, ~$1,069 direct from DomiWorks — 9,500 SEK; MaxxECU store lists at $1,249.50 and may be out of stock; buy direct). Confirmed fitment: 8HP70/75 from RAM 1500 with 23-spline output ✅. Bolt-on anodized aluminum adapter housing a high-speed bearing + SS2541 steel output flange. Output: dual 1350 yoke (SPICER #3-2-119) + Supra MKIV pattern. Installs in under 1 minute.  
    > ⚠️ **Pitfall:** Confirm the sealing method with DomiWorks before final torque. The TC mounting face-to-adapter interface likely uses a machined O-ring or RTV sealant — not a separate paper gasket. DomiWorks does not call out a gasket in the kit contents. Email DomiWorks directly for the sealing spec. Clean the TC mounting face thoroughly before installing the adapter regardless of method.

    The DomiWorks adapter includes a mounting bracket on the adapter housing (machined boss/holes) for an optional output-end secondary support brace to the E36 tunnel. The primary rear mount is the Guru + SLG crossmember (see below); the output-end bracket role is determined at mock-up.

---

### 8HP Drop-In

16. **Lower 8HP into place on transmission jack. Align to adapter plate and crossmember.**  
    > ⚠️ **Pitfall:** The 8HP is significantly heavier than the Getrag. Two people minimum. A transmission jack on a floor makes this manageable — doing it with jack stands and a floor jack is possible but risks damaging the ECU wiring on the unit.

---

### Rear Mount System

17. **Install Guru Autowerks Adjustable Dodge 8HP Transmission Mount (BMW-style).**  
    At SLG, select dropdown **"E8X/E9X for Dodge 8HP Ram/Charg..."** — this is the BMW-style variant (dropdown label is truncated); it covers both Ram and Charger/Challenger and explicitly pairs with E36/E46 crossmembers. Do NOT select the Universal flat mount (that is for custom crossmember fabrication). Energy Bushing add-on (+$50) = urethane NVH isolator; recommended for track/drift use. Bolts to Dodge 8HP case via 4 "D1" bolts.  
    > ⚠️ **Verify with SLG** [(631) 905-9675](tel:6319059675) or email `sales@seemslegitgarage.com` before ordering: *"Does your E36/Z3 8HP crossmember work with a Ram 1500 AWD 8HP70 + Guru BMW-style Dodge mount + DomiWorks AWD→RWD adapter? Any length or geometry concerns vs. the Charger/Challenger unit?"* SLG documentation cites the Charger/Challenger as the primary reference — the Ram AWD + DomiWorks configuration adds overall length that must be verified.

18. **Install SLG E36/Z3 8HP Crossmember** ($205). Use included spacers for height adjustment. SLG states: "Fits wide variety of combinations, even a Dodge 8HP70 with a Guru rear mount."

19. **Torque sequence — follow in order:**

    | Fastener | Torque | Notes |
    | --- | --- | --- |
    | D1 bolts (mount to 8HP case) | **44 lb-ft** | Blue threadlock required |
    | M10 socket cap screws | **55 lb-ft** | After driveline angle is set |
    | M8 set screws | **6 lb-ft** | Final lock |

    **Conical spring washers must have cones facing bolt heads.** Verify orientation before final torque — this is called out specifically in Guru documentation.

---

### Driveshaft

20. **Order custom 1-piece aluminum driveshaft from [Seems Legit Garage](https://www.seemslegitgarage.com/product-page/single-piece-driveshaft)** ($1,350). Specify connection type at order time based on your path:

    - **Dodge AWD + DomiWorks adapter path (this build):** Connection is 1350 U-joint via DomiWorks adapter output flange (SPICER #3-2-119 yoke — included with DomiWorks kit). **Measure from the DomiWorks adapter flange face to the diff input flange at ride height, with the adapter installed.** Specify "Dodge 8HP70 AWD + DomiWorks adapter" when ordering.
    - **Dodge 2WD "Truck" path:** Connection is 1350 U-joint via OEM Dodge flange PN `68417910AA`. Specify "Dodge 8HP70 RWD output" when ordering. [SLG "RAM 1350" yoke adapter](https://www.seemslegitgarage.com/product-page/3102-42x-t35-alfy-07-flange-yokes) ($70 billet / $70 cast) bolts directly to the 2WD output flange.
    - **BMW N57 or N63 path:** 96mm guibo flange on trans → BMW guibo (flex disc) → driveshaft. Specify "BMW 8HP70 N57" or "BMW 8HP70 N63" when ordering.

---

### DCT Shifter Wiring

21. **Install DCT Shifter E36** ([dctshifter.com](https://dctshifter.com/), $454). All models (270GT Aluminum, 290GTE Carbon, 390GT) wire identically — choice is ergonomic. Per `maxxecu-m52.wv`:

    | Signal | Wire color | MaxxECU destination |
    | --- | --- | --- |
    | UP | Black | DIN 2 — Transmission UP shift (ECU_16PIN pin 16) |
    | DOWN | Blue | DIN 1 — Transmission DOWN shift (ECU_16PIN pin 15) |
    | GND | Brown | Sensor GND or chassis GND |

    **MTune:** Advanced → 8HP gearbox control → Shifter type → **8HP SEQ shifter**. Assign DIN 2 = UP, DIN 1 = DOWN.  
    Standstill logic (brake held): single DOWN = Reverse; single UP = Drive; double-tap DOWN = Park; double-tap UP = Manual. While driving: UP/DOWN = manual gear requests; unsafe shifts blocked automatically. **Hold UP** = launch control / transbrake (configurable hold time).  
    > ⚠️ **Pitfall:** Do NOT wire an OEM BMW CAN shifter in parallel with the DCTShifter in SEQ mode — the two paths conflict. The BMW 10-pin end of CAN harness #2287 must remain capped. That is the correct state.

---

### Park-Lock Kit — Cabin Cable Routing

> **TODO:** Find a primary source (forum thread, build log, or SLG install video) showing how builders route the cable and mount the handle specifically in an E36. SLG's install videos cover their DCT kit in a generic swap context — E36-specific tunnel access points and cable routing path are not yet confirmed from a primary source.

The transmission-side bracket bolts to the 8HP case at the parking pawl actuator point. A Bowden cable runs from there through the tunnel to the cabin-side handle. How that cable gets from the transmission tunnel into the cabin is not obvious:

- The E36 has a narrow center tunnel with limited penetration points between the transmission area and the cabin. The handbrake cable runs through the same general zone — that routing path is the natural reference for where this cable should follow.
- SLG states: *"Most customers mount the handle under the seat or along the transmission tunnel for quick access."* Under-seat (along the sill) or along the tunnel wall (above the carpet line) are both consistent with how the handbrake cable enters the cabin on the E36.
- The GT kit includes a zinc-coated steel cable stay with a threaded adjustment section — this mounts to the chassis or body to fix the cable's position near the handle end. The stay needs a solid body panel attachment point; the tunnel wall or the seat rail area are the logical candidates.
- **Standard handle:** any accessible pull point within reach from the driver seat works. No stay required — just a fixed bracket for the handle itself.
- **GT handle:** the locking arm needs to be reachable but not in the way of the seat or harness. SLG's DCT install shows the handle mounted low along the tunnel forward of the seat — same approach applies here.

---

### MaxxECU CAN Harness #2287

22. **Install MaxxECU 8HP GEN1 CAN harness #2287** (~$368.61 from [MaxxECU store](https://www.maxxecu.com/store/gearbox/8hp/maxxecu-8hp-gen1-cable-harness) or [LPS Fab](https://lpsfab.com/products/maxxecu-8hp-gen1-cable-harness-bmw-8hp-shifter)).  

    Pre-terminated: 2,100mm run → 12-pin GT150 connector (8HP TCU: CAN H/L, main 12V, wakeup, GND) + 1,800mm run → BMW F-series 10-pin CAN shifter connector (cap unused when running DCTShifter). Per `8hp-can.wv`:

    | TCU pin | Signal | Gauge | Source |
    | --- | --- | --- | --- |
    | TCU pin 13 | KL30 — main +12V, CONSTANT | 14 AWG | Powerhold relay (not ignition-switched) |
    | TCU pin 9 | KL15 — wakeup, IGN switched | 18 AWG | Ignition relay output |
    | TCU GND | Chassis GND | 14 AWG | Cabin distribution bar (bulkhead pin 9) |
    | TCU pin 5 | CAN H | 22 AWG twisted pair | MaxxECU CAN 1 (bulkhead pin 47) |
    | TCU pin 6 | CAN L | 22 AWG twisted pair | MaxxECU CAN 1 (bulkhead pin 48) |

    **Power sequencing is critical:** KL30 main power (TCU pin 13) must be live **10–15 seconds before** KL15 wakeup (TCU pin 9) is asserted. Use a powerhold relay: main 12V runs constant from first key-on; wakeup is key-on only. If both are on the same ignition-switched fuse, the TCU partially fails to initialize and SEQ mode will not function.  
    CAN bus: 500 kbps. MaxxECU CAN 1 has a built-in 120Ω terminator (cabin end). The MaxxECU GEN1 harness kit includes a 120Ω terminator at the TCU end (engine end).  
    > ⚠️ **Pitfall:** This harness is engine-agnostic and stays untouched at the 07K swap. It connects MaxxECU → 8HP TCU via CAN — the same MaxxECU and the same gearbox remain through all phases. Only the engine harness changes at Phase 3b.

---

### MTune Commissioning

23. **Configure MTune for 8HP CAN control:**
    - Advanced → 8HP gearbox control → Enable
    - Set ZF 8HP70 ratio table (4.71 / 3.14 / 2.11 / 1.67 / 1.29 / 1.00 / 0.84 / 0.67)
    - Advanced → 8HP → Shifter type → **8HP SEQ shifter**
    - Assign DIN 1 = Transmission DOWN shift; DIN 2 = Transmission UP shift
    - Set shift points (configurable 1,500–9,000 RPM)
    - **Virtual clutch (Binary5 required):** Advanced → 8HP → 8HP clutch control → `Enabled, Virtual clutch`. Set clamp start and clamp end. Calibrate AIN 5 = 0% pedal up, 100% pedal fully depressed. Do not skip clamp calibration — incorrect values produce wrong clutch pressure at pedal extremes.

      **Physical input — two options for the AIN 5 signal:**

      | Option | Method | Notes |
      |---|---|---|
      | A — standalone potentiometer | Separate hall-effect or wiper-type pedal position sensor wired to AIN 5 | Requires mounting a pedal or sensor bracket; wiper types wear over time |
      | **B — OEM E36 clutch pedal + pressure sensor (preferred)** | OEM E36 clutch pedal box retained; hydraulic pressure sensor tapped into existing clutch MC outlet port; sensor output → AIN 5 | Clutch pedal becomes dead mechanical linkage after 8HP swap — this reuses it. Pressure sensor has no moving contacts, more durable than potentiometer. Retains factory pedal feel and spring return. Map min/max pressure to 0–100% in MTune. |

      Option B confirmed in E36 8HP builds ([instagram.com/p/Dd-AFmfgqkB](https://www.instagram.com/p/Dd-AFmfgqkB/) — see build notes). Specific pressure sensor part number TBD — requires research for thread size matching OEM E36 clutch MC outlet port.

    - Transbrake: configure hold time on UP input
    - Reference: [MaxxECU 8HP Installation & Wiring](https://www.maxxecu.com/webhelp/advanced-8hp-installation_and_wiring.html) · [MaxxECU Virtual Clutch](https://www.maxxecu.com/webhelp/advanced-8hp-virtual_clutch.html)

---

### Reverse Light Relay

24. **Wire reverse light relay per `8hp-body-integrations.wv`.**  
    The Getrag's mechanical reverse switch is eliminated with the swap. All gear state now lives in MaxxECU via 8HP CAN. MaxxECU GPO drives the reverse lights via an interposed relay.

    **GPO assignment (Phase 1):** GPO 1, accessed at the `BOOST_SOLENOID` Superseal 2-pin connector (pin 2) in the MaxxECU M50 terminated harness. On NA M52 Phase 1, this connector is unpopulated (no turbo). Splice a new 18 AWG wire from GPO 1 signal (pin 2 of the Superseal connector) to relay coil pin 85.

    **Relay wiring:**

    | Relay pin | Connection |
    | --- | --- |
    | 85 — Coil − (low-side) | GPO 1 signal (MaxxECU sinks to GND when in Reverse) |
    | 86 — Coil + | OEM IGN relay +12V (body harness) |
    | 30 — Contact in | Fused +12V, 15A mini blade fuse |
    | 87 — Contact out | X20 engine-side pin 10 (BL/GE wire — reverse light body circuit) |

    **Flyback diode:** 1N4007 across relay coil. Cathode (banded end) → pin 86 (+12V). Anode → pin 85 (GPO). Required to prevent GPO output damage from coil back-EMF.

    **MTune:** Outputs → GPO 1 → Function: **"Transmission Reverse"**.

    X20 pin 10 is the correct target for a manual-gearbox E36 (no EGS module). X20 pin 22 (EGS automatic path — GN/WS) is left floating. No body harness modification is needed — the relay output replaces the mechanical switch at the existing X20 pin 10 connection.

    > ⚠️ **Pitfall:** Do not splice the GPO wire directly into the reverse light bulb circuit without a relay. The E36 reverse light current is higher than a MaxxECU GPO is rated for. The GPO drives the relay coil only (~150 mA); the relay switches bulb power.

---

### Starter Inhibit

25. **Configure starter inhibit in MTune — software only, no relay required** (per `8hp-body-integrations.wv`).  
    MTune: Advanced → Starter control → Starter inhibit → inhibit crank when gear is not P and gear is not N.  
    Requires MaxxECU to be in the starter crank circuit. If the stock E36 start circuit bypasses MaxxECU (starter relay coil wired directly to X20 pin 18 without MaxxECU in the path), add a MaxxECU-controlled relay in series with the starter relay coil to bring it under ECU control.

---

## References

- `8hp-can.wv` — MaxxECU ↔ 8HP TCU CAN + power wiring ([diagram](https://htmlpreview.github.io/?https://github.com/wesleyxcooper/e36-wiring/blob/main/output/8hp-can.html))
- `8hp-body-integrations.wv` — reverse light relay + starter inhibit ([diagram](https://htmlpreview.github.io/?https://github.com/wesleyxcooper/e36-wiring/blob/main/output/8hp-body-integrations.html))
- `maxxecu-m52.wv` — full MaxxECU M52 harness, GPO/DIN assignments ([diagram](https://htmlpreview.github.io/?https://github.com/wesleyxcooper/e36-wiring/blob/main/output/maxxecu-m52.html))
- `body-x20.wv` — X20 bulkhead connector pinout, X20 pin 10 reverse light path ([diagram](https://htmlpreview.github.io/?https://github.com/wesleyxcooper/e36-wiring/blob/main/output/body-x20.html))
- [MaxxECU 8HP Feature Page](https://www.maxxecu.com/features/8hp_gearbox)
- [MaxxECU 8HP Installation & Wiring](https://www.maxxecu.com/webhelp/advanced-8hp-installation_and_wiring.html)
- [MaxxECU 8HP Hardware Identifier](https://www.maxxecu.com/webhelp/advanced-8hp-hardware_identifier.html)
- [MaxxECU 8HP TCU Firmware](https://www.maxxecu.com/webhelp/advanced-8hp-tcu_firmware.html)
- [MaxxECU Virtual Clutch](https://www.maxxecu.com/webhelp/advanced-8hp-virtual_clutch.html)
- [Guru Autowerks FAQ — Dodge 8HP70/75 Swap](https://www.guruautowerks.com/post/faq-n54-n55-s55-to-8hp70-75-dodge-adapter-bmw-e9x-e8x-e6x)
- [DomiWorks AWD→RWD Adapter Product Page](https://www.domi-works.com/products/dodge-8hp70-75-ram-1500-and-ram-ecodiesel-awd-to-rwd-conversion-adapter-kit-1350)
- [HPR TCH-102-T2 TCA Product Page](https://hpr-tuning.com/products/dodge-ram-thermostatic-transmission-cooler-adapter)
- [RevMax TMU Delete Manual](https://manuals.plus/m/d0ce99a6bd3cd18188a5abebed567d585dc6320d60b1577f57e77db30a5fd270)
- [RamForum TBV Assembly Diagram](https://www.ramforum.com/threads/8hp70-thermostatic-valve.109089/)
- [Hill Performance Starter Adapter — Demo Video](https://youtu.be/bWVo-TpdQCQ)
- [DCT Shifter Installation Guide](https://dctshifter.com/pages/installation)
