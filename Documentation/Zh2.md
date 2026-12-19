# ALEON Ж2 — Gesture-Controlled Mini Quadcopter

© 2026 ALEON. All rights reserved.

**Project date:** 19 December 2026  
**Project status:** Early prototype planning; components partly ordered  
**Product family:** ALEON  
**Product:** Ж2  
**Role in roadmap:** Proposed second product after Ж1 / SpeedyDrone

## 1. Concept

Ж2 is a compact quadcopter concept paired with a wearable glove intended to recognise hand and finger gestures. The glove and aircraft are planned as separate embedded systems communicating wirelessly.

The design direction is a small, lightweight and inexpensive aircraft with a reprintable 3D-printed frame. All specifications and performance figures in this document are preliminary until verified on a complete prototype.

## 2. Proposed system architecture

### Aircraft
- 4 × 720 brushed coreless motors.
- 4 × HQProp 2×0.8 propellers.
- 1 × ESP32-C3.
- 1 × MPU6050 inertial sensor for aircraft attitude sensing.
- 2 × DRV8833 dual H-bridge motor-driver boards.
- 1 × 1S LiPo battery.
- Lightweight 3D-printed frame.

### Gesture glove
- 1 × ESP32-C3.
- 5 × MPU6050 sensors for finger/hand motion sensing.
- 1 × I²C multiplexer.
- 3 × AAA battery holder (proposed power source).
- TPU glove or flexible printed mounting elements.

### Wireless link
ESP-NOW is the proposed communication method between the glove and aircraft. Pairing, message format, update rate, loss-of-link handling and security/reliability behaviour remain to be designed and validated.

**Power note:** The exact ESP32-C3 development-board variant and its permitted input-voltage range must be checked. Never assume a board can accept battery voltage at its 3.3V pin. The final power architecture, regulation and protection must be documented against the actual board specifications.

## 3. Gesture concept

| Gesture | Intended function | Status |
|---|---|---|
| Index finger pointing | Request a waypoint in the pointing direction | Concept only |
| Closed fist | Request return-to-home behaviour | Concept only |
| Open hand | Function undecided | Unassigned |
| Inverted hand | Request a hand-landing manoeuvre | Planned gesture concept; implementation and safety assessment outstanding |
| Sweeping / whipping motion | Request dynamic directional movement | Concept only |

Gesture recognition alone does not provide a reliable world-space position. A pointing-based waypoint requires a defined reference frame, orientation estimation, coordinate transformations and a way to estimate the aircraft's position. Finger angles by themselves are insufficient.

The inverted-hand gesture is part of Ж2's intended feature concept: it is meant to request a landing on the user's hand. This is a design intention, not a validated capability. The behaviour must not be treated as ready for implementation or testing on a person; safe landing behaviour requires a separate engineering and safety assessment before any real-world use.

## 4. Preliminary bill of materials

All prices are current planning estimates supplied for the project. They are not confirmed production quotations.

| Component | Quantity | Estimated cost |
|---|---:|---:|
| 720 brushed motors | 4 | €17.00 |
| HQProp 2×0.8 propellers | 4 | €2.50 |
| ESP32-C3 boards | 2 | €8.00 |
| MPU6050 sensors | 6 | €13.50 |
| I²C multiplexer | 1 | €2.00 |
| DRV8833 motor-driver boards | 2 | €2.00 |
| TPU glove material | ~50g | €0.50–1.00 |
| DOGCOM 550mAh battery | 1 | €6.00 |
| Printed frame allowance | 1 | €0.80 |
| Velcro dots | 2 | €0.0278 |
| **Raw subtotal** | | **€52.33–52.83** |

### Additional cost allowances

| Item | Estimate |
|---|---:|
| Packaging | €3.23–4.73 |
| Delivery allocated to one unit | €6.00 |
| Wiring and connectors | Not fully priced |

The project's stated estimated unit cost is **€64.00**, but the detailed subtotal and allowances above do not yet reconcile to that figure. The difference must be resolved in a complete cost sheet before treating €64 as a confirmed unit cost. Clarify whether delivery is a per-unit cost or a one-time procurement cost, and include all connectors, wiring, assembly, testing, losses and other omitted items.

## 5. Battery record

Current proposed battery:
- DOGCOM 550mAh, 150C, 3.7V, 1S LiPo.
- BT2.0 connector.
- Estimated mass: 14.5g.
- Estimated price: €6.00.

Earlier comparison option:
- 1800mAh.
- Estimated mass: 36g.
- Estimated price: €10.47.
- Advertised discharge rating in the original comparison: 2.2C.

The 550mAh option is approximately 21.5g lighter and retains about 30.6% of the earlier option's nominal capacity. Advertised C-ratings are supplier claims and have not been independently verified. Confirm the exact battery variant, connector polarity, dimensions, discharge suitability and charger compatibility. An HV variant may have a different full-charge voltage and requires a compatible charger.

## 6. Frame concept

Reference concept: 88mm brushed FPV frame (Thingiverse thing 2534220).

Initial material direction: PLA. PETG remains a comparison option.

| Material / print type | Preliminary mass estimate |
|---|---:|
| Lightweight PLA | 8–10g |
| Standard PLA | 11–14g |
| Lightweight PETG | 9–12g |
| Standard PETG | 13–16g |

Initial frame mass target: **10g**.

Proposed design intent:
- Keep the frame light and inexpensive to reproduce.
- Make the frame replaceable after damage.
- Give motor mounts and arm roots appropriate structural attention.
- Ensure all electronics and wiring have secure, protected locations.
- Check fit against the actual motors, propellers, battery and boards before calling the design final.

These mass estimates are not measured results. Actual mass depends on geometry, material, printer, settings, supports and post-processing.

## 7. Mounting and assembly concept

| Component | Proposed mounting approach |
|---|---|
| ESP32-C3 | Double-sided tape for initial prototype layout |
| DRV8833 boards | Double-sided tape for initial layout |
| MPU6050 | Thin, firm mounting tape; vibration behaviour to be assessed |
| Battery | Retention arrangement using two Velcro dots |
| Wiring | Retained and strain-relieved; avoid loose wiring |

These are preliminary packaging and layout choices, not validated mounting specifications. Final retention must be checked for vibration, heat, maintenance access and normal handling.

Velcro cost calculation: 216 dots for €3.00; two dots per unit gives 108 pairs, approximately €0.0278 per unit.

## 8. Preliminary mass and performance targets

| Parameter | Current estimate / target |
|---|---:|
| Frame mass target | 10g |
| Aircraft maximum take-off mass target | ~65g |
| Estimated total thrust | ~104g |
| Implied thrust-to-weight ratio | ~1.6:1 |

These are unverified planning targets, not measured performance. Actual thrust, current draw, voltage sag, motor temperature, all-up mass and flight duration have not yet been established. No performance claim should be published until measured under documented conditions.

## 9. Procurement status

### Ordered
- 4 × 720 brushed motors.
- 2 × DRV8833 boards.

### Still to acquire or confirm
- DOGCOM battery and exact variant.
- HQProp propellers.
- Compatible battery connector and charger.
- Wiring and connectors.
- TPU glove material.
- Final printed frame.
- Remaining sensors, boards and mounting materials as needed.

Update this section against actual orders and receipts.

## 10. Commercial pricing concept

| Item | Current estimate |
|---|---:|
| Stated unit cost | €64.00 |
| Proposed retail price | €119.99 |
| Difference before selling costs | €55.99 |

The €55.99 is a simple gross contribution calculation, not net profit. It excludes any costs not already captured in the €64 estimate, as well as applicable taxes/VAT, payment fees, sales costs, warranty, returns, labour and customer shipping.

### Arithmetic scenarios

| Units | Revenue at €119.99 | Difference at €55.99/unit |
|---:|---:|---:|
| 10 | €1,199.90 | €559.90 |
| 100 | €11,999.00 | €5,599.00 |
| 500 | €59,995.00 | €27,995.00 |
| 1,000 | €119,990.00 | €55,990.00 |

These are arithmetic illustrations only, not sales forecasts or profit projections.

## 11. Development priorities

1. Finalise the frame concept and confirm component fit.
2. Assemble a documented component and mass inventory.
3. Establish a safe, reviewed aircraft electronics and power architecture.
4. Develop and validate the aircraft's stabilisation and control system in an appropriate controlled test environment.
5. Develop glove sensor interpretation independently.
6. Define the wireless message format and robust loss-of-link behaviour.
7. Integrate the two systems only after their individual functions are understood.
8. Conduct documented reliability and safety reviews before any public demonstration or commercial release.
9. Reconcile the complete unit cost, packaging and delivery assumptions.

No person should be used as a landing surface or placed in the flight path during development or demonstrations.

## 12. ALEON product roadmap

1. **Ж1 / SpeedyDrone:** first planned product; intended to establish the product line and brand.
2. **Ж2:** proposed gesture-controlled mini quadcopter.
3. **Ж1.5:** possible FPV variant, only if demand and project capacity justify it.

## 13. Open decisions

- What should the open-hand gesture do?
- What is the final glove form and sensor placement?
- What is the final wireless protocol and message design?
- What is the final aircraft power architecture for the selected ESP32-C3 board?
- What are the actual measured mass, thrust, current draw and flight duration?
- What is the fully reconciled unit cost, including packaging, delivery allocation, wiring and connectors?
- What packaging format best protects the aircraft and glove while meeting the cost target?

---

**Current baseline:** Ж2 is an early-stage gesture-controlled quadcopter concept. The preliminary raw component subtotal is €52.33–52.83, with packaging and delivery listed separately. The stated €64 unit cost remains unreconciled. Frame finalisation, component verification, safe control-system development and a complete cost sheet are the principal next steps.
