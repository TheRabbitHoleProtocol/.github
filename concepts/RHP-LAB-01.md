# RHP-LAB-01 — RabbitHole home laboratory

Captured 2026-12-03. Phase 00 — Concept. No deadlines, purchase commitments or obligation to implement.

## Purpose

Modular home laboratory and workshop infrastructure for local computing, self-hosting, authorized isolated security experiments, telemetry, fabrication, and CrumbleGrid resilience research. A 10-inch mini rack is a candidate, not a selection.

## Essential design requirement: hurricane resilience

Design battery backup into the architecture from the outset. Account for extended utility outages, voltage disturbances, network outages, heat and flood exposure.

- Short-duration UPS for graceful shutdown, surge protection and bridging brief outages.
- Longer-duration backup power for essential low-power services; evaluate compatible certified portable power stations or professionally installed backup systems separately.
- Prioritize modem/ONT, router, essential switch, communications nodes and local reference services; shed nonessential compute and storage loads as needed.
- Measure real power consumption, startup loads and runtime; select UPS watt and VA ratings and battery capacity from measured requirements.
- Evaluate USB or network UPS monitoring, automatic load shedding, safe shutdown and staged restart; test recovery and backups.
- Maintain offline copies of essential references, configuration and data; communications may still fail if upstream providers lose power.
- Protect equipment from water, heat and unsuitable battery environments; follow manufacturer guidance and local electrical requirements. No DIY mains backfeeding or improvised battery charging.
- This experimental lab is not a certified emergency or life-safety system.

## Open questions

Rack size/depth, available hardware, power budget, minimum essential services, desired runtime, battery chemistry, recharge options, flood-safe placement and ventilation remain TBD. Solar or generator integration may be researched separately with appropriate safety and professional review.

See [research policy](../RESEARCH_POLICY.md) and [disclaimer](../DISCLAIMER.md).
