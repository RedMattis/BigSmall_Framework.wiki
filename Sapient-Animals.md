# Configuration

Must be enabled by a sub-mod as described in [Framework Features](Framework-Features).

It can then be configured using the following XML:
```xml
<Defs>
  <BigAndSmall.HumanlikeAnimalSettings>
    <defName>(unique defname)</defName>
    <compWhitelist />
    <tabWhitelist />
    <modExtensionWhitelist />
    <renderTreeWhitelist />
    <hasHandsWildcards />
    <hasPoorHandsWildcards />
    <animalFamilySettings />
  </BigAndSmall.HumanlikeAnimalSettings>
</Defs>
```
### compWhitelist 
Specifies what comps can be inherited from the original Human or Animal ThingDefs:
```xml
<compWhitelist>
  <!-- By CompProps -->
  <li>RimWorld.CompProperties_HoldingPlatformTarget</li>

  <!-- By CompClasses -->
  <li>Verse.CompAttachBase</li>
</compWhitelist>
```
### tabWhitelist 
Configures what iTabs can be inherited from either Human or Animal base class.

### modExtensionWhitelist 
Configures what modExtensions can be inherited from either Human or Animal base class.

### renderTreeWhitelist
Allows overriding render trees for any ThingDefs names containing given values:
```xml
<renderTreeWhitelist>
  <li>
    <thingDefNames>
      <li>wolf</li>
    </thingDefNames>
    <renderTreeDefName>PawnRenderTreeDef</renderTreeDefName>
  <li>
</renderTreeWhitelist>
```

### hasHandsWildcards 
Anything that can plausibly manipulate things if given specialized tools qualify.
E.g. Elephants have trunks. Spiders have limbs and possibly web to assist, etc.
```xml
<hasHandsWildcards>
  <li>rat</li>
  <li>squirrel</li>
  <li>monkey</li>
</hasHandsWildcards>
```

### hasPoorHandsWildcards 
Generally the category for creatures that can just barely hold something without using their mouth:
```xml
<hasPoorHandsWildcards>
  <li>cat</li>
  <li>dragon</li>
  <li>wyvern</li>
</hasPoorHandsWildcards>
```
### animalFamilySettings 
Provides a way to configure common rommance tags for one or more animals based on wildcards or exact naming:
```xml
<animalFamilySettings>
  <li>
    <!-- Use members for wildcard. Member exact for exact matches only. -->
    <members>
      <li>snake</li>
      <li>python</li>
      <li>cobra</li>
      <li>serpent</li>
      <li>hydra</li>
    </members>
    <membersExact>
      <li>boa</li>
      <li>viper</li>
    </membersExact>
    <romanceTags>
      <Serpent>1.0</Serpent>
    </romanceTags>
  </li>
</animalFamilySettings>
```
Additionally, romance tags can by tagged with the following attributes:
* `Exclude` Makes all animals in the group be excluded from the given tag.
* `Factor` Makes the value act as a multiplicative factor instead of an offset.
* `Priority` Not currently implemented.