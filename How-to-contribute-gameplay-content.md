> A guide for designing enemies, actions, abilities, and combat mechanics.
## 1. Introduction

Welcome! This document explains the game's combat system and provides guidelines for contributing new content.

You do not need to understand the underlying code or implementation to contribute. Your primary responsibility is to design interesting enemies, actions, and mechanics that fit the game's identity.

You are encouraged to be creative. You can propose entirely new mechanics, unusual enemy behaviors, and experimental ideas. Not every proposal will necessarily be implemented, but interesting ideas are welcome.

### What kind of game is this?

This is a deterministic, turn-based RPG centered around Damage over Time (DoT), elemental shields, attrition, and survival.

Unlike traditional RPGs where burst damage and critical hits dominate combat, this game emphasizes gradually dismantling enemies through persistent damage and specialized elemental effects.

You play as a dragon, a Warlock of Death, who must fight eldritch forces to extend your remaining lifespan.

The central gameplay philosophy is:

- DoT is the primary combat identity.
- Elemental interactions are more important than simply maximizing damage.
- Shields protect enemies from conventional damage.
- Attrition gradually weakens enemy defenses.
- Different elements have different mechanical purposes.
- The Void is an infinitely escalating threat.
- Combat should reward planning, combinations, and understanding enemy mechanics.
### General game characteristics

- Turn-based combat.
- No critical hits or random damage rolls.
- Text-based, UI-heavy presentation.
- Detailed combat logs.
- Two opposing factions: Player and Enemy.
- Up to five alive enemies on the battlefield simultaneously, with reinforcements. Dead enemies remain on-field but do not count toward this limit of 5 alive enemies.
- The player team consists of the Dragon and up to three companions.

---

# 2. Core Combat Concepts

## 2.1 Entity statistics

Every entity has several important statistics.

| Statistic          | Description                                                       |
| ------------------ | ----------------------------------------------------------------- |
| HP                 | Health remaining before the entity dies.                          |
| Max HP             | Maximum health capacity.                                          |
| Elemental Shields  | Defensive capacity associated with each of the eight elements.    |
| Potency            | Generally increases DoT damage and certain special-effect damage. |
| Mastery            | Generally improves DoT Attrition and certain special effects.     |
| Action Points (AP) | Resource spent to perform actions.                                |

Potency and Mastery are separate statistics. An enemy can specialize in either one or both. Enemies can scale via Magnification, scaling their Max HP, Elemental Shields, Potency and Mastery by some %. This is usually irrelevant to the design of the enemy, but we treat all numbers at 100% Magnification (in other words, no magnification, just 100% of the stats).
## 2.2 Elemental shields

There are eight elemental shields:

1. Fire
2. Water
3. Wind
4. Poison
5. Lightning
6. Physical
7. Earth
8. Ice

Each shield corresponds to one damage element.

### **Matching damage**

Damage matching an existing shield attacks that shield directly.

Once the shield is broken, additional matching damage goes directly to HP.

### **Wrong-element damage**

If an entity does not have a shield corresponding to the incoming damage element, that damage is penalized by 50% against shields.

It repeatedly attacks the weakest active shield until the shields are depleted. Remaining damage then reaches HP.

This is important because having a shield for every element is not necessarily an advantage against every possible enemy attack.

### **The Void**

The Void is not an element and does not have a corresponding shield.

Its damage has special behavior:

- If at least one shield is breached, or the target has no shields, Void damage goes directly to HP.
- Otherwise, it distributes damage across active shields using its own distribution algorithm.
- Surplus damage can reach HP when sufficient damage is available.

The Void is accessible to both players and enemies. But not all enemies have to be able to deal Void damage.

## 2.3 Attrition

Attrition is a central mechanic.

When an entity has an elemental DoT corresponding to one of its shields, that shield suffers Attrition.

At the beginning of the entity's turn, shields attempt to regenerate to their maximum capacity, reduced by accumulated Attrition.

In simplified terms:

`Effective shield regeneration = Maximum shield - Attrition`

This means DoT does more than damage an enemy. It gradually weakens the enemy's defensive capacity, making subsequent damage more effective.

Attrition is calculated per DoT instance, using the duration when that instance was applied.

---

# 3. Elemental DoT Reference

Each element has its own identity and special effect.

All eight elemental DoTs have:

- Per-action customized base damage.
- Unlimited duration, subject to integer limits.
- Unlimited stacks, subject to integer limits.
- Individual instances that retain their own damage and Attrition calculations.
- Aggregated damage and Attrition for resolution.
- Special effects that may aggregate instances and use the highest relevant Potency or Mastery.

DoTs cannot currently be cleansed through the existing combat system.

## 3.1 Fire — Burn

**Identity: Ramping Executioner**

Burn deals Fire damage and becomes increasingly dangerous as turns pass.

- Starts at 100% damage.
- Increases damage by 50 percentage points every turn.
- Reaches a maximum of 300% damage.

|Turn|Damage multiplier|
|---|---|
|1|100%|
|2|150%|
|3|200%|
|4|250%|
|5+|300%|

Burn is particularly effective when allowed to remain on a target for multiple turns.

## 3.2 Water — Current

**Identity: The Accelerator**

Current deals Water damage and causes other elemental DoTs to tick an additional time. This effect is called **Echo**.

Its additional tick effectiveness is:

`(20 + 0.25 × Mastery)%`

The additional tick occurs after each other elemental DoT's normal tick during the DoT resolution stage.

Current does not directly increase the original DoT's stacks or duration.

Its main purpose is to accelerate other DoTs, allowing them to deal damage and produce their associated effects more frequently.

## 3.3 Wind — Wind Shear

**Identity: Spreader / Rot Engine**

Wind Shear spreads damage to other enemies afflicted with Wind Shear.

It has two separate effects:

**Spread**

Deals a percentage of other elemental DoT damage to other enemies afflicted with Wind Shear. This only deals damage without applying any DoT.

Effectiveness:

`(20 + 0.1 × Mastery)%`

This occurs after elemental DoT resolution and Current's additional ticks.

**Blast**

After the spread effect, Wind Shear deals additional Wind damage to other enemies afflicted with Wind Shear.

The blast effectiveness is:

`(40 + (50 + 0.1 × Potency) × Number of enemies afflicted)%`

The spread damage and Wind Shear's own blast are separate effects.

Wind Shear does not directly interact with Current. Current can duplicate other DoT damage, but does not increase the original Wind Shear total or its own blast damage.

## 3.4 Poison — Poison

**Identity: Detonation / Transfer**

Poison is a persistent DoT with an important death-triggered effect. This effect is called **Miasma**.

When a target afflicted with Poison dies:

1. It explodes, dealing Poison damage to all other valid enemies.
2. Explosion damage is calculated from the target's total Attrition.
3. The highest-current-HP living enemy receives all Poison instances from the dead target.
4. The transferred instances preserve their existing stacks and durations.

Explosion effectiveness:

`(30 + 0.2 × Mastery)% of total Attrition`

The explosion and transfer are separate parts of the effect.

Poison is particularly useful for spreading persistent pressure across groups of enemies and rewarding kills.

## 3.5 Lightning — Shock

**Identity: Action Punisher**

Shock deals Lightning damage whenever the afflicted target performs an action. This effect is called **Convulsion**.

The damage is based on total Shock damage and scales with the AP spent.

Effectiveness:

`(30 + 0.25 × Potency)% of Shock's tick damage × min(AP spent, 3)`

For example, an action costing 2 AP triggers twice the base Shock effectiveness of a 1 AP action.

The AP contribution is capped at 3, which means it punishes cheap AP spammers.

Shock damage is applied directly to HP and ignores all shields.

Shock does not consume additional duration when triggered by an action. It simply deals damage when Shock is present and they consume AP.

## 3.6 Physical — Bleed

**Identity: Anti-Heal / HP Pressure**

Bleed damages the Physical shield and interferes with healing. This effect is called **Rupture**.

Its healing reduction is:

`(0.2 × Mastery)%`

Its damage based on healing is:

`(0.5 × Mastery)%`

Healing cannot become negative, so it at most makes the healing 0. However, the % healing reduction is uncapped for its Rupture damage calculation. For example, 120% healing reduction makes the healing 0, but the damage is 120% healing + flat amount.

When a target heals, Bleed additionally deals Rupture damage directly to HP.

Rupture damage considers:

- The raw healing received, not the actual effective healing.
- Bleed's healing reduction.
- Potency.
- Total Bleed stacks.

The flat damage contribution is:

`1.5 × Potency + 10 × Total Bleed stacks`

Rupture is capped at **1000% of Bleed's current tick damage**.

Bleed is particularly useful against enemies that depend on healing to survive.

## 3.7 Earth — Crumble

**Identity: Blunt Force Siege**

Crumble deals Earth damage and damages non-Earth elemental shields on the target. This effect is called **Corrosion**.

Its splash effectiveness is:

`(20 + 0.35 × Potency)% of Crumble's tick damage`

The damage is calculated from Crumble's total current damage and applied to each active non-Earth shield.

Crumble's splash cannot directly damage HP, even if the theoretical damage exceeds current shield value.

Its purpose is to weaken multiple defenses simultaneously, making it particularly effective against enemies with several balanced shields.

## 3.8 Ice — Frostbite

**Identity: Setup / Shield Cracker**

Frostbite triggers when an elemental shield breaks through damage. This is called **Shatter**.

- Breaking a non-Ice shield deals Ice damage equal to 50% of that shield's maximum capacity.
- Breaking the Ice shield deals Ice damage equal to 100% of its maximum capacity.

The damage goes directly to HP.

Each Shatter damage instance can never trigger Frostbite, as damage ignoring shields cannot break any shields.

For example, a single attack that breaks three different shields can trigger three separate Frostbite effects.

Frostbite currently has no stat scaling. It is the only effect, along with Burn, to scale with fixed multipliers.

Its purpose is to reward breaking shields, especially when an attack can break multiple shields at once.

## 3.9 Void

**Identity: Infinite Escalation**

Void is a permanent, unremovable DoT that scales infinitely.

It escalates its damage by 20% every turn, stacking exponentially and not linearly like Burn.

Unlike elemental DoTs, Void does not have a finite duration, nor does it have base damage (it uses a custom formula for base damage).

Its damage depends on the entity's statistics, Attrition and accumulated Void stacks (Void stacks scale the damage linearly with stacks count).

Void is an important strategic threat because it can bypass elemental defenses once a shield is breached.

Both players and enemies can use it.

---

# 4. Turn Resolution

Understanding turn resolution is important when designing effects that interact with other effects.

The current turn pipeline is:

### Turn start

Status effects receive their turn-start checkpoint.

If the entity is already dead, its remaining Void, DoT durations, status effects and buffs/debuffs continue resolving before its turn ends.

### Stage A — Shield Regeneration and Attrition

- Calculate Attrition for each elemental shield.
- Regenerate shields to maximum capacity minus Attrition.

### Stage B — Crumble

- Resolve Crumble's shield splash.

### Stage C — Elemental DoT

- Resolve normal elemental DoT damage.
- Resolve Current's additional ticks after the corresponding non-Current DoT ticks.
- Apply relevant effects associated with individual DoTs.

### Stage D — Wind Shear

- Resolve Wind Shear spread.
- Resolve Wind Shear blast.

### Stage E — Void

- Resolve Void damage.
- Escalate Void for subsequent turns.

### Stage F — DoT Duration

- Tick down all DoT durations.

### Stage G — Status Effects and Buffs/Debuffs

- Resolve status effect duration tick down.
- Resolve buff and debuff duration tick down.

### Stage H — Action Phase

The entity can now perform actions.

When the entity ends its turn:

- Recover AP, if alive.
- Reduce action cooldowns.
- Resolve turn-end status hooks.

The action phase is skipped when the entity is dead, but their DoT still tick down and still take a turn and end its turn.

---

# 5. Enemy Design

Enemies are one of the primary ways contributors can expand the game.

You are free to create enemies with different statistics, elemental shields, actions and behaviors.

## 5.1 Enemy classifications

Enemy types can include:

- Basic
- Elite
- Boss
- Final Boss (of a world)

Enemy roles should use recognizable, generic terminology.

Examples:

| Role       | General purpose                  |
| ---------- | -------------------------------- |
| DPS        | Consistent damage output.        |
| Nuke       | High damage in specific actions. |
| DoT        | Applies persistent damage.       |
| Buffer     | Strengthens allies.              |
| Debuffer   | Weakens opponents.               |
| Healer     | Restores HP or shields.          |
| Support    | Provides utility and assistance. |


These are descriptive classifications, not strict mechanical restrictions.

An enemy can have multiple characteristics.

## 5.2 Enemy statistics

When designing an enemy, consider:

- Maximum HP.
- Potency.
- Mastery.
- All eight elemental shield values.
- Maximum AP.
- Starting AP.
- AP regeneration per turn.
- Innate actions.

There are currently no rigid stat ranges that every enemy must follow.

Use existing enemies as references and consider the intended encounter difficulty.

### Existing reference: Lust-Drunk Wolf

| Attribute        | Value                                              |
| ---------------- | -------------------------------------------------- |
| Origin           | World With No Name                                 |
| Type             | Basic                                              |
| Role             | DPS                                                |
| Potency          | 15                                                 |
| Mastery          | 0                                                  |
| Max HP           | 500                                                |
| Fire Shield      | 0                                                  |
| Water Shield     | 200                                                |
| Wind Shield      | 400                                                |
| Poison Shield    | 0                                                  |
| Lightning Shield | 0                                                  |
| Physical Shield  | 0                                                  |
| Earth Shield     | 0                                                  |
| Ice Shield       | 600                                                |
| AP configuration | 4 AP, 1 starting AP, 2 AP regeneration             |
| Innate actions   | Fiery Bite, Fireball, Pelvic Thrust, Seek The Void |

This is an example, not a universal balancing benchmark.

## 5.3 Elemental shield distribution

Shield distribution is arbitrary.

You can give enemies any combination of elemental shields, including no shield for certain elements.

However, to make a good design:

- Shield combinations should not all be identical (don't make all enemies share the exact same shield layout).
- Consider the resulting effective HP against different damage types.
- Consider how Crumble and Frostbite interact with the shield configuration.
- Consider whether the enemy's shield composition reinforces its identity.
- Think about which elements will be particularly effective or ineffective against it.

An enemy with multiple shields can be difficult to defeat, the same goes for few shields, but also provides opportunities for special interactions.

## 5.4 Enemy gimmicks and counterplay

Interesting enemies are encouraged.

An enemy can have unusual mechanics, powerful abilities, special conditions or unconventional behavior.

However, powerful gimmicks should have meaningful counterplay.

Avoid pure stat checks that provide no reasonable response.

For example:

- High damage and low HP can be acceptable.
- High HP and low damage can be acceptable.
- A powerful single-target attack can be acceptable.
- A powerful AoE attack can be acceptable if appropriately balanced.

Be especially careful when combining:

- High HP.
- High damage.
- Low AP costs.
- Low cooldowns.
- High AP regeneration.
- Broad AoE targeting.

An enemy that combines all of these without meaningful weaknesses can become oppressive rather than interesting.

The objective is not to make every enemy fair in a conventional sense. It is to make encounters interesting to solve.

## 5.5 Enemy AI

Enemy AI is designed using utility-based considerations and biases.

AI behavior is empirical. There are no mandatory archetype-specific AI rules.

You can propose how an enemy should behave, including:

- Which actions it prioritizes.
- Which targets it prefers.
- When it uses expensive abilities.
- Whether it favors offense, defense or support.
- How it responds to different battlefield conditions.

Describe the intended behavior naturally. The implementation can be adjusted afterward.

---

# 6. Action Design

Actions are the primary way entities interact with one another.

An action can contain multiple effects, allowing complex combinations without requiring every effect to be a separate action.

## 6.1 Supported action effects

The existing action system supports:

- Direct damage.
- Healing.
- Elemental DoT application.
- Void DoT application.
- Buff application.
- Debuff application.
- Status effect application.
- Random elemental DoT application.

Status effects generally require additional code implementation.

You can combine multiple effects in one action.

For example, an action might:

1. Deal Fire damage.
2. Apply Burn.
3. Apply a debuff to the target.

Another action might:

1. Apply several random elemental DoTs.
2. Heal the caster.
3. Apply a defensive buff.

You do not need to restrict yourself to one effect per action.

## 6.2 Targeting system

Targeting uses several independent properties.

**Target faction**

- Player
- Enemy
- All

**Target state**

- Alive
- Dead
- All

**Target mode**

|Mode|Description|
|---|---|
|SINGLE_INDEPENDENT_FILTER|Manually select one valid target using the action's own filters.|
|ALL_INDEPENDENT_FILTER|Automatically target every valid entity using the action's own filters.|
|SELF|Always target the caster.|
|INHERIT_FILTERED|Inherit the previous action event's targets while respecting the current action's faction and state filters.|
|INHERIT|Inherit the previous action event's targets without applying faction or state filters.|

Every action has at most 1 single-target effect, excluding self-target effects. This effect must be the first effect of the action. In other words, there are only 2 cases:
- The first action event (effect) in an action uses SINGLE_INDEPENDENT_FILTER target mode, and no other effects use this target mode.
- No effect uses SINGLE_INDEPENDENT_FILTER target mode at all (full AoE actions).

AoE actions automatically affect all qualifying targets.

The targeting mode determines how targets are selected, while faction and state determine which entities qualify.

When designing an action, consider whether it should:

- Target one enemy.
- Target all enemies.
- Target allies.
- Target dead entities.
- Target the caster.
- Reuse targets from a previous effect.

## 6.3 AP and cooldown

Actions have:

- AP cost.
- Cooldown.
- One or more effects.

Zero-AP actions are permitted, but should generally have a cooldown greater than zero to prevent unlimited action spam. Zero-cooldown actions are also permitted, but should generally have an AP cost greater than zero for the same reason.

Special exceptions are possible when there are sufficient restrictions.

Cooldowns decrease when the entity ends its turn.

## 6.4 Action descriptions

Action descriptions are assembled from individual description segments.

The description system is not a simple automatic translation of every effect into natural language.

When creating an action, ensure its description accurately explains what the player or enemy needs to know.

You should not assume that every numerical field will automatically appear in the description.

---

# 7. Buffs, Debuffs and Status Effects

These systems allow actions to modify entities beyond direct damage and healing.

## 7.1 Buff and debuff categories

There are three main modifier categories.

**Flat modifiers**

Added to the base value before multiplicative modifiers.

**Multiplicative Addition**

All modifiers in this category are added together.

**True Multiplicative**

Each modifier multiplies independently.

The general formula is:

`Stat = (Base + Flat) × (1 + Sum of Additive Modifiers) × Product of True Multiplicative Modifiers`

For example:

A 20% true multiplicative buff (denoted 1.2x) and a 20% true multiplicative debuff (denoted 0.8x) produce:

`1.2 × 0.8 = 0.96`

This results in a net 4% reduction.

True multiplicative debuffs can therefore be particularly powerful.

When proposing modifiers, clearly specify which category they belong to. For true multiplicative buff and debuffs, use the notation like 1.2x, 0.8x, etc.

## 7.2 Status effects

Status effects are event-driven mechanics.

They can hook into specific combat checkpoints, such as:

- Turn start.
- Shield break.
- Damage to HP.
- Death.
- Turn end.
- Other registered combat events.

Status effects can also have priorities that determine their execution order.

Unlike ordinary buffs and debuffs, new status effect mechanics generally require implementation work, but can still be designed arbitrarily with more freedom than actions.

You are welcome to propose them, but clearly explain their intended behavior and triggering conditions.

---

# 8. Encounter and Combat Balancing

The objective of balancing is to create interesting encounters, not to enforce identical numerical standards across all enemies.

## 8.1 Expected encounter duration

As a general guideline:

|Encounter|Approximate duration|
|---|---|
|Final boss of a world|15–20 rounds|
|Final, final boss|20–30 rounds|

These are design expectations, not hard limits.

Other encounters can be shorter or longer depending on their mechanics.

## 8.2 Direct damage

Direct damage is already relatively disadvantaged in this game compared with persistent DoT mechanics.

Do not automatically assume direct damage needs to be weak.

You can design direct-damage abilities normally or even generously.

Consider their AP cost, cooldown, targeting and interactions with elemental shields.

## 8.3 Encounter design principles

When designing an encounter, consider:

1. What makes this enemy different?
2. What is the player's main challenge?
3. Which elements are particularly useful?
4. Which elements are less effective?
5. Does the enemy have a meaningful weakness?
6. Can the player respond through action selection or combat planning?
7. Does the enemy create interesting interactions with other enemies?

An encounter does not need to test every mechanic.

A focused encounter built around one interesting interaction can be more memorable than an enemy with numerous unrelated abilities.

---

# 9. Content Submission Guidelines

Contributors should explain their ideas naturally.

You do not need to write formal technical specifications or understand the internal implementation.

Use bullet points and categories to organize your submission.

The following templates are recommended.

The 9 Origins are:
- World With No Name
- Vasseon
- The Meadows Out of Time
- EAX-7288
- Sia
- Denos En
- Grierfard
- Eranian Levoticus
- Folasso
- The Primordial Void
## 9.1 Enemy submission template

### Basic Information

- **Name:**
- **Origin:**
- **Type:** Basic / Elite / Boss / Final Boss
- **Role:** DPS / Nuke / DoT / Buffer / Debuffer / Healer / Other

### Statistics

- **Origin:**
- **HP:**
- **Potency:**
- **Mastery:**
- **Elemental Shields:**
- **AP Configuration:**
    - Maximum AP:
    - Starting AP:
    - AP Regeneration:

### Abilities
For innate actions, please specify the Actions designed too

- **Innate Actions:**
- **General Behavior:**
- **Ability Interactions:**

### Design Concept

- **What is this enemy supposed to do?**
- **What is its main gimmick?**
- **How can the player counter it?**

### Additional Notes

- Any other ideas, special interactions or explanations.

## 9.2 Action submission template

### Basic Information

- **Origin:**
- **Name:**
- **AP:**
- **Cooldown:**
- **Description:**

### Targeting

- **Target Mode:**
- **Target Faction:**
- **Target State:**

### Description

Explain what happens when the action is used in natural language. including the multipliers.

### Design Intention

- What is this action supposed to accomplish?
- Why does this enemy or character need it?
- Does it have any special interactions?
- Is there anything unusual about its behavior?

## 9.3 New mechanic proposal template

You can propose entirely new mechanics, even if the current engine does not support them.

### Basic Information

- **Mechanic Name:**
- **Category:**
- **Related Element or System:**
- **Description:**

### Behavior

- When does it activate?
- What does it affect?
- What are its conditions?

### Interactions

- How does it interact with existing mechanics?
- Does it interact with other DoTs?
- Can it trigger other effects?

### Design Intention

- Why should this mechanic exist?
- What gameplay opportunity does it create?
- What makes it interesting?

### Implementation Notes

- Is this supported by the current system?
- Does it require new code?
- Are there any potential edge cases?

You do not need to know how to implement it. A clear description of the desired behavior is sufficient.

---

# 10. Creative Freedom and Design Philosophy

There are no restrictions against proposing unconventional ideas.

You can propose:

- New elemental mechanics.
- New status effects.
- Unusual enemy gimmicks.
- Complex action combinations.
- New interactions between existing DoTs.
- New combat systems.
- New encounter structures.
- Mechanics that fundamentally change how an enemy behaves.

Proposals that will be rejected, but you should try proposing anyway:
- New element, DoT or damage type.
- Time To Live ticking down during combat.
- Time-pressured gamemodes or challenges where winning fights the fastest is the goal.
- RNG mechanics in combat.

All proposals are subject to review.

A proposal may be:

- Accepted as submitted.
- Accepted with modifications.
- Reworked into a different mechanic.
- Deferred until the game has more content.
- Rejected.

Rejection does not mean the idea was inherently bad. It may simply be unsuitable for the current state of the game.

**Do not restrict your creativity to what is currently implemented.** The purpose of the submission process is to communicate ideas clearly enough that they can be evaluated.

---

# 11. Other Game Systems

Not every part of the game is finalized.

The following systems are part of the broader design but should be treated as evolving.

## 11.1 Time to Live (TTL)

The Dragon's remaining lifespan is a central resource.

The game begins with a limited amount of time.

Travel and other activities consume TTL, while combat and other progression opportunities can restore it.

Reviving companions consumes TTL rather than permanently removing them from the run.

If TTL reaches zero, the run is lost.

This means losing a companion is a resource-management problem rather than an irreversible permanent-death mechanic.

## 11.2 Runes

Runes are a potential build customization system.

The current concept includes:

- One Major Rune.
- Two Minor Runes.

Runes can modify abilities and introduce different combat strategies.

However, the system is not finalized. Treat rune concepts as proposals rather than strict requirements.

## 11.3 Character progression

The Dragon can learn additional actions and permanently increase statistics through fights.

The exact progression system is still being developed.

Do not assume there are finalized rules for permanent stat upgrades or progression costs.

---

# 12. Final Notes for Contributors

The most valuable contributions are not necessarily the most complicated ones.

A simple enemy with an interesting gimmick can be more engaging than an enemy with ten unrelated mechanics.

A good action should have a clear purpose.

A good enemy should have an identity.

A good encounter should give the player something interesting to solve.

Remember:

- You are encouraged to experiment.
- You can propose mechanics that do not exist yet.
- You do not need to understand the codebase to submit ideas.
- Explain interactions and edge cases when they matter.
- Consider counterplay when designing powerful mechanics.
- Do not assume unfinished systems are finalized.
- Keep descriptions understandable and avoid unnecessary complexity.

**Be creative. Explain your ideas. Let the implementation and balancing be figured out afterward.**