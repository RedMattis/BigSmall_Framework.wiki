`modExtensions` is a special xml entry that can be added to most entries in RimWorld. The modExtensions mentioned here and in other places are added as list items "li" to this entry. When added in the right place they will be picked up and used by this framework.

# PawnExtension
The PawnExtension can be applied to Traits, Genes, Hediffs, PawnKinds, ThingDefs (E.g. "Human", "AnimeWaifu_png", "Militor"), and Royalty-style Ranks, and contains a large part of the Big & Small Framework's features.

Sometimes the order matters. PawnExtensions on (non-race) hediffs take priority over others when there is a conflict. The `priority` value can be set to override this.

If you for example want to make a bionic, gene, or race which cannot get "disfigured" you can set preventDisfigurement in a ModExtension tagged with it's class:

```xml
<modExtensions>
  <li Class="BigAndSmall.PawnExtension">
    <preventDisfigurement>true</preventDisfigurement>`
  </li>
</modExtensions>
```

[PawnExtension source](https://github.com/RedMattis/BigSmall_Framework/blob/main/1.6/Base/Source/BigSmallFramework/ModExtensions/PawnExtension.cs)

# PawnKindExtension
This is a small extension which lets you modify pawnkinds in a few way. For example give them extra psylink levels, genes, and so on.

[PawnKindExtension source](https://github.com/RedMattis/BigSmall_Framework/blob/main/1.6/Base/Source/BigSmallFramework/ModExtensions/PawnKindExtension.cs)

# XenotypeExtension
Mostly relevant if you have a xenotype you want to always spawn in as a particular race, or if you are setting up morphs such as insect castes or were-creatures.

[XenotypeExtension source](https://github.com/RedMattis/BigSmall_Framework/blob/main/1.6/Base/Source/BigSmallFramework/ModExtensions/XenotypeExtension.cs)

# Other
There are a few other extensions, such as the extension for pilotable pawns. The best way to figure them out is to track down their associated gene and see how they are set up.

