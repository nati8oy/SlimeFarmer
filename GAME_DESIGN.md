# Slime Farmer — Game Design Reference

## Overview

2D simulation game. Core goal: breed slimes. Player selects slime types from a menu and places them into the world. Slimes live, eat, breed, mutate, age, and die autonomously.

---

## Slime Diet Types

| Type | Eats |
|---|---|
| Herbivore | Grass only |
| Carnivore | Other slimes, insects |
| Omnivore | Grass + other slimes |

"Other slimes" means slimes of a different diet type. Eating your own type requires the cannibal mutation.

---

## Breeding

- Slimes must reach **maturity** before breeding (see Age section).
- Once mature, slimes breed on a per-type interval.
- Each breed event produces **1–5 offspring** (random).
- Baseline fertility: **100%** — every breed attempt produces at least 1 offspring.
- Omnivores breed on a longer interval and produce fewer offspring (1–3, avg 2) as a balance tradeoff.

### Breed Intervals
| Type | Interval After Maturity |
|---|---|
| Herbivore | Every 10 min |
| Carnivore | Every 10 min |
| Omnivore | Every 15 min |

### Proximity & Timing

When a slime's breed timer fires it searches for an eligible partner within **breed radius (3 world units, configurable)**. An eligible partner is a mature slime of a compatible type that is not already seeking or engaged in another action.

- If a partner is found: the slime enters **SeekingMate** state and walks directly toward the target.
- On reaching the partner: the slime stops moving and enters **Mating** state. A **2-second timer (configurable)** counts down before offspring are produced.
- If the mating timer completes: offspring spawn, both slimes resume normal behaviour, and the breed timer resets.
- If no partner is found within radius: the breed timer resets and the slime waits for the next interval before searching again.

### Mating Interrupts

Mating can be cancelled before the timer completes by two events:

1. **Attack** — the slime is targeted by a carnivore, omnivore, cannibal, or predator event.
2. **Critical hunger** — the slime's HP drops to 1 mid-mating (next hunger tick fires while mating).

On interrupt: the mating action is cancelled with **no offspring produced** and the breed timer resets. The slime returns to normal movement.

---

## Attributes (Heritable Mutations)

Each breed event rolls the following for each offspring. Attributes stack but have diminishing returns where noted.

| Attribute | Chance Per Offspring | Effect |
|---|---|---|
| Faster Movement | 5% | Speed boost (diminishing returns — see Speed section) |
| Grow Larger | 5% | +1 HP per stack. −3% baseline speed per stack (see below) |
| Increased Fertility | 5% | Higher chance of larger litter |
| Decreased Fertility | 5% | Lower chance of larger litter |
| Efficient Digestion | 5% | Hunger tick increases from 5 min to 8 min. −5% baseline speed (metabolic cost). |
| Toxic | 5% | When this slime is eaten by a carnivore or omnivore, 50% chance to kill the attacker immediately. |
| Toxic Resistance | 5% | Reduces kill chance from eating toxic slimes. Single stack only — no stacking (see below). |
| Spore Death | 15% | On death (any cause), spawns 3–5 grass clumps at the death location. Any diet type. (Raised from 5% to ease grass pressure; own config field `sporeDeathMutationChance`.) |

Attributes can be passed to offspring. Inheritance chance: **5% per attribute per breed event**.

### Efficient Digestion
Extends the hunger tick from 5 min to 8 min. The slime still loses 1 HP per missed tick, but ticks happen less often — giving it more time to find food before starving. Particularly valuable in grass-scarce periods and for slimes that are slower due to age or Grow Larger stacks. Does not stack — a slime either has it or doesn't.

**Tradeoff:** Efficient Digestion carries a **−5% baseline speed penalty** representing the metabolic cost of slower processing. For herbivores this is meaningful — a slight reduction in their grass access priority. The benefit of the extended hunger tick generally outweighs the speed cost, but in highly competitive grass scenarios an ED herbivore will occasionally lose a grass race it would otherwise have won.

### Toxic
When a slime carrying this mutation is eaten, there is a **50% chance the attacker dies immediately.** The toxic slime still dies — the toxin activates on consumption, not on attack. This creates meaningful risk for carnivores and omnivores hunting unfamiliar slimes. There is no way to identify a toxic slime before eating it.

Toxic is heritable and can spread through any diet type. A toxic carnivore eaten by a cannibal omnivore triggers the same 50% kill chance.

**Predator interaction:** If the predator kills a Toxic slime and the kill chance triggers (50%), the predator retreats immediately — ending the event before completing its remaining targets.

### Toxic Resistance
Carnivores and omnivores that carry this mutation are partially protected against the Toxic trait when eating a toxic slime. **Does not stack — maximum 1 stack.** Full immunity is not possible.

| Stacks | Effect |
|---|---|
| 0 | No protection. Toxic kill chance: 50%. |
| 1 | Partial resistance. Toxic kill chance reduced to 25%. |

Toxic Resistance can appear in any diet type at the standard 5% mutation rate, but only has any effect on carnivores and omnivores (since herbivores never eat other slimes and cannot trigger Toxic). A herbivore carrying the mutation will pass it to offspring — if a descendant later becomes carnivore via diet mutation, the resistance becomes active.

**Arms race dynamic:** As Toxic spreads through the prey population, carnivores that happen to carry Toxic Resistance survive hunts that would kill unresistant hunters. This creates selection pressure in favour of Toxic Resistance within carnivore lineages. As resistance spreads, Toxic becomes less effective as a deterrent, which in turn reduces the survival advantage of Toxic in prey populations. Over long sessions this creates a natural oscillating cycle between the two traits. Capping resistance at 1 stack ensures Toxic never becomes irrelevant — resistant hunters still face a 25% kill chance, keeping the threat meaningful throughout.

### Spore Death
Only slimes that carry this mutation release spores on death. On death from any cause — starvation, predator attack, or being hunted — the slime generates **3–5 grass clumps** at or near its death location. Any diet type can carry and trigger Spore Death. A carnivore with Spore Death will still generate grass when it dies — it cannot use that grass itself, but it benefits any herbivores or omnivores nearby. This creates situations where carnivore deaths passively enrich the ecosystem rather than leaving nothing behind.

### Grow Larger — HP & Speed Tradeoff

Each stack of Grow Larger adds +1 HP (base HP is 3) and −3% baseline speed.

| Stacks | HP | Baseline Speed Penalty |
|---|---|---|
| 0 | 3 | — |
| 1 | 4 | −3% |
| 2 | 5 | −6% |
| 3 | 6 | −9% |

Higher HP means more resilience against starvation (more missed meals before death) and greater survival chance against predator attacks. The speed penalty is minor but compounds with age.

**Predator interaction:** Each Grow Larger stack reduces the external predator's kill success rate by 5% (see Predator Events section).

---

## Special Mutations

| Mutation | Chance Per Offspring | Effect |
|---|---|---|
| Diet Change | 1.5% | Slime's diet type changes to herbivore, carnivore, or omnivore |
| Cannibal | 0.5% | Slime can eat its own diet type, including immature slimes |

Cannibal is heritable at the standard 5% attribute pass rate.

---

## Speed System

### Base Speed by Type
Herbivores have a **+50% base speed bonus** over carnivores and omnivores. This gives them first access to grass and makes them harder to hunt (reduces predator success rate to ~60% vs the standard ~80%).

### Faster Movement Mutation — Diminishing Returns

Each stack of the faster movement mutation adds less than the previous.

| Stacks | Speed Multiplier Added | Total Bonus |
|---|---|---|
| 0 (base) | — | 0% |
| 1 | +20% | +20% |
| 2 | +10% | +30% |
| 3 | +5% | +35% |
| 4 | +2.5% | +37.5% |
| 5+ | +1.25% per stack | Hard cap ~40% |

The mutation bonus caps at approximately **+40% over the slime's base speed**. Herbivores apply their +50% base first, then the mutation bonus on top (also capped at +40% extra).

### Age Speed Penalty (see Age section)

Old slimes move slower regardless of mutations. Age penalty overrides and reduces effective speed.

---

## Age

Slimes age continuously. Age affects two things: **maturity** and **speed**.

### Maturity Windows (Staggered)

Slimes do not all mature at the same time. Each slime is assigned a random maturity time within a range at birth.

| Type | Maturity Window |
|---|---|
| Herbivore | T+5 to T+10 (avg T+7.5) |
| Omnivore | T+7 to T+13 (avg T+10) |
| Carnivore | T+9 to T+15 (avg T+12) |

### Age Speed Penalty

As a slime ages past its maturity point, it gradually slows down. Age is tracked in minutes from birth. Speed loss is **capped at −35% total** regardless of age stage — a slime never loses more than 35% of its effective speed to age alone.

| Age Stage | Time Since Birth | Speed Modifier |
|---|---|---|
| Young | 0 – maturity | Full speed |
| Adult | Maturity – 40 min | Full speed |
| Ageing | 40 – 55 min | −10% per 5 min (−10% at 40, −20% at 45, −30% at 50, cap hit at 55) |
| Old | 55 – 80 min | −35% flat (cap) |
| Decrepit | 80+ min | −35% flat (cap, no further loss) |

**Age does not cause death.** Old and decrepit slimes remain alive indefinitely. However, age increases vulnerability to external predators (see Predator Events). A slow, old slime that cannot reach food in time will still starve, but the cap prevents guaranteed starvation from age alone.

**Interaction with faster movement mutation:** The age penalty applies after mutation bonuses. 

Example:
- Herbivore base: +50%
- Mutation bonus (3 stacks): +35%
- Age penalty at Old stage (cap): −35%
- Net speed modifier: +50% + 35% − 35% = **+50% over carnivore baseline** (still at full herbivore base)

---

## Health & Feeding

- Health decreases every **5 minutes** if a slime has not eaten.
- Slime HP: **3 base** — loses 1 HP per missed meal. Dies after 3 consecutive missed meals (15 min without food).
- Grow Larger increases base HP (+1 per stack). Battle-Hardened affliction adds +1 HP.
- Maximum possible HP: **7** (3 base + 3 Grow Larger stacks + 1 Battle-Hardened).
- One slime consumes one unit of food per feeding. Eating restores 1 HP (up to base maximum).
- Efficient Digestion extends the tick interval to 8 min, giving more time between HP losses.

### Eating Proximity & Timing

When a slime identifies a food target it enters **SeekingFood** state and walks directly to it.

- **Eat distance: 0.3 world units (configurable).** Once the slime is within this range it stops moving and enters **Eating** state.
- A **1.5-second timer (configurable)** counts down before the food is consumed and HP is restored.
- The food is only removed from the world when the timer completes — not when the slime arrives.

### Eating Interrupts

Eating can be cancelled before the timer completes by two events:

1. **Attack** — the slime is targeted by a carnivore, omnivore, cannibal, or predator event.
2. **Critical hunger** — the slime's HP drops to 1 mid-eat (hunger tick fires while eating).

On interrupt: the eating action is cancelled, **the grass clump is NOT consumed**, and the slime returns to normal movement. The food target is cleared and the slime will seek new food on the next tick.

### Affliction Window

When a slime reaches **HP = 1** (one missed meal from death), the affliction window opens before the next tick resolves:

- **Resilience** — 25% chance. Slime survives the next tick and gets one extra meal window to find food.
- **Listless** — 25% chance (only if Resilience did not fire). Slime gains permanent −8% speed.

If the slime finds food before the next tick it exits the window and survives. If not, it dies.

### Hunt Success Rates

| Attacker | Default Success | Against Herbivore |
|---|---|---|
| Carnivore / Omnivore | 80% | 60% (H speed advantage) |
| External Predator | 90% | 90% (predator ignores speed) |

### Carnivore Food Priority
Carnivores prefer insects when **≥ 10 insects** are available. They hunt slimes when insects drop **below 10**.

---

## Predator Events

An external predator (not a slime) enters the map at random intervals. It is not controllable and not a permanent resident — it attacks, kills, and leaves.

| Parameter | Value |
|---|---|
| Frequency | Every 10–12 minutes (random within range) |
| Targets | Any slime type — H, O, or C — chosen at random |
| Kills per event | 1–3 slimes |
| Base kill success | 90% |
| Against Old slimes (55–80 min) | 95% |
| Against Decrepit slimes (80+ min) | 98% |
| Grow Larger modifier | −5% kill success per stack |

The predator does not distinguish between diet types. Old and decrepit slimes are preferentially dangerous to encounter because their effective kill rate is higher — age makes them vulnerable, not dead.

**Grow Larger interaction:** A slime with 2 Grow Larger stacks reduces predator kill success from 90% → 80% (equivalent to a carnivore baseline hunt). At 3 stacks: 75%. This makes the size tradeoff meaningful — bulk provides real predator resilience at the cost of speed.

**Toxic interaction:** If the predator kills a Toxic slime and poison triggers (50% chance), the predator retreats immediately — ending the event early — and carries the poison tick into its next visit, losing 1 HP at the start of that event.

---

## Grass

| Parameter | Value |
|---|---|
| Starting amount | 150 clumps |
| Cap | 200 clumps |
| Growth rate | 0–2 clumps per minute (staggered, avg ~1.2/min) |
| Consumption | 1 clump per slime per feeding |

Grass grows in a staggered pattern — not all on the same tick. This means herbivores (with their speed advantage) consistently access new clumps first.

**Feeding priority when grass is contested:** Herbivores eat before omnivores due to speed advantage.

---

## Insects

| Parameter | Value |
|---|---|
| Starting amount | 15 |
| Cap | 40 |
| Spawn rate | ~4–5 per 5 min (~1/min) |
| Consumption | 1 insect per carnivore per hunt cycle |

Insects provide a stable food floor for carnivores that is not dependent on prey population. Without insects, carnivores face extinction when slime prey is depleted.

---

## Starting Values

All values below are the confirmed starting point from the final balanced simulation. Use these as the defaults when implementing in Unity.

### Slime Population

| Type | Starting Count |
|---|---|
| Herbivore | 33 |
| Carnivore | 10 |
| Omnivore | 33 |
| **Total** | **76** |

### Slime Stats

| Stat | Value |
|---|---|
| Base HP | 3 |
| HP tick interval | Every 5 min without food (8 min with Efficient Digestion) |
| Death threshold | 3 consecutive missed meals (15 min without food) |
| Affliction window | Opens at HP = 1 (one missed meal from death) |
| Carnivore hunt interval | Every 8 min |
| Carnivore insect threshold | Switch to hunting slimes when insects < 10 |
| Base hunt success (vs O/C prey) | 80% |
| Base hunt success (vs H prey) | 60% |
| Eat distance | 0.3 world units |
| Eat duration | 1.5 seconds |
| Breed radius | 3 world units |
| Mate duration | 2 seconds |

### Maturity Windows

| Type | Maturity Range | Average |
|---|---|---|
| Herbivore | T+5 to T+10 | T+7.5 |
| Omnivore | T+7 to T+13 | T+10 |
| Carnivore | T+9 to T+15 | T+12 |

Each slime is assigned a random maturity time within its range at birth. Maturity time is staggered, not simultaneous.

### Breed Intervals (post-maturity)

| Type | Interval | Offspring per Event |
|---|---|---|
| Herbivore | Every 10 min | 1–5 (avg 3) |
| Carnivore | Every 10 min | 1–5 (avg 3) |
| Omnivore | Every 15 min | 1–3 (avg 2) |

### Speed

| Type | Base Speed Multiplier |
|---|---|
| Herbivore | 1.5 (50% faster than baseline) |
| Carnivore | 1.0 (baseline) |
| Omnivore | 1.0 (baseline) |

### Grass

| Parameter | Value |
|---|---|
| Starting amount | 150 clumps |
| Cap | 200 clumps |
| Growth rate | 0–2 clumps per minute (staggered, avg ~1.2/min) |
| Consumption | 1 clump per slime per feeding |

### Insects

| Parameter | Value |
|---|---|
| Starting amount | 15 |
| Cap | 40 |
| Spawn rate | 4–5 per 5 min (~1/min) |
| Consumption | 1 per carnivore per hunt cycle |

### Predator Events

| Parameter | Value |
|---|---|
| First event | T=10 |
| Frequency | Every 10–12 min (random) |
| Kills per event | 1–3 slimes |
| Base kill success | 90% |
| Kill success vs Old (55–80 min) | 95% |
| Kill success vs Decrepit (80+ min) | 98% |

### Mutation Rates (per offspring, per breed event)

| Mutation | Chance |
|---|---|
| Faster Movement | 5% |
| Grow Larger | 5% |
| Increased Fertility | 5% |
| Decreased Fertility | 5% |
| Efficient Digestion | 5% |
| Toxic | 5% |
| Toxic Resistance | 5% |
| Spore Death | 15% (own field `sporeDeathMutationChance`) |
| Diet Change | 1.5% |
| Cannibal | 0.5% |
| Attribute inheritance (parent → offspring) | 5% per attribute |

---

## Simulation Results Summary

### Original (Unbalanced) Run
- 33H / 33C / 33O, no insects, all mature T=10 simultaneously
- **Outcome:** Carnivores ate all H/O by T=20. Carnivore starvation cascade T=20–45. Total extinction by T=45.
- Root cause: carnivore:prey ratio too high, no food fallback, simultaneous maturity created unsustainable resource spike.

### Adjusted Run (Pre-Age)
- 33H / 10C / 33O, insects added, H/O mature T=7 simultaneously, C mature T=12
- **Outcome:** Massive grass shortfall at T=10 (162 eaters, 26 clumps). ~90 slimes die T=20. Omnivores dominant. Herbivores marginally viable.
- Root cause: simultaneous maturity still caused population spike; H had no competitive advantage vs O.

### Balanced Run (Pre-Age, Pre-Predator)
- Staggered maturity, H speed boost, O slower breeding, 150 start grass, staggered grass growth, 0.5% cannibal
- **Outcome:** Stable cycling ecosystem. No extinctions. Key milestones:
  - T=10: ~86 total slimes, all fed
  - T=20: ~134 total, grass contested but H reliably fed
  - T=30: First cannibal mutation emerges (~250 offspring threshold)
  - T=45: Equilibrium — H: 40–55, C: 25–35, O: 35–45
  - T=60+: 2–3 cannibals active, faster-movement in ~30–40% of gene pool, diet mutants circulating

### Full Balanced Run (Current Rules — All Mechanics Active)
- All above + age speed cap (−35% max), Grow Larger HP/speed tradeoff, predator events every 5–6 min, no age-caused death
- **Outcome:** Stable ecosystem with active generational turnover and predator-driven old-age clearance. Key milestones:
  - T=5: First predator event. 2 O killed.
  - T=20: ~120 total (14 killed by predator so far). Leaner than pre-predator run, less resource pressure.
  - T=28: First Grow Larger slime survives a predator attack (85% kill rate vs 90%).
  - T=30: First cannibal emerges. Targets aging O in its own population.
  - T=45: Equilibrium — H: 33–45, C: 22–28, O: 28–38. ~10% lower than pre-predator run.
  - T=55: Age cap kicks in. Founding generation reaches −35% cap, stabilises. No mass starvation.
  - T=57+: Predator begins clearing Old slimes at 95% kill rate — becomes the old-age death mechanism.
  - T=65: Grow Larger lineage visible. Tank slime (3 GL stacks, HP 6, 75% predator kill rate) present.
  - T=68: One of two cannibals killed by predator. Cannibal lineage at risk.
  - T=80–90: Founding generation fully cleared by predator events. Gene pool diversified across 3+ generations.
  - T=90: ~115 total — H: 45–55, C: 20–28, O: 30–40. ~3 active cannibals. Faster-movement in ~50% of H gene pool.

---

## Afflictions

Afflictions are permanent conditions acquired through experience. They are distinct from mutations in every way:

| | Mutations | Afflictions |
|---|---|---|
| Source | Random chance at birth | Triggered by specific in-game events |
| Heritable | Yes (5% pass rate) | No — never passed to offspring |
| Timing | Assigned at birth | Acquired during life |
| Stackable | Some yes | No — each affliction is gained once |

A slime can carry multiple afflictions simultaneously. They do not interact with the genetic system at all — a slime with Resilience will not produce resilient offspring.

Afflictions are split into two categories: **Virtues** (survival responses to hardship) and **Negative** (trauma responses that impair behaviour).

---

### Virtues

#### Resilience
**Trigger:** Slime reaches the starvation death point — the hunger tick that would kill it (3rd consecutive missed meal).
**Trigger chance:** 25%
**Effect:** The slime survives that tick and gains one additional hunger window (one extra tick duration — 5 min standard, 8 min if the slime has Efficient Digestion). If it finds food within that window it recovers to 1 HP and continues living. If it does not find food, it dies at the end of the extra window.
**Notes:** Can only be gained once. A slime that already has Resilience and reaches the death point again receives no second chance — it dies normally. Represents the slime's body finding an unexpected reserve under extreme pressure.

#### Battle-Hardened
**Trigger:** Slime survives a predator attack (predator targets it but the kill roll fails).
**Trigger chance:** 30%
**Effect:** Permanently gains +1 HP. Stacks with Grow Larger HP bonuses. Represents the slime's body toughening from the experience.

#### Fleet-Footed
**Trigger:** Slime is hunted by a carnivore or omnivore and successfully escapes (hunt roll fails against it).
**Trigger chance:** 20%
**Effect:** Permanently gains +5% movement speed (applied after mutation bonuses, before age penalty). Represents survival instinct reinforcing faster movement.

#### Brave
**Trigger:** Slime is attacked and survives — by a predator (kill roll fails), a carnivore or omnivore hunt (hunt roll fails), or a cannibal.
**Trigger chance:** 20%
**Effect:** In any future attack the Brave slime has a **50% chance to fight back**, dealing **1 HP damage to the attacker** once per encounter. If the counter-hit fires, it resolves before the attack outcome.

**Attacker interactions:**
- **Carnivore / Omnivore hunt:** 50% chance the attacker takes 1 HP before the outcome resolves. A hunting slime already at 1 HP that targets a Brave slime risks dying from the counter-hit — even if its hunt would have succeeded.
- **Predator event:** 50% chance the predator takes 1 HP per Brave slime it attacks. Predators have 3 HP per event visit. If the predator accumulates enough counter-hits from Brave slimes, it retreats early — ending the event before completing its remaining targets.
- **Cannibal:** Same as carnivore/omnivore. A cannibal hunting repeatedly through a Brave-heavy population faces a 50% HP cost per encounter.

**Notes:** Brave does not prevent the attack from landing — it only gives a chance to impose a cost. A Brave slime can still be killed in the same encounter it fights back in. The 50% chance means Brave is a meaningful risk rather than a guaranteed tax — attackers cannot rely on absorbing it, but they also cannot count on avoiding it.

**Brave + Toxic combination:** If a slime carries both Brave and Toxic, both effects roll independently. Best case for the attacker: both miss — exits at full HP. Middle case: Brave hits, Toxic misses — exits at 2 HP. Worst case: Brave hits and Toxic kills — attacker dies despite winning the hunt.

---

### Negative Afflictions

#### Fearful
**Trigger:** A slime is killed within proximity radius of this slime, by either an external predator or a cannibal slime.
**Trigger chance:** 15% per witnessed kill
**Proximity:** Fearful only triggers if the kill occurs within a defined radius of the slime (tuned in Unity to cover roughly 3–5 slimes in a typical cluster). Kills outside that radius have no effect. Multiple kills in one predator event can trigger multiple separate 15% rolls on the same slime — a slime that witnesses 3 nearby kills in one event rolls 3 times and can develop Fearful from any one of them.
**Effect:** Slime actively moves away from clusters of other slimes. This reduces its exposure to future predator and cannibal events (which tend to target dense groups) but also reduces breeding opportunities — it is less likely to be near a partner when its breed interval fires, potentially missing breed cycles.
**Cannibal note:** Cannibal kills trigger Fearful rolls on nearby slimes the same way predator kills do. This makes active cannibals socially destabilising beyond the direct kill — they scatter nearby slimes, break up breeding clusters, and can cause a ripple of Fearful afflictions through a local population over time.

#### Gluttonous
**Trigger:** Slime survives a starvation event (reaches 1 HP from hunger and then finds food).
**Trigger chance:** 20%
**Effect:** When food is available, the slime consumes 2 units per feeding instead of 1. In resource-scarce environments this is strictly harmful — it depletes food faster for others. In resource-rich environments the impact is minor.

#### Listless
**Trigger:** Slime misses two consecutive meals (reaches 1 HP) without gaining Resilience.
**Trigger chance:** 25%
**Effect:** Permanently reduces movement speed by 8%. The slime carries lasting physical damage from the starvation period. Compounds with age penalty.

#### Bloodthirsty
**Trigger:** Slime successfully kills another slime — from a normal hunt or a cannibal kill.
**Trigger chance:** 15%
**Applies to:** Carnivores, omnivores, and cannibal-mutant slimes of any type.
**Effect:** After every kill, the slime rolls a **40% chance to immediately attempt one bonus hunt** outside its normal hunting window, regardless of hunger state. The bonus hunt follows normal success rates. If the slime's HP is already full, any food gained from the bonus kill provides no HP benefit — the kill is wasted. A Bloodthirsty slime over-hunts relative to its actual needs, generating excess prey deaths beyond what sustains it.
**Notes:** The bonus hunt cannot chain — a kill from a Bloodthirsty bonus attempt does not roll another bonus attempt. One extra hunt per kill at most. Mutually exclusive with Compassionate — a slime that already has either affliction cannot develop the other.

#### Compassionate
**Trigger:** Slime successfully kills another slime — same triggering event as Bloodthirsty, opposite response.
**Trigger chance:** 20%
**Applies to:** Carnivores, omnivores, and cannibal-mutant slimes of any type.
**Effect:** At the start of each hunting window, the slime rolls a **35% chance to skip the hunt entirely**. A skipped hunt means no food is consumed that cycle — the slime accepts the risk of hunger rather than killing. Override condition: if the slime is at **HP = 1**, survival instinct overrides and it hunts regardless of the affliction. A Compassionate slime will never let itself starve to death through restraint, but it will regularly deny itself food when not in immediate danger, pushing itself toward lower HP more often than a normal hunter.
**Notes:** Applies to all hunt types — insect hunts, slime hunts, and cannibal hunts. A Compassionate slime skips the entire window, not just slime targets — it does not selectively spare slimes and eat insects instead. Mutually exclusive with Bloodthirsty.

---

### Affliction Trigger Summary

| Affliction | Type | Trigger Event | Chance |
|---|---|---|---|
| Resilience | Virtue | 3rd consecutive missed meal (death tick) | 25% |
| Battle-Hardened | Virtue | Survives a predator attack | 30% |
| Brave | Virtue | Survives any attack (predator, hunt, cannibal) | 20% |
| Fleet-Footed | Virtue | Escapes a carnivore/omnivore hunt | 20% |
| Fearful | Negative | Witnesses nearby predator or cannibal kill (within proximity radius) | 15% per kill |
| Gluttonous | Negative | Survives starvation then finds food | 20% |
| Listless | Negative | Reaches 1 HP without gaining Resilience | 25% |
| Bloodthirsty | Negative | Successfully kills a slime | 15% |
| Compassionate | Negative | Successfully kills a slime | 20% |

---

### Design Notes

- Afflictions are intended to make individual slimes feel like they have a history. Two slimes of the same type and same mutations can behave differently based on what they have experienced.
- Virtues skew toward surviving dangerous events. Negative afflictions skew toward the aftermath of repeated failure. Together they create a mild natural selection pressure — experienced survivors become slightly tougher, while repeatedly stressed slimes degrade slightly.
- Fearful has an interesting interaction with Spore Death — a Fearful slime that isolates itself away from groups is less likely to die near other slimes, meaning its Spore Death (if it has it) generates grass in unusual, isolated locations rather than hotspots.
- Gluttonous is the only affliction that directly affects other slimes through resource consumption. In a grass-scarce environment a Gluttonous herbivore is actively harmful to nearby slimes.
- Bloodthirsty and Compassionate are thematic opposites triggered by the same event — the first kill. Two hunters with identical genetics can become permanently different creatures based on which response fires. They are mutually exclusive to keep that contrast clean.

---

## Open Design Questions

- Should the cannibal trait have a visible indicator to the player?
- Carnivore insect dependency creates a hidden cliff around population 20–25 — worth designing that inflection point intentionally.
- Faster movement stacking in H lineages may still become too dominant over very long sessions — monitor with −35% age cap now in place.
- Should predator events scale in frequency or kill count as population grows, to prevent runaway growth?
- Should players be able to see or react to predator events (e.g. warning, timer), or are they fully silent?

---

# Implementation Status

> Working notes for the Unity build. This section tracks what exists in code vs. what
> is still design-only. Everything above this line is the design target; this section
> is the current reality. Keep it updated as phases land.

## Project layout

- Unity project lives in `Slime Farmer/` (Unity **6000.3.5f1**). Open `Assets/Scenes/SampleScene.unity`.
- Hand-written gameplay code: `Slime Farmer/Assets/Scripts/` — subfolders `Core`, `Slime`, `World`, `Data`, `UI`, `Debug`. Everything else under `Assets/` / project root is Unity-generated (packages, csproj, Library).
- **All balance numbers** live in one ScriptableObject: `Assets/ScriptableObjects/Config/SimulationConfig.asset` (class `SimulationConfig.cs`). It mirrors the tables above. Edit values there, not in code.

## Verification

- Compile and play-test **in the Unity editor**. Do not run offline `dotnet build` against the generated csprojs — that is not the intended workflow.

## Debug tools

- **Death tally** — every death routes through `SlimeEntity.Die(DeathCause)` and records a per-cause tally (kept on `SlimeManager`: `RecordDeath`, `DeathTallyString`, `TotalDeaths`). The per-death `[Death] ...` console line (cause + tally + population) is gated behind `SlimeManager.logDeaths` (**off by default**); the tally is still recorded when off, so the trend's death counts stay accurate. Filter the Console by `[Death]` when enabled.
- **Population trend** — `SlimeManager` subscribes to `OnTick` and logs `[Trend] ...` every `populationLogIntervalMinutes` (default 5): current pop + per-type breakdown, births/deaths in the last interval (with net ▲/▼/▬), and cumulative totals. Births counted via `RecordBirth` (breeding offspring only, called from `SlimeEntity.SpawnOffspring`). Toggle with `logPopulationTrend`. Tallies zero on reload via `ResetStats`.
- **Random seed** — `SimulationManager` exposes `useFixedSeed` + `randomSeed`. Seed is applied in `Awake` via `ApplySeed()` (before grass spawns) and logged as `[Seed] ...`. With `useFixedSeed` on, layouts/rolls are reproducible; off, a fresh seed is generated and logged so a run can be replayed.
- **Reload (clean repeat)** — `DebugWorldLoader.LoadPresetWorld` (bind to a UI button) re-seeds, resets resources (`ResourceManager.ResetResources`), then respawns the preset slimes — in fresh-start order, so a fixed seed reproduces the exact world each press.

## Architecture

- **Tick model:** `SimulationManager` converts real seconds → "sim-minutes" (`secondsPerSimMinute`, default 1) and raises events: `OnTick` (every sim-minute), `OnHungerTick` (every 5 — currently **unused**, per-slime hunger is self-paced), `OnPredatorEvent` (scheduled). `debugTickMode` allows manual single-stepping.
- **Singletons** (`Instance` pattern): `SimulationManager`, `ResourceManager`, `SlimeManager`, `SlimeSpawner`, `MapBounds`, `SlimeInspector`. `PredatorManager` is a scene component (not a singleton) that subscribes to `OnPredatorEvent`.
- **`SlimeEntity`** is the per-slime brain: a state machine (`Wandering / SeekingFood / SeekingMate / Eating / Mating`). Discrete logic (aging, hunger, breed timers, target selection) runs on `OnTick`; continuous movement + action timers run in `Update`.

## What's implemented

- **Time, resources, movement** — grass/insect spawning, caps, staggered growth, nearest-lookup; wander/seek movement; speed math (faster-movement diminishing returns, Grow Larger penalty, age curve + −35% cap, Fleet-Footed/Listless modifiers).
- **Hunger & feeding** — eat distance/duration, eat-on-timer, interrupts on critical hunger; affliction window. **Slimes only seek food when `CurrentHP < MaxHP`** (full-HP slimes don't eat, to avoid wasting grass); Gluttonous is the exception — it eats regardless and can push HP *above* MaxHP. Result: a healthy slime hovers at MaxHP/MaxHP-1, eating ~once per 2 hunger cycles instead of every cycle (roughly halves grass consumption).
- **Breeding** — maturity windows, mate-seeking within breed radius, mating timer, 1–5 / 1–3 offspring, full mutation rolls + parent inheritance, diet-change at birth. The breed timer only progresses/fires while `State == Wandering` — this is required, otherwise the per-second tick re-fires `FindNearestMate` mid-`Mating` (mateDuration 2s > tick 1s) and `CompleteMating` never spawns offspring. `FindNearestMate` skips dead slimes, and `SeekingMate`/`CompleteMating` re-check `IsDead`, so a partner that dies (becomes a corpse) mid-courtship is abandoned rather than bred with. It does not check whether a *living* partner is busy, so a busy partner can still be chosen (permissive, favours growth).
- **Carnivore + omnivore slime hunting** (`SlimeEntity`: `FindNearestPrey`, `ResolveHunt`; `CompleteEating` handles `SlimeEntity` prey; `Killed()` public death entry). Carnivores hunt when insects `< carnivoreInsectThreshold`; omnivores hunt only when no grass exists. Success **60% vs herbivore, 80% vs O/C**. Kills increment `LifetimeKills` and route through `Die()` (so Spore Death fires).
- **Predator events** — `Core/PredatorManager.cs`: targets 1–3 random slimes, interrupts them, kill rate 90% / 95% Old / 98% Decrepit, −5% per Grow Larger stack, routes through `Killed()`. Predator has `predatorHPPerVisit` (3) HP; Brave counter-hits chip it and force an early retreat.
- **Corpses & decomposition** — non-`Hunted` deaths (Starvation/Predator/BraveCounter) leave a **corpse** instead of vanishing: `Die` → `BecomeCorpse` sets `State = Dead`, swaps to the per-prefab `corpseSprite` (`SlimeEntity` serialized field), stops movement (Update early-returns on `IsDead`), and moves the slime from `SlimeManager._slimes` to `_corpses` (so it's excluded from counts/breeding/hunting/predator/witnessing but findable as food). It counts down `corpseDecomposeMinutes` (sim-minutes, in `HandleTick`) then `Decompose()` fires **Spore Death** grass (if carried) and destroys it. Carnivores **scavenge** corpses (`GetNearestCorpse` → `EatCorpse` → `ConsumeAsCorpse`) when insects are below threshold, *before* live-hunting; a scavenged corpse is consumed → **no spores**. `Hunted` deaths are consumed by the killer → no corpse, no spores. **Spore Death grass now only fires on natural decomposition.** Requires assigning `corpseSprite` (and a SpriteRenderer) on each slime prefab.
- **Combat-triggered afflictions** — 8 of 9 wired. Central `SlimeEntity.AddAffliction` (no stacking, enforces Bloodthirsty/Compassionate mutual exclusivity, applies Battle-Hardened +1 HP). Triggers: `OnSurvivedHunt` (Fleet-Footed 20%, Brave 20%), `OnSurvivedPredatorAttack` (Battle-Hardened 30%, Brave 20%), `WitnessKill` (Fearful 15%/kill, fired by `PredatorManager.TriggerFearfulNearby` within `fearfulProximityRadius`), `RollKillAfflictions` (Bloodthirsty 15% / Compassionate 20% on a hunt kill). Effects: Brave counter-hit (`ResolveHunt` + predator), Battle-Hardened HP, Fleet-Footed/Listless speed, Bloodthirsty bonus hunt (nearby, no chain), Compassionate per-feeding-window skip (latched in `IsSkippingFeedingWindow`, HP-1 override), Fearful cluster-avoidance in `PickNewWanderTarget`/`ComputeClusterAvoidance`.

## Not yet implemented (hooks/TODOs in code)

- **Gluttonous (the 9th affliction)** — its *effect* is wired (bypasses the full-HP eat gate, can exceed MaxHP, consumes a bonus food unit in `OnAte`) but it is never *granted*; trigger (survive a starvation event then find food) is unbuilt. Note: the bonus consume still always grabs *grass* even for a carnivore — fix when wiring the trigger.
- **Toxic / Toxic Resistance / Cannibal** — data only, no runtime effect. `FindNearestPrey` and `FindNearestMate` exclude own type; Cannibal should later allow own-type targeting (and cannibal kills should call `WitnessKill` on nearby slimes, like the predator does).
- **Predator depth** — Toxic kill-back / early-retreat + carried poison is a TODO in `PredatorManager.AttackSlime`.
- **`carnivoreHuntIntervalMinutes` (8) is unused** — hunting is paced by the existing hunger/`_ateLast` model instead (one coherent feeding loop). Compassionate's "hunt window" is mapped to this hunger cycle. Revisit if the literal 8-min cadence is wanted.

## Scene-wiring conventions (for editing `SampleScene.unity` directly)

- All managers are separate GameObjects parented under the **"System"** container (GameObject `514197659` / Transform `514197660`). One GameObject per manager — do **not** stack manager components on one object.
- To add a manager via YAML: create GameObject + Transform blocks with fresh fileIDs, set `m_Father: {fileID: 514197660}`, and add the Transform's fileID to the System container's `m_Children` list.
- Script `.cs.meta` files in this project are minimal (just `fileFormatVersion` + `guid`); Unity regenerates the rest on import.
- Existing component reference: `PredatorManager` GameObject `1602055780` (script guid `a1b2c3d4e5f607182930a4b5c6d7e8f9`), config asset guid `0419f11aa2b134b1188324da88dac921`.
- Prefer making scene/wiring changes **in the editor** when possible; direct YAML edits are a fallback.

## Open bug (unresolved)

- Reported: "all slimes die out after two ticks." No script-level cause found — starvation requires 3 missed hunger ticks (15 sim-minutes) and grass is abundant, so the code path can't wipe the population that fast. Most likely **scene/prefab wiring** (e.g. the grass prefab missing its `GrassClump` component or collider, so `CompleteEating` never consumes food and every slime silently starves), or a misconfigured tick speed. Needs **editor inspection** of the slime/grass prefabs — not fixable from scripts alone.
