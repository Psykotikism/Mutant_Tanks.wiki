# Purpose
The Mutant Tank respawns upon death.

# Requirements
Requires `mt_respawn.smx` to be installed.

# Settings
```
// Admins with one or more of these access flags have access to this ability.
// --
// Empty: No access flags are immune.
// Not empty: These access flags are immune.
"Access Flags"				""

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
// Maximum: 999999
"Human Ammo"				"5"

// The ability is only effective toward human survivors.
// Note: This setting can be overridden for specific players.
// --
// 0: OFF
// 1: ON 
"Requires Humans"			"0"

// Enable this ability.
// Note: This setting can be overridden for specific players.
// --
// 0: OFF
// 1: ON
"Ability Enabled"			"0"

// Display a message whenever the ability activates/deactivates.
// Note: This setting can be overridden for specific players.
// --
// 0: OFF
// 1: ON
"Ability Message"			"0"

// The Mutant Tank respawns up to this many times.
// Note: This setting only applies if the "Respawn Random" setting is set to 0.
// Note: This setting can be overridden for specific players.
// --
// Minimum: 1
// Maximum: 999999
"Respawn Amount"			"1"

// The Mutant Tank has this many chances out of 100.0% to trigger the ability.
// Note: This setting can be overridden for specific players.
// --
// Minimum: 0.0 (No chance)
// Maximum: 100.0 (Highest chance)
"Respawn Chance"			"33.3"

// The type that the Mutant Tank will respawn as.
// Note: Chosen types that also have the Respawn ability will be replaced with the Mutant Tank's own type to prevent bugs.
// Note: This setting can be overridden for specific players.
// --
// -1: OFF, use current type.
// 0: OFF, use the randomization feature.
// 1-1000: ON, the type to respawn as.
"Respawn Type"				"-1"
```

# Example Format/Usage
```
"Mutant Tanks"
{
	"Tank #1"
	{
		"Respawn Ability"
		{
			"Human Ability"				"1"
			"Human Ammo"				"1"
			"Ability Enabled"			"1"
			"Ability Message"			"1"
			"Respawn Amount"			"1"
			"Respawn Chance"			"100.0"
			"Respawn Type"				"-1"
		}
	}
}
```

# Tips/Strategies
## Solo
Under construction...

## Multiplayer
Under construction...