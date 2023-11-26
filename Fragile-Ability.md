# Purpose
The Mutant Tank takes more damage while dealing more damage and running faster.

# Requirements
Requires `mt_abilities.smx` to be compiled with `mt_fragile.sp` to work.

# Settings
```
// Admins with one or more of these access flags have access to this ability.
// Note: This setting can be overridden for specific players.
// --
// Empty: No access flags have access.
// Not empty: These access flags have access.
"Access Flags"				""

// Admins with one or more of these immunity flags are immune to this ability's effects.
// Note: If the Mutant Tank has one or more of these immunity flags or has the same immunity flags as the survivor victim, the immunity is cancelled.
// Note: This setting can be overridden for specific players.
// --
// Empty: No immunity flags are immune.
// Not empty: These immunity flags are immune.
"Immunity Flags"			""

// The ability can only activate in close areas.
// Note: Do not change this setting if you are unsure of how it works.
// Note: This setting can be overridden for specific players.
// --
// Minimum: 0.0 (OFF)
// Maximum: 99999.0 (Farthest)
// --
// Keywords:
// "disabled"/"false"/"off"/"no" - 0.0 range
// "farthest" - 99999.0 range
"Close Areas Only"			"0.0"

// Use this ability in conjunction with other abilities.
// Note: Only use this when "Spawn Type" is set to "4" for the Mutant Tank.
// Note: This setting does not affect human-controlled Mutant Tanks unless the "Human Ability" setting is set to "2".
// Note: This setting can be overridden for specific players.
// --
// 0/"disabled"/"false"/"off"/"no": OFF
// 1/"enabled"/"true"/"on"/"yes": ON
"Combo Ability"				"0"

// Allow human-controlled Mutant Tanks to use this ability.
// Note: This setting can be overridden for specific players.
// --
// 0: OFF
// 1: ON, players can use buttons to activate abilities.
// 2: ON, abilities will activate automatically.
"Human Ability"				"0"

// Determines how many times human-controlled Mutant Tanks can use their abilities in one life.
// Note: This setting can be overridden for specific players.
// --
// Minimum: 0
// Maximum: 99999
// --
// Keywords:
// "none"/"off" - 0 ammo
// "infinite" - 99999 ammo
"Human Ammo"				"5"

// Human-controlled Mutant Tanks must wait this long before using their abilities again.
// Note: This setting can be overridden for specific players.
// --
// Minimum: 0 (OFF)
// Maximum: 99999 (Longest)
// --
// Keywords:
// "never"/"disabled"/"false"/"off"/"no" - 0 seconds
// "second" - 1 second
// "minute" - 1 minute
// "forever" - 99999 seconds
"Human Cooldown"			"0"

// The Mutant Tank's ability effects last this long.
// Note: This setting does not affect human-controlled Mutant Tanks unless the "Human Mode" setting is set to "0".
// Note: This setting can be overridden for specific players.
// --
// Minimum: 0
// Maximum: 99999
// --
// Keywords:
// "second" - 1 second
// "minute" - 1 minute
// "forever" - 99999 seconds
"Human Duration"			"5"

// The mode of how human-controlled Mutant Tanks activate their abilities.
// Note: This setting can be overridden for specific players.
// --
// 0: Press buttons to activate corresponding abilities. Cooldown starts after ability is activated.
// 1: Hold down buttons to keep corresponding abilities activated. Cooldown starts after the player lets go of the buttons.
"Human Mode"				"1"

// The ability can only activate in open areas.
// Note: Do not change this setting if you are unsure of how it works.
// Note: This setting can be overridden for specific players.
// --
// Minimum: 0.0 (OFF)
// Maximum: 99999.0 (Farthest)
// --
// Keywords:
// "disabled"/"false"/"off"/"no" - 0.0 range
// "farthest" - 99999.0 range
"Open Areas Only"			"0.0"

// The ability is only effective toward human survivors.
// Note: This setting can be overridden for specific players.
// --
// Minimum: 0
// Maximum: 32
// --
// 0: OFF
// 1-32: ON, the number of human survivors required to be present for this ability to be effective.
"Requires Humans"			"0"

// Enable this ability.
// Note: This setting can be overridden for specific players.
// --
// 0/"disabled"/"false"/"off"/"no": OFF
// 1/"enabled"/"true"/"on"/"yes": ON
"Ability Enabled"			"0"

// Display a message whenever the ability activates/deactivates.
// Note: This setting can be overridden for specific players.
// --
// 0/"disabled"/"false"/"off"/"no": OFF
// 1/"enabled"/"true"/"on"/"yes": ON
"Ability Message"			"0"

// The bullet damage received by the Mutant Tank is multiplied by this value.
// Note: Damage = Bullet damage x Fragile bullet multiplier
// Example: Damage = 30.0 x 5.0 = 150.0
// Note: Use the value "1.0" to disable this setting. (Bullet damage x 1.0 = Bullet damage)
// Note: This setting can be overridden for specific players.
// --
// Minimum: 1.0
// Maximum: 99999.0
"Fragile Bullet Multiplier"		"5.0"

// The Mutant Tank has this many chances out of 100.0% to trigger the ability.
// Note: This is ignored when the "Combo Ability" setting is set to "1".
// Note: This setting can be overridden for specific players.
// --
// Minimum: 0.0 (No chance)
// Maximum: 100.0 (Highest chance)
// --
// Keywords:
// "never" - 0% chance
// "sometimes"/"unlikely"/"seldom" - 33.3% chance
// "maybe" - 50% chance
// "often"/"likely"/"frequently" - 66.6% chance
// "always" - 100% chance
"Fragile Chance"			"33.3"

// The cooldown for the Mutant Tank's ability.
// Note: This is ignored when the "Combo Ability" setting is set to "1".
// Note: This setting can be overridden for specific players.
// --
// Minimum: 0 (OFF)
// Maximum: 99999 (Longest)
// --
// Keywords:
// "never"/"disabled"/"false"/"off"/"no" - 0 seconds
// "second" - 1 second
// "minute" - 1 minute
// "forever" - 99999 seconds
"Fragile Cooldown"			"0"

// The Mutant Tank's damage boost value when fragile.
// Note: This setting can be overridden for specific players.
// --
// Minimum: 0.1
// Maximum: 99999.0
"Fragile Damage Boost"			"5.0"

// The Mutant Tank's ability effects last this long.
// Note: This is ignored when the "Combo Ability" setting is set to "1".
// Note: This setting can be overridden for specific players.
// --
// Minimum: 0
// Maximum: 99999
// --
// Keywords:
// "second" - 1 second
// "minute" - 1 minute
// "forever" - 99999 seconds
"Fragile Duration"			"5"

// The explosive damage received by the Mutant Tank is multiplied by this value.
// Note: Damage = Explosive damage x Fragile explosive multiplier
// Example: Damage = 30.0 x 5.0 = 150.0
// Note: Use the value "1.0" to disable this setting. (Explosive damage x 1.0 = Explosive damage)
// Note: This setting can be overridden for specific players.
// --
// Minimum: 1.0
// Maximum: 99999.0
"Fragile Explosive Multiplier"		"5.0"

// The fire damage received by the Mutant Tank is multiplied by this value.
// Note: Damage = Fire damage x Fragile fire multiplier
// Example: Damage = 30.0 x 3.0 = 90.0
// Note: Use the value "1.0" to disable this setting. (Fire damage x 1.0 = Fire damage)
// Note: This setting can be overridden for specific players.
// --
// Minimum: 1.0
// Maximum: 99999.0
"Fragile Fire Multiplier"		"3.0"

// The hittable damage received by the Mutant Tank is multiplied by this value.
// Note: Damage = Hittable damage x Fragile hittable multiplier
// Example: Damage = 100.0 x 1.5 = 150.0
// Note: Use the value "1.0" to disable this setting. (Hittable damage x 1.0 = Hittable damage)
// Note: This setting can be overridden for specific players.
// --
// Minimum: 1.0
// Maximum: 99999.0
"Fragile Hittable Multiplier"		"1.5"

// The melee damage received by the Mutant Tank is multiplied by this value.
// Note: Damage = Melee damage x Fragile melee multiplier
// Example: Damage = 100.0 x 1.5 = 150.0
// Note: Use the value "1.0" to disable this setting. (Melee damage x 1.0 = Melee damage)
// Note: This setting can be overridden for specific players.
// --
// Minimum: 1.0
// Maximum: 99999.0
"Fragile Melee Multiplier"		"1.5"

// The mode of the Mutant Tank's damage and speed boosts.
// Note: This setting can be overridden for specific players.
// --
// 0:
// Mutant Tank's damage = Claw/rock damage + Fragile damage boost
// Mutant Tank's speed = Run speed + Fragile speed boost
// 1:
// Mutant Tank's damage = Fragile damage boost
// Mutant Tank's speed = Fragile speed boost
"Fragile Mode"				"0"

// The Mutant Tank's speed boost value when fragile.
// Note: This setting can be overridden for specific players.
// --
// Minimum: 0.1
// Maximum: 3.0
"Fragile Speed Boost"			"1.0"
```

# Example Format/Usage
```
"Mutant Tanks"
{
	"Tank #21"
	{
		"Fragile Ability"
		{
			"Human Ability"				"1"
			"Human Ammo"				"2"
			"Human Duration"			"5"
			"Ability Enabled"			"1"
			"Ability Message"			"1"
			"Fragile Bullet Multiplier"		"5.0"
			"Fragile Chance"			"15.0"
			"Fragile Damage Boost"			"5.0"
			"Fragile Duration"			"5"
			"Fragile Explosive Multiplier"		"5.0"
			"Fragile Fire Multiplier"		"3.0"
			"Fragile Hittable Multiplier"		"1.5"
			"Fragile Melee Multiplier"		"1.5"
			"Fragile Mode"				"0"
			"Fragile Speed Boost"			"1.0"
		}
	}
}
```

# Tips/Strategies
## Solo
Under construction...

## Multiplayer
Under construction...