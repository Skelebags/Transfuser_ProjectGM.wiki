Character Components:

Stats: Stored as a line of numeric values in a string.

Strength (Str): Determines hit chance and damage with strength-based weapons and abilities. Also improves the success rate of moving environmental objects via “Shove.” Determines the minimum damage Defence can reduce damage to.

Dexterity (Dex): Determines hit chance and damage with dexterity based weapons and abilities. Also improves the chance to resist damage from traps and environmental effects such as fire.

Intelligence (Int): Determines hit chance and damage of magic-based weapons and spells. Also grants a passive critical hit chance bonus to non-intelligence based weapons. Improves enemy data granted by the “inspect” action.

Stamina (Sta): Determines stamina limit, which determines how long the character can continue to perform actions before becoming Exhausted.

Luck(Lk): Grants a passive bonus to all critical hit chances and save percentages. Also affects loot rolls for the entire party.

Health (HP): Ability to soak damage.

Defence (Def): Passive damage resistance. Reduces damage by a fixed amount to a minimum inversely proportional to the character’s Str characteristic.

Evasion (Eva): Percentage chance to negate any given instance of damage.

Characteristics:
Saved as strings and/or tags.

Name: Randomly generated based on race and/or gender
Race: Grants passive ability, slightly affects starting stats, affects appearance and name, and occasionally grants proficiencies.
Appearance: A list of textures and/or socketed appearance items that define the character’s model.
Gender: Affects appearance options (hair, decorations etc) and some dialogue and/or description terminology.
Proficiencies: Gear usable by the character. Granted primarily by class but occasionally by race or other factors.
Classes and level: Name of class plus current level and xp total. Used to find data in class data. Can contain multiple entries if multiclassing.
Inventory: A list of all items the character is currently carrying and/or equipped with. Makes saving the game easy.

Abilities: Inherited from class, race, weapons and other sources. Stored locally in character block to allow for easier organisation.
