## Official statements from Blizzard
Source: https://web.archive.org/web/20140619092137/us.battle.net/wow/en/forum/topic/13087818929?page=6#114

> **Any action that one unit takes on another different unit used to be processed in batches every 400ms**. Some very attentive people may have noticed that healing yourself would give you the health instantly (minus client/server latency), whereas healing another unit would incur a delay of between 0ms and 400ms (again, on top of client/server latency). Same with damaging, applying auras, interrupting, knocking back, etc.

Source: https://eu.forums.blizzard.com/en/wow/t/spell-batching-in-classic/39542

> For WoW Classic, we’re moving spell casts to a low-priority loop that will cause them to be processed at the frequency that best fits how the game actually played in version 1.12. Two mages will be able to Polymorph each other somewhat reliably, resulting in two sheep nervously pacing around at range. Two warriors will be able to Charge one another, and the end result will be both warriors standing stunned in each other’s original location.

## Observations from the beta
The key takeaway from Blizzard's statements regarding spell batching is "**Any action that one unit takes on another different unit used to be processed in batches every 400ms**". What does this mean in practice? first of all it means that any action that you take on yourself (healing yourself, buffing yourself, etc.) is instant; only actions taken on other units, be it players or mobs, are spell batched.

### Auto attacks
When you're auto attacking a target the combat log will show you a `SWING_DAMAGE` message if you hit the target or a `SWING_MISSED` message if you missed or were avoided at the interval of your swing speed, i.e. if you're using a 3.6 speed weapon then these messages will show up every 3.6 seconds. But these messages are only one part of the equation; they signal when the attack table roll happens and damage calculations are performed but the actual damage of your auto attack is not applied to the target until the next batch is processed by the server. When this happens, and advanced combat logging is enabled in the client, the combat log will show a `SWING_DAMAGE_LANDED` message signaling the actual application of the damage on the target. Example (edited for brevity):

```
6/8 11:38:15.866  SWING_DAMAGE (Glance for 125)
6/8 11:38:15.967  SWING_DAMAGE_LANDED (Glance for 125)
6/8 11:38:19.480  SWING_DAMAGE (Glance for 107)
6/8 11:38:19.589  SWING_DAMAGE_LANDED (Glance for 107)
6/8 11:38:23.089  SWING_MISSED (Miss)
6/8 11:38:26.684  SWING_MISSED (Miss)
6/8 11:38:30.290  SWING_DAMAGE (Hit for 134)
6/8 11:38:30.528  SWING_DAMAGE_LANDED (Hit for 134)
6/8 11:38:33.887  SWING_MISSED (Parry)
6/8 11:38:37.409  SWING_DAMAGE (Crit for 258)
6/8 11:38:37.814  SWING_DAMAGE_LANDED (Crit for 258)
```

If you look at the time difference between the different `SWING_DAMAGE` and `SWING_MISSED` messages you will see they align with a 3.6 weapon swing timer.

### Instant melee attacks
Lets use a Hamstring as an example. When you hit the action bar button the client sends the server a message saying it wants to use Hamstring, the server then checks the requirements for using the skill (having enough rage, having a weapon equipped, etc.) If the requirement check is not passed a `SPELL_CAST_FAILED` event will show up in the combat log detailing the reason why.

If the server decides that you can use the skill it will **immediately** perform the steps involved in a melee special attack such as the attack table roll, weapon damage calculation, armor reduction, etc., and will send an acknowledgement to the client. This shows up in the combat log as the `SPELL_CAST_SUCCESS` message. If your Hamstring failed the attack table roll (parry, dodge, miss, immune, etc.) a `SPELL_MISSED` message will immediately follow.

When your Hamstring passes the attack table roll and is about to hit the target spell batching kicks in. Your Hamstring's movement speed debuff and damage are added into the batch processing queue but will not be applied to your target until the next batch is processed by the server (which occurs every 400ms). When this happens the combat log will show you the `SPELL_AURA_APPLLIED` message for the application of the movement speed debuff and the `SPELL_DAMAGE` message for the damage being done to the target. Example:

```
6/8 11:33:24.535  SPELL_CAST_SUCCESS (Hamstring)
6/8 11:33:24.535  SPELL_MISSED (Hamstring, Parry)
6/8 11:33:26.050  SPELL_CAST_SUCCESS (Hamstring)
6/8 11:33:26.050  SWING_DAMAGE (Auto attack for 133)
6/8 11:33:26.200  SPELL_DAMAGE (Hamstring damaged target for 11)
6/8 11:33:26.200  SPELL_AURA_APPLIED (Hamstring slow applied to target)
6/8 11:33:26.200  SWING_DAMAGE_LANDED (Auto attack for 133 damage applied)
```

Here we can see the attacker attempting to use Hamstring and getting parried by the target; `SPELL_CAST_SUCCESS` immediately followed by `SPELL_MISSED`. He then uses Hamstring again 1.5s later (GCD) and this time it connects. He also happens to auto attack at this time as we can see by the `SWING_DAMAGE` message. The application of the Hamstring damage and slow and the auto attack damage all happen at the edge of the batch window which occurs at `11:33:26.200`.

### Instant cast spells
Instant cast spells are handled much like instant melee attacks, which makes sense since instant melee attacks are really spells with a physical school where the server tries its best to make them appear like regular melee attacks. The sequence of events that happens when using an instant cast spell such as Fire Blast or Arcane Explosion is nearly identical to the one described for Hamstring above, only instead of the melee attack table the spell hit table is used and damage calculations use bonus spell damage and target resists. Example:

```
7/12 19:22:08.258  SPELL_CAST_SUCCESS (Forpex-ClassicBetaPvP, Arcane Explosion)
7/12 19:22:08.258  SPELL_MISSED (Son of Flame, Resist)
7/12 19:22:08.258  SPELL_MISSED (Son of Flame, Resist)
7/12 19:22:08.258  SPELL_MISSED (Son of Flame, Resist)
7/12 19:22:08.258  SPELL_MISSED (Son of Flame, Resist)
7/12 19:22:08.258  SPELL_MISSED (Son of Flame, Resist)
7/12 19:22:09.887  SPELL_CAST_SUCCESS (Forpex-ClassicBetaPvP, Arcane Explosion)
7/12 19:22:09.887  SPELL_MISSED (Son of Flame, Resist)
7/12 19:22:09.887  SPELL_MISSED (Son of Flame, Resist)
7/12 19:22:09.887  SPELL_MISSED (Son of Flame, Resist)
7/12 19:22:10.268  SPELL_DAMAGE (Son of Flame, 39 damage, 117 resisted)
```

Here we can see poor Forpex trying to cast Arcane Explosion on a bunch of Sons of Flame. His first cast is fully resisted by all of them which we can tell by the `SPELL_MISSED` messages immediately following the `SPELL_CAST_SUCCESS` (same timestamp). He then attempts a second cast and doesn't all that better; this cast is fully resisted by 3 of them and the 4th one receives 39 damage. We can see the `SPELL_DAMAGE` event has a different timestamp than the SPELL_CAST_SUCCESS and SPELL_MISSED events; this is spell batching at work.

### Buffing

When you buff yourself the buff is applied instantly, however when you buff other people the buff will only be applied to them on the next batch window. Example:

```
6/6 15:25:35.353  SWING_DAMAGE (Skit-ClassicBetaPvP, Scarlet Guardsman)
6/6 15:25:35.403  SPELL_AURA_APPLIED (Vannock-ClassicBetaPvP, Battle Shout)
6/6 15:25:35.403  SPELL_CAST_SUCCESS (Vannock-ClassicBetaPvP, Battle Shout)
6/6 15:25:35.515  PARTY_KILL (Skit-ClassicBetaPvP, Scarlet Guardsman)
6/6 15:25:35.515  SWING_DAMAGE_LANDED (Skit-ClassicBetaPvP, Scarlet Guardsman)
6/6 15:25:35.515  SPELL_AURA_APPLIED (Colty-ClassicBetaPvP, Battle Shout)
6/6 15:25:35.515  SPELL_AURA_APPLIED (Skit-ClassicBetaPvP, Battle Shout)
6/6 15:25:35.515  SPELL_AURA_APPLIED (Puffymuffins-ClassicBetaPvP, Battle Shout)
```

This log excerpt begins with Skit auto attacking the Scarlet Guardsman. Shortly after, Vannock decides to cast Battle Shout and as can be seen the buff is applied to him immediately. The next batch processing occurs at `15:25:35.515` where we can see several actions taking place: Skit's auto attack swing lands which causes the Scarlet Guardsman to die from the damage, and the Battle Shout cast by Vannock earlier is finally applied to the other party members.
