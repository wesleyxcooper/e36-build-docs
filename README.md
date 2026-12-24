# E36 Build Docs

Planning documents and bill-of-materials CSVs for the E36 restomod build.

> **Bay orientation convention — all docs:** Use **intake side** and **exhaust side** as the primary references. These are fixed to the engine geometry regardless of steering configuration. "Driver" and "passenger" are avoided because this is a RHD build.
> - **Intake side** = RHD passenger side = same side as the M52/07K intake manifold and throttle body.
> - **Exhaust side** = RHD driver side = same side as exhaust manifold, downpipe, and OEM front power distribution box.

> **8HP compatibility — cross-reference the MaxxECU list before buying:** MaxxECU supports GEN1 8HP45/70/90 only, RWD output only (no transfer-case control), and only the Bosch TCU IDs on its [8HP hardware identifier list](https://www.maxxecu.com/webhelp/advanced-8hp-hardware_identifier.html); several IDs are listed as NOT SUPPORTED. The TCU ID is inside the transmission (mechatronic), so it cannot be read before purchase; MaxxECU reads it with the ACDP-2 identification step once the unit is in hand ([reflash procedure](https://www.maxxecu.com/webhelp/advanced-8hp-reflash_procedure.html)).
>
> Before buying any unit:
> 1. Record the donor make, model, year, and VIN if available.
> 2. Record the ZF Stückliste number, any other case engravings, and the barcode sticker (photos from the seller).
> 3. Cross-reference the donor vehicle against the example vehicles on the MaxxECU list. Start-stop donors are most likely supported; the 2011 F11 550i, 2013 F07 540i, and 2013 F13 650 are listed as NOT SUPPORTED.
> 4. Read the second digit group of the ZF Stückliste number (`1087 0xx xxx`): `014` is the 8HP70 HIS variant (start-stop, a good sign); `010` is the non-start-stop 8HP70; `020` / `024` are X (AWD, transfer case) and must be avoided ([Transmida](https://www.transmida.lt/en/automatic-transmission-parts/zf-2/8hp70-8hp70x-ga8hp70h-ga8hp70z-his)). HIS is ZF's hydraulic impulse storage accumulator fitted to start-stop units ([ZF](https://web.archive.org/web/20090719174513/www.zf.com/corporate/en/products/innovations/8hp_automatic_transmissions/lower_consumption/lower_consumption.html)). This is a hint, not proof, and it does not give the Bosch TCU ID. See "Reading the ZF case tag" in the project plan for the full number decoding.
>
> Once the unit is in hand, confirm the TCU ID with the ACDP-2 identification read before any flash. If the ID is not listed, contact MaxxECU support; the list only covers IDs they have seen.

## Planning Docs
- [Project Plan](E36_9000RPM_Project_Plan_Verified.md)
- [DIY Checklist](E36_DIY_Build_Checklist.md)
- [Enhancements & Side Projects](E36_Enhancements_SideProjects.md)
- [Euromotive Shop Intake](E36_Euromotive_ShopIntake.md)
- [Euromotive Handoff](E36_Euromotive_Handoff.md)
- [Wheel Shortlist (B8S4)](B8S4_Wheel_Shortlist.md)
- [RHD E36 Notes](rhd%20e36.md)

## Bill of Materials (CSV)
| File | Description |
|------|-------------|
| [E36_Phase0_Chassis.csv](E36_CSVs/E36_Phase0_Chassis.csv) | Phase 0 — Chassis |
| [E36_Phase1_Foundation.csv](E36_CSVs/E36_Phase1_Foundation.csv) | Phase 1 — 8HP, ECU, fuel, suspension |
| [E36_Phase1_Combined.csv](E36_CSVs/E36_Phase1_Combined.csv) | Phase 2a + Phase 1 — M5x turbo build + NA M52 completion |
| [E36_Phase2b_07KBuild.csv](E36_CSVs/E36_Phase2b_07KBuild.csv) | Phase 2b — 07K engine build |
| [E36_Phase3b_FinalSwap.csv](E36_CSVs/E36_Phase3b_FinalSwap.csv) | Phase 3b — Final swap + turbo |
| [E36_Phase4_Calibration.csv](E36_CSVs/E36_Phase4_Calibration.csv) | Phase 1 Cal / Phase 4a / Phase 4b — tune, break-in, flex fuel validation |

## Technical Diagrams

### 8HP70 Tunnel Fitment — E36 vs Dodge 8HP70
Generated Aug 2026. Dimensions marked `*` are community estimates with no primary source. Dimensions marked `✓` are cited from primary sources.

| Diagram | View | Source |
|---------|------|--------|
| [Top/Plan View](e36_8hp70_tunnel_topview.svg) | Looking down — tunnel footprint vs 8HP70 pan + length | [DomiWorks 717.6mm](https://www.domi-works.com/pages/transmission-information) · [GRM pan 257mm](https://grassrootsmotorsports.com/forum/grm/zf-8hp70-transmission-dimensions/260842/) · [TeamImpulse S5D-320Z 533mm](https://teamimpulse.style/2021/01/27/zf-transmission-swap/) (physically measured) |
| [Front Cross-Section](e36_8hp70_tunnel_xsection.svg) | Looking forward at crossmember — tunnel arch vs case + boss protrusions | [lateral-g T56 comparison](https://lateral-g.net/forums/printthread.php?t=59958) · [guruautowerks boss grind](https://www.guruautowerks.com/) |

**Key findings:** 8HP70 case (~228mm wide) clears E36 tunnel inner (~256mm*) with ~14mm each side. Bellhousing mounting bosses (+21mm/side) are the primary collision — grind ~7 bosses (angle grinder, 1–2 hrs, no sheet metal cutting). Pan (257mm wide, **44mm deep** — stock plastic pan per [Truck Master Diesel](https://truckmasterdiesel.com/products/trans-pan-8hp70-low-w-collar-bk)) extends below floor — ground clearance issue only, not tunnel conflict. 8HP70 is 717.6mm total vs **533mm** for stock ZF S5D-320Z manual — ~185mm longer; new crossmember position + custom driveshaft required.

> ⚠️ **Diagram confidence caveat:** These are schematic illustrations, not engineering drawings. Cited dimensions: `717.6mm` total length (DomiWorks), `257mm` pan width (GRM — physically measured), `44mm` pan depth (Truck Master Diesel: "deepest section of the stock plastic pan measures 1.75 inch"). All other dimensions (`*`) are community estimates with no primary source — E36 tunnel widths (256mm, 286mm) in particular have no BMW dimensional drawing to back them. **Do not use these diagrams for fabrication clearance decisions — mock-up with the actual transmission.**

## Related
- [Wiring repo (e36-wiring)](https://github.com/wesleyxcooper/e36-wiring)
- [Google Sheets BOM](https://docs.google.com/spreadsheets/d/1RvWglJQ5h60HYXyukfPzipnDcFYT3F9rwGVZZGb-tCE)
