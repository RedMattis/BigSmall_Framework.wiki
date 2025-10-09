## Trait icon
This completely optional (and slightly confusingly named) entry can be set to an icon. If so, it will display the PawnRenderNode's description and icon in the Custom Race UI.

## Body Paths
Used to change the textures of the pawn's body. This is very useful for custom races since it is an easy way to give them new textures.
```xml
<bodyPaths>
  <Body_Female>Pawns/Commando/Naked_Female</Body_Female>
  <Body_Male>Pawns/Commando/Naked_Male</Body_Male>
</bodyPaths>
```

## Head Paths
Same idea as the above.

```xml
<headPaths>
  <Female>Pawns/Commando/Female_Average_Normal</Female>
  <Male>Pawns/Commando/Male_Average_Normal</Male>
</headPaths>
```

## Body Types
Lets you set the body type to be used by a pawn based on its gender and age state. For example, the following would make any male human use the BB body while females would use the hulk.

```xml
<bodyTypes>
  <FemaleBB>Male,Adult</FemaleBB>
  <Hulk>Male,Adult</FemaleBB>
</bodyTypes>
```

## Body Material
Set the material of the body of the pawn.

```xml
<bodyMaterial>
  <shader>CutoutComplex</shader>
  <overrideDesiccated>false</overrideDesiccated>
  <colorA>
    <hairColor>true</hairColor>
    <alts>
      <li>
        <triggers><li>Dead</li></triggers>
        <color>(0.2,0.05,0)</color>
      </li>
    </alts>
  </colorA>
</bodyMaterial>
```

## Head Material
`headMaterial` is identical to the above, but for the head.

## Apparent Gender
Lets you make a pawn render as a specific gender regardless of their actual gender.

Alternatively `invertApparentGender` can be used to instead invert what gender they will render as.
```xml
<apparentGender>Female</apparentGender>
```


## Remove Tattoos
`removeTattoos` lets you remove tattoos on the pawn.

## Forced Rot Draw Mode
Lets you force a pawn to render in a rotten or skeletal state.

```xml
<li Class="BigAndSmall.PawnExtension">
  <forcedRotDrawMode>Dessicated</forcedRotDrawMode>
  <isUnliving>true</isUnliving>
  <bleedRate>0</bleedRate>
</li>
```

## Body Pos Offset
Offsets the pawn's body up or down by this amount. Very useful for making sure your pawns have their feet- er, hips planted on the tile.

`bodyPosOffset`
## Head Pos multiplier
Offsets the head up or down relative to the body.

_Technically_ this is an offset to a multiplier.

`headPosMultiplier`

## Render Atlas Cache Off
Turns off atlas caching on the pawn. If your pawn has graphics that stick out significantly setting this will prevent them from being cropped

```xml
<renderCacheOff>true</renderCacheOff>
```

## Head Scaling Control
`preventHeadScaling`
Prevents head-scaling/offsets from sources other than the pawn's general size.

`bodyConstantHeadScale`
Prevents auto-scaling the pawn's head from changing body-size sources (other than explicit headscale).
This means large pawns won't get slightly smaller heads, and small ones won't get a chibi-head.

Basically a more specific version of the above.

`bodyConstantHeadScaleBigOnly`
Same as above, but permits the head to be made larger.

`preventHeadScalingFactor` and `preventHeadOffsetFactor` are similar to the above, but does it by a factor instead.

## hideHumanlikeRenderNodes
Disable render nodes flagged as humanlike.

For example, this is used on sapient animals to prevent rendering gene graphics on them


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


