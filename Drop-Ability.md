# Purpose
The Mutant Tank drops weapons upon death.

# Requirements
Requires `mt_drop.smx` to be installed.

# Settings
```
"Mutant Tanks"
{
	"Tank #1"
	{
		// The Mutant Tank drops weapons upon death.
		// Requires "mt_drop.smx" to be installed.
		"Drop Ability"
		{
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
			// 0: OFF
			// 1: ON
			"Ability Enabled"			"0"

			// Display a message whenever the ability activates/deactivates.
			// Note: This setting can be overridden for specific players.
			// --
			// 0: OFF
			// 1: ON
			"Ability Message"			"0"

			// The Mutant Tank has this many chances out of 100.0% to trigger the ability.
			// Note: This setting can be overridden for specific players.
			// --
			// Minimum: 0.0 (No chance)
			// Maximum: 100.0 (Highest chance)
			"Drop Chance"				"33.3"

			// The Mutant Tank has this many chances out of 100.0% to drop guns with a full clip.
			// Note: This setting can be overridden for specific players.
			// --
			// Minimum: 0.0 (No chance)
			// Maximum: 100.0 (Highest chance)
			"Drop Clip Chance"			"33.3"

			// The position of the Mutant Tank's weapon.
			// Note: This setting can be overridden for specific players.
			// --
			// Add up numbers together for different results.
			// --
			// Minimum: 0
			// Maximum: 3
			// --
			// 0 OR 3: Pick randomly between left and right hands.
			// 1: Right hand.
			// 2: Left hand.
			"Drop Hand Position"			"0"

			// The mode of the Mutant Tank's drop ability.
			// Note: This setting can be overridden for specific players.
			// --
			// 0: Both
			// 1: Guns only.
			// 2: Melee weapons only. (Only available in Left 4 Dead 2.)
			"Drop Mode"				"0"

			// The console name of the Mutant Tank's weapon.
			// Note: Leave this empty if you want a random weapon to be chosen.
			// Note: This setting can be overridden for specific players.
			// --
			// Weapon limit: 1
			// Character limit: 40
			"Drop Weapon Name"			""

			// The Mutant Tank's weapon size is multiplied by this value.
			// Note: Default weapon size (1.5) x Drop weapon scale
			// Note: This setting can be overridden for specific players.
			// --
			// Minimum: 0.1
			// Maximum: 2.0
			"Drop Weapon Scale"			"1.0"
		}
	}
}
```

# Example Format/Usage
```
"Mutant Tanks"
{
	"Tank #1"
	{
		"Drop Ability"
		{
			"Human Ability"				"2"
			"Ability Enabled"			"1"
			"Ability Message"			"0"
			"Drop Chance"				"33.3"
			"Drop Clip Chance"			"33.3"
			"Drop Mode"				"0"
			"Drop Weapon Scale"			"1.0"
		}
	}
}
```

# Tips/Strategies
## Solo
Under construction...

## Multiplayer
Under construction...