# Draechen — Run Progression

**Status:** Design draft / future work. Numerical examples are provisional; implementation details are not finalized.

## 1. Design goals

- Provide continuous character growth without levels, EXP, gear, or an inventory-based progression system.
- Allow the Draechen to accumulate raw stats and an arbitrarily expanding repertoire of learned actions throughout a run.
- Make encounter selection a deliberate build decision while preserving uncertainty through hidden reinforcements.
- Differentiate the Draechen's generalist, consumption-based growth from the recruits' individual quest-based progression.
- Avoid unrestricted stat or shield allocation that creates dominant defensive strategies.

## 2. Progression overview

| System                 | Timing                                 | Purpose                                                       |
| ---------------------- | -------------------------------------- | ------------------------------------------------------------- |
| Starting buff template | Before the run                         | Curated initial numerical advantages                          |
| Major rune             | Before the run/each fight              | Rule-changing build identity                                  |
| Two minor runes        | Before the run/each fight              | Conditional bonuses and synergy                               |
| Enemy defeat rewards   | During the run                         | TTL and permanent stat growth                                 |
| Learnable actions      | First qualifying defeat per enemy type | Expand the Draechen's action repertoire infinitely            |
| Elite and boss rewards | During the run                         | Rare true multiplicative bonuses, or just massive stat boosts |
| Devour action          | During combat                          | Healing and additional permanent growth                       |
| Recruit quests         | During the run                         | Unique character-specific rewards                             |

This means the Draechen's progression is fundamentally different from the recruits' progression
## 3. Starting configuration

### 3.1 Starting buff templates

Replace unrestricted allocation with a selection of curated starting buff presets. Each preset grants a predefined set of modifiers. This reduces the number of extreme configurations that need to be balanced, although presets still require testing.

Example templates (not final):

- Offensive: additional flat Potency (+50)
- Magical: additional flat Mastery (+50)
- Defensive: a single ×0.9 Damage Received modifier
- Shield-focused: increased capacity across all shield types equally (+500 to all shields)

Flat bonuses are naturally more relevant early in a run, whereas true multipliers retain their relative value as stats grow. Templates can exploit this distinction intentionally.

### 3.2 Shields

**Current direction:** remove freely allocatable shield points and give the Draechen equal starting capacity in every shield type. General shield growth should increase all types equally.

The original system assigned 100 shield per point and allowed arbitrary allocation. A player could concentrate all points into a single shield type, forcing much incoming damage to be treated as wrong-type damage and obtaining inflated effective HP. This defeats the intended purpose of adaptive shielding.

Equal capacity removes player-controlled concentration without changing the underlying shield interaction rules. It does not guarantee that wrong-type EHP is balanced in every situation. Whether to retain shield points as an internal unit or use raw capacity directly remains open. Specialized shielding for other entities is unaffected by this proposal.

### 3.3 Runes

Choose one major rune and two minor runes before the run. The proposed distinction is mechanical rather than strictly numerical:

- **Major rune:** gimmicky, rule-changing effect that can establish a build's central mechanic. Examples could alter Devour behavior, AP, cooldowns, or DoT interactions
- **Minor rune:** simpler, usually conditional effect that rewards a particular combat pattern. It can still be highly impactful or essential to a build

Example minor rune: while HP is above 90%, gain ×1.5 Damage Dealt. Shields and healing may make this condition particularly valuable; its practical uptime must be considered in balancing.

Whether runes and templates are locked for the entire run is not finalized; locking them is a proposed default. The rune pool, eligibility rules, duplicate selection rules and interaction limits are TBD.

## 4. Automatic enemy defeat rewards

### 4.1 Reward structure

The preferred direction is deterministic, enemy-type-specific rewards instead of randomized reward rolls. A defeated enemy automatically grants the Draechen progression, regardless of whether its corpse is later consumed.

Possible reward components:

- TTL (time-to-live) restoration (always)
- Flat stat modifiers
- Additively stacking percentage stat modifiers
- Rare true multiplicative stat modifiers, primarily from elites and bosses
- A learnable action on the first qualifying defeat of that enemy type, this needs a global cache

Repeated defeats of the same type continue granting numerical rewards and TTL, but do not teach the same action repeatedly. Not every enemy necessarily needs to provide a learnable action. Exact reward tables and kill-credit rules remain TBD.

Example: a basic enemy grants +10 Potency and +2% Potency on every defeat. An elite might additionally grant a true multiplicative modifier of 1.5x Potency. These numbers illustrate the reward structure, not finalized balance.

### 4.2 Stat stacking

Distinguish three modifier categories:

1. Flat bonuses, summed together.
2. Additive percentage bonuses, summed within a shared multiplier bucket.
3. True multiplicative bonuses, multiplied independently.

Illustrative composition for a core stat:

`FinalStat = (BaseStat + SumFlat) × (1 + SumAdditivePercent) × ProductTrueMultipliers`

For example, ten kills granting +10 Potency and +2% Potency each result in +100 flat Potency and +20% Potency, not ten independent ×1.02 modifiers. With 100 base Potency, the result is 240 before true multipliers.

Flat and additive percentage accumulation is linear within each bucket, but their combined effect can be quadratic. True multiplicative rewards can produce exponential growth if repeated, so their availability must be tuned to expected run length. This composition illustrates the intended categories and should be reconciled with the existing stat modifier pipeline and rounding rules.

### 4.3 Aggregated progression state

Avoid creating a separate permanent buff for every enemy defeated. Maintain one aggregated run-persistent progression modifier container that is updated as rewards accumulate. It may be represented as a single buff in the existing buff system, regenerated or updated when necessary.

The container must preserve the separate flat, additive percentage, and true multiplicative buckets. Learned actions and first-defeat tracking are separate progression data, not stat modifiers.

Naming is open: Devour was initially considered as the buff name, but Devour is now also an active action. A distinct name for the automatic progression container (e.g. Assimilation) could avoid ambiguity.

## 5. Encounter selection and action acquisition

Show the initial enemy composition before an encounter, allowing players to infer or inspect the associated rewards and plan their growth. Reinforcement composition remains hidden to preserve adaptation during combat.

With fixed rewards, choosing a fight is effectively choosing a direction of progression: pursue enemies that grant desired stats, new actions, or rare modifiers, while considering combat difficulty and TTL cost.

The Draechen should learn qualifying actions once per enemy type and retain them throughout the run. The action repertoire may expand arbitrarily, in the spirit of DOS2. Existing AP and cooldown constraints limit what can be used in combat; no additional action-slot or memory limit has been decided.

A preview may distinguish first-time action rewards from already learned actions. Exact UI presentation, action eligibility, and whether different enemy variants share an unlock identity are TBD.

## 6. Devour — active corpse consumption

### 6.1 Intended behavior

Devour is a separate combat action, not the trigger for ordinary enemy defeat rewards.

- Target a valid, unconsumed enemy corpse
- Restore HP to the Draechen
- Grant a small permanent stat bonus, tentatively ×1.01 to all eligible core stats as a true multiplier
- Consume the corpse or mark it as consumed so the same corpse cannot be used again

AP cost, healing amount, cooldown, eligible stats and corpse lifetime are not finalized. In particular, define what “all stats” means before implementation: offensive and defensive core stats may qualify, but AP, cooldowns, Damage Received and similar derived modifiers should not automatically be included.

If the ×1.01 reward stacks truly multiplicatively, the cumulative multiplier after n consumptions is `1.01^n`. At 50 corpses this is approximately ×1.64; at 100 it is ×2.70. This is a substantial growth source despite the small per-corpse number.

### 6.2 Implementation alternatives

**Option A — Devourer status:** give the Draechen a persistent status/passive that observes resolved enemy deaths through the combat event/checkpoint system and marks eligible dead entities. Devour queries and consumes those marked targets.

**Option B — Dedicated corpse/Devour system:** maintain eligible corpse records directly in combat state or a dedicated subsystem. Devour validates and consumes a record without requiring a status to own corpse tracking.

Neither implementation is selected yet. Prefer the status-based approach if the existing death hooks and entity lifetime model can support it cleanly; use dedicated code if corpse targeting requires new lifecycle or UI behavior. A dead entity may not remain targetable after cleanup, so a corpse record or stable snapshot may be necessary.

Suggested invariants, independent of architecture:

- Automatic defeat rewards resolve exactly once per qualifying death
- Each eligible corpse can be consumed at most once
- Devour does not grant the automatic defeat reward a second time
- The action validates corpse availability when it resolves, not only when selected
- Permanent progression survives combat cleanup but resets with the run
- Define how revivals, summons, reinforcements, and repeated deaths affect both rewards and corpse eligibility

### 6.3 Balance risks

Players may leave a weak enemy alive to consume all other corpses, especially if permanent growth outweighs the cost of prolonging combat. Devour could become routine housekeeping instead of an actual decision.

Potential counterweights include AP cost, TTL expenditure or danger from prolonging combat, corpse expiration, and immediate encounter completion after the last enemy dies. These are candidates, not committed rules. Decide whether post-combat consumption is allowed, and whether the final enemy's corpse is accessible at all.

Or Devour is once-per-combat to prevent any prolonging.
## 7. Recruits

Recruits retain their own quests and unique rewards rather than sharing the Draechen's unrestricted numerical growth and action acquisition loop. Their progression should emphasize character-specific mechanics and specialization.

The Draechen grows into a generalist statstick with an expanding action repertoire. Recruits should retain unique mechanics and interactions that remain useful even as the Draechen's raw numbers increase. This allows recruit quests and the Draechen's encounter choices to complement one another without requiring conventional levels or equipment.

## 8. Suggested implementation backlog

The following order is proposed, not a committed schedule.

- [ ] Define run-persistent progression data and modifier stacking semantics.
- [ ] Define deterministic enemy reward data, including TTL, stat modifiers and optional learned action identifiers.
- [ ] Connect automatic rewards to resolved death events; implement first-defeat/action deduplication.
- [ ] Replace freely allocated shield points with equal Draechen shield capacity.
- [ ] Implement starting buff templates and pre-run selection.
- [ ] Implement initial enemy preview and reward visibility; keep reinforcement details hidden.
- [ ] Decide corpse lifetime and ownership model; implement Devourer status or dedicated corpse tracking.
- [ ] Implement Devour targeting, healing, consumption and permanent modifiers.
- [ ] Implement one major and two minor rune selections using the existing modifier/passive infrastructure where appropriate.
- [ ] Integrate and verify recruit quest progression independently.
- [ ] Playtest early/late scaling, shield EHP, Devour stalling, rune interactions and recruit relevance.

## 9. Open design questions

- What is the expected number of kills and corpse consumptions per run, and what stat growth curve is desirable?
- How much TTL does each enemy grant, and can combat stalling be profitable?
- Are defeat rewards party-wide kills, Draechen-only kills, or another attribution rule?
- Do all enemy types grant unique actions, and how do variants and overlapping action rewards behave?
- What stats are included in Devour's multiplier, and how do Max HP increases affect current HP and healing order?
- Are corpses accessible after the final kill, and how are resurrection and repeated death handled?
- What are the final shield capacity, growth rates, starting templates and rune pool?
- How are progression modifiers exposed in the UI, persisted between encounters, and cleared at run end?

**Core direction:** the Draechen starts with a curated numerical and mechanical identity, then grows through deterministic enemy rewards, first-time action acquisition, and optional corpse consumption. Recruits grow through their own quests. No conventional level, gear, or item system is required.
