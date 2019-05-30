Everything we know so far about attack tables in WoW Classic.

## Officially confirmed by Blizzard
Source: https://us.forums.blizzard.com/en/wow/t/bug-hit-tables/185675/12

* Creatures at your level have a **5%** chance to Dodge your attacks. Each additional level the target has over the player grants them **0.5%** additional chance to dodge. (So **6.5%** chance to Dodge for creatures 3 levels above the player.)
* Creatures that are 3 levels above the player have a **14%** Parry chance.
* Players have an **8%** chance to miss a creature that is 3 levels above them.
* Critical Strike chance is reduced by **1%** per each additional level the target has over the player. (So if you have a **4%** chance to crit an at-level target, you have a **1%** chance to crit a +3-level target.)

## Work-in-progress results of our tests
### Glancing blows

ΔLevel|Chance to occur|Damage penalty
:---:|:---:|:---:
0|10%|5%
1|N/A|N/A
2|N/A|N/A
3|40%|35%

### Weapon Skill (for +3 levels target)
ΔSkill/Defense|Glancing penalty|Hit bonus
:---:|:---:|:---:
15|35%|0%
14|N/A|N/A
13|27%|N/A
12|N/A|N/A
11|N/A|N/A
10|15%|2%
