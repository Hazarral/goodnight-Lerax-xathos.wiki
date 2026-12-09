# Damage over Time (DoT) — Technical Reference

This document describes the combat rules relevant to implementing and maintaining DoT. Coefficients are balance parameters, not engine invariants. The latest confirmed design takes precedence over older design documents.
## 1. Instance model and numerical rules

- Eight elemental DoTs, each associated with one damage type and shield. Void is separate.
- Each elemental instance has a source, base damage, stacks, remaining duration and original application duration. Burn additionally tracks elapsed turns.
- Duration and stack count have no gameplay cap (subject to integer limits).
- Damage and Attrition are calculated per instance using its source's Potency and Mastery. Source statistics are queried dynamically, using cached values if the source dies, as described in the combat pipeline.
- Aggregate instances by element. Special effects use the highest relevant source Potency or Mastery among instances of that element, not a sum or average.
- No DoT cleansing is currently implemented.
- Keep intermediate calculations as floats. Use `ceili()` at integer resolution boundaries, without subtracting epsilon. HP and shields are authoritative integers. Apply damage-received modifiers once, before resolving integer damage against shields/HP.
- UI damage queries report raw damage, without recipient-specific damage-received modifiers. Do not reuse rounded UI values as intermediate damage inputs. Independently resolved hits can differ from a rounded aggregate preview.

## 2. Elemental formulas

Notation: `B` = base damage, `S` = stacks, `R` = remaining duration, `L` = duration on application, `P` = source Potency, `M` = source Mastery.
```text
Instance damage    = (B + R + DP*P + DM*M) * S
Instance attrition = (B + S + AP*P + AM*M) * L
```
Burn multiplies instance damage by its ramp multiplier. Attrition uses the original duration, not remaining duration.

| Element | DoT | DP | DM | AP | AM |
|---|---|---:|---:|---:|---:|
| Fire | Burn | 2.0 | 0.1 | 0.1 | 1.5 |
| Water | Current | 1.0 | 0.2 | 0.2 | 0.2 |
| Wind | Wind Shear | 1.0 | 0.1 | 0.1 | 2.0 |
| Poison | Poison | 0.2 | 0.1 | 0.5 | 3.0 |
| Lightning | Shock | 1.5 | 0.5 | 0.2 | 0.5 |
| Physical | Bleed | 0.1 | 0.1 | 1.0 | 1.0 |
| Earth | Crumble | 2.5 | 0.1 | 0.5 | 0.5 |
| Ice | Frostbite | 0.5 | 0.5 | 1.0 | 1.5 |

`DP/DM` are damage coefficients; `AP/AM` are Attrition coefficients (not Action Points).
```text
D[element] = sum(instance damage)
A[element] = sum(instance attrition)
TotalAttrition = sum(A[element])
RegeneratedShield[element] = max(0, MaxShield[element] - ceil(A[element]))
```
Attrition limits regeneration of its corresponding shield; it does not permanently change maximum shield capacity. Total Attrition includes all elemental instances, including elements without a corresponding shield.

## 3. Special effects

In this section, `P` and `M` refer to the highest relevant source stat among instances of the DoT responsible for the effect. Highest Potency and highest Mastery are not necessarily from the same source. `D[x]` is the raw aggregate current tick damage of element `x`. Percent expressions below are divided by 100 before multiplication.

| DoT / effect              | Trigger (effect)                          | Behavior                                                                                                                                                                                                                                           |
| ------------------------- | ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Burn                      | Standard tick (C)                         | Instance multiplier `min(3.0, 1.0 + 0.5*t)`, where `t` is elapsed turns starting at zero.                                                                                                                                                          |
| Current / Echo            | After each non-Current elemental tick (C) | Additional damage event of the same element on natural non-Current DoT tick: `D[x] * (20 + 0.25*M)/100`. No additional duration consumption or Burn ramp advancement. This echo tick happens immediately after the natural tick.                   |
| Wind Shear / Spread       | D, before Blast                           | Duplicate other elemental DoT damage natural tick at `(20 + 0.1*M)/100` effectiveness to other same-faction entities afflicted with Wind Shear. Preserve original sources and damage types; do not apply new DoT instances.                        |
| Wind Shear / Blast        | D, after Spread                           | Deal Wind damage to those other afflicted entities of the same faction: `D[Wind] * (40 + (50 + 0.1*P)*N)/100`, with `N` including the emitting entity.                                                                                             |
| Poison / Miasma           | Death                                     | Deal Poison damage to other same-faction targets: `TotalAttrition * (30 + 0.2*M)/100`. After explosion resolution, transfer all Poison instances to the surviving eligible target with highest current HP. Preserve stacks and remaining duration. |
| Shock / Convulsion        | After successful action                   | Direct-to-HP Lightning damage: `D[Lightning] * (30 + 0.25*P)/100 * min(AP_spent, 3)`. No additional duration consumption.                                                                                                                          |
| Bleed / Healing reduction | Healing                                   | Reduce healing by `(0.5*M)%`, with resulting healing clamped to zero.                                                                                                                                                                              |
| Bleed / Rupture           | After healing                             | Direct-to-HP Physical damage: `min(raw_heal * (0.5*M)/100 + 1.5*P + 10*total_bleed_stacks, 10*D[Physical])`. The healing reduction is uncapped for damage calculation.                                                                             |
| Crumble / Corrosion       | B                                         | Deal `D[Earth] * (20 + 0.35*P)/100` damage to each active non-Earth shield, capped to that shield's current value; no intended HP spillover. This effect is strictly multi-hit on single-target.                                                   |
| Frostbite / Shatter       | Shield break by damage                    | Direct-to-HP Ice damage equal to 50% of broken shield's maximum capacity, or 100% for Ice. No Potency or stack scaling.                                                                                                                            |

### Interaction rules

- Current is a damage echo, not an extra full DoT turn. It does not echo Void or echo itself (there is no recursion issue, this is just a design choice).
- Wind Shear Spread and Blast are separate damage operations. Current echoes do not contribute to their raw damage totals.
- Poison detonation uses total Attrition, not just Poison Attrition. Select the transfer recipient after explosion damage resolves; if none survives, there is no transfer.
- Shatter triggers once per shield crossing from positive to zero through damage. Multiple shields broken by one hit produce separate Shatter events. Regeneration to zero due to attrition is not a shield break.
- Convulsion, Shatter and Rupture bypass shields; they therefore do not directly cause shield breaks.
- Rupture follows healing and is capped at ten times the current Bleed tick.

## 4. Void (DoT)

Void is not an element, but it is a damage type, and its DoT has the same name; there is no Void shield or elemental Attrition coefficient. It is a separate permanent DoT with shared stacks and elapsed turns. It cannot be cleansed and has no forced death timer.

Let `V` = Void stacks, `t` = elapsed turns, `A` = target's total Attrition. Player-side Void uses Draechen stats (`HP`, total maximum shields `SH`, `P`, `M`). Enemy-side Void uses the highest enemy Potency and Mastery (`Pmax`, `Mmax`).

```text
Player-source (Enemy recipient) Void = (0.01*(HP + SH) + 0.5*P^1.2 + 0.5*M^1.2 + A^0.7)
                     * V * 1.20^t
Enemy-source (Player recipient) Void  = (10 + 10*ln(Pmax + 1) + 10*ln(Mmax + 1) + A^0.7)
                     * V * 1.20^t
```

Resolve damage before incrementing elapsed turns. Escalation has no gameplay cap; numerical overflow remains an implementation concern.

## 5. Damage routing

- Explicit shield bypass: damage goes directly to HP.
- Matching shield: damage hits that shield, then HP with any surplus. If the shield is already broken, hit HP directly.
- Missing matching shield: use the Shield Cascade Algorithm (SCA) with a cost of 2 damage per shield point. HP receives remaining damage at full effectiveness after active shields are exhausted.
- Void: bypass shields if any existing shield is breached or no shields exist. Otherwise distribute damage at a cost of 1 damage per shield point.

The intended Void rule in the coefficient/design documents permits HP overflow after the weakest shield layer breaks. The supplied older `Entity` implementation instead calls the multi-pass SCA for intact shields, which may consume further layers first. Verify current implementation before changing this behavior.

## 6. Turn pipeline

```text
TURN_START status hooks
  A  Regenerate shields, accounting for Attrition
  B  Crumble Corrosion
  C  Elemental ticks + Current echoes
  D  Wind Shear Spread, then Blast
  E  Void damage, then escalation
  F  Decrement elemental DoT durations
  G  Tick status effects, then buffs/debuffs
  H  Action phase
END_TURN: if alive, recover AP and tick cooldowns; execute turn-end hooks
```

Stage C order: Fire → Water → Wind → Poison → Lightning → Physical → Earth → Ice. Skip absent DoTs.

Death, shield break and healing can enqueue their corresponding effects outside standard tick stages. Shock resolves after a successful action. Preserve event ordering; do not treat these effects as additional duration ticks.

An entity dead at the turn-start state check skips A–D and H, but still processes Void, DoT duration reduction, status/buff/debuff tick-down and end-turn hooks. Damage application to an already dead entity is ignored by `take_damage()`.

## 7. Implementation checks

- Matching damage surplus must use resolved integer damage, not raw incoming damage.
- Ensure Crumble cannot spill into HP, including with damage-received amplification.
- Confirm that each damage event receives target modifiers exactly once; echoes are independent events.
- Verify integer overflow and non-finite values for uncapped stacks, duration and exponential Void scaling.
- Test zero-duration expiry, multiple shield breaks, chained Poison deaths, no surviving transfer target, zero-AP Shock actions, and healing reduction exceeding 100%.
