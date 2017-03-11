# Documentation

## Money and Currency

There is support for the various common fantasy currency scheme in the system. 1000 copper > 100 silver > 10 gold > 1 platinum.

This is done by basing all value stats off of copper to avoid any weirdness with floating point math. This will work well for the items valuations. 

Simple strings can be parsed into coins or value by the following:

    using SilverNeedle.Treasure;
    "20gp".ToCoins(); //Returns CoinBase (GoldPieces)
    "20gp".ToCoinValue();  //return 2000
