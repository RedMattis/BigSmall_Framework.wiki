## Pawn Extension's Pawn diet setting.
This is a [PawnExtension](https://github.com/RedMattis/BigSmall_Framework/wiki/PawnExtension-General) attribute

It sets which diet a pawn should have. If there are multiple PawnExtensions with different diets they will be combined. Note that the Big and Small Framework has a few included already. Notably `BS_Carnivore`, `BS_Herbivore`.

`pawnDietRacialOverride` if set o true will make the diet override a "racial" pawn diet.

```xml
<pawnDiet>BS_EverythingAndFuel</pawnDiet>
<pawnDietRacialOverride>true</pawnDietRacialOverride>
```

## Pawn Diet Def
A pawn diet def can be defined to control what a pawn can eat. It is mostly a set of filters, so see the general filter instructions for how to set those up.

For something like a carnivore diet it can be as simple as this:

```xml
<BigAndSmall.PawnDiet>
  <defName>BS_Carnivore</defName>
  <alwaysAcceptProcessed>true</alwaysAcceptProcessed>
  <alwaysAcceptNonIngestible>true</alwaysAcceptNonIngestible>
  <alwaysAcceptNutrientPaste>true</alwaysAcceptNutrientPaste>
  <foodCategory>Carnivore</foodCategory>
</BigAndSmall.PawnDiet>
```

While more complex diet may look more like

```xml
<BigAndSmall.PawnDiet>
  <defName>BS_ChemRobotDiet</defName>
  <!-- Don't accept drugs unless white-listed.-->
  <alwaysAcceptProcessed>false</alwaysAcceptProcessed>
  <alwaysAcceptNonIngestible>true</alwaysAcceptNonIngestible>
  <alwaysAcceptNutrientPaste>false</alwaysAcceptNutrientPaste>

  <foodFilters>
    <whitelist>
      <!-- <li>BS_AndroidFuel</li> -->
    </whitelist>
  </foodFilters>
  <newFoodCategoryFilters>
    <!-- Also ONLY the listed... -->
    <whitelist>
      <li>BS_ChemfuelLike</li>
    </whitelist>
  </newFoodCategoryFilters>
</BigAndSmall.PawnDiet>
```

## New Food Categories
If you need to declare a new category of food, you may create a `NewfoodCategory` Def. This is most useful if you're creating ingestible which regular humans and animals cannot consume. For example food for androids, rock people, etc.

For most other cases Ludeon's Food Tags are usually sufficient.

Here is an example:

```xml
<BigAndSmall.NewFoodCategory>
  <defName>BS_ChemfuelLike</defName>
  <foodDefs>
    <li>BS_AndroidFuel</li>
  </foodDefs>
  <!--The setting makes pawns unable to eat the new type of food by default.-->
  <allowByDefault>false</allowByDefault>
  <filterListFor>
    <!-- The preferred way is to use a DietFilter targeting this, but this can instead be patched into for easy compatibility for other modders. -->
    <pawnThingsDefs>
      <acceptlist/>
    </pawnThingsDefs>
    <geneDefs>
      <acceptlist/>
    </geneDefs>
  </filterListFor>
</BigAndSmall.NewFoodCategory>
```

## I want to Eat Wood!
And you can. One common solution used by mods is to patch a nutritional value unto wooden logs or chemfuel (or use a Harmony patch; safer, more controllable, but less performant complex). You can then combine that with a `BigAndSmall.NewFoodCategory` to stop others from eating it.

However if you can fit it into your lore I'd suggest using derived items like "wood-grain meals" or something. That way you don't run the risk of similar mods with different design intents clashing with you.

[Source Code](https://github.com/RedMattis/BigSmall_Framework/tree/main/1.6/Base/Source/BigSmallFramework/Diet)