# Hero advancement, talents and mundane skills

## Four independent earned budgets
At Hero level L, earned base attribute allocations = 2L; every fifth level adds +1 to each of the five base attributes independently. S is the number of deliberately allocated base points invested in SKL: racial base SKL, milestone gains, equipment, implants and multiplicative modifiers do not count toward S. Preserve fractional effective attributes until final rounding.

Mundane Skill Points (SP) = 15 additional creation SP + 2L. No SKL multiplier. Talents = 2L + 2 × (racial starting base SKL + S), separate from mundane SP and Training Points. The racial starting **base SKL** counts for talents, but multipliers, milestone gains, enchanted/implant bonuses do not. There is no extra starting-talent bonus: the author explicitly withdrew that idea. At L1, before SKL allocation, there are 2 attribute allocations, 17 mundane SP, 2 + 2 × racial starting base SKL talents, and 2 TP. A Kobold (base SKL 7) has 16 talents before any allocation.

Training Points (TP) = floor(2L + S × t(L)). The t(L) anchors are L1–10:0.5, L25:1, L50:2, L75:2.5, L100:2.5. Interpolate linearly between anchors. Owned ranks use current-level benefits. Record unspent balances separately. For a Kobold at L1 and S=2, the totals are 17 mundane SP, 20 talents, 3 TP; at L5 and S=3, 25 mundane SP, 30 talents, 11 TP.

## Mundane checks
Roll d20 + skill bonus against the task DC. Skill bonus = floor(effective governing attribute /10) + 2 × paid ranks + free boosts + applicable race/equipment/other modifiers. A paid rank costs one SP and adds +2. Every even level grants one free +1 skill boost, not another paid rank. Shared per-skill cap on paid ranks and boosts: 3 at creation, then 10+floor(L/10). Track rank contributions individually and apply prerequisites and actual attainable actions. GM adjudicates take-10/take-20 eligibility, impossibility, contested checks and repeated attempts; do not grant automatic skill-check criticals or success beyond the approved procedure.

| Governing attribute | Skill catalogue |
|---|---|
| STR | Athletics (including climb/swim), Intimidate |
| DEX | Acrobatics, Escape Artist, Fly, Ride, Sleight of Hand, Stealth, Disable Device |
| END | Survival |
| INT | Appraise, Heal, Investigation, Linguistics, Perception, Spellcraft |
| SKL | Bluff, Diplomacy, Disguise, Handle Animal, Sense Motive, Use Magic Device |
| INT | Knowledge (Arcana, Dungeoneering, Engineering, Geography, History, Local, Nature, Nobility, Planes, Religion; separate disciplines) |
| SKL | Craft, Profession, Perform (separate named specialties) |

Talents pay for learned magical Craft abilities and enhancements according to their named price. Earlier source manuscripts sometimes use SP for these purchases; interpret those as talent costs unless the current discipline says otherwise. Often magical Craft ranks cost 5; Jestercraft includes modifier prices of 3 and application prices of 4. A learned option still needs legal medium, prerequisites, range and resources.

## TP purchases
Accuracy and Agility rank costs: 2 each at ranks 1–4; 8/14/22/32/44/58/74 each for successive two-rank bands 5–18. Mana Capacity grants +5 maximum MP per rank, up to 20 ranks, with rank prices 2/3/4/5 respectively in four five-rank bands. Add the bonus after racial natural MP; this reservoir also supports Soul Strain and does not change racial recovery.
HP purchased benefit per rank: 8.5 at L1, linearly increasing to 25.5 at L25, constant thereafter. Additional purchased HP allowance = floor(1.5 × natural HP + k(L) × S); k anchors L1–25=0, L50=1, L75=1, L100=1.5, interpolate. Armor per rank at L1/5/10/25/50/100 is 3/5/8/12/14/17 AR, interpolate. HP, armor, and damage training **prices** are unresolved; use declared GM menu, no invented universal price. Ordinary mortals do not automatically use Hero progression.

Source provenance: Author 2026-12-26 corrections; 22_Combat_Endurance_and_Shimmer_Guard.md §§ 138–193; public/players/training.md; character-sheet author-approved skill catalogue. Current edition compiled 2026-12-26; direct author corrections from today outrank older teaching material.
