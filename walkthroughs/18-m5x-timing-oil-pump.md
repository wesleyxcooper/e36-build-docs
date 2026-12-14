# Phase 2a: M5x Timing Chain & Oil Pump Drive

**Phase:** 2a
**System tags:** `[ENGINE]` `[OIL]`  
**Shop-mandatory:** Oil chain tensioner installation — required; handled by VAC Motorsports during shortblock assembly. ATI damper install is owner-performed post-delivery.  
**Prerequisites:** Longblock scope discussion with VAC completed (`16-m5x-rotating-assembly.md`); ATI damper ordered

---

## Overview — Two Separate Chain Systems

The M50/M52 has two independent chain drives off the crankshaft:

1. **Upper timing chain** — drives the intake and exhaust camshafts. Runs up the front of the block through the timing cover. This is the chain most people think of when they say "timing chain."
2. **Lower oil pump chain** — drives the oil pump. Runs at the bottom of the block from a dedicated sprocket on the crank. Completely separate from the upper chain.

**Both chains can cause failure modes at high RPM** — the upper chain has a known tensioner issue on high-mileage engines; the lower oil pump chain has a well-documented failure mode at 7,200+ RPM under certain conditions.

---

## Upper Timing Chain

### Parts

| Part | PN / Source | Cost |
| --- | --- | --- |
| OE upper timing chain + tensioner + guides (if high mileage) | FCP Euro / ECS Tuning (BMW OE or Febi) | ~$100–200 for full kit |
| VANOS hub bolts (TTY — single-use, M50TU/M52 only) | BMW OE PN varies by variant — ask VAC | ~$20–40 |

### Procedure

On a used block with unknown or high mileage, replace the upper timing chain and plastic chain guides as standard practice at longblock rebuild. Chain guides on M50/M52 become brittle with age — a failed guide drops debris into the oil sump. VAC handles this during assembly; confirm it's included in their scope.

**Timing procedure (VAC):** Standard BMW timing alignment using the OEM timing pins for the crank and camshaft sprockets. No special complexity vs. any M50/M52 rebuild.

---

## Lower Oil Pump Chain — High-RPM Risk

### The problem

At high RPM (7,200 RPM+), the oil pump chain tensioner on M50/M52 engines can fail to maintain adequate tension. A slack oil pump chain can:
1. Jump sprocket teeth, causing immediate oil pressure loss (catastrophic)
2. Rattle against the block, generating metal debris
3. Cause the oil pump drive nut to progressively loosen and back off — documented on both M50 and M52 at sustained high RPM ([overruntuning.com](https://www.overruntuning.com/e36-turbo-guide))

The early M50B25 NV blocks sometimes came with an oil chain tensioner from the factory; most M50B25TU and M52 blocks did not.

### The solution

**Install a chain tensioner on the oil pump drive chain if targeting 7,200+ RPM.** This is the consistent recommendation across M5x turbo build guides for any engine revved past this threshold. ([overruntuning.com](https://www.overruntuning.com/e36-turbo-guide))

**For this build targeting 8,000–9,000 RPM:** the oil chain tensioner is **required**. Above 7,200 RPM the tensioner is not optional — the oil pump chain slack failure mode is well documented at this RPM range. Install it now while the pan is off; it cannot easily be added later.

Do this at VAC during shortblock assembly — it requires the oil pan to be off, which is already the case during a longblock build.

### Parts (oil pump chain tensioner)

Three confirmed kits use a drilling jig to add threaded bosses to the block (drill/tap M5×0.8 and M6×1.0) and install the OEM S50/S54 or equivalent tensioner. A fourth bolt-on option from Tech53 is in production validation and eliminates the drill/tap requirement entirely — monitor for release.

| Kit | Source | Price | Notes |
| --- | --- | --- | --- |
| **Hack Engineering HE-M5XOCTK** | [hackengineering.co.uk](https://www.hackengineering.co.uk/product/hack-engineering-m5x-oil-pump-chain-tensioner-upgrade-kit-m50-m52-m54/) | £65 | Includes 3D-printed drilling jig + genuine BMW S50/S54 tensioner + M5 and M6 hardened guide pins. Single-use jig. Machine shop installation recommended for parallelism. |
| **Boost Monkey kit** | [boostmonkey.com](https://boostmonkey.com/products/e34-e36-m50-m52-s50-s52-oil-pump-chain-tensioner-kit) | $114.99 | Includes drill bit + tap + tensioner + racing spec oil pump chain + shoulder bolts. Requires engine out, head off, timing cover off — plan at longblock assembly. |
| **Seems Legit Garage kit** | [seemslegitgarage.com](https://www.seemslegitgarage.com/product-page/upgraded-m50-m52-oil-pump-tensioner) | ~$75–90 | Polymer chain tensioner + drill/tap template. Single hole only. Addresses chain slack as root cause of nut backing off. |
| **⚠️ Tech53 bolt-on tensioner** *(not yet released)* | [@tech53](https://www.instagram.com/p/DfX-JtHncgk/) — DM for prototype tester list | TBD | **100% bolt-on — no drilling, no tapping, no front cover removal.** Oil pan off only. Production material validated as of Nov 2026; prototype testers being recruited. If available before longblock assembly at VAC, this is the preferred option — eliminates the drill/tap risk and shortens the job scope. Monitor tech53.com / Instagram for release. |

**Install at VAC during shortblock assembly** — block is already stripped at this point for the drill/tap kits. The Tech53 bolt-on (if released) can be installed with oil pan removal only and does not require engine-out. Confirm kit selection with VAC at drop-off.

### Oil pump drive nut and pump upgrade

The chain tensioner is the fix for the nut backing off — it eliminates the chain slack that causes the nut to vibrate loose at high RPM. With the tensioner installed, the nut is no longer under the oscillating load that backs it off.

**Belt-and-suspenders nut retention:** **Tech-53 Drilled Oil Pump Nut** — [tech-53.com](https://tech-53.com/products/bmw-e36-e46-drilled-oil-pump-nut) — **$14.99**. Pre-drilled M50/M52/M54/S50/S52 oil pump nut + safety wire. The nut is drilled through so a stainless safety wire can be looped around the sprocket, physically preventing rotation. Reversible (wire can be cut for future service). Complementary to the chain tensioner — the tensioner removes the oscillating load; the drilled nut is the last line of defense if any chain slack ever returns.

**VAC M50/M52 Oil Pump Upgrade Kit** — [store.vacmotorsports.com](https://store.vacmotorsports.com/vac-motorsports-oil-pump-upgrade-kit-bmw-m50m52s50s52-p1041.aspx) — $224.95. This is a pump capacity and flow upgrade — not a fix for the chain slack issue. The chain tensioner and the VAC pump kit address separate things: chain tension (root cause of nut failure) vs. pump output (oil supply margin at high RPM). Both are worth doing on this build; they're complementary, not redundant.

Welding the sprocket nut is a zero-cost insurance step at assembly time — if VAC is willing to do it while the pan is already off, it adds nothing to the job. It is not required if the chain tensioner is properly installed, but there is no downside to doing it.

> **TODO:** Monitor [@tech53](https://www.instagram.com/tech53/) for release of the bolt-on oil pump chain tensioner. The first prototype batch shipped to testers on 2026-12-10 ([Tech53 post](https://www.instagram.com/p/DgyK7p2HTy_/)); no price or release date is published. Install per Tech53: remove oil pan and oil pump sprocket, slide in the tensioner, secure with the supplied low-profile hardware, pull the preload tab. If available before longblock drop-off at VAC, replace the drill/tap kit selection with this — oil pan removal only, no block modification required. Check [tech-53.com/collections/all](https://tech-53.com/collections/all) and Instagram before ordering any drill/tap kit.
>
> **TODO — investigate before choosing Tech53 over the drill/tap kits** (ask via Tech53's Prototype Tester Program DM):
> - Fitment on an **iron-block M52/M50** (the post says only "BMW"; commenters mention M54).
> - Compatibility with the **VAC M50/M52 Oil Pump Upgrade Kit**, which replaces the pump shaft and sprocket and ships its own retaining hardware ([VAC](https://store.vacmotorsports.com/vac-motorsports-oil-pump-upgrade-kit-bmw-m50m52s50s52-p1041.aspx)).
> - **Oil pan clearance** with the Turner baffle kit or VAC windage tray (`19-m5x-oil-system.md`).
> - Tensioner type and whether preload holds at 8,000–9,000 RPM, versus the production BMW S50/S54 tensioner in the Hack kit.
> - Price, release date, and test data from the tester program.
> - Decision rule: the bolt-on is only worth switching to if it matches the S50/S54 tensioner's function; the install-ease benefit is small when the engine is already apart at VAC.

---

## VAC ATI Super Damper (Owner-Installed, Post-Delivery)

**Required for this build.** The stock M50/M52 crankshaft damper has no harmonic damper — it is a simple belt pulley with a rubber isolation ring. At sustained high RPM, torsional crank vibrations cause:
- Accelerated crank snout and oil pump drive wear
- Accessory belt walk (documented on E36 M50 at sustained track RPM)
- Potential for harmonic damage to the timing chain system

**VAC ATI Super Damper for M50/M52/S50/S52/M52TU/M54:**

- Part: VAC Motorsports ATI Super Damper
- Price: **$1,049.95** ([store.vacmotorsports.com](https://store.vacmotorsports.com/vac-motorsports-harmonic-damper-by-ati-bmw-m50m52s50s52m52tum54-p756.aspx))
- Install: Owner-performed; replaces the OEM damper on the crank snout. Requires the correct ATI installation tool (borrow or rent — do not hammer it on). Torque to BMW crank bolt spec.
- Phase 2a purchase only — alloy M52 runs stock in Phase 1 and does not require the ATI damper.

**Install the ATI damper after longblock delivery, before first start.** It ships separately from the longblock; plan to have it on hand for the assembly day.

---

## Timing Chain Slack — Engine Braking Operational Note

The M5x upper timing chain runs on a hydraulic tensioner that maintains tension under acceleration loads. Under sudden high-RPM deceleration — specifically a downshift that puts the engine into engine braking at or above redline — the drive side of the timing chain momentarily goes slack before the tensioner can react. At 7,500+ RPM this slack can cause the chain to jump a tooth or contact the guide with enough force to cause damage. This failure mode is documented at R3VLimited by Markert Motor Works, whose personal track/drift car dropped a valve after a moneyshift at ~7,500 RPM. ([r3vlimited.com](https://www.r3vlimited.com/board/forum/e30-technical-forums/24v-engine-swaps/m50-52-s50-52/332247-how-to-make-a-24v-safely-rev-and-make-power-to-8000rpms))

**Hardware mitigation:** None beyond the chain tensioner already specified. The oil pump chain tensioner addresses the lower chain; no aftermarket tensioner exists specifically for upper chain slack during deceleration.

**Software mitigation — MaxxECU 8HP downshift RPM limit:** MaxxECU's 8HP integration supports a configurable downshift RPM inhibit. This prevents the TCU from commanding a downshift that would put the engine into engine braking at an RPM where timing chain slack is a risk. Set this during the dyno tune session — see `19d-m5x-turbo-calibration.md` for the configuration note. Combined with the hard rev limiter (fuel/ignition cut at 8,200 RPM), the downshift inhibit means the transmission cannot force the engine into a chain-damaging deceleration event under normal operation.

**Operational rule regardless of software settings:** Do not moneyshift. Upshift through the gears as intended; never use a downshift to slow the car from high RPM. The 8HP's sequential manual mode respects the downshift RPM inhibit electronically, but a manual paddle input can still create the conditions for chain slack if the inhibit is not configured or is overridden.

---

## References

- [Overrun Tuning — oil pump chain tensioner recommendation at 7200+ RPM](https://www.overruntuning.com/e36-turbo-guide)
- [R3VLimited — timing chain slack and moneyshift failure mode at high RPM](https://www.r3vlimited.com/board/forum/e30-technical-forums/24v-engine-swaps/m50-52-s50-52/332247-how-to-make-a-24v-safely-rev-and-make-power-to-8000rpms)
- [VAC ATI Super Damper for M50/M52/S50/S52 — $1,049.95](https://store.vacmotorsports.com/vac-motorsports-harmonic-damper-by-ati-bmw-m50m52s50s52m52tum54-p756.aspx)
- [VAC Motorsports Philadelphia](https://www.vacmotorsports.com/) · 2501 Snyder Ave, Philadelphia PA · (215) 462-4666 · ask for John
