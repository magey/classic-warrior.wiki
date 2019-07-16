## Notes

* All tests done vs. +3 mobs of various levels
* All calculations are for auto attacks (or Auto Shots in the Hunter test)
* Base crit doesn't include crit from bonus weapon skill (if any) since bonus weapon skill has no effect on your crit chance vs. mobs; [see here](https://github.com/magey/classic-warrior/wiki/Attack-table#critical-strike)
* Suppression is calculated as `(BaseCrit + AuraCrit) - MeasuredCrit` and includes the 3% suppression from weapon skill / defense difference
* It has been demonstrated by our hit table data that without any crit aura from talents/gear/buffs/etc. you only suffer the 3% suppression due to weapon skill / defense difference

| Player | Class | +Skill | Spellbook Crit | Base Crit | Aura Crit | Attacks | Crits | Measured Crit | 95% CI | Suppression |
|:-------------:|:-------:|:------:|:--------------:|:---------:|:---------:|:-------:|:-----:|:-----------:|:------:|:-----------:|
| magey | Rogue | 0 | 8.68% | 7.68% | 1.00% | 5552 | 276 | 4.97% | 0.57% | 3.71% |
| theta | Rogue | 0 | 13.23% | 12.23% | 1.00% | 5935 | 550 | 9.27% | 0.74% | 3.96% |
| magey | Rogue | 0 | 9.68% | 7.68% | 2.00% | 2376 | 100 | 4.21% | 0.81% | 5.47% |
| Pyte | Warrior | 0 | 7.23% | 5.23% | 2.00% | 4965 | 119 | 2.40% | 0.43% | 4.83% |
| Toraque | Warrior | 0 | 11.41% | 8.41% | 3.00% | 5114 | 324 | 6.34% | 0.67% | 5.07% |
| Toraque | Warrior | 0 | 13.41% | 8.41% | 5.00% | 2705 | 228 | 8.43% | 1.05% | 4.98% |
| dmzor | Paladin | 0 | 9.33% | 4.33% | 5.00% | 6500 | 293 | 4.51% | 0.50% | 4.82% |
| theta | Rogue | 10 | 18.19% | 12.79% | 5.00% | 3132 | 411 | 13.12% | 1.18% | 4.67% |
| WatchYourSixx | Hunter | 0 | 8.34% | 3.34% | 5.00% | 8075 | 268 | 3.32% | 0.39% | 5.02% |
| dmzor | Druid | 0 | 14.03% | 8.03% | 6.00% | 5500 | 529 | 9.62% | 0.78% | 4.41% |
| Toraque | Warrior | 0 | 16.41% | 8.41% | 8.00% | 5140 | 612 | 11.91% | 0.89% | 4.50% |
| ShadowPanther | Rogue | 0 | 17.39% | 7.39% | 10.00% | 3513 | 432 | 12.30% | 1.09% | 5.09% |
| Pyte | Warrior | 5 | 17.43% | 5.23% | 12.00% | 3054 | 385 | 12.61% | 1.18% | 4.62% |
| Toraque | Warrior | 0 | 21.19% | 8.19% | 13.00% | 4076 | 684 | 16.78% | 1.15% | 4.41% |
| Puffymuffins | Warrior | 5 | 23.30% | 9.10% | 14.00% | 3421 | 609 | 17.80% | 1.28% | 5.30% |
| Toraque | Warrior | 0 | 25.41% | 8.41% | 17.00% | 3170 | 650 | 20.50% | 1.41% | 4.91% |

***

Table above charted below (Y axis is suppression, X axis is aura crit):

![image](https://user-images.githubusercontent.com/44882404/61177220-0a8c5a00-a5d8-11e9-9c47-3c21bc7a5d20.png)

***

## Observations
* Weighted average by number of attacks for all suppression results (without including the 1% aura crit tests which seem to be suppressed entirely) gives **~%4.84** average suppression with a 95% confidence interval of **±0.17%**, meaning the suppression to aura crit is likely **~1.8%**.
