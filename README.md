# ALEON SpeedyDrone — Prototype 1

**Engineering Beyond Convention**  

© 2026 ALEON. All rights reserved.
**Project status: Pre-procurement — frame redesign required**

© 2026 ALEON. All rights reserved.

SpeedyDrone is a speed-focused, distinctive and modular FPV quadcopter developed under the ALEON brand. Rather than adapting a conventional racing frame and styling it afterwards, the project aims to create a recognisable bullet-inspired aircraft with replaceable sections and a custom 3D-printed structure.

**Core identity:** Speed · Design · Modularity · Affordability

**Commercial targets (aspirational, not validated):**
- Target selling price: €300
- Target complete build and packaging cost: €200
- Target gross difference: €100 per unit, before taxes, sales expenses, labour, warranty and other overheads

> **Baseline notice:** This README records the current Prototype 1 direction. It supersedes the earlier 4S X-frame / BetaFPV 1805 / F4 V3S PLUS configuration documented in the previous project baseline. The old CAD/frame is not final and must not be treated as print-ready. No final parts procurement or performance validation has been completed.

## 1. Design concept

The intended aircraft has:
- A bullet-shaped, streamlined body.
- Four-motor configuration.
- Custom modular PETG construction.
- Replaceable body/frame sections.
- A distinctive exterior rather than conventional X-frame styling.
- A design prioritising speed, appearance, serviceability and affordability.

The frame is currently being redesigned. Its dimensions, arm/motor arrangement, attachment system and internal component layout remain open.

## 2. Proposed electronics and propulsion

| Component | Current proposal | Budget |
|---|---|---:|
| Motors | 4 × MAD BSC2306 V1.0, 1750KV, 6S | €47.60 |
| ESCs | 4 × generic ESCs, stated 40A continuous / 55A burst, 6S-capable | €40 total (fixed budget) |
| Flight controller | ESP32-WROOM-32, custom controller | €6.00 |
| IMU | MPU-series sensor (exact model to confirm) | €5.00 |
| Battery | CNHL Black Series 6S 1300mAh 130C | €29.90 |
| Propellers | HQProp Freestyle 5×4.3×3 V2S | €2.90 |
| Capacitor | 1000µF 35V low-ESR | €1.50 |

### Electrical architecture

- Battery: 6S LiPo, 22.2V nominal and 25.2V fully charged.
- Four separate ESCs, each connected to its motor.
- ESP32-WROOM-32 proposed as the custom flight-control processor.
- MPU-series IMU proposed for orientation sensing and stabilisation.
- Four motor-control outputs are planned.

The custom controller is not yet implemented or validated. It will require appropriate regulated power, reliable sensor acquisition, receiver input, control-loop processing, motor-output management and failsafe behaviour. Confirm the exact ESC input protocol, voltage compatibility, power distribution, regulator arrangement and electrical protections before assembly. A 35V capacitor rating must also be checked against the actual electrical system and transients.

Cooling is currently considered addressed in the design plan, but should be verified under real operating conditions.

## 3. Frame and materials

**Status: redesign required; no final geometry approved.**

| Parameter | Current plan |
|---|---|
| Material | PETG |
| Manufacturing | 3D printing |
| Estimated printed frame mass | 200g (unverified target/estimate) |
| PETG price assumption | €11.42/kg |
| Estimated filament cost | €2.28 at 200g |
| Construction | Modular |
| Shape | Bullet-inspired |
| Motor layout | Four motors |

The €2.28 is a material-cost estimate based on 200g of filament. It excludes print waste, supports, failed prints, hardware and finishing, and does not establish the final frame mass.

The redesign must resolve:
1. Overall body length, width and height.
2. Motor positions and motor-to-motor geometry.
3. Arm geometry and arm-to-body attachment.
4. Replaceable sections and mechanical fastening/locking.
5. Battery location and retention.
6. ESC, ESP32 and IMU mounting.
7. Propeller clearance and airflow.
8. Structural stiffness, durability and vibration isolation.

Do not release the frame for printing or commit to frame-dependent mounting dimensions until the CAD has been checked against the actual selected components.

## 4. Radio system

Two budget levels have been discussed; neither is selected:
- Budget radio and receiver option: approximately €30.
- Better radio and receiver option: approximately €60.

Exact transmitter and receiver models, protocol compatibility and failsafe behaviour remain to be confirmed.

## 5. Preliminary bill of materials and budget

| Item | Estimate |
|---|---:|
| 4 motors | €47.60 |
| Battery | €29.90 |
| Propellers | €2.90 |
| Capacitor | €1.50 |
| ESP32 | €6.00 |
| MPU sensor | €5.00 |
| PETG frame material (200g assumption) | €2.28 |
| Four ESCs | €40 (fixed budget) |
| Radio + receiver | €30–60 |

**Estimated subtotal before packaging and unlisted extras:**
- Budget radio: €165.18, with €40 ESCs.
- Better radio: €195.18, assuming €40 ESCs.

The €40 ESC allocation is now fixed in the project budget. Other component prices remain preliminary estimates until verified at procurement. The better-radio configuration leaves only €4.82 against the €200 complete-cost target with the fixed €40 ESC allocation, before packaging and any unlisted items. The budget-radio configuration leaves €34.82 on the same basis.

The current BOM does **not** include a camera or video transmitter (VTX); this is a no-camera build proposal. Confirm the intended operating configuration and applicable radio requirements before any later addition.

## 6. Performance and commercial objectives

| Metric | Current target / status |
|---|---|
| Primary objective | Speed-focused design |
| Battery | 6S |
| Propeller diameter | 5 inches |
| Motor KV | 1750KV |
| Frame | Custom modular PETG |
| Target retail price | €300 |
| Target complete cost | €200 |
| Target gross difference | €100 |
| Verified top speed | Not measured |
| Verified flight time | Not measured |

An earlier project baseline mentioned an 80–100km/h objective. It has not been demonstrated and should not be treated as a measured result or guaranteed capability. Flight time and all-up mass are also unknown until the complete aircraft is built and tested.

## 7. Marketing and development strategy

The development journey is intended to be documented under ALEON on:
- TikTok
- Instagram Reels
- YouTube Shorts

Potential content sequence:
1. Why a different FPV drone is being designed.
2. Designing the bullet-shaped frame.
3. Developing the custom ESP32 flight controller.
4. Printing and assembling Prototype 1.
5. Ground checks and first flight.
6. Performance measurement.
7. Demonstrating modular maintenance and repairs.
8. Improvements leading to Prototype 2.

Any performance claims should be based on measured results, with test conditions and configuration recorded.

## 8. Development status

- [x] ALEON / SpeedyDrone identity established.
- [x] Initial electronics architecture selected.
- [x] Preliminary BOM and budget established.
- [ ] Redesign frame — **current priority / blocker**.
- [ ] Verify exact component models, dimensions, compatibility and supplier prices.
- [ ] Finalise BOM and procurement.
- [ ] Print and inspect frame.
- [ ] Install electronics and complete wiring.
- [ ] Verify controller, sensor, radio, ESC and failsafe operation.
- [ ] Conduct appropriate ground checks.
- [ ] First flight and controlled flight testing.
- [ ] Record measured performance and actual costs.
- [ ] Prototype 1 review and launch content.

## 9. Immediate next milestone: frame redesign

The next major milestone is a complete frame redesign. The frame is the product's main visual differentiator and a central part of its modularity.

Design the structure around the intended bullet-shaped product, actual component dimensions and maintainability—not a conventional X-frame with cosmetic bodywork added afterwards.

Once the CAD is settled:
1. Check component fit and service access.
2. Check propeller clearance and structural integrity.
3. Recalculate frame mass and material cost.
4. Update the BOM against verified prices.
5. Only then proceed to procurement and prototype manufacture.

**Current baseline:** ALEON SpeedyDrone Prototype 1 is in pre-procurement. The proposed 6S electronics and preliminary budget are recorded, but the frame redesign is the immediate blocker. No final frame, completed build, first flight or measured performance is claimed.
