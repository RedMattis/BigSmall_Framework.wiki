# What are morphs?
Morphs are changes which activate when a certain trigger is met.

For example turning into a werewolf at night, or setting up an insect-like caste system where offspring might be born as workers, warrior, or royal bugs.

The framework essentially has two varieties.

## Auto-generated morphs
The framework can auto-generate a simple type of gene-morphs of the variety used by [Big & Small Xeno Insectoid Hive](https://steamcommunity.com/sharedfiles/filedetails/3328812977).

This type of morph does not necessarily even require touching XML beyond adding genes to your xenotypes. In fact when enabled morph genes can be set up in-game.

For this type of morph there are genes which declare the trigger for a "directional" morph, and genes which target a xenotype for one of those directions.

### Xeno Princess Example
The `Xeno princess` has the `Xeno Queen Metamorph`. This is a "forward" morph.
The forward morph has two metamorph trigger. `Morph pregnant (+)` and  `Morph adult (+)`. If the Princess is BOTH adult and pregnant they will morph into a `Xeno Queen` next time the morph is checked.

The Princess also has the "retromorphs" `Xeno Alate retromorph` and `Xeno Nymph retromorph`. As well as `Morph Preteen (-)`
If the xeno princess becomes YOUNGER than teen she will morph into either a nymph or alate.

In practice this means that children of the princess (or more plausibly xeno queen) will retromorph into alate or nymph.

The chance of specific morphs triggering as well as locking morphs to genders can be set via a fully optional extension on the Xenotypes.

## Custom Morphs
Custom morphs require XML which goes into the PawnExtension. It is possible to set up this type of morph without needing Biotech.


### MorphTarget
Morphtargets essentially tell the system what you want to do when a morph is triggered.
Change their Thing-Race? Change genes or the xenotype? Apply Hediffs? Change traits?

The avilable properties as of writing at the following
```cs
public ThingDef raceThingDef = null;
public XenotypeDef xenotype;
public XenotypeDef fakeXenotype;
public List<HediffDef> hediffs;
public List<HediffToBodypart> hediffsToParts;
public List<GeneDef> endoGenes;
public List<GeneDef> xenoGenes;
public List<GeneDef> removeGenes;
public List<HediffDef> removeHediffs;
public List<TraitDef> addTraits;
public List<GeneticTraitData> addTraitsDegree;
public List<TraitDef> removeTraits;
```


### MorphSettings
Morph settings tell the system when to perform a morph. For custom morphs you likely want to set `isStandalone` to true. This means it will look only for morph targets on itself and will ignore the metamorph/retromorph behaviour

Beyond that you can set most types of triggers. Require certain hediffs, certain races, genes, ages, stat conditions (e.g. "the map light level is above 0.4"). and so forth.

If you need the system to frequently check for changes (e.g. map light level) set the `<requiresFrequentChecks>true</requiresFrequentChecks>`.

### Example
Apply the PawnExtension which B&S uses for most of its stuff can be applied to just about anything. (HediffDef, GeneDef, races, pawnkinds, royalty ranks...). You can have multiple of it on the same thing as well. 

Anyway... Let's go!
```xml
<modExtensions>
  <!-- This extension! Put it inside your Def of choice -->
  <li Class="BigAndSmall.PawnExtension">


    <!-- What triggers the morph -->
    <morphSettings>
      <!-- Means we're only triggering effects on ourselves instead of using the retro/metamorph system -->
      <isStandalone>true</isStandalone>

      <!-- Trigger the morph if the Malaria health condition is found -->
      <requiredHediffs>
        <li>Malaria</li>
      </requiredHediffs>

      <!-- ...and we're younger than 18 -->
      <morphUnderAge>18</morphUnderAge>

      <!-- ...and we don't already the thing we want to apply -->
      <disallowedHediffs>
        <li>RadioActiveMosquitoPowersYeah</li>
      </disallowedHediffs>
    </morphSettings>


    <!-- What happens when the morph triggers -->
    <morphTargets>
      <li>
        <!-- Remove malaria. This also prevents it constantly refiring even if didn't have the disallowedHediffs -->
        <removeHediffs>
          <li>Malaria</li>
        </removeHediffs>

        <!-- Add radioactive mosquito powers -->
        <hediffs>
          <li>RadioActiveMosquitoPowersYeah</li>
        </hediffs>

        <!-- Add a trait, because why not. Radioative mutant ninja mosquitos! -->
        <addTraits>
          <li>RadioactiveNinjaSomething</li>
        </addTraits>
      </li>
    </morphTargets>

  </li>
</modExtensions>
```

### WARNING
When setting up custom morphs ensure the triggers in your morph settings cannot re-trigger. Otherwise it will just keep trying to apply your morph.

For example if you set your character to gain a new hediff, (say: `improved mechanites`) if they got fiberous mechanites I'd suggest either removing the fiberous mechanites as part of the changes or make your morph settings exclude morphs if it already finds the `improved mechanites`.

## When to use morphs/transformations
Morphs are best used when you are making large changes to a character, especially permanent ones.

I personally do not use morphs for things like temporary "angelic/demonic/werewolf"-forms preferring to instead apply a temporary Hediff with a PawnExtension, because I did not feel like physically giving the angel/demon/werewolf wings or tails was needed.

That said the system certainly can do that, and I used to handle my own werewolves at one point in the past.

## Gene toggles
A special case worth mentioning.

Pawnextensions on genes can conditionally toggles genes on or off using the prerequisite system. If you have a genes that toggles on or off each night this might be a more light-weight system.

The prerequisite system can also be used to "chain" effects, and this was in fact how I made the first iteration of werewolves. It was dropped mostly because it got strange when children inherited only some of the "chained" genes. For something similar to Sanguophages which have genes dependent on a central gene (e.g. Hemogen User) this may be a very neat approach however.

The [Imphilee](https://steamcommunity.com/workshop/filedetails/?id=2990674516) while apparently no longer functional used said system. Most likely because of changes since rimwrold 1.5, but it could probably still be used as a reference.