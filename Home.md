# Documentation

## CharacterSheet

Everything is tied together in the SilverNeedle.Characters.CharacterSheet class. This ties all the various components together. An early implementation had this doing a lot more than was appropriate in the early stages. As that has been stripped out the goal is that the CharacterSheet is a giant container holding onto all the various other attributes that define a character. 

Downside is it is a heavy handed way of keeping a complex object together. Many actions are dependent on this to implement their behaviors. The plus side is because the cross-referencing is so complex, making one class essential in charge of where things lives ensures that various behaviors can get access to everything they need.

An example of the complexity of interlocking systems is something like how AbilityScores contribute to so many different aspects of the stats in a character. Or how do manage inventory, with offensive abilities, or defensive stats like armor class. 

Inside the CharacterSheet are more specialized classes for dealing with specific sets of attributes. AbilityScores, SkillRanks, OffenseStats, DefenseStats, and Inventory being prime examples.

## Stats and StatTrackers

Because values can be modified from so many sources. (Take a feat with +2, this race has this bonus, ability score goes up increase your skill) stats require a level of computation to assemble the character. 

TODO: Fill in examples, because off the top of my head. It's kind of complicated but works well

## Money and Currency

There is support for the various common fantasy currency scheme in the system. 1000 copper > 100 silver > 10 gold > 1 platinum.

This is done by basing all value stats off of copper to avoid any weirdness with floating point math. This will work well for the items valuations. 

Simple strings can be parsed into coins or value by the following:

    using SilverNeedle.Treasure;
    "20gp".ToCoins(); //Returns CoinBase (GoldPieces)
    "20gp".ToCoinValue();  //return 2000

