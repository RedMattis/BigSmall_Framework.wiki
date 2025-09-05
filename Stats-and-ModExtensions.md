# StatDefs 
You can change a variety of behaviour by simply changing StatDefs such as `SM_BodySizeOffset` which will make a pawn larger and stronger, but also hungrier. Or `SM_Cosmetic_BodySizeOffset` for a cosmetic version.

The file linked in the header contains a number of other StatDefs such as `SM_BulletDmgMult` which reduces how much damage you take from small-piercing projectiles (and to a lesser degree stabs from spears and arrows).

[StatDefs XML](https://github.com/RedMattis/BigSmall_Framework/blob/main/1.5/Common/Defs/StatDefs.xml)

# PawnExtension
The PawnExtension can be applied to Traits, Genes, and Hediffs, and contains a large part of the Big & Small Framework's fancies features.

If you for example want to make a bionic, gene, or race which cannot get "disfigured" you can set preventDisfigurement in a ModExtension tagged with it's class:

```xml
<modExtensions>
  <li Class="BigAndSmall.PawnExtension">
    <preventDisfigurement>true</preventDisfigurement>`
  </li>
</modExtensions>
```

[PawnExtension source](https://github.com/RedMattis/BigSmall_Framework/blob/main/1.6/Main/Source/BetterPrerequisites/ModExtensions/PawnExtension.cs)

# PawnKindExtension
This is a small extension which lets you modify pawnkinds in a few way. For example give them extra psylink levels, genes, and so on.

[PawnKindExtension source](https://github.com/RedMattis/BigSmall_Framework/blob/main/1.5/Main/Source/BetterPrerequisites/ModExtensions/PawnKindExtension.cs)

# XenotypeExtension
Mostly relevant of you have a xenotype you want to always spawn in as a particular race, or if you are setting up morphs such as insect castes or were-creatures.

[XenotypeExtension source](https://github.com/RedMattis/BigSmall_Framework/blob/main/1.5/Main/Source/BetterPrerequisites/ModExtensions/XenotypeExtension.cs)

# Other
There are a few other extensions, such as the extension for pilotable pawns. The best way to figure them out is to track down their associated gene and see how they are set up.

