# 29 Physical Shield Profiles

**Scope:** world or discipline reference, quantitative mechanics only where current rules establish them. Extracted source passages; any quantitative game-mechanics passages withheld in high-risk manuscripts are not silently reconstructed. Use current rules first.

Source: source/29_Physical_Shield_Profiles.md; snapshot b497d1653aa582db6c09fbe1577c7eda46175fac.

**Current terminology:** Springsteel replaces Thornspring; shield mechanics unchanged.

**Scope:** The author approves the following replacement-prototype shield durability philosophy; old operative shield wound/Rating tables, Quality/material special traits and legal Guard interception remain in force until an integrated numeric conversion is approved. Define `H_generalist(L)` as maximum ORDINARY HP of the agreed typical level-`L` generalist fighter (NOT Shimmer Reserve), and `A_light(L)`, `A_medium_generalist(L)`, `A_heavy(L)` as the appropriate armor protection reference at that level under the future replacement armor conversion.

**Interpretation caveat:** The user's words “For light armor, hp is half that fighter and its armor is light” appear in a sequence describing light/medium/heavy shields, therefore are recorded as **light shield**; this is interpretation, not independent author approval of the wording. The author gave BOTH light and medium **half a generalist's HP** and heavy **twice that half-HP amount**. **Do not silently invent a quarter-HP light shield or double-HP heavy shield.** The medium shield's “just as much armor as a generalist fighter” does not independently establish the generalist's precise armor loadout/material/Quality; treat medium armor as a useful reference until final reference builds are authorized.

**Resolution:** Damage against a shield should use the common prototype armor-reduction and finite HP framework, respecting legal shield interception, coverage, material effects, broken/repair states, passive block versus Trapped, and physical/magical attack eligibility. Whether a shield's armor absorbs damage once before shield HP is reduced, and precise overflow into the bearer when it breaks, are important integrated conversion details; do not invent values. Fractional HP rounding, reference generalist attributes and progression are still OPEN. No replacement numbers are assigned to actual named Quality/material shields or inventory.

---

---

---

Preserve the approved real geometry and coordinated opponent restrictions without using the former automatic-Guard-specific one-of-two interception exception as the pilot's attack-routing method. Ordinary shield Rating, actual materials and physical durability, ceramic breakage, Junk handling, one-time breaking overflow, bash and legal Double Strike remain unchanged. **Magical** Glassweave/Nullporcelain interception is a separate established eligible effect, not processed by physical Candidate A routing. **Shield Deflect is retired by the latest author approval**. Do not give shieldbearers an offhand Defense PP counteraction merely for holding a shield; ordinary offhand Defense itself remains intact. This is no longer a pending balancing decision. Do not run AI playtesting or set a playtest timetable.

---

---

The author approved the numerical package and ceramic Balanced B, and corrected Reprise Bronze's Rating and standard price. The material rules below identify remaining implementation questions. Special-material construction remains subject to lawful forging and component requirements.

### Approved material directions and operational constraints

**Approved balance target:** Skyvein throws should be comparable in effectiveness to a bow with similar stat requirements, accounting for the ability to hit distinct targets and for losing all shield benefits on the throwing turn. Exact throwing Power, range bands, and return-path details remain proposals until selected.

### Skyvein bow comparison and approved multi-target split

Earlier landed-contact trials below use the provisional coefficients and ranges identified in each trial. The approved throw profile is at the top of this document.

### Approved numerical package

The Hearthiron budgets are measured relative to ordinary final bash Power. Ember Rim, Searing Clash, and Furnace Ram use the normal bash action. Elemental wound Power conversion and heat expenditure remain unresolved.

| Candidate | Glassweave physical Rating / STR factors | Nullporcelain physical Rating / STR factors | QV Heavy Glassweave Rating / STR | QV Heavy Nullporcelain Rating / STR |
|---|---|---|---|---|
| Conservative A | ×1.15 / ×0.85 | ×1.05 / ×0.70 | 207 / 43 | 189 / 35 |
| **Balanced B (approved)** | **×1.25 / ×0.95** | **×1.15 / ×0.75** | **225 / 48** | **207 / 38** |
| Aggressive C | ×1.35 / ×1.00 | ×1.25 / ×0.80 | 243 / 50 | 225 / 40 |

**Cases remaining intact after FIVE equal contacts:** Each cell counts intact ceramic shields out of 15 size×Quality profiles. A profile whose contact `P` is below its own `D_ceramic` survives all five without wear; once P reaches D, it shatters on the **first** such contact.

| Incoming P / same-tier Boughsteel D | Conservative Glass / Null intact | Balanced Glass / Null intact | Aggressive Glass / Null intact | Boughsteel equivalent contacts to BREAK |
|---|---|---|---|---|
| 1.0× | 15/15 / 15/15 | 15/15 / 15/15 | 15/15 / 15/15 | 3 |
| 1.3× | 14/15 / 0/15 | 15/15 / 14/15 | 15/15 / 15/15 | 3 |
| 1.5× | 0/15 / 0/15 | 15/15 / 0/15 | 15/15 / 15/15 | 3 |
| 1.7× | 0/15 / 0/15 | 0/15 / 0/15 | 15/15 / 0/15 | 3 |
| 2.0× | 0/15 / 0/15 | 0/15 / 0/15 | 0/15 / 0/15 | 2 |
| 3.0× | 0/15 / 0/15 | 0/15 / 0/15 | 0/15 / 0/15 | 1 |

**Remaining implementation decisions:** Open rules include spell magnitude-to-Power conversion, exact absorption and overflow, and partial non-damage effects, whether magic can wound ceramic shields, Skyvein absolute range distances and return-path details, Bellcopper acoustic scope and qualifying quiet-turn criteria, Hearthiron elemental conversion and heat economy, Springsteel winding, recharge and Pressure refresh, Celestite weapon Leydrain radius and cutoff, and special-material construction, sourcing, and shield fabrication hours.

---

### Automatic shielding and the explicit synchronized-flank exception (APPROVED)

**Default qualified Guard:** While genuinely **wielding a usable shield in Guard**, and **not under Extreme Pressure (net three or more meaningful PP)**, the shield **AUTOMATICALLY INTERCEPTS any otherwise successful incoming blockable physical attack** that would hit its bearer. This applies to ordinary melee or physically interceptable ranged projectiles. There is **no declaration, reaction roll, separate shield-success check, per-projectile reflex/timing test or arc-selection bookkeeping** for the default one-attacker case. Shield coverage is treated as always protecting the wielder against this ordinary eligible attack; no further fixed facing cone, behind-the-back exception or exact projectile transit calculation applies just to obtain the intercept. **Ordinary attacker hit/evasion rules still determine whether the attack would connect**; automatically blocking does NOT turn a missed attack into a hit or make the shield permanently indestructible. If it would hit, direct the **one contact** to Shield Defense/its applicable condition track; continue torso overflow only on a breaking contact. Real shields cannot block attacks that are physically non-interceptable (e.g. pure mental/nonphysical effects), and a shield not held/usable/being used in Guard does not give a free automatic block.

**Adjacent-initiative coordinated flank (APPROVED):** Two actually positioned attackers **flanking the shieldbearer**, whose initiative entries are **adjacent in the current initiative order**, may **choose to make their otherwise legal attacks simultaneously**. Both consume their normal eligible attack actions; initiative adjacency is the simple timing criterion for this no-extra-delay case. The shieldbearer **chooses ONE of the two simultaneous threats to intercept automatically** while eligible for Guard. Resolve the other attack **against its intended body target using its own ordinary hit, evasion, END, relevant armor and other legal defense**; the shield does NOT block both. The unblocked attack is **not an automatic hit, bonus penetration, guaranteed rear hit or free extra PP**, and two attacks are not merged into one larger shield-Power packet. If one attempt independently misses, it remains a miss. The existing approved option for a faster attacker to delay to synchronize with an ally remains available under its own conditions; this explicit adjacent-initiative case does not erase those existing legal delays. Additional unusual mass synchronized-attack conflicts and specific nonphysical attack types remain for future action/Proficiency work, rather than inventing a new reaction budget now.

### Ceramic load-bearing shields (APPROVED BREAKAGE RULE AND CALIBRATION)

### Junk shields (APPROVED)

### Interim mundane smith repair and ammunition exception (APPROVED; detailed economy deferred)

**Repair time:** A smith genuinely **qualified and equipped to CRAFT the actual damaged item** may fully repair it in **ONE-HALF the time that same finished item would take to craft**, using the existing lawful crafting workload/time reductions, qualifications, tools, material/construction and exceptional divine restrictions. This is an item-repair baseline, **not** a new permit to craft restricted items, free repair, a low-rank workaround, or guaranteed special-material replacement. Repair returns an otherwise repairable physical item to its normal functional condition, including restoring an ordinary shield's condition track, a Junk shield's two-usable-state track, or an eligible shattered ceramic shield. Smithcraft labor charges, supply of replacement components, repair Gem/mundane price, salvage, availability and extraordinary repair material sourcing remain in the **MUNDANE CRAFTING AND ECONOMY BACKLOG**. An item which no longer exists to be repaired and repair-vs-replacement edge cases need a future specific ruling.

**Ammunition may NOT be repaired**, even if ordinary arrows/bolts/cartridges or comparable expendable ammunition can otherwise be crafted in batches; an **actual reusable throwing weapon** is the explicit exception and may be repaired by an appropriately qualified smith on the ordinary half-full-craft-workload rule. Recovery of undamaged ammunition for reuse is not itself a repair and is not forbidden by this rule. No new regeneration, quiver capacity, special ballistic or magical ammo effect is inferred.

### Deferred attack targeting and end-to-end balance sequencing

**Future Proficiency design, NOT an action currently granted:** Called shots against **an opponent's hands, shield straps, structural fasteners and specifically weak equipment joints** are a future **Proficiency-system design task**. No free shield disarm, item sundering hit category, new target action, additional Power, invented SP cost or universal weakpoint bonus is introduced. Preserve the separately approved ordinary exposed-body and armor-gap precision rules, which are not identical to a Proficiency that deliberately attacks a held shield's structural weakpoints.

**Final complete combat win-rate/hit-probability and character balance simulations are intentionally DEFERRED until AFTER the ENCHANTMENT SYSTEM is developed.** Existing conditional physical-contact and injury-stage studies remain evidence, not realistic encounter victory probabilities. Enchantment design may provide a future explicitly approved balance adjustment, but do not preapprove, invent or silently backfill enchantment numerical effects today.

---

# Mystaria — Physical Shield Profiles and Material Handling

## Approved conventional shield class and Quality Rating

| Quality | Light Boughsteel Rating | Medium Boughsteel Rating | Heavy Boughsteel Rating |
|---|---:|---:|---:|
| I | **18** | **24** | **31** |
| II | **32** | **43** | **55** |
| III | **53** | **71** | **90** |
| IV | **78** | **104** | **135** |
| V | **105** | **140** | **180** |

## Approved core material coefficients for actual legal shields

| Actual material | Shield Rating multiplier | Shield support STR multiplier | Quality V Heavy example |
|---|---:|---:|---:|
| **Boughsteel** | **×1.00** | **×1.00** | Rating180 / Heavy-synergy STR50 |
| **Trufula** | **×0.90** | **×0.60** | Rating162 / STR30 |
| **Adamantite** | **×1.15** | **×2.50** | Rating207 / STR124 |

**Derivation:** Multiply the reference Boughsteel Rating for that *class and Quality* by the applicable material Rating factor, then **round to nearest whole point with halves UP before squaring**. Apply no factor a second time to D. Reuse existing actual material hazards, material manufacture restrictions and access requirements; particularly Trufula's established flammability and Adamantite's material constraints. These multipliers are defensive shield factors, NOT a newly authorized global weapon F or body-armor AR change.

**Base Boughsteel shield impact contact thresholds (Power):**

| Quality | Light `D / 2D / 3D` | Medium `D / 2D / 3D` | Heavy `D / 2D / 3D` |
|---|---|---|---|
| I | 324 / 648 / 972 | 576 / 1,152 / 1,728 | 961 / 1,922 / 2,883 |
| II | 1,024 / 2,048 / 3,072 | 1,849 / 3,698 / 5,547 | 3,025 / 6,050 / 9,075 |
| III | 2,809 / 5,618 / 8,427 | 5,041 / 10,082 / 15,123 | 8,100 / 16,200 / 24,300 |
| IV | 6,084 / 12,168 / 18,252 | 10,816 / 21,632 / 32,448 | 18,225 / 36,450 / 54,675 |
| V | 11,025 / 22,050 / 33,075 | 19,600 / 39,200 / 58,800 | 32,400 / 64,800 / 97,200 |

## Approved ordinary physical shield contact, durability and overflow

The existing durability track is **Intact (0 losses) → Dented (1) → Cracked (2) → Broken (3)**. Dented and Cracked remain **FULLY functional**. Physical actual-contact `P` compared against `D = Rating²` causes:
- `P < D`: **0 losses**.
- `D ≤ P < 2D`: **1 loss**.
- `2D ≤ P < 3D`: **2 losses**.
- `P ≥ 3D`: **3 losses**.

## Conditional special-material physical shield references (APPROVED ONLY FOR INDEPENDENTLY LEGAL DESIGNS)

The author's adoption of the Work report supports the following **conditional Rating/support-STR reference factors** for a shield made with a legitimate approved load-bearing face and qualifying actual supporting construction. This approval **does NOT authorize constructing an otherwise excluded composite, applying a dedicated worn-suit ability to a shield, or making an ordinary Quality I–IV Celestite item**. Until a particular design's manufacture and item legality are independently approved, these coefficients are **reference/calibration inputs, not a purchasable new product**.

These are **one integrated design's total shield coefficients**, not component multipliers that may be stacked. The declared actual **load-bearing face** determines physical shield-contact and ceramic breakage; a smaller decorative/anti-magic inset does **not** turn a Boughsteel face into a ceramic shatter shield. A genuine separately approved shield may inherit actual specific material dangers; it does **not** automatically acquire armor-only powers, magical protection, anti-magic contact effects, burst mobility or composite suit abilities that require a differently constructed item. Celestite remains extremely restricted and no ordinary catalogue availability is implied.

## Evidence, unresolved questions, and scope limits
