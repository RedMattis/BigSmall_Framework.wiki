# PawnExtension Filters

## Conditionals
Conditionals can be used to trigger the activation of a **gene** if this PawnExtension is on it.

`invert` can be used to invert the condition.

```xml
<conditionals>
  <li Class="BigAndSmall.ConditionalStatAffecter_PsychicSensitivityNormal" />
</conditionals>
```

## ThingDef Swap (Race Swap)
When found/activated this may try to swap the thing of a pawn into the supplied ThingDef or a hybrid version if one exists.

`forceThingDefSwap` can be defined if you want to force the change and not let pre-existing races or hybrids interfere.

```xml
<thingDefSwap>BS_Centaur</thingDefSwap>
```xml

## Apply Hediff to Body
Applies a Hediff to the pawn. It can contain conditions.

The below example applies a vacuum insulating condition if the pawn is in vacuum.

```xml
<applyBodyHediff>
  <li>
    <hediff>BS_VacuumInsulation</hediff>
    <conditionals>
      <li Class="BigAndSmall.ConditionalStatAffecter_InVacuum"/>
    </conditionals>
  </li>
</applyBodyHediff>
```

## Apply Hediff to Part
Similar to the above, but specifies a part to add it to.
```xml
<applyPartHediff>
  <li>
    <hediff>BS_Talons</hediff>
    <bodyparts>
      <!--So it can add up to 6 sets of talons.-->
      <li>Hand</li>
      <li>Hand</li>
      <li>Hand</li>
      <li>Hand</li>
      <li>Hand</li>
      <li>Hand</li>
    </bodyparts>
  </li>
</applyPartHediff>
```

## Null thoughts
Anything on this list will be set to supress the thought, similar to how traits/genes disable thoughts in vanilla.

```xml
<nullsThoughts>
  <li>Pain</li>
</nullsThoughts>
```

## Can wield things
If disable the pawn won't be able to use tools or weapons.

```xml
<canWieldThings>false</canWieldThings>
```

## Aptitudes
Modifies the base-skill of a pawn.

```xml
<aptitudes>
  <Cooking>5</Cooking>
  <Crafting>4</Crafting>
</aptitudes>
```

## Force Gender
Forces the gender of a pawn.

See also Apparent Gender (WIP, link)

`ignoreForceGender` can be used to override it if you for example have a temporary transformation that should change their gender. (This is used by the Hermaphromorph gene)

```xml
<forceGender>Female</forceGender>
```

## Pawn diet
Sets which diet a pawn should have. If there are multiple PawnExtensions with different diets they will be combined

_(WIP explain this when the proper diet section is done)_

`pawnDietRacialOverride` if set o true will make the diet override a "racial" pawn diet.

_(note: this should probably have its own section)_
```xml
<pawnDiet>BS_EverythingAndFuel</pawnDiet>
<pawnDietRacialOverride>true</pawnDietRacialOverride>
```

## Force Unarmed
Pawn will only us unarmed, natural, or bionic melee attacks.

```xml
<forceUnarmed>true</forceUnarmed>
```

## Disable Facial Animations
Disables facial animations from Nal's Facial Animation mod on this pawn.

Useful if you have a custom head.

```xml
<disableFacialAnimations>true</disableFacialAnimations>
```

## Disable Facial Animations++
Let you disable specific facial animation features. For example the below example will show only the head and brows.

Note: Nal's mod will still yeet the actual custom head you define, so you may need to apply graphics via other nodes.

```xml
<facialDisabler>
  <headName>retain</headName>
  <browName>retain</browName>
</facialDisabler>
```

## Frequent Update
Not a filter or forced condition, but mentioned here because of its relevance to them

This node will make the pawn update more often. This is useful if you have filters that need to evaluate every now and then, such as adding hediffs based on the severity of how drunk the pawn is.

Note: Adding or removing a hediff will already force updates, so no need to add it unless you need to check state data like severity or time of day.

```xml
<frequentUpdate>true</frequentUpdate>
```

## Gene Filters 
Filters a gene on a pawn. Especially useful for races. To prevent genes entirely you can specify an empty whitelist.

The similar `activeGeneFilters` which works identically, but instead of removing it disables the gene.

You may also filter by tag or category using `geneCategoryFilters`, `geneTagFilters`, `activeGeneCategoryFilters`, `activeGeneTagFilters`

```xml
<geneFilters>
  <blacklist>
    <li MayRequire="Ludeon.Rimworld.Biotech">Body_Fat</li>
  </blacklist>
</geneFilters>
```

# Race Hediff Specific (PawnExtension)
These filters are designed for use on the race-hediff of a pawn.

They may or may not work as expected if used on other things.
## Forced Hediffs 
A simpler version of the "apply body hediff". Mostly intended to be used by races.

Will keep reapplying the hediff if it gets removed, so take care not to get it into an infinite loop with something that removes hediffs.

If the PawnExtension that adds it gets removed the hediff gets removed as well

```xml
<forcedHediffs><li>BS_RobotNonSapient</li></forcedHediffs>
```

## Forced Traits
Force-adds a trait to the pawn. Intended to be used by races.

```xml
<forcedTraits><li>Tough</li></forcedTraits >
```

## Forced Endogenes
Force-adds a endo-gene to the pawn. Intended to be used by races.

```xml
<forcedEndogenes><li>Robust</li></forcedEndogenes >
```

## Immutable Endogenes
Force-adds a endo-gene to the pawn, if a clashing gene would overwrite the gene it gets removed instead. Intended to be used by races.

```xml
<immutableEndogenes><li>Nose_Pig</li></immutableEndogenes >
```

## Forced Xenogenes
Force-adds a xeno-gene to the pawn. Intended to be used by races.

```xml
<forcedXenogenes><li>FireSpew</li></forcedXenogenes >
```

