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

## Trait Filters
Filters traits from pawns.
```xml
<traitFilters>
  <blacklist>
    <li>Wimp</li>
    <li>BodyPurist</li>
  </blacklist>
</traitFilters>
```

## Hediff Filters
Filters hediffs

```xml
<hediffFilters>
  <banlist>
    <li>Flu</li>
    <li MayRequire="vanillaracesexpanded.fungoid">VRE_GeneInfection</li>
  </banlist>
</hediffFilters>
```

## Hair Filters
Made to filter hair. Not yet fully implemented.

```xml
<!-- No example exists yet.-->
<hairFilters />
```

## Surgery Filters
Filters surgery operation. The Allowlist is especially useful for adding surgeries otherwise not available when used on a Race Hediff.

```xml
<surgeryRecipes>
  <blacklist>
    <li>InstallNaturalLiver</li>
    <li>InstallNaturalLung</li>
    <li>InstallNaturalKidney</li>
    <li>InstallNaturalHeart</li>
    <li MayRequire="Ludeon.RimWorld.Royalty">InstallStoneskinGland</li>
    <li MayRequire="Ludeon.RimWorld.Royalty">InstallArmorskinGland</li>
    <li MayRequire="Ludeon.RimWorld.Royalty">InstallToughskinGland</li>
    <li MayRequire="RedMattis.BigSmall.SimpleAndroids">BS_AndroidConversion</li>
  </blacklist>
  <allowlist>
    <li>BS_RepairAndroidBrain</li>
    <li>BS_RepairAndroidReactor</li>
    <li>BS_RepairAndroidOrgan</li>
    <li>BS_RepairAndroidMinorOrganPart</li>
    <li>BS_RepairAndroidPart</li>
    <li>BS_RepairAndroidPartSmall</li>
  </allowlist>
</surgeryRecipes>
```

## Null thoughts
Anything on this list will be set to supress the thought, similar to how traits/genes disable thoughts in vanilla.

```xml
<nullsThoughts>
  <li>Pain</li>
</nullsThoughts>
```