# E36 Restomod — Enhancement & Side Project Ideas

> **Purpose:** Cosmetic, comfort, and non-critical performance upgrades. None of these are required to make the car run — they're considered after the swap work is complete or in parallel as budget allows. Add, remove, or reprioritize freely.
>
> **System Tags:** `[EXTERIOR]` `[WHEELS]` `[DRIVETRAIN]` `[EXHAUST]` `[SUSPENSION]` `[WEIGHT]` `[TRACK]` `[BRAKES]` `[PLUMBING]` `[INTERIOR]` `[LIGHTING]` `[PROTECTION]` `[ELECTRICAL]`

---

## Fabrication & Machining Resources

> General-purpose resources for any precision machining or fabrication need across the build — brackets, adapter plates, custom housings, rotor hats, structural fab, etc.

| Resource | Type | Notes |
| :---- | :---- | :---- |
| **JLC CNC** | Online CNC machining (remote) | [jlcmc.com](https://jlcmc.com) · `@jlccnc_official` ([IG](https://www.instagram.com/p/DaAO7WoMmf0/)). Upload CAD (STEP/DWG), instant quote, factory-direct pricing. Aluminum, steel, and other materials. Prototypes to small-batch. Primary fallback when no local shop is available or competitive — covers any precision part in the build: adapter plates, custom brackets, rotor hat drilling, billet components, etc. |
| **Adjustable AN Wrench + TPU Jaw Covers** | Shop tool | The `@bendbrothers` concept ([IG](https://www.instagram.com/p/DcyMSnJtVWz/)): a 3D printed **TPU** adapter that clips over standard adjustable wrench jaws to make them non-marring on anodized AN fittings — soft enough that the fitting's anodizing is safe. **US option (wrench):** [Evil Energy adjustable AN wrench 3AN–20AN](https://www.amazon.com/EVIL-ENERGY-3AN-20AN-Adjustable-Aluminum/dp/B0D9QNVZV6) — $24.99 on Amazon, Diamond Bar CA, 6061-T6 aluminum. Their own Amazon listing notes to wrap jaws in electrical tape to avoid scratching — confirm this before use. **Better approach:** print TPU jaw covers for whatever adjustable wrench you already own — free STLs on Printables (search "adjustable wrench jaw covers TPU"). TPU is softer than aluminum and truly non-marring. |

---

## Exterior & Aero  [EXTERIOR]

### Name — "Pop Star"

The car's name. Applied as one or more of the following — all are cut vinyl or printed decal, reversible, no permanent modification:

| Format | Location | Notes |
| :---- | :---- | :---- |
| **License plate** | Front and/or rear | Custom plate: [licenseplatesinc.com](https://www.licenseplatesinc.com) or any local sign shop. Script lettering in Barbie Medium font. NJ does not allow a custom front plate on a registered car — front plate is cosmetic/show use only. |
| **Hardtop rear window banner** | Inside or outside of rear glass | Lettered vinyl strip across the lower third of the rear glass. Visible from behind and at angle. Best applied inside to protect from elements. Font: Barbie Medium. Color: white or chrome on the Lila Metallic body. |
| **Windshield banner** | Top strip of windshield | Narrow strip across the top of the windshield (sun strip style). Keep above driver sightlines — NJ law prohibits obstructing vision. |

Font reference: [Barbie Medium](https://fontmeme.com/fonts/barbie-medium-font/) — the 1991–1999 Barbie logo typeface. File in `rc-fleet/rc-popstar/assets/barbie-medium.ttf`. RC car uses the same name and font.

---

**Note:** All Fitmentlab kits are reinforced FRP (fiberglass). Convertible-specific variants exist. The rear arch line is raised ~20mm, which levels the car and eliminates the exposed-axle rake. Prep and paint required — kits ship raw.

| Component | Specification | Cost / Notes |
| :---- | :---- | :---- |
| **Widebody Overfenders** | **Fitmentlab E36 Cabrio "Phase 2"** | [fitmentlab.net/product/e36-cabrio](https://fitmentlab.net/product/e36-cabrio/) — **€380 (~$415 USD)**. Full kit: 2x front + 2x rear overfenders. Reinforced FRP. Convertible-specific variant — note: rear panels require ~20mm trim at top edge to meet convertible's lower waistline. Coupe kit also available if body style changes: [fitmentlab.net/product/e36-coupe](https://fitmentlab.net/product/e36-coupe/). |
| **Front Lip** | **Fitmentlab E36 P3 Front Lip** | [fitmentlab.net/product/e36-p3-front-lip](https://fitmentlab.net/product/e36-p3-front-lip/) — **€150 (~$165 USD)**. Pairs with Phase 2 or Phase 3 widebody kits. |
| **Rear Bumper Addons** | **Fitmentlab E36 Phase 3 Rear Bumper Addons** | [fitmentlab.net/product/e36-phase-3-rear-bumper-addons](https://fitmentlab.net/product/e36-phase-3-rear-bumper-addons/) — **€100 (~$110 USD)**. |
| **Widebody (Alt.)** | **Hard Motorsports / DTM Fiberwerks** | Established US-based alternatives with wider availability and more aggressive fitment options. Referenced by Apex Wheels fitment guide for extreme-offset setups. Search current inventory — no fixed storefront link. |

### E46 Fender Profile in Metal — Research References

> **Goal:** Achieve the E46 (M or non-M) fender arch shape on the E36 convertible via metal fabrication — not bolt-on FRP/ABS kits. Dedicated build threads documenting E46 donor steel grafted to an E36 cabrio are genuinely rare; the approach exists conceptually but is not well-documented publicly. Best path is a skilled fabricator using an E46 donor fender as a physical template to hammer/weld matching steel into the E36 arch. References below cover: (a) confirmation of the target profile, (b) technique references from comparable BMW metal widening work, and (c) an E36 cabrio custom fender build in-progress.

| Source | Summary | Link |
| :---- | :---- | :---- |
| **HARD Motorsport E36 Widebody** | Explicitly shaped from factory BMW E46 330 fender profiles — their words. Confirms the E46 330 arch geometry translates to the E36 body without gross incompatibility. Useful as a dimensional target: if the profile works as a bolt-on template, it works as a metal template too. ABS kit itself is not the goal — the profile reference is. | [hardmotorsport.com](https://www.hardmotorsport.com/hard-motorsport-bmw-e36-coupe-widebody-overfender-kit/) |
| **Bimmerforums: E36 M3 Track Car — Making E46 Fender Flares** | **Primary reference.** 1997 E36 M3 4-door sedan built for track use. Builder (bimerok) grafts E46 330 non-M front fenders onto the E36 using edge-to-edge welds (not overlap). All four arch inserts come from E46 front fenders — 4 fronts total, 2 reused for the E36 rears. Photo-documented process, full detail in OP and post #8. [Post #23332530](https://www.bimmerforums.com/forum/showthread.php?1727098-e36-M3-Track-Car-Prep-Making-e46-Fender-Flares-Pix-More&p=23332530#post23332530) confirms E46 330 non-M as donor (~$27/ea from RockAuto) and wheel sizing implications. [Post #24328928](https://www.bimmerforums.com/forum/showthread.php?1727098-e36-M3-Track-Car-Prep-Making-e46-Fender-Flares-Pix-More&p=24328928#post24328928) is the builder's own procedural summary for the rears. Skip the YouTube link in the first post and bimerok's post on page 2. | [Full thread](https://www.bimmerforums.com/forum/showthread.php?1727098-e36-M3-Track-Car-Prep-Making-e46-Fender-Flares-Pix-More) |

> **Process detail (from thread):**
>
> **Donor selection:**
> - **Material:** E46 front fenders — OEM and aftermarket — are **steel sheet metal**. Confirmed directly for the sedan body style: costautoricambi.com lists OEM `41358240405` (E46 sedan, 1998–2001) with feature ["Made of sheet metal"](https://www.costautoricambi.com/gb/lamierato/40639-front-left-fender-for-bmw-3-series-e46-1998-2001-oem-41358240405.html). Facelift sedan aftermarket equivalents are marketed as ["primed steel replacement"](https://ancientamerica.com/1999-2001-BMW-323i-325i-328i-330i-Primed-Steel-Replacement-Part-580277) and ["made from steel, just like the original"](https://premoli-automobiles.com/2002-2005-BMW-3-Series-330i-325i-Etc-Primed-Steel-220036/). The Bimmerforums build thread itself corroborates this — the builder cuts with a cut-off wheel and reciprocating metal saw, tack welds, and grinds flush ([posts #1 and #8](https://www.bimmerforums.com/forum/showthread.php?1727098-e36-M3-Track-Car-Prep-Making-e46-Fender-Flares-Pix-More)) — operations that only apply to steel.
> - **Variant differences — what actually matters:**
>   - **Sedan/wagon vs. coupe/cabrio:** *Different fenders, different OEM part numbers.* Sedan/wagon left = `41357042323`; coupe left = `41347065263` ([costautoricambi.com](https://www.costautoricambi.com/gb/lamierato/40646-front-left-fender-for-bmw-3-series-e46-coupe-2003-2006-oem-41347065263.html)). Coupe fender has a shorter rear section. **Use sedan front fenders** — that's what the thread used.
>   - **330i vs. 325i vs. 328i vs. 323i (non-M sedan):** **Same part.** BMW OEM `41357042323` fits 2001-2005 320i, 325i, 325xi, 330i, and 330xi sedan/wagon — one part number covers all of them ([BMW Parts Deal](https://www.bmwpartsdeal.com/parts/bmw-side_panel_front_left-41357042323.html)). Model designation on the eBay listing is irrelevant; buy whichever is cheapest.
>   - **Pre-facelift (1998–2001) vs. facelift (2001–2005):** Different OEM numbers — `41358240405` pre-facelift, `41357042323` facelift — due to headlight surround geometry. Arch profile is the same; either works for the graft. Facelift parts are easier to source.
>   - **E46 M3:** Wider, distinct part number. ~$275+/ea. Only relevant if targeting 11"+ wheel width at the rear (see sizing note below).
> - E46 non-M sedan front fenders (any model, 2001–2005 facelift preferred). You need 4 total — all from E46 *front* fenders, 2 used for E36 rear arches. Thread quoted ~$27/ea in 2011. Current pricing (Jul 2026):
>   | Source | Type | Per side | Notes |
>   | :----- | :--- | :------- | :---- |
>   | RockAuto ([2003 330i](https://www.rockauto.com/en/catalog/bmw,2003,330i,3.0l+l6,1411580,body+&+lamp+assembly,fender,1380)) | Aftermarket CAPA (TECHPRO) | **$17–49** | Only 1 of each in stock Jul 2026 — check before ordering |
>   | eBay (new aftermarket, primed) | Aftermarket steel | **$67–85** | Several listings for 02-05 E46 sedan; buy-it-now |
>   | Partify | Aftermarket | **~$110** | |
>   | BMW Parts Deal (genuine OEM) | OEM steel | **~$283–296** | Overkill — you're cutting the arch out |
>   - For a graft, primed aftermarket from eBay (~$68–85/side) is the sweet spot — 4× donor fenders ≈ **$270–340 total**.
> - E46 M3 fenders (~$275+/ea) only worth it for the rear if targeting 11"+ wheels. Non-M handles 10" front and rear easily. Experienced fabricator in thread (vjlax18, 2005–2006 builds) ran 9.5" front / 11" rear with 295s on non-M flares and notes "MUCH more work to get M fenders to work in the rear."
>
> **Front arch process (from OP posts #1 and #8):**
> 1. Rough-cut arch section from E46 fender with cut-off wheel, leaving excess
> 2. Mock up against E36 fender, mark excess, trim and smooth on grinding stone — iterate until satisfied
> 3. Place final piece against E36, trace with sharpie, score line with grinder
> 4. Cut stock E36 arch off with small reciprocating metal saw
> 5. Sand paint from both mating edges
> 6. Tack weld every ~2 inches, then knock high spots with a light hammer to align
> 7. Full weld alternating sides (prevent distortion/pull); grind welds flush
> 8. Bondo and block sand to blend
> - **Key method choice:** edge-to-edge weld, not overlapping the new piece over the old — gives a cleaner result
>
> **Rear arch process (from post #24328928 — builder's own words):**
> - "Cut the whole arch off, welded the E46 arch, once the arch was added I banged the original remains towards the new arch for better clearance"
> - Same E46 front fender donor piece, same weld method
>
> **E36 sedan vs. convertible note (post #61 — dallas02E39):**
> - E36 sedan front fender back half is longer than coupe — he had to fabricate custom fronts when doing his sedan, using E46 grafting as the starting method then going DTM-style all-metal. Convertible rear quarter beltline is lower than coupe — factor this into templating the rear arch insert height.
>
> **E36 front fender material:**
> - Also **stamped steel sheet metal** — same as the E46 donor. Confirmed by costautoricambi.com listing for E36 OEM fender `41358215271` (E36 1990–1998), which explicitly states ["Made of sheet metal"](https://www.costautoricambi.com/gb/lamierato/40638-front-left-fender-for-bmw-3-series-e36-1990-1998-oem-41358215271.html) — identical language to their E46 sedan listing. The graft is steel-to-steel throughout.
>
> **Philadelphia-area labor estimate (custom fab + paint):**
>
> Independent body shop rates in Philadelphia: **$90–145/hr** for most shops; premium/specialty shops (Center City, Main Line) run $115–165/hr ([woogoro.com](https://woogoro.com/philadelphia-pa-auto-repair-cost.html), [localservicecost.com](https://localservicecost.com/services/auto-body/)). Custom welding/fabrication shops lean toward the upper end. **This is not a standard repair — most volume body shops won't take it.** You need a shop comfortable with custom metal fab on European sheetmetal; expect to call around.
>
> | Phase | Est. Hours | Notes |
> | :---- | :--------- | :---- |
> | Fabrication (4 arches — 2 front, 2 rear) | 20–28 hrs | Fronts ~4–5 hrs each; rears ~6–8 hrs each (into unibody) |
> | Body work (filler, block sand, primer, 4 panels) | 8–12 hrs | |
> | **Subtotal — fab + body work** | **28–40 hrs** | |
> | Paint option A: color-match 4 panels + blend | +8–12 hrs | Blend into adjacent panels (doors, quarters) required for invisible seam |
> | Paint option B: full respray | +25–40 hrs | Strip, prep, mask, spray all panels |
>
> | Finish option | Est. labor cost | Est. materials | **Total est.** |
> | :------------ | :-------------- | :------------- | :------------- |
> | Fab + color-match new fenders only | $3,600–$6,200 | $500–$900 | **~$4,100–$7,100** |
> | Fab + full respray | $5,300–$10,000 | $700–$1,800 | **~$6,000–$11,800** |
>
> - Donor fenders add ~$270–340 to either option (see pricing table above).
> - Full respray makes more sense if the car needs paint anyway — the marginal cost of doing it during this job is lower than a standalone respray later. Color-match-only is higher risk for visible blending seams on metallic/complex colors.
>
> **Regional shops to contact (custom metal fab / widebody):**
>
> Most of these are not E36-specific — that's fine. What matters is sheet metal fabrication + welding capability. Call and describe the job: cutting E46 arch sections and grafting them edge-to-edge onto E36 fenders.
>
> | Shop | Location | Why Relevant | Contact |
> | :--- | :------- | :----------- | :------ |
> | **Performance Metalcraft Solutions** | South Jersey | Best fit for this job — specializes in chassis, suspension, sheet metal, welding, CNC plasma cutting. Motorsports-focused. | (856) 723-2494 · [performancemetalcraft.com](https://www.performancemetalcraft.com/) · sales@performancemetalcraft.com |
> | **Brandywine Valley Fabricators** | Coatesville, PA (~45 min W of Philly) | 69 years automotive sheet metal fabrication + stamping. Tri-state area shop; does custom body panels, welded assemblies, powder coating. | [brandywinevalleyfab.com](https://brandywinevalleyfab.com/automotive-sheet-metal-fabrication-metal-stamping/) |
> | **AS1 Automotive** | Emmaus, PA (Lehigh Valley, ~1 hr N) | Custom fabrication + welding shop, 20 years experience, 3,200 sq ft. Explicit testimonials for custom fab work on builds. | [as1automotive.com](https://as1automotive.com/) |
> | **Golden Custom NY** | Pine Island, NY (Orange County, ~1.5 hr N) | Widebody fabrication, fender flares, sheet metal custom panels — explicitly listed services. | (845) 537-0357 · [goldencustomsny.com](https://goldencustomsny.com/services/custom-exterior/) |
> | **Nizo Motorsports** | Queens, NYC | Full custom fabrication (steel, aluminum, titanium, carbon fiber), widebody conversions, fender flares. European-friendly. | [nizomotors.com](https://www.nizomotors.com/services/customization/) |
> | **Custom Import Performance** | East Stroudsburg, PA (Poconos) | Foreign/import specialist, collision + custom bodywork. Worth a call — European focus and Poconos proximity. | (570) 476-9484 · [customimportperformance.com](https://www.customimportperformance.com/) |

### Front Fender Cutout — Arch Pressure Relief  [EXTERIOR · AERO]

| Component | Specification | Cost | Notes |
| :---- | :---- | :---- | :---- |
| **Front Fender Cutout** | **ST Trackparts E36 Fender Cutout** — [st-trackparts.com/products/bmw-e36-fender-cutout](https://st-trackparts.com/products/bmw-e36-fender-cutout) | €299.99 cutout only · €339.99 with replacement side moulding strip · €349.99 with fender add-on · €389.99 with both | Fiber-reinforced plastic insert that vents turbulent air out of the front wheel arches, reducing lift and adding front-end grip. Optional fender add-on guides the exiting air along the side of the car; optional replacement moulding strip avoids cutting the original trim. Fits all E36 body styles including the Cabrio. Original fenders only; requires cutting the fenders. Motorsport product — a clean finish needs additional bodywork and paint. |

**Interaction with the E46 front arch graft (above):** the cutout is cut into the original E36 front fender, so template and cut it in the same fabrication session as the front E46 arch graft — after the grafted arch is welded and blended, before filler and paint — so the existing body-work and paint hours cover it. Confirm with ST Trackparts that the widened, grafted arch edge does not interfere with the cutout outline before ordering. The Fitmentlab bolt-on overfender row above is a separate path; confirm outlet clearance with ST if the two are combined.

### Rear Spoiler / Wing Options  [EXTERIOR]

Primary: the **Arcade Ultra Design "Low Tail v1" trunk wing (E36 coupe version, carbon fiber)**. Secondary: a **Class II (LTW/GT-style) wing base** run bare. Also documented: the **AC Schnitzer Type-II 3-piece rear deck spoiler**.

#### Option 1 (primary) — Arcade Ultra "Low Tail v1" Trunk Wing

Low-profile trunk wing from [@arcadeultra_](https://www.instagram.com/p/Df0CjoSmvKq/) (that post shows the E46 sedan version; the E36 version is a separate listing). Designed from high-resolution 3D scans and CAD, 3D-printed prototypes used to verify fitment, molds complete and production underway per the Dec 8 2026 listing update.

| Item | Detail |
| :---- | :---- |
| **Selected** | [Arcade Ultra E36 Coupe 'Low Tail v1'](https://arcadeultra.com/products/pre-order-e36-coupe-low-tail-v1-trunk-wing), **carbon fiber, $299.99** (pre-order price, first batch of 15; fiberglass/gelcoat is $199.99) |
| Lead time | Carbon is made to order, 3-4 weeks; the listing also quotes 4-8 weeks for pre-orders |
| Convertible | No E36 convertible listing. Coupe and sedan only; cabrio decklid fitment is unconfirmed, ask Arcade Ultra before ordering |

- Prices and stock are from the search-indexed product pages; arcadeultra.com returned 403 to a direct fetch, so confirm price at checkout.
- Heavy wings want upgraded trunk struts (see strut note under Option 2).

#### Option 2 (secondary) — Class II / LTW-style wing base (flush slab look)

Reference look: a flush-mount body-color slab sitting directly on the trunk's trailing edge, i.e. the **base/pedestal of a Class II (LTW/GT-style) wing run bare** without the top blade, risers, or gurney flap.

The Class II spoiler family (318is Class II, M3 GT, M3 Lightweight/LTW, Clubsport "GT2") is modular: a body-color **base** bolts to the trunk edge, the interchangeable **top blade** mounts on it, optional **riser blocks** raise the blade, and a **gurney flap** caps the trailing edge. The base alone presents as a flat slab directly on the decklid. Anatomy + OEM PNs per [bmwe36.it GT/LTW guide](https://www.bmwe36.it/e36-info/info-sugli-spoiler-gt-ltw/):

| Component | BMW PN | Notes |
| :---- | :---- | :---- |
| Base — sedan | 51 71 2 264 034 | PN molded at outer corner |
| Base — coupe | 51 71 2 267 486 | PN molded at center |
| Base — Clubsport | 51 71 2 464 705 | |
| Top blade (shared by all) | 51 71 2 264 035 | |
| Risers (left / right) | 51 71 2 265 740 / 51 71 2 265 739 | Optional lift blocks for high-rise config |
| Gurney flap | 51 71 2 268 786 (104cm) / 51 71 2 265 784 (110cm) | |
| Install kit | 51 71 2 489 686 | |

- All OEM components discontinued — used/parts-car market only. Search "E36 GT Heckspoiler Basis" on eBay.de.
- BMW never made a cabrio Class II base — sedan/coupe/Clubsport only. Cabrio decklid contour differs at the edges; any base (OEM or rep) will need body-shop fitting.

**Replica kits (the base comes in the box):**

| Source | Product | Price | Notes |
| :---- | :---- | :---- | :---- |
| **Race German** | [E36 LTW Style Spoiler](https://racegerman.com/products/e36-ltw-style-spoiler) — also via [drifthq](https://drifthq.com/products/e36-ltw-style-spoiler) | **$249.99** | Molded ABS (not fiberglass). True 4-piece high-rise or 2-piece low-rise (base + top, no risers). Colors incl. Titanium Silver (354). Coupe/sedan only — not ti. Their own checkered "NOT LTW" mule runs this rep. |
| **rare36parts** | [E36 LTW Style Rear Spoiler](https://rare36parts.com/products/e36-ltw-style-rear-spoiler) | **$539** | Fiberglass, "true 4 piece (base, risers, top section)," run low or high rise. Unpainted. |
| **Turner Motorsport** | [E36 LTW Inspired Carbon Spoiler](https://www.turnermotorsport.com/n-E36_Coupe_Sedan_LTW_Carbon_Fiber_Spoiler) | **~$1,767–1,784** | 5 components (base, 70mm risers, upper, gurney, billet brackets). Clamp-on — no drilling. Overkill if only the base is wanted. |
| eBay fiberglass reps | "LTW style" kits (Lester molds, Italy) | **~$100–200** | Mixed fitment reports per [rmsmotoring](https://rmsmotoring.com/forum/threads/e36-ltw-spoiler.192567/) — usable for the price, expect bodywork. |

- No vendor sells the base as a standalone SKU. Cheapest path: buy the Race German 2-piece and run the base alone; the top mounting channel on the base's upper surface will need a body shop to glass/cap it smooth for the clean slab look.
- Abrahams Motorsport historically sold riser *blocks* alone ($129/pair for low→high conversion) per [bimmerforums LTW replica thread](https://www.bimmerforums.com/forum/showthread.php?1593277-The-definitive-E36-LTW-Spoiler-Replica-Thread%2Fpage13=).
- Trunk strut note (rare36parts): heavy spoilers want 610N struts — OEM PN `51242264448`.

#### Option 3 — AC Schnitzer Type-II 3-Piece Rear Deck Spoiler

The period ACS part — center blade + two end sections, flush-mount slab profile. Reference car: Jonathan Huang's Dakar Yellow E36 M3 convertible ([FCP Euro feature, Apr 2019](https://www.fcpeuro.com/blog/ac-schnitzer-e36-s3-sport-m3-dinan-supercharged) / [MotorMavens](https://motormavens.com/ac-schnitzer-e36-m3-convertible-dinan-supercharger/)) — genuine ACS 3-piece sourced from Canada.

| Item | Detail |
| :---- | :---- |
| OEM PNs (period ACS catalog) | Coupe **5171-36-50** · Sedan 5171-36-45 · 318ti 5171-36-44 — [karparts ACS list](https://karparts.tripod.com/BodyKitsBMW/3Series92-99.htm) |
| Cabrio variant | No 3-piece was listed for the convertible; ACS's cabrio-specific item was the taller "Rear Wing" **5171-36-38** (Kevlar/glass) |
| **Replica — Mway Workshop (Poland)** | [AC Schnitzer 3-piece replica](https://mway-workshop.eu/product/bmw-e36/spoilers-bmw-e36/bmw-e36-compact-spoiler-acs/) — **€198, fiberglass, black gelcoat**. Listed for the Compact; coupe/cabrio decklid fitment would need a body shop — worth emailing mway.workshop@gmail.com about a coupe variant. |
| Genuine used | Surfaces sporadically — e.g. [ebay.co.uk 275707630549](https://www.ebay.co.uk/itm/275707630549) had a genuine convertible 51713638 at £259 (sanded to primer). NOS sedan 3-piece was seen on ebay.de at €761. |

### Hardtop Roof Wing  [EXTERIOR]

Mounts on the hardtop's roof above the rear glass. It is separate from the trunk spoiler options above and can be run in addition to any of them. Made specifically for the E36 cabrio hardtop by KZ klee ("Japanese inspired fiberglass parts", Cayuga, Ontario).

| Item | Detail |
| :---- | :---- |
| Vendor | [KZ klee on Instagram](https://www.instagram.com/kzklee/) (e36vert story highlight: "Finally — our E36 Cabrio Hardtop Roof Wing is READY to go to the first cars") · [Facebook page](https://www.facebook.com/KZkleeWorld/) |
| Announcement | Facebook post dated 08/10/2026: "Roof wing for E36 cabrio hardtop… completely transforms the rear end" — [mirror](https://www.autos1000.com/CA/Cayuga/110133397245440/KZ-klee) |
| Material | Fiberglass (vendor tagline) |
| Reference build | Red E36 convertible with hardtop, owner Richard Kilpatrick, who confirmed "kzklee" as the spoiler source in the [e36drift Facebook group post](https://www.facebook.com/groups/e36drift/permalink/3088202274851915/) |
| Price / shipping | Not published — message the shop on Facebook or Instagram |

---

## Wheels & Tires  [WHEELS]

**E36 bolt pattern:** 5×120mm PCD | **Hub bore:** 72.6mm | **Lug:** M12×1.5

### OEM Fitment Reference (no widebody)
| Position | OEM Size | Aftermarket Target | Max Without Rubbing |
| :---- | :---- | :---- | :---- |
| **Front** | 205/55R16, ET47 | 8J×17, ET35–47, 215–225/45 | 8.5J×18, ET35 |
| **Rear** | 225/50R16, ET20 | 9J×17, ET25–35, 225–235/45 | 9.5J×18, ET22 |

### Widebody Fitment (Fitmentlab Phase 2 or equivalent)
| Position | Target Size | Notes |
| :---- | :---- | :---- |
| **Front** | 9J×18, ET20–30, 225/40R18 | Negative camber required |
| **Rear** | 10–10.5J×18, ET15–25, 255/35R18 | Arches raised ~20mm by kit — use this headroom |

### Wheel Options
| Brand | Model | Notes | Link |
| :---- | :---- | :---- | :---- |
| **Apex Wheels** | **EC-7 or FL-5** | Most popular E36 aftermarket wheel — dedicated E36 fitment guide, available in 5×120, wide range of offsets. [Fitment guide](https://apexwheels.com/fitment-guides/bmw/3-series/bmw-e36-3-series-wheel-and-tire-fitment-guide). $250–$400/wheel. | [apexwheels.com](https://apexwheels.com) |
| **Volk Racing TE37** | **TE37SL or TE37 Ultra** | Forged, lightweight, iconic. 5×120 available. ~$500–$700/wheel. | [volk.co.jp](https://www.volk.co.jp) |
| **BBS RS/CH-R** | **Modular or forged** | Classic BMW fitment, three-piece. Used sets (~$1,500–3,000/set) widely available on forums. | eBay / BimmerForums |
| **SSR SP1** | **19" competition mesh** | Aggressive fitment, popular in JDM-influenced E36 builds. ~$400–$600/wheel. | Various retailers |

> ⚠️ **Fitment note:** Convertible has slightly different rear fender geometry than coupe. Confirm clearance at full suspension droop before ordering aggressive offsets. [wheel-size.com E36 data](https://www.wheel-size.com/size/bmw/3-series/e36-1990-2000/eudm/) for baseline.

---

### Tire Options

| Tire | Category | Available E36 Sizes | Notes |
| :---- | :---- | :---- | :---- |
| **Hankook Ventus RS4 (Z232)** | Semi-slick, DOT-legal | 225/45R17, 235/45R17, 245/40R17, 255/40R17 (and 18") | Track/HPDE tire. Exceptional thermal stability and longevity — documented surviving a 12-hour endurance race on one set (Tyre Reviews). Lower peak grip than a true R-compound but outlasts them significantly. Good for learning/endurance. No widebody 18" sizes needed unless running 18" wheels. Source: [hankooktire.com RS4 spec page](https://www.hankooktire.com/us/en/tire/ventus/z232-z232.html) |

---

### Bolt Pattern Conversion — 5×114.3

> **Context:** Converting to 5×114.3 opens the entire JDM wheel market (Rays, Work, Enkei, SSR, Volk, Advan) at significantly lower cost than equivalent 5×120 options. The 5×114.3 pattern is drilled and tapped M12×1.5 — same thread as OEM. Hubs retain the BMW 72.6mm center bore. The rotor hat clearance holes must also be re-drilled or replaced with pre-drilled units because the lug bolts pass through both the wheel and the rotor hat.

**M3 hub PN:** `31226761487` — differs from non-M `31226757024`. Verify against your spindle before ordering any conversion hub.

| Supplier | M3 Spindle | Pre-drilled Rotors | Price | Notes |
| :---- | :---- | :---- | :---- | :---- |
| **NDI Machine** *(manufacturer)* | ✅ M3 + Non-M | ✅ Zimmermann (add-on) | **$675 USD** base M3 set | Full front + rear; optional rear bearings/hardware (+$125) and pre-drilled Zimmermann rotors (+$325) add-ons. Direct source. [ndimachine.com](https://ndimachine.com/collections/bmw/products/92-99-bmw-3-series-wheel-hubs-5x114-3) |
| **Island Racewerks** *(NDI Machine reseller)* | ✅ M3 + Non-M | ✅ Zimmermann (add-on) | **$675 USD** base M3 set | Same NDI Machine product — Island Racewerks lists it under the NDI Machine brand. Identical pricing and options. [islandracewerks.com](https://islandracewerks.com/products/e36-wheel-hubs-5x114-3) |
| **Core4 Motorsports** | ✅ "E36 M3 & E46 330" specific | Contact for rotors | ~$300–400 | ARP stud option (75mm / 90mm); FAG front + FEBI rear bearings. [core4motorsports.com](https://www.core4motorsports.com/product-page/5x114-3-bmw-e36-m3-e46-330-conversion-hubs-threaded-holes-or-press-in-studs) |
| **GarageTechnik** | ✅ M3 + Non-M | ❌ Laser-cut steel template | TBD (CA) | Dual-drilled 5×120 + 5×114.3 — retains ability to run either pattern. [garagetechnik.ca](https://garagetechnik.ca/product/5x114-3-e36-wheel-hubs/) |
| **ISR Performance** | ⚠️ PN is non-M — verify | ❌ Template only | TBD | Dual-drill hub. [isrperformance.com](https://www.isrperformance.com/isr-performance-dual-drilled-conversion-front-hub-e36-46-5x114-3-5x120/) |
| **Villains Drift** | Non-M primarily | ❌ 3D-printable drill jig | ~$250–305/set | [villainsdrift.bigcartel.com](https://villainsdrift.bigcartel.com/product/bmw-5x114-conversion-hubs) |

> **Rotor path — 2-piece floating, drill the aluminum hat for 5×114.3:**
>
> The wheel bolts pass through both the wheel and the rotor hat, so the hat clearance holes must match the new bolt pattern. The chosen path: buy a 2-piece rotor sized for the BBK (E46 M3 325×28mm — required by the BR0013 bracket), then drill the aluminum hat to 5×114.3. In a 2-piece rotor the hat is a separate 6061-T6 aluminum CNC piece — drilling aluminum takes ~15 minutes at a machine shop and is a far simpler operation than fixturing and drilling cast iron. The floating design also adds: ~3–4 lbs weight reduction per rotor, thermal decoupling (aluminum hat expands at a different rate than the iron ring, eliminating the warping mode that plagues heavy 1-piece cast rotors), and the ring self-centers between the pads.
>
> Two confirmed options at the correct **E46 M3 325×28mm** geometry:
>
> | Rotor | Type | Price (pair) | Notes |
> | :---- | :---- | :---- | :---- |
> | **Zimmermann Formula-Z Semi-Floating** | Semi-floating | **$627** | [Turner Motorsport](https://www.turnermotorsport.com/p-375843-european-semi-floating-front-brake-rotors-pair-325x28/). German OE supplier (Porsche/Mercedes/BMW). Aluminum hat + cross-drilled cast iron ring. Direct E46 M3 325×28mm drop-in — correct geometry for BR0013 bracket. Semi-floating = hat-to-ring bolted (not drive-pin floating). Drill the hat to 5×114.3 at install time. |
> | **CEIKA 2-Piece 325×28mm** | Semi-floating | **$769** (sale) | [ceika-store.com](https://ceika-store.com/products/28). 6061-T6 aluminum hat, FC30 cast iron ring, materials from JP/TW/UK. Custom hat anodize color. 14 reviews all 5-star, track-tested. Free US shipping. Full-floating only at 330mm+; 325mm is semi-floating. Contact them to spec the hat with 5×114.3 holes from the factory — they do fully custom work. |
>
> **⚠️ Girodisc does NOT make 325×28mm** — their E46 M3 product (A1-012) is 345×28mm for ZCP/CSL only. Wrong size for this bracket.
>
> **Rear rotors:** NDI pre-drilled Zimmermann rears (312×20mm) are the correct stock E36 M3 rear spec and can be ordered with the hub set — no 2-piece equivalent needed at the rear. Alternatively drill standard 312×20mm cast iron rears using the NDI template (~$50–80/pair machine shop).



---

### Centerlock Conversion

> **Context:** Centerlock allows use of motorsport-spec wheels (BBS E50/E87, Dymag, OZ Racing DTM) via a single large central nut. Requires a centerlock flange adapter threaded onto the existing hub stub axle. Verify stub axle thread pitch (M72×2.5 most common on E36 M3) before ordering.

| Supplier | Thread | Price (per side) | Notes |
| :---- | :---- | :---- | :---- |
| **GEMA Motorsport** | M72×2.5 or M60×2.5 | **€399.99 (~$430)** | CNC billet flanges for BMW 5×120 hubs. [gema-motorsport.de](https://www.gema-motorsport.de/shop/en/zentralverschluss-centerlock-dtm-btcc-stw-3-piece-rim-bbs-ronal/bmw/central-locks-177/center-lock-adapter-182/) |
| **AGS (Group A / DTM)** | Various | Used / auction market | Original BMW E30 M3 Group A / DTM adapters — fits E36 hubs. Rare. [racecarsdirect.com](https://racecarsdirect.com/Advert/Details/133243/ags-bmw-e30-m3-group-a-dtm-centerlock-wheel-a) |
| **Hard Motorsport** | 5×120, 72.56CB | Contact | US-based; correct center bore for E36. |

**Compatible centerlock wheels:**

| Wheel | Spec | Notes |
| :---- | :---- | :---- |
| **BBS E87** | 17×9, ET29, 5×120 | Available new. [WheelFlip](https://shop.wheelflip.com/products/bbs-e87-17x9-29-5-5x120-silver-set) |
| **BBS E50** | Various race sizes | Period-correct DTM/BTCC. Used market. Requires M72×2.5 GEMA flange. |
| **Dymag** | Various | Carbon/magnesium options; multiple centerlock specs. |
| **OZ Racing DTM / Ultraleggera HLT** | Various | Centerlock spec on competition variants. |

---

## Drivetrain — Differential Upgrade  [DRIVETRAIN]

> **Background:** Stock US E36 uses a **188mm ring gear** housing. The mount side fails in two documented ways: the single M12 front mount bolt bends or shears, and the cast aluminum cover ears crack, often once the front bolt has been upgraded ([KAZZ Engineering](https://kazzengineering.com.au/product/e36-differential-brace-kit/), [Garagistic](https://garagistic.zendesk.com/hc/en-us/articles/45077976264087-Heavy-Duty-Differential-Brace-Installation), [Turner Motorsport](https://www.turnermotorsport.com/BMW-E36-Parts/c-37-bmw-differential-and-gearing-upgrades): cast aluminum is porous and the ears "cannot withstand the intense shocks typical in motorsport"). Aftermarket fixes exist for the 188mm case: [Garagistic billet brace](https://www.garagistic.com/products/e36-billet-differential-mount), [RacingDiffs steel brace](https://racingdiffs.com/products/bmw-e36-diff-brace-reinforcement-plate) (vendor states "proven on drift, time-attack and turbo builds up to 1000 Nm"), [BTKUSA billet brace](https://www.kiesmotorsports.com/products/btkusa-e36-diff-brace) (also repairs housings with broken ears), [Turner billet cover](https://www.turnermotorsport.com/p-30497159-e36-reinforced-billet-differential-cover-kit/), and the [Active Autowerke DSB](https://store.activeautowerke.com/products/active-autowerke-bmw-differential-support-bracket-dsb-e36) ($429). A 350z diff swap onto the E36 has **no documented adapter kit** — that's Nissan S-chassis territory (S13/S14). The 210mm big case is the larger-housing alternative, via the **RallyRoad kit** with an E32 750i or E34 M5 diff.
>
> **210mm and mount failures:** no source found shows the 210mm swap prevents mount failures. A Driftworks forum poster reports a friend with an Evo (210mm) rear end "still has broken the rear carrier" ([Driftworks](https://www.driftworks.com/forum/threads/my-e36-1jz.93637/page-6), anecdote). The E32 large-case diff has its own front carrier on one long bolt through a rubber bushing, and a broken E32 carrier is documented ([ShiftBMW](https://www.shiftbmw.com/model/e32/e32-difffinal-drive-carrier-repair/)). Some high-power builds chose 210mm anyway, for example the [LowBoostFilms turbo LS E36](https://www.diyauto.com/manufacturers/bmw/generations/3-series-2/diys/turbo-ls-e36-rear-end-upgrade-210mm-lsd-and-subframe-reinforcement-e36-turbo-ls-swap-ep-25) (video description only).
>
> **Mount loads go into the subframe:** a braced or solid-mounted diff pushes torque into the rear subframe. [Projects of Dan](https://projectsofdan.com/?p=346) describes a cracked E36 subframe where solid aluminum diff mounts were paired with original rubber subframe mounts. The Phase 1 plan already includes the BimmerWorld rear subframe reinforcement and Revshift poly bushings, which this depends on.

> **Compatibility with the Garagistic differential brace:** the brace (Phase 1 plan, 188mm) and the stock Euro 328i / Euro M3 S50 188mm diffs, VAC cover and Born2Drift halfshafts all stack together. Option A does not: RallyRoad's kit "requires removal of stock front mount and welding of new bracket to subframe" ([RallyRoad product data](https://rallyroad.net/products/e36bullet-proofdifferentialconversion)), which removes the mount the brace works on, and Born2Drift lists fitment for "All E36 models with 188 differential". Option B's Active Autowerke DSB does the same job as the brace, so run one or the other.

### Option A — 210mm Big Case Swap (Alternative)

| Item | Detail | Cost | Source |
| :---- | :---- | :---- | :---- |
| **RallyRoad Bullet-Proof Differential Conversion Bracket** | Steel subframe bracket — removes stock 188mm front mount, welds new bracket in its place to accept the 210mm housing. Requires ~1 hr fabrication (weld). All hardware included. | **$234.95** | [rallyroad.net](https://rallyroad.net/products/e36bullet-proofdifferentialconversion) |
| **E32 750i / E34 M5 210mm Complete LSD Diff — Option 1** | "Used 1988-1994 BMW E32 750i 3.15 Limited Slip Differential Assembly LSD" — complete ready-to-run unit, or best offer | **$1,999.99 OBO** + $75 ship | [eBay — itm/198330264240](https://www.ebay.com/itm/198330264240) · Seller: Obscure Euro Parts (1183) |
| **E32 750i / E34 M5 210mm Complete LSD Diff — Option 2** | "BMW E32 E34 S3.15 Large Case Differential LSD Typ 210mm OEM" — complete unit, free ship | **$2,849.95** free ship | [eBay — itm/336576174486](https://www.ebay.com/itm/336576174486) · Seller: Ayolouie3272 (2400, 99.9% positive) |
| **Budget path: bare 210mm housing** | Open diff housing only — add LSD internals below. Look for E32/E34 "210mm large case" listings. Axle flanges often separate — verify before buying. | **$190–295** free ship | [eBay search](https://www.ebay.com/sch/i.html?_nkw=BMW+E32+E34+210mm+differential+case&_sacat=262245) · **Forum classifieds (BimmerFest, r/BMWE36) often cheaper** |
| **210mm LSD inner gear set** | OEM clutch pack / LSD internals — pairs with a bare 210mm open housing above | **$189.99** + $14.99 ship | [eBay — itm/266685764864](https://www.ebay.com/itm/266685764864) · lane_myerss (3.6K, 100% positive) |

> ⚠️ **Output flange note:** The 210mm diff uses **larger output flanges than the E36 188mm diff** — they are not interchangeable. When sourcing a bare housing, confirm output flanges are included (they often separate and sell separately on eBay). The diff output flanges are removable/swappable components ([bimmerboard](http://www.bimmerboard.com/forums/posts/793511): *"The side flanges pop out and are an easy swap"*), but **whether E36-compatible output flanges can be fitted to the 210mm housing to retain stock E36 half-shafts is unconfirmed in available sources** — the [RallyRoad product page](https://rallyroad.net/products/e36bullet-proofdifferentialconversion) (the definitive install reference) makes no mention of half-shaft compatibility. **Verify with RallyRoad directly before assuming stock axles carry over.**

> ⚠️ **Half-shaft (axle) strength at 600 whp:** Regardless of diff choice, stock E36 non-M rear half-shafts are undersized for sustained 600 whp drift use — the 8HP's torque multiplication in lower gears under repeated drift launches will stress or fracture them. The Driveshaft Shop (DSS) makes custom half-shafts for high-power applications; no retail E36 rear half-shaft kit is listed in their catalog — custom quote required: [driveshaftshop.com/custom](https://driveshaftshop.com/custom-driveshafts/). Budget **~$500–800/pair** for custom chromoly half-shafts. This is a required line item for Phase 3b at this power level regardless of which diff path is chosen.

> ⚠️ **Subframe note:** The RallyRoad bracket requires removing the stock front diff mount and welding the new bracket to the subframe. Do this while the subframe is already out during Phase 1 chassis work — zero additional teardown cost.

### Option B — Reinforced 188mm (Phase 1 Plan)

| Item | Detail | Cost | Source |
| :---- | :---- | :---- | :---- |
| **Turner Motorsport Billet 188mm Diff Cover** | Billet 6061 cover with reinforced ears, external fins, -6AN cooler ports, 1/8 NPT temp sensor bung. Keeps stock housing, replaces the cast cover and its ears. | **$1,110.64 sale** ($1,144.99 list) | [turnermotorsport.com](https://www.turnermotorsport.com/p-30497159-e36-reinforced-billet-differential-cover-kit/) |
| **Cover ear brace — RacingDiffs** | 3 mm laser-cut zinc-plated steel plate tying both cover ears into the subframe; fits stock 188mm cover. Vendor states "proven on drift, time-attack and turbo builds up to 1000 Nm" | **EUR 80** | [racingdiffs.com](https://racingdiffs.com/products/bmw-e36-diff-brace-reinforcement-plate) |
| **Cover ear brace — KAZZ Engineering** | 5 mm steel plate, medium case (188mm) option; KAZZ advises it for anyone running stiffer diff bushings | **$150** (currency not stated; Australian vendor) | [kazzengineering.com.au](https://kazzengineering.com.au/product/e36-rear-differential-brace-plate/) |
| **Cover ear brace — BTKUSA billet** | 6061-T6 billet with 17-4 stainless inserts and 90A poly bushings; designed to repair housings with broken ears. **Not a direct bolt-on: BTKUSA states modification of the differential housing is required** | **$382.49** ([BTKUSA](https://builttokillusa.com/products/btkusa-e36-diff-brace)) / $449.99 ([Kies Motorsports](https://www.kiesmotorsports.com/products/btkusa-e36-diff-brace)) | Two listings, two prices |
| **Cover ear brace — Battle Tested** | 1/4 in CNC steel; requires trimming the stock cover with a sanding disc; solid-mounts the diff | Not checked | [battletestedmotorsports.com](https://battletestedmotorsports.com/products/e36-diff-brace) |
| **Active Autowerke Diff Support Bracket (DSB)** | Addresses the single front bolt failure point — stainless support bracket with a new diff bolt, bolt-on, no welding. | **$429** | [store.activeautowerke.com](https://store.activeautowerke.com/products/active-autowerke-bmw-differential-support-bracket-dsb-e36) |

> **Billet cover versus cover brace:** the ears are part of the cover, so a billet cover replaces them with machined 6061 ears (Turner states its ears are "unified with the one-piece billet cover"; VAC's page claims strength and cooling features but does not mention ears). A brace leaves the cast ear in place and ties it into the subframe so a cracked ear still holds. Neither has independent test data; both strength claims are vendor statements. The billet cover also adds cooling, a temp sensor port and oil capacity, which a brace does not. No source says whether a brace fits over a billet cover; the braces above are written for the stock cast cover, and Battle Tested's requires trimming it. Ask the brace vendor before combining them. **Documented combinations:** searches found none for a rear cover brace with the Garagistic front brace, with a billet cover, or with Revshift bushings. The closest is [KAZZ's kit](https://kazzengineering.com.au/product/e36-differential-brace-kit/), which bundles a rear cover brace plate with an M14 front bolt and Delrin bushings. Garagistic's front brace lists compatibility with "any OEM or aftermarket differential bushing" and M12 or M14 bolts, and says nothing about a rear brace. Xcessive/DriftHQ's cover brace notes an extra 20 mm of height that some rear sway bars may not clear ([DriftHQ](https://drifthq.com/products/e36-differential-reinforcement)). A RacingDiffs cover brace is in the Phase 1 CSV as pending vendor confirmation, not in the main plan. Braces and solid-style mounts also push more load into the subframe; see the subframe note above.

> **Build plan uses the 188mm path.** The Phase 1 plan keeps the 188mm diff (Born2Drift halfshafts, VAC cover) and fixes the front bolt with the [Garagistic Heavy Duty Billet Differential Brace](https://www.garagistic.com/products/e36-billet-differential-mount) ($217.50 with M14 bolt) instead of the Active Autowerke DSB. The brace is 188mm-only and does not combine with Option A's RallyRoad conversion bracket.

> **Verdict for this build:** The Phase 1 188mm path (Garagistic brace with M14 bolt, VAC billet cover, Revshift diff bushings, BimmerWorld subframe reinforcement, Born2Drift halfshafts) addresses both documented mount failure modes without welding the subframe. Option A trades that for a welded bracket, custom axles, and no evidence that it prevents mount failures; take it only if you want the larger ring gear for its own sake.

### Option C — Nissan 350Z (Z33) Diff in an E36 (Investigate)

> **TODO — investigate:** A drift E36 with a Z33 (350Z) rear end appears in a [Nathan Makovec reel](https://www.instagram.com/p/DguFN8shi2u/) (on-screen text: "100% Best Mod on my E36" / "350Z Rear end taking all the abuse"). The reel shows a finned Z33 diff and cover under the car. It names no kit, ratio, mounting method or axles, and commenters ask him to make a kit. Items to find out:
> - How the diff is mounted (custom subframe fabrication, an adapter bracket, or a commercial kit) and which axles it runs.
> - Whether an off-the-shelf kit exists. Closest references found: [Sikky E36 quick-change subframe kit $1,679.99](https://www.sikky.com/product/bmw-e36-quick-change-differential-subframe-kit), [Inline Pro S2000/350Z/370Z diff conversion kit $3,595](https://inlinepro.com/products/inline-pro-s2000-nissan-350-370z-rear-diff-conversion-kit-diff-not-included) (S2000 application, diff not included), [GKTech Z33 dual-stud diff cover $309](https://us.gktech.com/products/z33-350z-z34-370z-rz34-extended-dual-stud-diff-cover). None is confirmed as what the reel uses.
> - Available Z33 ratios and LSD type against the 8HP's gearing and the 3.46/3.15 188mm plan.
> - Whether it would displace the Born2Drift halfshaft kit (fitment is listed for "All E36 models with 188 differential") and the Garagistic brace, VAC cover and Revshift bushings stack.
> - Another reported route in the reel's comments: an E34 Type 210 diff with fabrication and E32/E34 axles (compare with Option A).

---

## Oil System — Dry Sump  [OIL]

For sustained high-angle drifting beyond what the Turner baffle kit can handle on the M5x (see `walkthroughs/19-m5x-oil-system.md`). Phase 3a follow-on, not a Phase 3a requirement. The kits below are M50/M52/S50/S52 only and do not carry to the 07K; the 07K path uses the iABED baffled pan (Phase 2b CSV).

| Component | Specification | Cost | Notes |
| :---- | :---- | :---- | :---- |
| **Dry Sump Kit** | **VAC Motorsports Billet Dry Sump Kit, BMW M50/M52/S50/S52** — [VAC product page](https://store.vacmotorsports.com/vac-motorsports-billet-dry-sump-kit-bmw-m50m52s50s52-p2691.aspx) | **$6,499.95 base** | Billet oil pan by Dailey Engineering, Dailey 4-stage pump, pump drive pulley, two pump belts, crank drive pulley and gear, hardware. No tank included. |
| **Kit options** | Billet oil filter housing · inline filter · 3 or 4 gallon tank · tank brackets · vacuum regulator | $479.95 · $179.95 · $849.95 (3 gal) or $1,799.95 (4 gal with filter) · $99.95 · $239.95 | Base kit with the 3-gallon tank, billet housing, inline filter, brackets and regulator ≈ **$8,350** before shipping, install labor and lines. |
| **Dry Sump Kit (Peterson pump, alt.)** | **VAC Motorsports Dry Sump Kit, BMW M50/M52/S50/S52/S54** — [VAC product page](https://store.vacmotorsports.com/vac-motorsports-dry-sump-kit-bmw-m50m52s50s52s54-p75.aspx) | Not captured | Peterson 4-stage pump, pulleys, bracket, belts and scavenge filters; pan sold separately. |
| **E36-specific pans** | ARE (Automotive Racing Equipment) | Not priced | Named in `walkthroughs/19-m5x-oil-system.md`; no source or price recorded. |

## Cat-Back Exhaust  [EXHAUST]

> **Build-specific note:** The turbo build (Phase 2a/3a and Phase 3b) routes exhaust from a downpipe → 3" cat → cat-back. All systems below connect at the cat/mid-pipe junction. Choose a system with a 3" inlet if retaining the turbo downpipe. Most E36 cat-backs are 2.5"–3" — verify inlet size at purchase.

| Option | Specification | Cost | Link |
| :---- | :---- | :---- | :---- |
| **ISR Series II EP Dual** | Dual 2.5" mid-pipes → resonator → dual 3" outlets. Dual blast pipe tips. OBD2 E36. Stainless steel. | **$825** | [isrperformance.com](https://www.isrperformance.com/isr-performance-series-ii-ep-dual-resonated-modular-cat-back-exhaust-system-bmw-e36/) |
| **ISR Series II MBSE** | Dual 2.5" mid-pipes → resonator → 3" section → dual 2.5" tip muffler. More muted than EP Dual. | ~$700–800 | [isrperformance.com](https://www.isrperformance.com/isr-performance-series-ii-mbse-resonated-modular-cat-back-exhaust-system-bmw-e36/) |
| **BimmerWorld / MagnaFlow** | Single 2.5"–3" DTM-style tips. Street-biased tone — deeper than OEM, not aggressive. | **$789.99** | [bimmerworld.com](https://www.bimmerworld.com/Exhaust/Cat-Backs/BimmerWorld-E36-Cat-Back-Exhaust-by-Magnaflow.html) |
| **Active Autowerke SS** | E36 M3 specific. Aggressive street tone. | **$949** | [bimmerworld.com/active-autowerke](https://www.bimmerworld.com/Exhaust/Cat-Backs/Active-Autowerke-Stainless-Exhaust-System-E36-M3.html) |
| **Turner Motorsport DTM** | DTM-style dual tips, stainless. Street to track. | ~$750–900 | [turnermotorsport.com](https://www.turnermotorsport.com/BMW-E36-Parts/c-307-bmw-catback-exhaust-systems) |

> ⚠️ **Turbo compatibility:** A straight-piped or low-restriction cat-back benefits a turbo build. Any of the ISR modular systems are good candidates — the modular design lets you swap sections if downpipe routing changes between M5x and 07K.

---

## Suspension & Handling  [SUSPENSION]

> **Prerequisite:** Coilovers should be installed after subframe reinforcement plates (Phase 1 chassis work) to avoid re-doing alignment twice.

| Component | Specification | Cost | Link |
| :---- | :---- | :---- | :---- |
| **Coilovers (Track-biased)** | **BC Racing ER Series — True Rear Coilover (on-center)** | **$1,935** (sale from $2,230) | [bc.springrates.com](https://bc.springrates.com/products/bc-racing-er-series-coilovers-1992-1999-bmw-3-series-e36-true-rear-coilover-on-center) |
| **Coilovers (Street/Track)** | **BC Racing BR Series E36** | ~$700–900 | [bc.springrates.com/collections/bmw-e36-coilovers](https://bc.springrates.com/collections/bmw-e36-coilovers) |
| **Coilovers (Premium)** | **Öhlins Road & Track** | ~$2,500–3,000 | [ohlins.com](https://www.ohlins.com) |
| **Camber Plates** | **Ground Control E36 camber plates** | ~$200–350/pair | [Ground Control](https://www.ground-control-store.com) — required for aggressive negative camber with widebody fitment |
| **Rear Subframe Bushings** | **Solid / poly** | ~$50–100 | Essential before any suspension tune — OEM rubber deflects under torque |
| **Rear Lower Camber Arms** | **Garagistic Adjustable Rear Lower Camber Arms `33326770813`** | **$331.50/pair** | [garagistic.com](https://www.garagistic.com/products/e36-e46-garagistic-adjustable-rear-camber-arms-33326770813) — billet body, spherical bearings, keep OEM eccentric hardware. Install in the Phase 1 subframe-out window |
| **Z3 Steering Rack** *(low priority — see note)* | **BMW Z3 rack (direct E36 bolt-in)** | ~$150–250 used | 2.75 turns LTL vs ~3.5 turns OEM E36. Direct bolt-in to E36 subframe. **Do not combine with the SLR Mini Kit if targeting ~900° LTL:** OEM rack + SLR ~28–30% quickening = ~2.45–2.52 turns / ~880–907° — on target. Z3 rack + SLR = ~1.93–1.98 turns / ~695–713° — too aggressive for street. Z3 rack is only viable as a standalone upgrade on an unmodified rack with no angle kit. Cap hydraulic lines if also running EPS (Phase 3b). Source from Z3 donor or eBay. |
| **Alignment** | **Corner balance + 4-wheel alignment at coilover install** | ~$150–300 shop rate | Set camber to -2.0° to -3.0° front / -1.5° to -2.5° rear for track use with widebody |

---

## Weight Reduction  [WEIGHT]

> **Source:** [@max_th36 "Random weight savings on E36" carousel](https://www.instagram.com/p/DgPnIs2Dp_K/) (Nürburgring E36 touring-car build; 1142 kg for the 2026 season at 50% fuel with driver seat only; goal is another ~60 kg this winter). Savings below are his reported figures unless a vendor source is given. This car is an RHD convertible that keeps cabin heat and A/C, so several of his items do not apply.

### Applicable items

| Item | Reported saving | Cost | Link / notes |
| :---- | :---- | :---- | :---- |
| **Lightweight bumper supports (replace OEM bumper shocks)** | mt-fabrication front L 1144 g to 265 g, front R 1412 g to 291 g, rear L 1431 g to 271 g, rear R 1336 g to 245 g: **-4,251 g** | mt-fabrication EUR 315 + shipping (front and rear set); **Elian Motorsport** Full Kit $539.95, Front Kit $299.95, Rear Kit $248.95 (all but the Rear Kit out of stock at last check; full kit saves about 10 lb, bolt-in with no drilling, FIA/NASA/SCCA tow straps, fits sedan, coupe, convertible and compact); Wehran EUR 199.90 (about 5.55 kg) | [mt-fabrication.de](https://www.mt-fabrication.de/fahrzeugtechnik/e36-fahrwerk/) (fits Cabrio) · [Elian](https://elianmotorsport.com/products/bmw-e36-aluminum-bumper-supports-tow-hooks) · [Wehran](https://wehranmotorsport.com/en/products/lightweight-bumper-brackets-for-bmw-e36) · [Garagistic](https://www.garagistic.com/products/lightweight-e36-bumper-brackets) ($96.90, out of stock). Wehran states motorsport use only. **Decision: keep the factory rear shocks for the Alex Gold rear jack point, which attaches there; only the front supports are candidates (front share of the post's saving: 1144 g to 265 g and 1412 g to 291 g, about 2.0 kg).** Check the front quick-release brackets against the replacement supports before ordering. Not in the CSV until a front-only source is in stock. |
| **Carbon hood (decided: carbon, vented CSL/GTR style)** | Edenhofer carbon hood: **-12.5 kg** (post does not say which variant) | Vented GTR style [EM10088](https://edenhofer-motorsport.de/en/Carbon-GTR-Style-Motorhaube-passend-fuer-BMW-E36-Coupe-Limousine-Compact-Touring-M3/EM10088): EUR 1,899, listed 5.5 kg, with stock mounting points. Non-vented Coupe and Cabrio [EM10102.5](https://edenhofer-motorsport.de/en/Carbon-Motorhaube-passend-fuer-BMW-E36-Coupe-Cabrio-auch-M3/EM10102.5): EUR 1,449, listed 6 kg. Dry carbon CSL style from [CVRBONIZED](https://cvrbonized.com/products/dry-carbon-fiber-csl-style-hood): $2,250 (E36 fitment not stated on the page). | **One row in the Phase 1 CSV.** EM10088's title lists Coupe, saloon, Compact, Touring and M3 but not Cabrio. BimmerFest posters state the coupe and convertible share the same hood and the sedan hood is different ([BimmerFest](https://www.bimmerfest.com/threads/do-e36-sedan-hoods-fit-the-coupes.717020/)), so a coupe-fitment hood should fit, but confirm with Edenhofer before ordering. The saloon part EM10087.1 is listed at 2.7 kg versus the cabrio part's 6 kg, so the saving may be lower than 12.5 kg; weigh the OEM hood first. Check hood clearance for the 07K plenum and ITB bank. |
| **LiFePO4 battery** | **-12 to -20 kg** depending on OEM battery, about EUR 80 (post) | Already planned: Antigravity ATX20-HD (~$300) or Braille B2317 (~$200) | See Trunk Battery section below. The post's "power cable to the rear ~2.5 kg" saving does not apply because this car's battery is already in the boot. Battery mount shown: @mt_fabrication_. |
| **E46 upper rear control arms** | 2x E46 upper rear arm: **-1.6 kg** (post) | Used E46 part | Unverified for this build. Aftermarket adjustable uppers such as the [VAC kit](https://store.vacmotorsports.com/vac-motorsports-adjustable-rear-upper-control-arm-kit-bmw-e36e46-p4677.aspx) ($319.95) are "not compatible with OEM-style rear suspension" (true coilover with sway bar delete only). Confirm which rear coilover layout is used before choosing. |
| **Lightweight lower camber arms** | 24/7 Performance camber arms: **-0.6 kg** (post) | Garagistic RLCA already planned ($331.50/pair) | Garagistic does not publish a weight for PN 33326770813; weigh the OEM and new arms at install. |
| **Cut and drill brackets** | Example brackets 525 g to 373 g and 279 g to 103 g: **about -150 to -175 g each** | Free | Low value per part; do while parts are already off the car. |
| **Upper cooling duct to flat carbon plate** | 579 g to 118 g: **-461 g** | Custom | Revisit once the CSF radiator and FMIC layout is fixed. |

### Not applicable or conflicting with existing plan

| Item | Reported saving | Why it is not in the plan |
| :---- | :---- | :---- |
| Sunroof panel swap | OE 6.24 kg to GFK 1.05 kg (about 16 kg with mechanism) | Convertible has no sunroof |
| Three rear Makrolon windows | -7.3 kg | Convertible has no sedan or coupe rear side glass |
| Heater core delete with aluminum plate and small fan | -5 kg | Plan retains cabin heat intentionally (see 33-coolant-turbo.md) and keeps A/C (37-ac.md) |
| Passenger seat rail delete | -2.54 kg ("better to delete the whole seat") | Plan buys a matching passenger Sabelt GT3 (Phase 1 CSV); decision needed |
| BMW OE GT splitter to Rieger GT lip | -7 kg | No OE GT splitter on this car; plan uses the Fitmentlab P3 lip |
| 168mm diff and axles from a 4-cylinder | Reader comment on the post claims -21 kg diff plus -20 kg rotating mass, and says it "doesn't last that long" | Not suitable behind an 8HP at the target power; Born2Drift kit is 188mm only |

---

## Track Infrastructure — Air Jacks  [TRACK]

> **Context:** Onboard air jacks allow rapid corner-lifting during pitstops or driver changes without a floor jack. All systems below use low-pressure pneumatics (6–14 BAR / 87–200 PSI) — compatible with standard onboard air compressor hardware used in air suspension (air bag) builds.

### Nuke Performance Air Jack Systems

| System | Lift Capacity | Pressure | Price | Link |
| :---- | :---- | :---- | :---- | :---- |
| **Nuke 90C — Single** | 500 kg/unit | 6–12 BAR (87–174 PSI) | **€555.50 (~$600)** | [drifthq.com](https://drifthq.com/products/nuke-performance-air-jack-90c) |
| **Nuke 90C — 2-piece rear kit** | 1,000 kg combined | 6–12 BAR | **€1,451.88 (~$1,570)** | [nukeperformance.com](https://www.nukeperformance.com/product.html/air-jack-90c-2kit) |
| **Nuke 60C — 3-piece set** | Full car | 6–12 BAR | **$2,043 USD** | [drifthq.com](https://drifthq.com/products/nuke-performance-air-jack-60-c-3pc-set) |
| **Nuke On Board 12V Compressor Kit** | System supply | 13.8 BAR (200 PSI) output | **€1,341.88 (~$1,450)** | VIAIR 485C Gen.2 + 2.5 gal VIAIR tank + all Nuke pneufit fittings pre-configured. [nukeperformance.com](https://www.nukeperformance.com/product.html/air-jack-90c-compressor-kit) |

### Onboard Compressor — DIY vs. Branded Kit

> The Nuke branded onboard kit **is** a VIAIR 485C Gen.2 + 2.5 gallon VIAIR tank — identical hardware used in air suspension (bags) builds. The Nuke 90C was deliberately designed at the 6–12 BAR range to be compatible with standard air suspension compressors. DIY saves ~$650 over the Nuke-branded kit.

| Component | Cost | Notes |
| :---- | :---- | :---- |
| **Nuke branded onboard kit** | **€1,341 (~$1,450)** | All-in: VIAIR 485C + 2.5 gal tank + Nuke pneufit fittings pre-configured. No sourcing required. |
| **VIAIR 485C OBA system** | **~$705 MSRP** | Same compressor + tank as Nuke kit. Missing Nuke-side pneufit quick-connect fittings. |
| **Pneufit/BSPP adapters + petcock valve** | **~$50–100** | 1/4" BSPP→NPT adapters + petcock ball valve. Source from Nuke Performance or hydraulic supplier. |
| **DIY total** | **~$750–800** | Savings of ~$650 vs. Nuke kit. |

**Practical notes for this build:**
- **Draw:** 23A max — dedicated fused circuit required (20A+ inline fuse). Same wiring approach as air suspension.
- **Tank capacity:** 2.5 gal @ 200 PSI is sufficient for the E36 (~1,100–1,200 kg with 07K swap). Approximately 5–8 full lift cycles per charge before pressure drops below the 6 BAR minimum.
- **Refill time:** ~75 sec (VIAIR 485C, 165→200 PSI).
- **Mounting:** Compressor + tank mount to roll bar, trunk floor, or spare wheel well. Tank footprint: approximately 607×151×193mm.

---

### Bash Bars — Front + Rear

> **Context:** Bash bars replace the OEM pressed-steel front crash beam or add a rear protection/lift bar. The central jack tube allows a standard floor jack to lift both corners simultaneously — complementary to onboard air jacks (not a replacement). All options below are USA-made and ship domestically.

> ⚠️ **Coupe fitment confirmed** for all options below. Convertible fitment is unverified — rear chassis structure differs.

> ⚠️ **FMIC note (front bars):** No active product explicitly states FMIC clearance. Tubular construction is more open than the OEM crash beam, so most moderate-depth IC cores should clear. Confirm with manufacturer before ordering — email dimensions of your IC core. Contact: True Focus `Contact@truefocusfab.com`.

#### Front — Single Row Only (recommended for turbo/FMIC builds)

| Product | M3 Bumper | Jack Point | Price | Link |
| :---- | :---- | :---- | :---- | :---- |
| **Limitless Auto Fab Single Front** | ✅ M3 + non-M | Optional | **from $239.99** | [limitlessautofab.com](https://limitlessautofab.com/products/bmw-e36-single-front-bash-bar) |
| **True Focus Standard Front** | ✅ OEM + most aftermarket | Optional +$110 | **from $335** | [truefocusfab.com](https://truefocusfab.com/products/bmw-e36-standard-front-bash-bar) · [drifthq.com](https://drifthq.com/products/bmw-e36-standard-front-bash-bar) |

> Single row preferred over dual row for any turbo build — more FMIC clearance, better airflow, lighter. Dual row is an aesthetic choice for bumperless NA builds only.

#### Rear

| Product | Jack Point | Price | Link |
| :---- | :---- | :---- | :---- |
| **Limitless Auto Fab Rear** | ✅ Included | **from $259.99** | [limitlessautofab.com](https://limitlessautofab.com/products/bmw-e36-rear-bash-bar) · [drifthq.com](https://drifthq.com/products/bmw-e36-rear-bash-bar) |
| **True Focus Standard Rear** | Optional +$35 | **from $335** | [truefocusfab.com](https://truefocusfab.com/products/bmw-e36-standard-rear-bash-bar) |
| **Alex Gold bolt-on rear jack point (E36 / E46)** | ✅ Jack point only, no bash bar | **Not published, DM only** | [Instagram reel](https://www.instagram.com/p/DgHK67_hSmS/) · DM [@alex_gold55](https://www.instagram.com/alex_gold55/) · new page [@echassis.info](https://www.instagram.com/echassis.info/) |

> **Alex Gold jack point:** bolts to the factory rear bumper shocks and sits behind the factory crash bar, so the crash bar and bumper go back on with factory hardware (no zip ties or brackets). The only modification is a small square cut in the rear apron panel for the jack pintle to poke through. Most cars on decent coilovers lift off the ground with just the jack point; a separate jack pad extension adds about 5" of lift for stock or long-travel suspension and to get jack stands under the car. Per the caption: E36 units arrive late December or very early January, front jack points for both chassis in mid-January, and pre-orders are by DM. No price or shop link is published yet; check @echassis.info for a listing ([reel caption and video](https://www.instagram.com/p/DgHK67_hSmS/)).

#### DIY Construction

> No published schematics exist — fabricators use proprietary 3D chassis scans. The tube spec is known and consistent across commercial bars.

| Item | Spec | Notes |
| :---- | :---- | :---- |
| **Tube** | **1.5" OD × 0.095" wall mild steel** (DOM or ERW) | Same spec used by Limitless and True Focus. Zwingbar used 1.25" OD. |
| **Mounting plates** | 3/16" laser-cut, matches E36 front frame rail hole pattern | **Nerp Tech** — $22.00/pair: [nerptech.bigcartel.com](https://nerptech.bigcartel.com/product/e36-diy-bash-bar-plates) |
| **Approach** | Bolt plates to frame rails → mock up tube shape with bumper on car → tack-weld → test fit → final weld | Frame rail span: ~1,000–1,050mm center-to-center. |

---

## Brakes  [BRAKES]

> OEM E36 brakes (286mm front rotors) are adequate for street use. For sustained track use, especially with 400+ whp, upgrade is worthwhile. **Build uses M3 spindles — verify M3 spindle compatibility before ordering any caliper bracket.** All systems below are front axle unless noted.

### Big Brake Kits — 4-Pot Minimum, Fits 17" Wheels

| Option | Caliper | Rotor | 17" Fit | Est. All-in Cost | Notes |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **E38 Brembo 4-pot + Epytec adapter** | BMW E38 4-piston Brembo (PN L: 34111163757 / R: 34111163758) | E46 M3 325×28mm (PN L: 34112282801 / R: 34112282802) | ✅ | **~$350–600** | Most documented budget 4-pot path. Adapter brackets from [epytec.de](https://epytec.de/uk/bmw-e36-brake-caliper-adapter-brake-disc-bmw-e46-m3-325x28mm-brake-caliper-4-piston-bmw-e38-tuning-adapter-971). Used E38 calipers: $100–250/pair. Compatible with E36 incl. M3 variants — verify M3 vs non-M adapter variant at order. |
| **Porsche 996 Brembo 4-pot + BR0013** | Porsche 996 (1999–2004, non-turbo) / Boxster S / Cayman S front Brembo (996.351.425 / .426) — same casting as 350Z/STI/EVO era 4-pot | E46 M3 325×28mm (17", requires 12mm machined from caliper boss) — or E46 M3 CSL 345×28mm (18" only, no mod) | ✅ with 325mm rotor | **~$500–800** | Specifically designed for E36 M3 spindle. Bracket **£175 (~$220)** from [creationsmotorsport.com/BR0013](https://creationsmotorsport.com/car-parts-170/brakes/brake-upgrade-porsche-calipers-brembo-bmw-m3-e36-e46-1.html). Braided lines £59.99 extra. Porsche 996 calipers: $200–450 used. Track-tested. The 996/350Z/STI Brembo 4-pots are from the same casting family — BR0013 is the documented E36 M3 path. |
| **Wilwood FNSL6R — #140-8797** | Wilwood Forged Narrow Superlite 6R, 6-piston | 332mm (13.06") | ✅ many 17" | **$2,414** | Specifically designed for E36 M3 (1995–1999). New, warrantied, complete kit. [shop.wilwood.com](https://shop.wilwood.com/blogs/news/bmw-e36-e46-e90-brake-buyers-guide) |
| **Wilwood FNSL6R Lug-Drive Race — #140-16005** | Wilwood FNSL6R/ST, 6-piston, Thermlock pistons | 332mm floating lug-drive | ⚠️ some 17" | **$3,023** | Race-spec floating rotor reduces thermal distortion. Verify clearance with Wilwood's printable template before purchase. |
| **HGK E36 Wilwood Kit** | 6-piston front, 4-piston rear | 310×20mm front / 305mm rear | ✅ | **~$1,800–2,200** | Complete front + rear Wilwood kit. [hgkshop.com](https://www.hgkshop.com/products/e36-lightweight-brake-kit-wilwood) |
| **Brembo GT 4-piston** | Brembo 4-piston radial mount | 320×28mm | ✅ | **$2,085** | [BimmerWorld](https://www.bimmerworld.com/Brakes/Brembo-Big-Brake-Kits-BBK/Brembo-GT-Front-4-Piston-Brake-System-320x28-1pc-E36-Z3-E46-E85-E86-Z4.html). **Listed for non-M E36 only (318i/325i/328i) — does not cover M3 spindle.** Noted here for reference if spindle configuration changes. |

> **350Z / STI Brembo note:** No dedicated E36 conversion kit exists for these calipers specifically. The Porsche 996 path above (BR0013) uses the same Brembo casting family as the 350Z/STI/EVO era 4-pot. If you have 350Z or STI calipers on hand, measure caliper mounting ear spacing center-to-center. If it matches the 996 at 130mm, BR0013 brackets will likely work — verify before purchase.

> **Verdict for this build (M3 spindles, drift/track, 17" target):** E38 Brembo + Epytec (~$400–600) is the most common upgrade in the E36 community for this spindle and the best value. Porsche 996 Brembo + BR0013 (~$500–800) is the M3 spindle-specific engineered option and the clearest path if you want that casting family. Wilwood #140-8797 ($2,414) if you want new off-the-shelf with no used parts sourcing.

### Brake Consumables

| Component | Specification | Cost | Notes |
| :---- | :---- | :---- | :---- |
| **Brake Pads (Track)** | Ferodo DS2500 / Hawk HPS 5.0 / Carbotech XP8 | $80–160/axle | Required alongside any rotor upgrade — OEM pads fade quickly on track |

> **Braided SS brake lines** are in Phase 1 of the main checklist (Condor E36 kit, $154–169 — not listed here as optional).

### Brake Line Routing — Billet Holders (Optional)  [BRAKES · AESTHETIC]

> Add these if original routing clips are damaged/missing, or you want clean line presentation with the widebody + respray. The lines themselves are a Phase 1 required item.

| Option | Description | Notes |
| :---- | :---- | :---- |
| **Finishing Lines billet holders** | CNC-machined billet aluminum routing clamps — secure and display braided lines along chassis/firewall | [@finishing_lines on Instagram](https://www.instagram.com/finishing_lines/) — small-batch, DM for pricing. Compatible with any braided SS line including Condor. Purely cosmetic vs. standard plastic clips. |
| **OEM-style replacement clips** | BMW E36 plastic brake line routing clips | Available from FCP Euro / RealOEM. Cheap and correct — use if existing clips are broken and billet isn’t a priority. |

### Dual-Caliper Hydro Handbrake — Competition Upgrade (Alt. to Phase 1 Inline)  [BRAKES]

> Upgrade path if the car moves toward sustained competition drift use (repeated hard corner entries stacking service-brake heat + hydro pulls in the same run). Adds a second OEM E36 M3 rear caliper per side, dedicated to the handbrake circuit, on a CNC bracket that bolts to the factory handbrake mounting points on the M3 trailing arm. Independent thermal mass and independent hydraulic circuit vs. Phase 1 inline.

#### Bracket options

| Bracket | Caliper | Cost | Source |
| :--- | :--- | :--- | :--- |
| **Kakuma dual-caliper bracket** | Second OEM E36 M3 rear caliper (same as service brake — one part number to stock) | €160 (~$175) | [kakumaracingparts.com](https://www.kakumaracingparts.com/product/bmw-e36-dual-caliper-bracket-kit/) |
| **CNC71** | Second OEM E36 rear caliper | ~€150 | [driftshop.com](https://www.driftshop.com/cnc71-rear-dual-caliper-adapter-kit-bmw-e36.html) |
| **Big Duck Club** | Wilwood Dynapro 4-piston `120-9703` (⚠️ **NOT** Dynalite — M3 arm requires Dynapro) | ~$300 bracket only | [bigduckclub.com](https://www.bigduckclub.com/product-page/e36-dual-caliper-bracket-for-wilwood) |
| **Chase Bays E36/E46 dual-rear-caliper kit** | Wilwood 4-piston, brackets + calipers + BP-10 pads + hardware bundled | Contact | [iraceautosports.com](https://www.iraceautosports.com/product/chase-bays-dual-rear-caliper-kit-bmw-e36-e46/) |
| **Sikky E36 M3 dual-caliper kit** | Wilwood 4-piston, full bundle (bracket + handle + MC) | Contact | [sikky.com](https://www.sikky.com/product/dual-caliper-brake-kit-for-e36-m3/) |
| **SLG bracket** | Wilwood Dynapro 4-piston `120-9703` | $335 | [drifthq.com](https://drifthq.com/products/slg-bmw-e36-m3-wilwood-dual-caliper-bracket-kit) |
| **Seems Legit Garage** (patented) | Wilwood 4-piston for M3 (2-piston for non-M) | Contact | [seemslegitgarage.com](https://www.seemslegitgarage.com/product-page/e36-dual-caliper-bracket-kit) |

> **Preferred:** Kakuma. Cheapest full path, uses a second OEM caliper (single part number to stock, competition-proven for hydro duty per Kakuma's own product spec), bolts to factory M3 trailing arm handbrake mounts with OEM hardware. Deletes OEM mechanical handbrake system and ABS sensor at the rear.

#### Additional hardware beyond the bracket

- Second OEM E36 M3 rear caliper per side (Kakuma/CNC71 path) — ~$80–150/pair
- **Standalone** (non-pass-through) master cylinder, 5/8" bore — the dual-caliper hydro circuit is fully independent from the service brake, so a reservoir-style MC is correct here. Wilwood `260-14242` or similar
- Handbrake lever body — reverse-mount removable-handle options still available (Paul's Parts sells a **standalone** MC variant; specify at order)
- Dedicated braided lines from hydro MC → new rear T → each hydro caliper
- Independent DOT4 reservoir feed for the hydro MC

#### Total cost estimate

| Path | Total |
| :--- | :--- |
| Kakuma (OEM second caliper) | **~$430–580** |
| Big Duck / SLG (Wilwood Dynapro 4-piston) | **~$650–900** |
| Sikky full bundle | **~$800–1,100** |

#### Tradeoffs vs. Phase 1 inline

| Factor | Phase 1 Inline | Dual-caliper |
| :--- | :--- | :--- |
| Total cost | ~$370–670 | ~$430–1,100 depending on caliper choice |
| Independent thermal capacity | ❌ shared with service brake | ✅ dedicated caliper |
| Single hydraulic failure risk | ⚠️ hydro MC seal failure affects service brake rear circuit | ✅ isolated |
| Removable-handle options | ✅ common | ⚠️ most bundled units are forward-mount non-removable — sourceable separately (Paul's Parts standalone-MC variant) |
| Unsprung + rotating mass | no change | +1 caliper per side |
| Deletes OEM mechanical handbrake | Optional | ✅ required for bracket install |
| Best for | Street + occasional lot/track | Sustained competition drift days |

#### References

- [Kakuma dual-caliper bracket](https://www.kakumaracingparts.com/product/bmw-e36-dual-caliper-bracket-kit/)
- [Kakuma M3-specific dual caliper adaptors](https://www.kakumaracingparts.com/product/bmw-e36-m3-rear-control-arm-dual-caliper-adaptors/)
- [CNC71 dual caliper adapter kit](https://www.driftshop.com/cnc71-rear-dual-caliper-adapter-kit-bmw-e36.html)
- [Big Duck Club E36 Wilwood bracket](https://www.bigduckclub.com/product-page/e36-dual-caliper-bracket-for-wilwood)
- [Chase Bays dual rear caliper kit E36/E46](https://www.iraceautosports.com/product/chase-bays-dual-rear-caliper-kit-bmw-e36-e46/)
- [SLG Wilwood dual-caliper bracket](https://drifthq.com/products/slg-bmw-e36-m3-wilwood-dual-caliper-bracket-kit)
- [Sikky E36 M3 dual-caliper full kit](https://www.sikky.com/product/dual-caliper-brake-kit-for-e36-m3/)
- [Seems Legit Garage dual-caliper bracket](https://www.seemslegitgarage.com/product-page/e36-dual-caliper-bracket-kit)

---

## Plumbing Upgrades — AN Quick-Release  [PLUMBING]

> These replace standard AN fittings and worm-gear clamps with tool-free push-collar connectors. Highest ROI on circuits you'll service most often: oil cooler, turbo oil lines, heater hose.

### Dyme PRO/SPEC — Push-Collar AN Quick-Release Fittings
| Fitting Type | Description | Price (each) | Link |
| :---- | :---- | :---- | :---- |
| **A-Type (Crimped Swivel)** | Push-collar no-nut fitting, crimped to hose — permanent hose end, field-disconnectable. Sizes -4 to -20AN. | **~$22–25** | [dymepsi.com](https://www.dymepsi.com/category/prospec-fittings) |
| **B-Type (Reusable Swivel)** | Same push-collar mechanism, compression fitting — reusable without cutting hose. | **~$22–25** | [dymepsi.com](https://www.dymepsi.com/category/prospec-fittings) |
| **E-Type (Dry Break)** | Self-sealing on disconnect — no drip when popping off. Premium option for oil/coolant. | **~$100** | [dymepsi.com](https://www.dymepsi.com/category/prospec-fittings) |

**Best applications for this build:**
- **Turbo oil feed (-4AN)** — disconnect turbo without draining oil
- **Turbo oil drain (-10AN)** — same, other end
- **Oil cooler lines (-10AN)** — both ends of the Setrab/Mocal cooler
- **8HP transmission cooler lines** — if running AN-style braided lines
- **Heater hose circuit** — with AutoPlumb barb adapters below

### AutoPlumb — No-Weld AN Water Neck Adapters
| Component | Description | Price | Link |
| :---- | :---- | :---- | :---- |
| **-16AN / -20AN Water Neck Adapters** | Screw-together collar + silicone-sealed compression ring that clamps onto an existing rubber-hose neck (radiator, water pump, or thermostat housing) and converts it directly to AN — no welding, no clamps, no cut bungs. Removable/reusable, warranted against mechanical failure. Sized by measured neck OD behind the raised bead, in 0.025" steps from 1.250"–2.040". Pair with braided silicone AN hose + Dyme fittings above for fully tool-free coolant hose removal. | **$69.95 each** (not a pair — budget ~$140 for a radiator's 2 necks) | [autoplumb.com](https://autoplumb.com/products/autoplumb-16an-20an-water-neck-adapters) |

**Where this could apply on this build:**
- **CSF radiator (Phase 1)** — convert its factory hose-barb inlet/outlet to AN. Only worth doing at Phase 1 install, while the radiator is out of the car anyway; retrofitting later means pulling it again.
- **07K thermostat housing outlet (Phase 3b)** — avoids welding onto a cast/machined housing you'd rather not modify.

**Reality check — not currently recommended over what's already in the main plan:** the Phase 3b coolant routing already specs a proven approach (Samco/Vibrant silicone hose + Dorman barb adapters) sourced directly from the 944 07K-swap community reference build (alliedcam1/Rennlist p138) for this exact swap. None of those reference builds use AN for coolant — it's a low-pressure circuit (~15–20 psi cap) where clamps are the accepted standard, and AN adds cost + rigid routing (worse for first-time custom-fit hose runs) without a functional gain. Revisit this only if the "measure at engine-in-car stage" tool-free-service angle becomes genuinely appealing once the car is track-active — not as a default.

---

### RaceFlux HS1 Heat Sleeve — AN Hose Protection  [PLUMBING · THERMAL]

**RaceFlux HS1 Silicone Fiberglass Sleeving** — the specific product filling the "DEI Titanium or equivalent heat sleeve" requirement called out in the main plan (Electrical section line re: Painless 70970 loom, Oil Pressure Sensor wiring within 18" of turbo). Sold through [improvedracing.com](https://www.improvedracing.com).

| Part # | ID | Fits AN size | Price (3 ft) | Price (13 ft roll) |
| :--- | :--- | :--- | :--- | :--- |
| **HS1-12** | 3/4" | -8AN (loose) / -10AN (snug) | $15.90 | $51.90 |
| **HS1-14** | 7/8" | -10AN (loose) / -12AN (snug) | $16.90 | — |
| **HS1-16** | 1" | -12AN / -16AN | $19.90 | $63.90 |

**Rating:** 500°F (260°C) continuous · 3,000°F (1,650°C) short-term · −65°F minimum. Silicone outer transforms to non-flammable SiO₂ on direct flame contact; fiberglass inner insulates from radiant heat. Matte black finish.

**For this build:** Route HS1-12 (3/4") on the -4AN turbo oil feed run from the iABED housing to the G25-660 inlet — covers the section running nearest the exhaust manifold. HS1-14 (7/8") on the -10AN turbo oil drain. Any oil pressure sensor wiring bundle within 18" of the hot side gets sleeved before final routing. Buy by the 3 ft meter for these targeted runs; 13 ft roll if sleeving multiple circuits.

> For zones where hose or wiring contacts the turbo body or exhaust manifold flange directly, 500°F continuous may be marginal — use a physical standoff (P-clamp or Adel clamp to a nearby hard point) to maintain clearance rather than relying solely on the sleeve material rating.

---

### Treadstone Quick-Disconnect Fittings  [PLUMBING]

Treadstone ([treadstoneperformance.com](https://www.treadstoneperformance.com)) makes two categories relevant to this build:

**Existing — Dry Break AN Quick-Disconnect ([catalogue](https://www.treadstoneperformance.com/quick-disconnect/c3365)):** Self-sealing on disconnect (no drip/spill when popped apart). Covers -6AN, -8AN, -10AN, -12AN pairings. Alternative to the Dyme PRO/SPEC E-Type documented above — same application (turbo oil feed/drain, oil cooler lines), different manufacturer. Dyme is the better-characterized option for this build; Treadstone is a secondary source if Dyme is out of stock.

**Coming soon — Charge Pipe Quick-Release Fittings:** The Sep 2026 Instagram post ("Introducing our latest project — Quick Release Fittings") previews a no-wrench connector for charge piping (silicone coupler/boost pipe connections), not AN fittings. This fills a gap the Dyme system doesn't cover — the FMIC-to-intake-manifold charge pipe connections currently use silicone couplers + worm gear clamps. Check back at [treadstoneperformance.com](https://www.treadstoneperformance.com) for the release. Potentially useful at the intercooler outlet and throttle body inlet where quick turbo/charge pipe removal is an advantage at the track.

---

### DeatschWerks Locking Quick-Disconnect AN Fittings — Fuel  [PLUMBING · FUEL]

[DeatschWerks](https://deatschwerks.com/blogs/news/locking-quick-disconnect-an-fittings) (announced 2026-12-04): 33 fittings in 6AN, 8AN and 10AN. The female half is a swivel PTFE hose end (straight, 45°, 90° or 180°); the male half comes in flare, ORB, NPT and female-flare versions. Female halves only mate with DeatschWerks male halves. Rated for gasoline and ethanol/E85; sold for sanctioned competition use ([tech sheet 6-02-12xx-B](https://deatschwerks.com/collections/locking-quick-disconnect-an-fittings)). The -10AN feed line is PTFE-lined braided, so the hose ends fit (`e36-wiring/fuel-pump-hanger-reference.md`).

| -10AN part | Price |
| :---- | :---- |
| Female swivel PTFE hose end, straight (6-02-1202-B) | $36 |
| Female swivel PTFE hose end, 45° / 90° | $64 |
| Female swivel PTFE hose end, 180° | $69 |
| Female to 10AN male flare adapter (6-02-1214-B) | $29 |
| Male QD to 10AN male flare (6-02-1224-B) | $14 |
| Male QD to 10AN ORB male (6-02-1221-B) | $14 |

One -10AN disconnect with a straight hose end is about $50 ($36 + $14); with a 90° end about $78.

**Candidate location:** one disconnect on the -10AN feed near the engine bay, to make the M52-to-07K fuel re-plumb and engine pulls cleaner (`walkthroughs/32-fuel-injection.md`). Not recommended at the Radium hanger swivel (direct ORB thread, tight tank tunnel), the OEM-barb return line, or any oil, ATF or coolant circuit; the published ratings cover fuel only.

> **TODO — investigate before buying** (DeatschWerks tech support, 405-217-0701, techsupport@deatschwerks.com):
> - Pressure rating (feed runs about 43.5 psi base, regulated up to 75 psi max on the Aeromotive 13129).
> - Flow data for the male half and the full assembly at the E85 flow this build needs.
> - Whether the locking fittings are dry-break or leak fuel on disconnect (the older DeatschWerks QDs are sold as dry-break; the new sheet does not say).
> - Whether the oil, ATF or coolant circuits are rated at all (sheet lists fuels only).
> - Confirm the feed hose is PTFE-lined at purchase.
> - Compare against [Dyme PRO/SPEC](https://www.dymepsi.com/pro-spec) (documented above) for the same disconnect: it publishes FKM dual O-rings, burst resistance up to 10,000 psi, and fuel/oil/coolant/brake/power steering coverage. Check whether its compression fittings fit the PTFE-lined braided feed line and whether the E85 O-ring option is available.

---

### Clear Silicone Coolant Hoses — Aesthetic Option  [PLUMBING · AESTHETIC]

> Clear (transparent) silicone coolant hoses are available for the E36 from Mishimoto, HPS, and similar suppliers. Aesthetic appeal is obvious — visible flowing coolant, visible level, matches a clean engine bay. Several real downsides to factor in before committing:

**Downsides:**

1. **Coolant permeation / smell.** Silicone is roughly 400× more gas-permeable than butyl rubber. You will lose a small but measurable amount of coolant through the hose walls over time — not a fast leak, but enough to cause a faint coolant smell in and around the engine bay after hard runs. Antifreeze/water ratio drifts with it. This is not unique to clear hoses (all silicone hoses have this property) but it is worth knowing before assuming silicone = better sealed. Monitor coolant level and concentration more frequently than you would with rubber. ([Source: northamericanmotoring.com](https://www.northamericanmotoring.com/forums/r50-r53-hatch-talk-2002-2006/231898-why-you-shouldn-t-install-silicone-hoses.html) — MINI community, same material behavior; [siliconerubberextrusions.co.uk](https://www.siliconerubberextrusions.co.uk/news/yellowing-of-silicone-rubber-causes-and-solutions/) — permeability data)

2. **Yellowing/hazing over time.** This is the biggest hidden downside for clear specifically. Most automotive clear silicone hoses are peroxide-cured; the peroxide curing byproducts oxidize under sustained heat and UV, causing the hose to turn yellow or hazy — sometimes within one or two seasons of track use. The mechanical properties are unaffected (it's not cracking), but the transparency you paid for degrades. Platinum-cured formulations are significantly more stable but harder to source in E36-specific sizes and cost more. ([Source: medicalsiliconetube.com](https://www.medicalsiliconetube.com/faq-why-does-transparent-silicone-tubing-yellow-and-how-can-it-be-slowed.html))

3. **Spring clamp incompatibility.** BMW uses self-adjusting spring clamps from the factory. These maintain constant clamping pressure across thermal expansion cycles and are genuinely difficult to beat for a hose barb. Silicone hoses (including clear ones) require either worm gear clamps — which don't self-adjust and can loosen across hot/cold cycles — or constant-torque clamps, which do maintain pressure but cost significantly more per clamp. The MINI write-up above documents an actual hose-on-alternator rubbing failure from slightly-off silicone fitment that OEM hoses (with their length and angle markers) would have caught. Check fitment carefully and use constant-torque clamps if going this route.

4. **Shows every impurity in the coolant.** Looks excellent with fresh, correctly concentrated blue or green coolant. Any rust particulate, scale, OAT dye degradation, or flush residue is immediately, permanently visible from the engine bay. Given the M52 system's age, a full flush + fresh coolant fill is non-negotiable before installing clear hoses — don't install them over a system you haven't already verified is clean.

**Build-specific context:**

- **Phase 1 (M52):** A pre-made E36 M3 / 328i silicone hose kit in clear is a drop-in option at this phase. Sources: Mishimoto and HPS both list E36-specific kits. Verify fitment for the convertible — some kits are coupe-spec only.
- **Phase 3b (07K):** The 07K Phase 3b coolant routing is fully custom (Samco/Vibrant silicone hose, measured and cut at the engine-in-car stage). Clear hose bulk stock works fine for custom-routed runs — source by ID/OD and radius needed rather than as a kit. Applies equally to clear or any other color.
- **Verdict:** Worth doing if the aesthetic is important to you — the downsides are real but manageable with a clean system, quality constant-torque clamps, and a habit of checking coolant level. The yellowing timeline is the only genuinely non-recoverable issue; avoid budget peroxide-cured clear hose if longevity of the clarity matters.

---

## Interior  [INTERIOR]

> Beyond the safety gear already spec'd (roll bar, harness), these are comfort and driver-experience upgrades.

| Component | Specification | Cost | Notes |
| :---- | :---- | :---- | :---- |
| **Steering Wheel** | **Momo Prototipo / Sparco R383 / NRG 350mm** | $100–400 + hub adapter ~$80 | Quick-release hub makes steering wheel removal trivial for entry/exit in a caged car. Pairs with the roll bar install. |
| **Shift Knob** | **Weighted shift knob (brass or stainless)** | $50–150 | The 8HP DCTShifter has its own mechanism — this applies to any auxiliary selector or the DCT unit's handle aesthetics |
| **Sound Deadening** | **Dynamat Xtreme / Second Skin Damplifier** | $200–500 | Floor, firewall, doors. Significant on a convertible — no roof to absorb road noise. Do before door cards and carpet go back in. |
| **Seats (Additional)** | **Recaro Pole Position / Bride Zeta** | $800–1,500/seat | If upgrading beyond the harness-compatible seats already in the plan. |
| **Floor Mats** | **Lloyd Ultimat custom fit** | ~$100–150 | Trivial but worth noting — OEM mats are gone if carpet is removed for the build |

---

### Trunk — Spare Tire Well Delete + Trunk Battery Wiring

**Full procedure:** `walkthroughs/02b-trunk-floor-battery.md` — complete step-by-step walkthrough including parts, tools, wiring procedure, and engine weight reference table.

**References:**
- [@ethurtysix](https://www.instagram.com/p/DcpJaBCqjIp/) — E36 spare tire well delete + battery relocation reel and comment thread (primary visual reference)
- [GSR Motorsports spare tire well delete panel](https://gsrmotorsports.net/products/e36-sedan-trunk-floor) — $300, steel with X-brace pressed in, stitch-weld in. Made to order. **Product description says "sedan" — no coupe/convertible variant listed. Verify convertible fitment with GSR before ordering; may require custom flat-sheet fabrication instead.**
- [Driftworks forum — center post removal](https://www.driftworks.com/forum/threads/e36-spare-wheel-well.229713/) — center post is underseal-held, not welded
- [bmw2002faq — Battery Relocation Wiring](https://www.bmw2002faq.com/forums/topic/222060-battery-relocation-wiring-with-help-from-an-e36-and-e46/) — E36 junction box location, grounding discipline, OFC cable sizing
- [bmw2002faq — Cable gauge thread](https://www.bmw2002faq.com/forums/topic/256401-sanity-check-on-battery-relocation-cable-4ga-or-2ga/) — 2/0 AWG minimum confirmed

#### Spare Tire Well Delete

Cut out the pressed spare tire well from the trunk floor and weld in a flat sheet metal patch. Done at the chassis reinforcement shop visit — the trunk is already stripped and the car is on the lift. The GSR Motorsports panel ($300) is steel with an X-brace pressed in for rigidity — stitch-weld in per GSR spec.

The Turtle Lab fill-in ($115) slides into the existing well without cutting — do not use it. It leaves the pressed well structure in place, which defeats the purpose.

> **Convertible note:** Soft top hydraulic/mechanical components live in the front of the trunk behind the rear seat — confirm the well cut boundary doesn't conflict with those mounts. The well itself is aft of the soft top hardware.

#### Trunk Battery — LiFePO4 Upgrade + Build Wiring

- **Factory position:** The E36 convertible has the battery in the right rear of the boot from the factory — driver's side in this RHD car. No relocation is needed. Sources: MotorsForum UK, 1994 E36 320i SE RHD ([motorsforum.com](https://www.motorsforum.com/bmw/e36-battery-dilemma-15589-.htm)); BimmerForums UK, 1996 E36 convertible RHD ([bimmerforums.co.uk](https://www.bimmerforums.co.uk/threads/1996-e36-convert-ecu.29057/page-2)).
- **Battery spec:** LiFePO4 — Antigravity ATX20-HD (~$300) or Braille B2317 (~$200). Bentley manual (section 020-12) requires a vibration-resistant battery for the cabriolet due to body scuttle in the trunk area. LiFePO4 satisfies this and is lighter than OEM AGM. Can be mounted in any orientation. Source: [BMWFanatics E36 Cabriolet thread](https://www.bmwfanatics.co.za/threads/e36-cabriolet-battery-concerns.29064/).
- **Box mounting (apex_187 community method):** Weld or bolt a steel reinforcement plate to the underside of the new flat patch before final install. Battery box sits on top, secured with carriage bolts through floor + reinforcement plate with fender washers underneath. Ground stud in the trunk area — clean bare metal, star washer, per the build ground strategy.
- **Cable routing:** New 2/0 AWG OFC positive run along the right sill (factory routing path, driver's side in RHD) to the engine bay. The factory cable is undersized for this build's current demands. 150–200A ANL fuse within 12" of battery positive. Route through existing grommet — never a bare drilled hole. Source: [bmw2002faq community consensus on gauge](https://www.bmw2002faq.com/forums/topic/256401-sanity-check-on-battery-relocation-cable-4ga-or-2ga/); W8JI uses 2/0 welding cable for his 15-ft trunk build ([w8ji.com](http://www.w8ji.com/battery_wiring.htm)).
- **Build plan integration:** The Radlok connectors already spec'd (TTI `RL00801-50BK`/`-50RE`) suit tool-free disconnects at the battery end. The Moroso 74108 4-post battery cutoff switch mounts on the trunk floor or rear bulkhead near the battery.

#### Engine Weight — M52 vs 07K

| Engine | Weight | Measurement | Source |
| --- | --- | --- | --- |
| M52B25 single VANOS | 166 kg / 366 lbs | BMW official, dressed | [Estonian BMW Club, citing usautoparts.net BMW figures](https://foorum.bmwclub.ee/viewtopic.php?t=154362) |
| M52TUB25 double VANOS | 177 kg / 390 lbs | BMW official, dressed | Same source |
| M52B28 single VANOS | 170 kg / 374 lbs | BMW official, dressed | Same source |
| M52B28 double VANOS | 180 kg / 396 lbs | BMW official, dressed | Same source |
| 07K longblock (bare) | 124.7 kg / 274.9 lbs | VW factory spec | [VWPartsGiant 07K100031M](https://www.vwpartsgiant.com/genuine/volkswagen~engine~07k100031m) |
| 07K fully dressed (accessories, mounts — no turbo) | ~158 kg / 349 lbs | Community scale measurement | [TheProjectPad — Hank's build thread](https://theprojectpad.com/viewtopic.php?start=25&t=244) |

The 07K dressed (~349 lbs) is lighter than the M52B25 dressed (366–390 lbs depending on variant) despite being an iron block — one fewer cylinder more than offsets the block material difference. The swap does not add nose weight.

#### Quick-Release Bumper Brackets

**@petrolworksusa** (US) — CNC aluminum, hidden behind factory trim. [Front](https://petrolworksusa.com/products/e36-front-bumper-brackets) / [Rear](https://petrolworksusa.com/products/e36-rear-bumper-brackets) sold separately. **Currently sold out** — monitor for restock. Requires trimming factory bumper liner; fender liner cannot be retained.

---

## Lighting  [LIGHTING]

| Component | Specification | Cost | Notes |
| :---- | :---- | :---- | :---- |
| **Headlights** | **Depo or Hella E36 projector retrofit / angel eye housing** | $150–400 | OEM E36 halogen units are dim. Projector retrofit + H7 HID or LED significantly improves visibility. Morimoto LF500 projectors are popular for custom retrofits. |
| **Headlights (alt: Roundel Parts MLED 2.0)** | **Roundel Parts E36 Morimoto MLED 2.0 retrofit, built inside the stock Euro housing. Options: complete kit with OEM NOS ZKW or Depo Euro glass headlights; DIY kit for headlights you already own** | Complete kit: $995 (Depo) / $1,800 (NOS ZKW), +$65 for matched LED high beam. DIY kit: $699.99 | Choose US 9005/9006 or Euro round connector, LHD or RHD (DIY kit). Modern output with a stock look; no external modules. Sources: [complete kit](https://roundel-parts.com/products/e36-complete-morimoto-mled-2-0-kit), [DIY kit](https://roundel-parts.com/products/pre-order-e36-zkw-depo-mled-diy-retrofit-kit). Euro housings are deeper than US-spec and can interfere with some intake or supercharger piping ([BimmerWorld](https://www.bimmerworld.com/Lighting/Headlamps/E36-Euro-Headlight-Left-E36-318i-323i-325i-328i-M3-BMW-63121393271.html)). |
| **Headlights (alt: Lightwerkz send-in service)** | **Lightwerkz E36 Projector Retrofit Service (Euro Bosch lights)** — Morimoto MLED 2.0 Bi-LED projectors, iris shrouds, error cancellers, high beam splitters and labor, installed in your own Euro Bosch headlight assemblies | $1,025 (product page) / $1,125 (services collection page), plus shipping to Lightwerkz | Sources: [service page](https://lightwerkz.net/products/lightwerkz-bmw-e36-projector-retrofit-service-euro-bosch-lights), [services collection](https://lightwerkz.net/collections/lightwerkz-projector-retrofit-services). Send-in service with a lead time before Lightwerkz requests the lights; free return shipping is excluded. Euro Bosch assemblies only — ZKW lights cannot be used. The page does not state RHD support; confirm with Lightwerkz before sending housings. Lightwerkz also lists the Roundel complete and DIY kits above ([complete kit](https://lightwerkz.net/products/e36-complete-morimoto-mled-2-0-kit), [DIY kit](https://lightwerkz.net/products/pre-order-e36-zkw-depo-mled-diy-retrofit-kit)). |
| **Tail Lights** | **Depo smoked / clear lens swap** | $100–200 | Euro-spec clear tails are a common clean-up mod on E36 convertibles |
| **Reverse Light** | Already addressed by MaxxECU GPO (Phase 1) — but bulb upgrade to LED is trivial | ~$10–20 | |
| **Backup Camera** | Any compact reversing camera wired to reverse light relay output | $30–100 | The MaxxECU GPO reverse light circuit (Phase 1) already provides a switched trigger — zero additional wiring needed for the camera power. Mount camera to license plate surround or rear bumper. Display via a small mirror-mount screen or integrated into dash. |

---

## Paint, Wrap & Protection  [PROTECTION]

### Target Color — BMW Individual 0490 Lila Metallic

**Code:** 0490 | **BASF formula:** FE86-403X | **Autocolor cross-ref:** MPE3B | **Name:** Lila Metallic | **Type:** BMW Individual (special order, non-catalog) | **Finish:** Pearl metallic

**Hex value:** No verified digital hex published for this BMW Individual color. It is a pearl-metallic finish whose appearance shifts significantly with viewing angle and lighting — a single hex is an inherent approximation. Visual character: saturated magenta-purple, jewel-tone quality. Rough digital swatch approximation `#A0478A` (use only as reference, not for specification). Sources checked: dreambmw.com, e38registry.org, paintref.com, encycolorpedia.com — none carry a verified hex for this Individual code.

A vivid magenta-purple metallic from the BMW E36 Individual program. Sits in natural light as a jewel-tone between pink and purple — not garish, shifts character depending on sun angle and distance. Applied to at least one documented 1 of 1 1996 E36 M3 3.2L convertible ([@bmw_e36_individual, Instagram](https://www.instagram.com/p/DTTL9uMDVV3/)). Not a standard catalog color — must be mixed to code by the paint supplier (PPG, BASF/Glasurit, or Axalta all carry BMW Individual formulations).

> **Note on availability:** 0490 exists in all major OEM paint databases. Any reputable shop with a spectrophotometer or access to BMW Individual codes can mix it. Expect a $150–350 material premium over a standard solid or metallic color for the custom mix. Confirmation of code: [second Instagram reference](https://www.instagram.com/p/DWj41RVAXTa/).

### Full Respray Cost Estimate (E36 Convertible, Color Change)

| Tier | Cost Range | What You Get | Suitable For |
| :---- | :---- | :---- | :---- |
| **Budget (Maaco / production)** | $1,500–3,500 | Scuff-only prep, masked trim (tape lines likely), 2-coat enamel or basic base/clear | Not recommended for a color change to a BMW Individual metallic — prep quality determines final result |
| **Quality respray** | $5,000–8,000 | De-trimmed car, scuff to primer, proper basecoat/clear, color sand + buff | Correct minimum for a custom metallic on a build-quality car. BimmerFest/BimmerForums community consensus for a proper E36 respray. |
| **Show quality / strip to metal** | $10,000–15,000+ | Bare metal, block sand, multi-stage clearcoat. SE PA shops quoting ~$11K starting (2024). | If the car receives widebody work, do this — you're paying for bodywork anyway |

> **Sources:** [BimmerFest — Cost to Respray Convertible](https://www.bimmerfest.com/threads/approximate-cost-to-respray-convertible.969886/) · [BimmerForums — Paint Cost thread](https://www.bimmerforums.com/forum/showthread.php?2467049-Paint-cost) · [UseCalcPro 2026 Auto Paint Pricing](https://usecalcpro.com/auto/auto-paint-job-cost-calculator)

> **Convertible note:** Add ~10–15% to coupe equivalent pricing — more complex panel surfaces, soft top surround, and door sill exposure. De-trimming a convertible is more labor-intensive than a coupe.

> **Strategy:** If the imported car arrives in a non-ideal color (common with UK/AU stock), a full respray to 0490 is the correct approach once widebody panels are fitted and bodywork is done — do paint and widebody prep as a single shop visit. Widebody kit ships raw (FRP) and requires paint regardless, so the incremental cost of doing the whole car at the same time is mostly labor efficiency.

| Component | Specification | Cost | Notes |
| :---- | :---- | :---- | :---- |
| **Paint Correction + Ceramic Coating** | XPEL Fusion Plus or Gtechniq Crystal Serum | $800–2,000 | Do after all bodywork and widebody install — before final paint, not before |
| **PPF (Paint Protection Film)** | Full front clip or partial (hood, fenders, mirrors) | $1,000–2,500 | Particularly worthwhile if widebody fenders are painted — stone chips on fresh FRP/paint. XPEL Ultimate Plus or SunTek Ultra. |
| **Vinyl Wrap** | Full body or accent panels | $2,000–5,000 installed | Lets you run a non-permanent color over the base while saving OEM paint underneath. Good strategy if the imported car has a non-ideal color. |
| **Underbody Coating** | Raptor Liner or Lizard Skin | $200–400 DIY | Worthwhile after subframe reinforcement work while the underside is accessible |

---

## Wiring Architecture — Firewall Bulkhead Connector  [ELECTRICAL]

> **Inspired by:** Evoluto F355 restomod (MoTeC M150 + Deutsch AS circular connector engine harness). The core concept: the entire engine harness terminates at a single circular connector mounted on the firewall. Cabin side stays permanently wired; engine side unplugs as one unit with the motor.
>
> **Build relevance:** This is particularly compelling for a two-swap build (M52 → 8HP, then M52 → 07K). A single firewall bulkhead connector means the 07K harness (built offline in Phase 2b) plugs directly into the same cabin-side socket as the M52 harness, with zero cabin wiring touched at swap time.

### Connector Options

| Type | Manufacturer | Pin Range | Key Trait | Source |
| :---- | :---- | :---- | :---- | :---- |
| **Deutsch Autosport (AS series)** | TE Connectivity | 1–128 pins | US de facto standard. Integrated knurl ring (no separate backshell needed). 500 mating cycles. 7 keyways (color-coded to prevent mis-mating). | [racespeconline.com](https://racespeconline.com/collections/deutsch-as-series) |
| **Souriau 8STA** | Souriau / Esterline | 1–128 pins | Cross-compatible with Deutsch AS on shared planforms. Better availability on non-standard keyways. Supports Size 8 contacts (45A) — useful for high-current circuits. Preferred by professional harness builders. | [racespeconline.com](https://racespeconline.com/collections/souriau-8sta) |
| **MIL-Spec (MIL-DTL-38999)** | Amphenol / Cannon | 3–61 pins | Larger and heavier than AS/8STA for equivalent pin count. Requires separate backshell. More cost-effective at lower pin counts. | [peigenesis.com](https://www.peigenesis.com/en/amphenol-connectors/amphenol-mil-dtl-38999-connectors.html) |

> ⚠️ **"MIL-Spec" is often misused** — connectors marketed as "mil-spec" in the budget automotive market are typically not to any defense standard. Genuine Deutsch AS or Souriau 8STA are the correct choice for motorsport.

### Contact Sizes (Deutsch AS / Souriau 8STA)
| Size | Current Rating | Wire Range | Typical Use |
| :---- | :---- | :---- | :---- |
| **Size 20** | 7.5A | 20–24 AWG | Sensor signals (TPS, CLT, MAP, crank, cam) |
| **Size 16** | 13–20A | 16–20 AWG | Injectors, solenoids, small relay coils |
| **Size 12** | 23A | 12–14 AWG | Fuel pump, ignition coil power, GPO outputs |
| **Size 8** | 45A (Souriau only) | 8 AWG | High-current power feeds |

### Sizing for This Build

A **47-way** connector comfortably handles the full M52 or 07K engine harness signal count. A **79-way** gives room for expansion (additional sensors, 07K 5th cylinder, flex fuel, wideband, lambda, turbo speed, etc.) without needing a second connector.

**Recommended approach:**
- Mount a **flanged bulkhead 47- or 79-way Deutsch AS (or Souriau 8STA)** at the firewall during Phase 1 chassis prep, while the firewall is accessible
- Wire cabin side (ECU CMC connector, fuse block, power relay board) to the bulkhead — this side is permanent
- Build M52 engine harness to terminate at a mating plug — use this through the entire M52 phase
- Build 07K harness offline (Phase 2b) using same pinout → same bulkhead → drop-in swap at Phase 3b

### Cost Estimate
| Item | Qty | Est. Cost |
| :---- | :---- | :---- |
| Souriau / Deutsch AS 47-way flange receptacle | 1 | ~$80–120 |
| Mating plug (engine side, x2 — one per harness) | 2 | ~$60–90 each |
| Contacts (Size 20/16/12 mix, per pin) | ~50–80 | ~$0.50–2.00 each |
| Raychem DR-25 boot + backshell | 2 | ~$20–40 |
| **Total per harness termination** | | **~$250–400** |

> Well-regarded harness supplier and connector source: [RaceSpec Online](https://racespeconline.com) — also publishes detailed guides on planform selection, contact installation, and backshell fitment.

---

## Harness Mockup Tooling  [ELECTRICAL]

### Magnetic Cable Tie Mounts — Trial-Fit Aid

**Mag-Daddy 62411-10** — [magdaddyusa.com](https://magdaddyusa.com/products/small-magnetic-cable-tie-mount-black-ul-listed-10lbs/) — **$19.71–27.85 per 10-pack (~$2/unit)**, 10 lb pull, **cUL/UL Listed** (genuine third-party safety certification) and **Plenum rated**. Cheapest per-unit and best-certified option checked — sold through actual electrical-trade distributors (ispsupplies.com, homelectrical.com). Also checked and ruled out: Mr. Gasket/Holley ($5–10.40/unit, no certification found, paying for brand name only) and Accele WTM-16 (price unconfirmed, reasonable trade-standard fallback if Mag-Daddy is unavailable).

**Primary use — form-board layout / trial-fit (matches the open TODOs in `e36-wiring/docs/loom-routing.md`):** the loom-routing doc explicitly defers final breakout points and P-clip anchor locations to a trial-fit session ("Confirm firewall bulkhead pass-through hole location," "Trial-fit before final sleeve"). Magnetic mounts are reusable and repositionable with zero commitment — route a sub-loom, live with it for a day, move it, no drilled holes or adhesive residue to undo. Once the actual path is confirmed, replace with permanent P-clips/Adel clamps at the same points.

**Do not use near the Engine Bay Trunk loom or any turbo/exhaust-adjacent run** — per `loom-routing.md`'s own Sleeving Reference table, that zone requires DR-25 heat-shrink rated to 135°C continuous; standard N45 magnets used in these mounts top out around 80°C. Rule applies during mockup too, not just final install — a magnet that demagnetizes mid-fitment session is a dropped harness onto a hot surface.

**Is there a case for permanent use, not just mockup?** Yes, but narrow — only in the Cabin Loom and Trans Tunnel/Rear Loom zones, which `loom-routing.md` classifies as "lower heat exposure." In those zones a magnetic mount is a legitimate permanent fastener choice over a P-clip when: (a) the panel is bare sheet metal with no existing captive stud/grommet to reuse (avoids adding a new drilled hole), or (b) the run may need to be repositioned again later (e.g. if the DCT shifter or gauge cluster wiring gets revised after the harness is otherwise finished). For anywhere with an existing factory P-clip anchor point or body grommet already planned in `loom-routing.md`, use that instead — it's free and it's what the doc already specifies as the permanent solution. Treat magnetic mounts as filling gaps in the permanent plan, not replacing it wholesale.

---

## DBW Wiring Pinouts  [ELECTRICAL]

### BMW E-Pedal (35426786282 manual / 35426786281 auto) — Bench-Verified Pinout

6-pin connector, dual independent hall-effect sensor circuits. Pinout confirmed by bench test at HP Academy forum ([source](https://www.hpacademy.com/forum/efi-wiring-fundamentals/show/bmw-epedal-for-dbw-setup-wiring/)) and consistent with openinverter.org BMW pedal wiki.

| Pin | Function | Notes |
| :---- | :---- | :---- |
| 1 | Ground 1 (APS1 GND) | Sensor ground, circuit 1 |
| 2 | Ground 2 (APS2 GND) | Sensor ground, circuit 2 |
| 3 | VCC 2 (+5V supply) | 5V supply for circuit 2 |
| 4 | Output 1 (APS1 signal) | 0.7V idle → 4.5V WOT |
| 5 | VCC 1 (+5V supply) | 5V supply for circuit 1 |
| 6 | Output 2 (APS2 signal) | 0.36V idle → 2.2V WOT (inverse ratio = redundancy check) |

> **Total current draw ~20mA — 24 AWG wire is sufficient for all 6 pins.** Two independent circuits allow MaxxECU to cross-check sensors for safety shutoff. Output 2 is intentionally ~half the voltage of Output 1 at any given position — MaxxECU uses this dual-track ratio to detect sensor failure. Wire all 6 through dedicated bulkhead connector pins (reserved in Phase 1).

> **MaxxECU mapping:** APS1 signal → AIN (low-number priority, e.g. AIN 5); APS2 signal → AIN (e.g. AIN 6); VCC1/VCC2 → MaxxECU +5V sensor supply outputs; GND1/GND2 → MaxxECU sensor GND. Configure in MTune: Settings → E-Throttle → Pedal position.

> **Reference:** [openinverter.org — BMW Electronic Throttle Pedal](https://openinverter.org/wiki/BMW_Electronic_Throttle_Pedal) | [HP Academy bench test thread](https://www.hpacademy.com/forum/efi-wiring-fundamentals/show/bmw-epedal-for-dbw-setup-wiring/)

---

### 07K DBW Throttle Body — Pinout

The stock 07K TB is a VDO/Continental unit in the Bosch 0280 750 family (6-pin connector). MaxxECU has **pre-defined profiles** for this family — use the identification method below if your exact variant isn't listed.

**Bosch 0280 750 474** (common 1.8T/VAG family TB, closest to 07K unit):

| Pin | MaxxECU Function |
| :---- | :---- |
| 1 | Motor − |
| 2 | Sensor GND |
| 3 | +5V power supply |
| 4 | Motor + |
| 5 | TPS 2 (Analog input) |
| 6 | TPS 1 (Analog input) |

**Audi S3/A4 variant (Bosch 0280 750 009)** — also in MaxxECU docs, same family:

| Pin | MaxxECU Function |
| :---- | :---- |
| 1 | TPS 1 (Analog input) |
| 2 | Sensor GND |
| 3 | Motor − |
| 4 | TPS 2 (Analog input) |
| 5 | Motor + |
| 6 | +5V supply |

> **If pin order is uncertain:** Use MaxxECU's self-ID method — measure resistance between all pairs. Two pins reading 0.1–10Ω = motor (Motor+/Motor−, polarity doesn't matter at this stage). Of the remaining 4: the pair with stable ~1–10kΩ resistance = 5V and GND. The remaining two vary with throttle plate position = TPS1 and TPS2.

> **Source:** [MaxxECU E-Throttle Bodies Wiring Docs](https://maxxecu.se/webhelp/wirings-e-throttle_bodies.html)

---

### Larger Throttle Body for High-Power 07K Builds

**Stock 07K TB bore: ~65mm.** Community consensus from Rennlist 944 07K swap thread: *"adequate for well beyond 500 hp at 7000 rpm, 25 psi"* — calculated at ~220 mph air speed, well below choked flow. Not a limitation at moderate power. ([Rennlist source](https://rennlist.com/forums/944-turbo-and-turbo-s-forum/803341-vw-audi-07k-2-5l-20v-i5-swap-thread-28.html))

**At very high power (600–750+ whp at crank), a larger TB is worth considering.** Options with pre-defined MaxxECU profiles:

| TB | Bore | Part # | MaxxECU Profile | Notes |
| :---- | :---- | :---- | :---- | :---- |
| **VW 3.6 VR6 TB** | ~74mm | `03H 133 062` | Bosch 0280 750 family | **Best direct upgrade** — same VAG flange as 07K, confirmed fitment on MKV 2.5 (VW Vortex). Used by 07K community. |
| **Audi RS6 TB** | ~70mm | `077133062` | Yes — native MaxxECU | VAG V8 origin; verify flange compatibility with BBG manifold before ordering. |
| **Chrysler 80mm** | 80mm | `53032801AC` | Yes — native MaxxECU | Requires adapter flange. |
| **Corvette LS2** | 90mm | `12570790` | Yes — native MaxxECU | Requires adapter flange; very large for this application. |

> **Recommended upgrade path:** VW 3.6 VR6 TB (`03H 133 062`, ~$40–80 used eBay). Direct flange fit candidate on BBG manifold. Confirm flange O-ring compatibility before ordering. Re-calibrate in MTune e-throttle wizard — same procedure as stock TB, just different PID starting values. **Do not upgrade TB before the tune is dialed in** — start with stock 65mm TB, upgrade at or above 550–600 whp if flow modeling shows restriction.

> **BBG manifold note:** The BBG cast aluminum intake manifold may use the same stock 07K TB flange, OR a custom/modified inlet for the longitudinal orientation. Confirm TB flange spec directly with Boost Brothers Garage before ordering an upgraded TB.

---

## RFID Ring — Kill Switch / Immobilizer  [ELECTRICAL]

**Reference:** [@s2kicken9](https://www.instagram.com/p/Dcbvo0vD1IJ/) — RFID kill switch demo (S2000 implementation)

### Why This Matters for This Build

The OEM E36 EWS2 immobilizer is bypassed at Phase 1 (required — MaxxECU has no EWS protocol). That leaves no factory anti-theft once the ECU swap is done. An RFID ring/fob kill switch is the replacement.

RFID keys are passive (no battery). The reader is powered by the car's ignition-switched supply — no reader power = no auth signal, which is part of the security model (a scanner needs the reader active to clone a tag, and the reader only powers up with ignition on). Not easy to clone: requires physical access to the ring, the reader powered on simultaneously, and the exact RFID frequency.

### Integration with MaxxECU

The cleanest implementation for this build uses MaxxECU's native anti-theft digital input:

1. RFID reader → powered from ignition-switched 12V
2. Reader signal output (normally-open relay) → MaxxECU DIN configured as **Anti-theft / Immobilizer**
3. **Tag present:** relay closed → DIN sees ground → MaxxECU disarmed → normal operation
4. **No tag:** relay open → DIN floating/high → MaxxECU armed → fuel delivery cut (engine cranks but will not sustain)

Configure in MTune: `Settings → Inputs → Digital Inputs → [selected DIN] → Function: Anti-theft`. The engine can still crank without the tag to avoid tipping off a thief — it simply won't run.

### Notes

- The S2000 product from the reference post is **plug-and-play for S2000 OEM harness only** — not compatible with this build. Source a universal RFID reader + relay module; the MaxxECU DIN integration above is car-agnostic.
- RFID ring formats: 125 kHz (EM4100 — common, widely cloneable) or 13.56 MHz (MIFARE/NTAG — much harder to clone). **Use 13.56 MHz** for meaningful anti-theft protection.
- Reader mounting: inside the cabin, concealed — behind the shift console, under the dash lip, or behind the center armrest. Reader power wire draws from ignition-switched rail (MaxxECU IGN power or PMU16 output).
- See @s2kicken9 page for RFID key/ring form factor options (rings, fobs, cards).

---

## Engine Bay Presentation — Clean Bay  [ELECTRICAL] [EXTERIOR]

**Goal:** Unobstructed sight lines from above, clean wheel arch areas, wiring hidden in looms rather than draped across components. Not a full wire tuck — no firewall re-routing or manifold-through wiring. The build architecture provides most of the wins automatically.

### What You Get for Free from the Build Architecture

| What | Why it's clean |
| :---- | :---- |
| MaxxECU H2O + PMU16, intake-side engine bay | Both mount engine-bay on the intake side. Exact mounting location and bracket TBD at Phase 1 — H2O footprint is larger than OEM DME, a fabricated plate will likely be needed. PMU16 location alongside H2O, also TBD. Once in, nothing is visible from above. See `docs/vendor/maxxecu/MaxxECU_RACE_H2O.md` §7–8 for fit check. |
| Trunk battery | Factory configuration on this import — no OEM battery, tray, or clamp hardware in the engine bay from day one. |
| PMU16 handles fuel pump, fan, ECU power, EPS | No relay board on the inner fender. No discrete relay sockets, no inline fuse holders in the bay — PMU16 per-channel MOSFETs with internal fusing replace all of it. |
| OEM front power distribution box simplification | The E36 OEM relay box (exhaust side inner fender) can be gutted — most relays it contains are replaced by PMU16. Retained fuses (body electrics: windows, lights, etc.) fit inside the OEM housing with relay sockets pulled out or relocated under the battery tray cover. Source: E36 ETM section 0670.0 ("POWER DISTRIBUTION CHART FRONT POWER DISTRIBUTION BOX") — relay-to-PMU16 mapping in `e36-wiring/harnesses/power-distribution.wv`. |

### Harness Routing Discipline

The M50 pre-terminated harness naturally divides into three physical zones. Route each one before looming:

| Zone | Route | Notes |
| :---- | :---- | :---- |
| Main trunk | Along the firewall face, low — below the cam cover height. Zip-tie to OEM clip points that exist on the firewall. Invisible from above. | Techflex over the full run. |
| Injector sub-loom | From main trunk, route through the gap between the block and the underside of the intake runners. Invisible from any normal viewing angle. | Already a separate Techflex sleeve per `maxxecu-m52.wv`. |
| Coil sub-loom | Along one edge of the cam cover, not across the top. Route down the near edge, out of the sightline from above. | Same sleeve-separation discipline as injectors — keep away from crank/cam trigger wires. |
| Supplemental runs (CAN, PST-F1, AIN) | Bundle alongside the main trunk through the OEM firewall grommet. Keep in own sleeves — do not co-loom with injector or coil wires. | |

### Vacuum System Cleanup

| Item | Action | Notes |
| :---- | :---- | :---- |
| Brake booster vacuum line | **Deleted at Phase 1** — NES Engineering booster delete removes the booster and the large vacuum hose entirely. No vacuum pump needed. | Already in the Phase 1 plan. |
| MAP sensor vacuum hose | **Keep** — single small hose from intake manifold port to MAP sensor in the M50 harness bundle. Short, runs along the firewall. | Pre-installed in M50 harness. Invisible once trunk routed. |
| Crankcase ventilation (CCV) | **Replace OEM PCV with catch can.** OEM PCV valve on the valve cover runs a hose to the intake manifold. A baffled catch can replaces the OEM PCV valve with an AN fitting — much cleaner than the OEM rubber hose. Mandatory for the turbo build anyway (boost back-feed prevention) so doing it at Phase 1 is not wasted effort. | Radium competition catch can (20-0772 or 20-0771) — documented in `rhd e36.md`. |
| Fuel pressure regulator vacuum reference | **Keep** — one small hose from intake manifold to Aeromotive 13129 FPR vacuum/boost port. | |
| EVAP charcoal canister | **Delete.** Located on the exhaust side inner fender. Remove canister, bracket, and all associated hoses (3–4 runs to intake manifold and fuel tank). Cap the intake manifold port with a vacuum cap. Removes a significant amount of hose clutter from the exhaust side corner. | Standard delete on modified E36s. No emissions equipment required for track/modified use. |

### Result

After the above, the visible vacuum system is three small hoses (MAP sensor, CCV-to-catch-can, FPR reference) plus the catch can itself. The exhaust side inner fender is clear. The intake side is covered by the OEM DME plastic cover. Main harness trunk is invisible at firewall level. Injectors and coils are wired but not visible from above.
