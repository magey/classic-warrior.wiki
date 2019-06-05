First, thank you for taking the time & effort to help contribute.

## Current tests of interest by order of priority
1. Attacks vs. a +3 levels mob with no bonus weapon skill and 1% hit from gear/talents
2. Attacks vs. a +3 levels mob with 5 bonus weapon skill and no hit from gear/talents
3. Attacks vs. a +3 levels mob with 5 bonus weapon skill and 1% hit from gear/talents
4. Attacks vs. a +3 levels mob with any other non-zero amount of bonus weapon skill and no hit from gear/talents
5. Bloodthirst/Shield Slam vs. +3 levels mob with 5 bonus weapon skill and no hit from gear/talents
6. Procs of Windfury Totem via instant attacks
7. Procs of the Warrior/Rogue Sword Specialization talent via instant attacks

## How to contribute combat logs for analysis

* It's recommended that you find the fastest weapon of the type you intend to use to maximize the number of hits. You can use a query [like this](https://itemization.info/?search=subtype%3Amace+maxlevel%3A40+sortasc%3Aspeed) to figure out what weapons are available to you.
* Make sure your weapon skill is maxed out on all the weapon types you plan to use.
* Take careful note of your crit, hit and weapon skill bonuses from gear and/or talents.
* Activate combat log recording by typing `/combatlog`. This will print out a message like `Combat being logged to Logs\WoWCombatLog.txt`. Note that you can toggle the logging off by typing `/combatlog` again. This is useful if you want to take a break and go do other stuff or do something that you don't want to taint the logged hits.
* Go hit some mobs that fit the level you want to test. For a more efficient use of your time it's recommended to not actually kill the mob but reset it every time it's about to die.
* *DO NOT* use any skills or attacks which cause the mob to be unable to parry/dodge/block, like stuns/incapacitates/etc. as this will severly skew the log and make it unusable.
* It's ok to use special attacks or spells; we can filter all that out and extract just the white hits from the combat log.
* When you're done recording send the log along with your level, your crit/hit/weapon skill bonuses, the name of the mob(s) you attacked and their levels to magey#0001 on Discord (preferable) or post it in the Attack Table issue. It should be located at `<WoW installation directory>/_classic_beta_/Logs`.

## Class-specific guidelines

### Rogue
* Keep Slice & Dice up as it's a big boost to maximize the number of hits.
* Remember that at level 40 you have access to the Precision talent which can increase hit chance, to the Weapon Expertise/Mace Specialization talents which can give you weapon skill points and to the Sword Specialization talent which can give you 5% chance to get an extra attack with swords.

### Paladin
* Preferably make a Human Paladin since that increases the variety of tests that you can perform.
* Use Seal of the Crusader for high attack speed. It's fine if you don't have 100% uptime during the recording - we can compensate for this during log analysis.

### Warrior
* Preferably make an Orc or Human Warrior since that increases the variety of tests that you can perform.
* If you're testing white hits/weapon skill, spec into Bloodthirst or Shield Slam and use them on cooldown so we can collect data for those as well and determine whether they are affected by weapon skill
* This goes without saying but stay in Defensive Stance, use Demoralizing Shout, use Shield Block on cooldown and if possible use a Troll's Blood Potion to maximize your uptime.
