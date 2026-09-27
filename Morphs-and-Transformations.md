# What are morphs?
Morphs are changes which activate when a certain trigger is met.

The framework essentially has two varieties.

## Auto-generated morphs
The framework can auto-generate a simple type of gene-morphs of the variety used by [Big & Small Xeno Insectoid Hive](https://steamcommunity.com/sharedfiles/filedetails/3328812977).

This type of morph does not require touching C# code, instead there are genes which declare the trigger for a "directional" morph, and genes which target a xenotype for one of those directions.

### Xeno Princess Example
The `Xeno princess` has the `Xeno Queen Metamorph`. This is a "forward" morph.
The forward morph has two metamorph trigger. `Morph pregnant (+)` and  `Morph adult (+)`. If the Princess is BOTH adult and pregnant they will morph into a `Xeno Queen` next time the morph is checked.

The Princess also has the "retromorphs" `Xeno Alate retromorph` and `Xeno Nymph retromorph`. As well as `Morph Preteen (-)`
If the xeno princess becomes YOUNGER than teen she will morph into either a nymph or alate.

In practice this means that children of the princess (or more plausibly xeno queen) will retromorph into alate or nymph.

The chance of specific morphs triggering as well as locking morphs to genders can be set via a fully optional extension on the Xenotypes.

