First, thank you for taking the time & effort to help contribute.

## Current tests of interest
* Chain-casting Slam with Windfury Totem using a variable number of points into Improved Slam to test at what cast time reduction the WF extra attack can go off between the casts
* Bloodthirst/Shield Slam vs. +3 levels mobs with 5 bonus weapon skill and no hit from gear/talents
* Sweeping Strikes + Whirlwind interaction *without* Windfury Totem. Gather 4 mobs, get enough rage, face away from the mobs so your auto attack doesn't interfere with the testing, wait like 1-2 sec, cast SS and then WW.
* White melee attacks vs. +3 levels mobs with:
  * 5 bonus weapon skill and 1% hit from gear/talents
  * No bonus weapon skill and 1% hit from gear/talents
  * 5 bonus weapon skill and no hit from gear/talents
  * Any other non-zero amount of bonus weapon skill and no hit from gear/talents
* Any other test from issues that are flagged `research needed` / `research in progress`

## Class-specific notes

### Rogue
* Keep Slice & Dice up as it's a big boost to maximize the number of hits.
* At level 15 you have access to the Precision talent which can increase hit chance
* At level 30 you have access to the Weapon Expertise/Mace Specialization talents which can give you weapon skill points and to the Sword Specialization talent which can give you a chance to get an extra attack with swords.

### Paladin
* Preferably make a Human Paladin since that increases the variety of tests that you can perform.
* At level 15 you have access to the Precision talent which can increase hit chance
* Use Seal of the Crusader for high attack speed. It's fine if you don't have 100% uptime during the recording - we can compensate for this during log analysis.

### Warrior
* Preferably make an Orc or Human Warrior since that increases the variety of tests that you can perform.
* If you're testing white hits/weapon skill, spec into Bloodthirst or Shield Slam and use them on cooldown so we can collect data for those as well and determine whether they are affected by weapon skill
* This goes without saying but stay in Defensive Stance, use Demoralizing Shout, use Shield Block on cooldown and if possible use a Troll's Blood Potion to maximize your uptime.
* Avoid Berserker Stance unless your test involves using Whirlwind because it's possibly bugged and not giving the 3% bonus crit chance

## How to contribute combat logs for analysis

* It's recommended that you find the fastest weapon of the type you intend to use to maximize the number of hits. You can use a query [like this](https://itemization.info/?search=subtype%3Amace+maxlevel%3A40+sortasc%3Aspeed) to figure out what weapons are available to you.
* Make sure your weapon skill is maxed out on all the weapon types you plan to use.
* Take careful note of your crit, hit and weapon skill bonuses from gear and/or talents.
* Activate combat log recording by typing `/combatlog`. This will print out a message like `Combat being logged to Logs\WoWCombatLog.txt`. Note that you can toggle the logging off by typing `/combatlog` again. This is useful if you want to take a break and go do other stuff or do something that you don't want to taint the logged hits.
* Go hit some mobs that fit the level you want to test. For a more efficient use of your time it's recommended to not actually kill the mob but reset it every time it's about to die.
* *DO NOT* attack mobs below level 10; they have a modifier on their total avoidance that reduces it based on their level.
* *DO NOT* use any skills or attacks which cause the mob to be unable to parry/dodge/block, like stuns/incapacitates/etc. as this will severly skew the log and make it unusable.
* It's ok to use special attacks or spells; we can filter all that out and extract just the white hits from the combat log.
* When you're done recording send the log along with your level, your crit/hit/weapon skill bonuses, the name of the mob(s) you attacked and their levels to magey#0001 on Discord (preferable) or post it in the Attack Table issue. It should be located at `<WoW installation directory>/_classic_beta_/Logs`.

