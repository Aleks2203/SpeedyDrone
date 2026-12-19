# ALEON SpeedyDrone P1 — Prototype 1

**Engineering Beyond Convention**  
© 2026 ALEON. All rights reserved.

## ALEON drone projects

This repository contains documentation for multiple ALEON drone projects. Each product has its own specification and development status.

| Project | Description | Status |
|---|---|---|
| [SpeedyDrone P1](README.md) | Bullet-inspired 6S FPV quadcopter | Frame redesign outstanding |
| [Ж2](Documentation/Zh2.md) | Gesture-controlled mini quadcopter with wearable glove | Early prototype planning |

Ж2 is a separate product concept, not a P1 variant. Shared repository hosting is for project organisation; its BOM, specifications and development records remain separate.

**Project status:** Concept and preliminary BOM established; frame redesign outstanding.  
**Product:** ALEON SpeedyDrone — P1  
**Target retail price:** €300 (standard edition)  
**Target component cost:** €195.68  
**Target complete manufacturing cost, including packaging:** €200  
**Product identity:** Speed · Distinctive design · Modularity · Affordability

SpeedyDrone is a proposed FPV quadcopter with a distinctive bullet-inspired form rather than a conventional X-frame appearance. The project aims to combine a recognisable exterior, modular construction, serviceability and an accessible price.

The streamlined appearance is a design direction, not a proven aerodynamic or performance advantage. Performance claims must wait for properly documented measurements.

## 1. Product concept

- **Speed:** performance-oriented product identity; no verified speed figure yet.
- **Design:** bullet-inspired fuselage and recognisable silhouette.
- **Modularity:** replaceable sections and repairable construction.
- **Affordability:** €300 target retail price for the standard edition.
- **Engineering:** custom-designed structure and proposed ESP32-based control architecture.

The frame is not final. The current CAD must be treated as preliminary until the redesign and component-fit checks are complete.

## 2. Current preliminary bill of materials

The figures below are the latest project estimates supplied for P1. They are planning figures, not verified supplier quotations or a confirmed production cost.

| Component | Current specification / note | Estimated cost |
|---|---|---:|
| Motors, smoke stopper, propellers and battery | Combined package; 4 × MAD BSC2306 1750KV 6S motors, HQProp 5×4.3×3 propellers, 6S 1100mAh battery (197g), smoke stopper | €88.20 |
| ESCs | 4 × individual 40A ESCs, stated 55A burst, 6S | €40.00 |
| Flight controller | ESP32-WROOM | €0.00 (already available / allocated) |
| IMU | MPU-series gyroscope and accelerometer; exact model to confirm | €5.00 |
| Radio transmitter and receiver | FlySky FS-i6 + FS-iA6B | €60.00 |
| Buck converter | Adjustable module; already available / allocated | €0.00 |
| Capacitor | Panasonic 1000µF, 35V, low ESR | €0.20 |
| Printed frame material | PETG, estimated 200g at €11.42/kg | €2.28 |
| **Estimated component subtotal** | **Excludes packaging and unlisted costs** | **€195.68** |

### Battery comparison

| Specification | Previous option | Current option |
|---|---:|---:|
| Capacity | 1300mAh | 1100mAh |
| Weight | 223g | 197g |
| Price | €29.90 | €22.90 |
| Difference | — | 26g lighter; €7 cheaper |

The current battery has approximately 15.4% less nominal capacity than the previous option. Confirm the exact model, connector, dimensions, discharge rating and compatibility before procurement.

### Cost interpretation

The €195.68 subtotal is not the final manufacturing cost. It excludes packaging, small hardware, wiring and connectors not listed, print waste, failed prints, labour, quality control, shipping, warranty provision, payment fees, tax/VAT and other overheads.

The €200 target leaves only **€4.32 for packaging and any other unlisted manufacturing items**. This is a tight target and must be validated with actual quotations and a completed prototype cost sheet.

## 3. Packaging concept

Packaging is part of the product, not an afterthought. It should protect the drone, present ALEON as a considered engineering brand and keep the components organised.

**Proposed visual direction**
- Matte-black outer box.
- Matte fitted foam interior.
- Custom cut-outs for the aircraft and included accessories.
- Silver ALEON / SpeedyDrone lettering.
- Clean, restrained industrial presentation.
- Orange matte accent stripe reserved for the camera-equipped edition.
- Components secured so they cannot move freely inside the box.

**Packaging scope to resolve**
- Box dimensions based on the final aircraft and included accessories.
- Foam insert layout and material.
- Protective separation for fragile parts and exposed components.
- Printed product identification and package contents.
- Basic documentation and safety information.
- Tamper-evident closure and shipping protection.
- Packaging weight and shipping-size impact.

**Packaging budget:** target maximum €4.32 per unit if the €200 complete-cost target is to be maintained with the current €195.68 component estimate. This is a budget ceiling derived from the current target, not a confirmed packaging quotation. If packaging costs more, revise the complete-cost target or reduce costs elsewhere; do not hide packaging outside the unit economics.

See [Packaging Specification](Documentation/Packaging.md) for the detailed packaging brief.

## 4. Proposed electronics architecture

The current concept includes:
- FlySky FS-i6 transmitter and FS-iA6B receiver.
- ESP32-WROOM as the proposed custom control processor.
- MPU-series inertial measurement sensor.
- Four individual ESCs and four motors.
- Battery-powered propulsion system and a separate regulated logic-power arrangement.

The custom controller is a development proposal, not a validated flight controller. Its reliability, compatibility, failsafe behaviour, power integrity and overall suitability remain unproven. No flight-readiness claim should be made until the complete system has been independently reviewed and thoroughly validated in an appropriate controlled environment.

Exact ESC models, signal compatibility, receiver configuration, IMU model, regulator specifications and wiring details remain to be confirmed. The BOM should be updated whenever a part is changed.

## 5. Frame and construction

| Parameter | Current direction |
|---|---|
| Form | Bullet-inspired fuselage |
| Material | PETG |
| Manufacturing | 3D printing |
| Estimated printed mass | 200g (unverified) |
| Estimated filament price | €11.42/kg |
| Estimated filament cost | €2.28 |
| Construction | Modular, replaceable sections |
| Motor layout | Four motors |

**Frame redesign is the immediate development priority.** The redesign must be based on the actual selected components and reviewed for fit, serviceability, structural integrity, vibration behaviour, cooling and safe clearances. The old CAD is not approved as a final production design.

The 200g mass and €2.28 material estimate are provisional. Actual printed mass and cost will depend on the final geometry, print settings, supports, waste and failed prints.

## 6. Product range and target pricing

| Edition | Target retail price | Package definition |
|---|---:|---|
| P1 Standard | **€300** | Standard drone; camera and charger excluded |
| P1 + Charger | **€370** | Standard drone plus compatible mains-powered 6S balance charger |
| P1 Camera | **€350** | Camera-equipped edition; complete video-system specification still to be finalised |
| P1 Camera + Charger | **€400–€420** | Camera edition plus compatible charger |

The charger candidate previously considered was the Gens Ace iMars S100. Its exact suitability, price and availability must be checked before listing it as an included accessory.

The camera edition requires a complete, compatible video-system definition; a camera alone is not a complete FPV video system. The camera, video transmitter, antenna and any associated components must be specified and costed before this edition is offered for sale.

Every product listing must state clearly what is included and excluded.

## 7. Commercial model

| Item | Amount |
|---|---:|
| Standard target retail price | €300.00 |
| Current component estimate | €195.68 |
| Difference before packaging and other costs | €104.32 |
| Packaging allowance to preserve €200 target | €4.32 |
| Target complete manufacturing cost | €200.00 |
| Difference after reaching €200 cost target | €100.00 |

The €100 difference is a target gross margin contribution before tax/VAT treatment, labour, shipping, warranty, payment fees, sales costs and overheads. It is not net profit.

Actual unit economics must be recalculated from invoices and production records after the first complete prototype.

## 8. Development and validation status

### Design
- [x] Product identity and design direction established.
- [x] Preliminary component list and cost estimate recorded.
- [ ] Redesign the frame.
- [ ] Confirm dimensions and component fit.
- [ ] Finalise modular interfaces and service access.
- [ ] Finalise packaging dimensions around the finished product.

### Procurement and specification
- [ ] Confirm exact motor, ESC, battery, propeller and radio models.
- [ ] Confirm the exact IMU and all regulator specifications.
- [ ] Verify supplier prices and availability.
- [ ] Confirm charger and camera-edition specifications.
- [ ] Cost all connectors, wiring, fasteners and other small parts.
- [ ] Obtain packaging quotations and physical samples.

### Engineering verification
- [ ] Complete a documented design review.
- [ ] Review electrical and mechanical safety.
- [ ] Verify control-system reliability and failsafe behaviour.
- [ ] Complete appropriate controlled testing before any performance claims.
- [ ] Record measured mass, performance, reliability and test conditions.

### Packaging and launch
- [ ] Finalise box and fitted insert.
- [ ] Finalise labels, contents list and documentation.
- [ ] Perform a packaging fit and protection review.
- [ ] Calculate actual complete unit cost, including packaging.
- [ ] Prepare product photography and engineering documentation.
- [ ] Publish accurate package inclusions, exclusions and substantiated specifications.

## 9. Marketing and brand direction

ALEON is the parent brand; SpeedyDrone is the product.

The development story can be documented through:
1. Initial concept and sketches.
2. Frame redesign and CAD iterations.
3. Material and print evaluation.
4. Electronics architecture and controller development.
5. Prototype integration.
6. Documented verification and testing.
7. Packaging development.
8. Final product presentation and future revisions.

Potential channels include TikTok, Instagram Reels and YouTube Shorts. Public claims about speed, flight time, durability or range must be supported by recorded test results and stated test conditions.

## 10. Immediate priorities

1. **Redesign the frame.**
2. Confirm the exact component specifications and physical dimensions.
3. Complete the packaging design in parallel, using the final external dimensions once available.
4. Obtain real packaging and component quotations.
5. Recalculate the complete BOM, including packaging and every small item.
6. Only describe the product as production-ready after the relevant engineering and quality checks are complete.

---

**Current project baseline:** ALEON SpeedyDrone P1 has a defined identity, proposed product range, preliminary BOM and packaging direction. The current estimated component subtotal is **€195.68**. Packaging must be included in the unit cost; the remaining €4.32 is the maximum allowance if the €200 complete-cost target is retained. The frame redesign remains the immediate blocker.
