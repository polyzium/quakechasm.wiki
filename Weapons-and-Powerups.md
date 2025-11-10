# Weapons and Powerups

This page details the mechanics of the various weapons and powerups available in Quakechasm.

## Health and Armor

Quakechasm uses a different health system than standard Minecraft. Player health is displayed in the action bar HUD and is based on the following formula:

**1 Minecraft Half-Heart = 5 Quake HP**

A player at full health has 20 half-hearts, which translates to **100 Quake HP**. All damage values in the tables below are listed in Quake HP.

## Weapons

Quakechasm features a diverse arsenal of seven unique weapons, each with its own strengths and weaknesses.

| Weapon          | Type       | Damage                                | Details                                                                                                  | Fire Rate | Ammo |
|:----------------|:-----------|:--------------------------------------|:---------------------------------------------------------------------------------------------------------|:----------|:-----|
| Machinegun      | Hitscan    | 7                                     | A basic, rapid-fire weapon with a slight spread.                                                         | 2 ticks   | 100  |
| Shotgun         | Hitscan    | 110 (10 x 11)                         | Fires a spread of 11 pellets, devastating at close range.                                                | 20 ticks  | 10   |
| Rocket Launcher | Projectile | 100 (direct) / 50 (splash)            | Fires explosive rockets that deal heavy area-of-effect damage.                                           | 16 ticks  | 10   |
| Lightning Gun   | Hitscan    | 8                                     | A continuous beam of lightning with a short range that pushes enemies back.                              | 1 tick    | 100  |
| Railgun         | Hitscan    | 100                                   | A powerful, long-range weapon that fires a piercing slug, capable of hitting multiple enemies in a line. | 30 ticks  | 10   |
| Plasma Gun      | Projectile | 30 (direct) / 30 (splash)             | Rapidly fires plasma bolts that deal minor area-of-effect damage.                                        | 2 ticks   | 50   |
| BFG             | Projectile | 200 (direct) / 200 (splash) / 5 (ray) | Fires a slow-moving ball of energy that shoots damaging rays at nearby enemies before exploding.         | 50 ticks  | 1    |

## Powerups

Powerups are temporary items that grant players significant advantages. When a player with an active powerup is killed, the powerup is dropped at their location for others to pick up.

| Powerup      | Effect                                                                                                | Duration   |
|:-------------|:------------------------------------------------------------------------------------------------------|:-----------|
| Quad Damage  | Triples all outgoing damage.                                                                          | 30 seconds |
| Regeneration | Rapidly regenerates health, up to a maximum of 200 HP.                                                | 30 seconds |
| Protection   | Reduces all incoming damage by 50%, makes the player invulnerable to environmental and splash damage. | 30 seconds |