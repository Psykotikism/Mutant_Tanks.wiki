# Purpose
The Mutant Tank takes away survivors' ammunition.

# Requirements
Requires `mt_abilities.smx` to be compiled with `mt_ammo.sp` to work.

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

// Human-controlled Mutant Tanks must wait this long before using their range ability again.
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
"Human Range Cooldown"			"0"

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
"Requires Humans"			"1"

// Enable this ability.
// Note: This setting does not affect the "Ammo Hit" setting.
// Note: This setting can be overridden for specific players.
// --
// 0/"disabled"/"false"/"off"/"no": OFF
// 1/"enabled"/"true"/"on"/"yes": ON
"Ability Enabled"			"0"

// Show a screen fade effect when the Mutant Tank uses its abilities.
// Note: The colors will randomly change between the colors set in the "Skin Color" and "Glow Color" settings.
// Note: This setting can be overridden for specific players.
// --
// Add up numbers together for different results.
// --
// Minimum: 0
// Maximum: 7
// --
// 0: OFF
// 1: Show effect when the Mutant Tank uses its claw/rock attack.
// 2: Show effect when the Mutant Tank is hit by a melee weapon.
// 4: Show effect when the Mutant Tank uses its range ability.
// --
// Keywords:
// "none"/"off" - 0
// "attack" - 1
// "hurt" - 2
// "attack,hurt" - 3
// "range" - 4
// "attack,range" - 5
// "hurt,range" - 6
// "attack,hurt,range" - 7
"Ability Effect"			"0"

// Display a message whenever the ability activates/deactivates.
// Note: This setting can be overridden for specific players.
// --
// Add up numbers together for different results.
// --
// Minimum: 0
// Maximum: 3
// --
// 0: OFF
// 1: Display message only when "Ammo Hit" is enabled.
// 2: Display message only when "Ability Enabled" is enabled.
// --
// Keywords:
// "none"/"off" - 0
// "hit" - 1
// "ability" - 2
// "both"/"all"/"hit,ability" - 3
"Ability Message"			"0"

// Check line-of-sight when the Mutant Tank uses its abilities.
// Note: This setting can be overridden for specific players.
// --
// Minimum: 0
// Maximum: 5
// --
// 0: OFF
// 1: Check if there is a solid object between the Mutant Tank and survivors.
// 2: Option 1 + Check if the Mutant Tank is looking toward the survivors.
// 3: Option 1 + Check if the Mutant Tank is looking away from the survivors.
// 4: Option 1 + Check if the survivors are looking toward the Mutant Tank.
// 5: Option 1 + Check if the survivors are looking away from the Mutant Tank.
"Ability Sight"				"0"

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
"Ammo Chance"				"33.3"

// The cooldown for the Mutant Tank's hit ability.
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
"Ammo Cooldown"				"0"

// The Mutant Tank takes this amount of ammunition from survivors.
// Note: This setting can be overridden for specific players.
// --
// Minimum: 0
// Maximum: 100
"Ammo Count"				"0"

// Enable the Mutant Tank's claw/rock attack.
// Note: This setting does not need the "Ability Enabled" setting to be set to "1".
// Note: This setting can be overridden for specific players.
// --
// 0/"disabled"/"false"/"off"/"no": OFF
// 1/"enabled"/"true"/"on"/"yes": ON
"Ammo Hit"				"0"

// The mode of the Mutant Tank's claw/rock attack.
// Note: This setting can be overridden for specific players.
// --
// 0: Both
// 1: Ability activates when the Mutant Tank hits a survivor.
// 2: Ability activates when the Mutant Tank is hit by a survivor.
// --
// Keywords:
// "both"/"all" - 0
// "tank"/"attack" - 1
// "survivor"/"hurt" - 2
"Ammo Hit Mode"				"0"

// The distance between a survivor and the Mutant Tank needed to trigger the ability.
// Note: This is ignored when the "Combo Ability" setting is set to "1".
// Note: This setting can be overridden for specific players.
// --
// Minimum: 1.0 (Closest)
// Maximum: 99999.0 (Farthest)
// --
// Keywords:
// "closest" - 1.0 range
// "farthest" - 99999.0 range
"Ammo Range"				"150.0"

// The Mutant Tank has this many chances out of 100.0% to trigger the range ability.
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
"Ammo Range Chance"			"15.0"

// The cooldown for the Mutant Tank's range ability.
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
"Ammo Range Cooldown"			"0"

// The Mutant Tank takes this type of ammunition from survivors.
// Note: This setting can be overridden for specific players.
// --
// Add up numbers together for different results.
// --
// Minimum: 0
// Maximum: 3
// --
// 0 OR 3: All types of ammunition.
// 1: Magazine (Clip)
// 2: Reserved (Ammo)
"Ammo Type"				"3"
```

# Example Format/Usage
```
"Mutant Tanks"
{
	"Tank #4"
	{
		"Ammo Ability"
		{
			"Human Ability"				"1"
			"Human Ammo"				"2"
			"Human Cooldown"			"120"
			"Ability Enabled"			"1"
			"Ability Effect"			"7"
			"Ability Message"			"1"
			"Ammo Chance"				"33.3"
			"Ammo Count"				"0"
			"Ammo Hit"				"1"
			"Ammo Hit Mode"				"0"
			"Ammo Range"				"150.0"
			"Ammo Range Chance"			"15.0"
		}
	}
}
```

# Tips/Strategies
## General
Make sure there's a nearby ammo pile or gun your team can run back to incase the Mutant takes your ammo. Take turns running back and forth so the tank doesn’t follow your team back to your only source of ammo.

Use any guns you can find if the ammo for your primary gets taken. Pistols and Melee can only get you so far without taking too much lethal damage.
## Solo
Let the bots take the damage for you and stay at a safe distance so the Mutant doesn't take your ammo away regardless of how far away you are.

IF not immune to fire, Burn it with a gas can or molotovs and beeline it for a safe distance as he burns to death.

## Multiplayer
Let your teammates know of ammo piles or stashes of guns that are nearby. It'll make a big difference in the long run against a Mutant with this ability.

Grab the tank's attention if someone that got their ammo taken away is being chased. It'll give that person a chance to run for ammo or a new gun and bring more firepower to the fight.

Magnums and Fast swinging melees are your best options when fighting if your ammo gets taken and there's no ammo piles or guns nearby. You can still do a decent amount of damage albeit the fight will last a little longer.

## Ability Combination(s) Warning
Fast. Lets the Mutant close in, take away your ammo, incapacitate you then find a new survivor to do the exact same in seconds.

Enforce. The Mutant can force survivors to hold their empty guns, making them useless and an easy target.

Gravity. Either pulls you in or pushes you into a corner. Easy targets as survivors have major difficulties moving anywhere.