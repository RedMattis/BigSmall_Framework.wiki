# GlobalSettings

Features in the Big & Small frameworks can be enabled by sub-mods by providing a configuration def:
```xml
<Defs>
  <BigAndSmall.GlobalSettings>
    <defName>(Unique def name)</defName>
    <enabledFeatures>
      <li>SapientAnimals</li>
      <li>SapientMechanoids</li>
    </enabledFeatures>
  </BigAndSmall.GlobalSettings>
</Defs>
```

## Sapient Animals

This feature generates a ThingDef for each animal PawnKind on startup, with the animal's defName prefixed by "HL_".

These pawn types act as entirely normal humanlike pawns, but with custom render trees making them appear as animals and a hediff potentially restricting manipulation and job types.

### Genes
While they can still have genes, most genes will not have any visual impact. However an exception exist for Hair color genes, which will set the color of the animal.

## Sapient Mechanoids

Similar to Sapient Animals, this feature generates a "HL_" ThingDef for each type of mechanoid.