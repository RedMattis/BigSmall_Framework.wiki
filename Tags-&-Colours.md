# Colours

There are in general 2 setups based on whether you want to use a "subtag" or a global one (each pawn has 3 "global custom" colours.

## Global Colours

Use this type of structure (if making a shared def).

The exact defs below also exist and can be used if you just want a custom colour without anything complicated.

```xml
  <BigAndSmall.ColorSettingDef>
    <defName>BS_CustomGlobalA</defName>
    <color>
      <triggers><li>CustomColorAIsSet</li></triggers>
      <customColorA>(1,0,0)</customColorA>
    </color>
  </BigAndSmall.ColorSettingDef>

  <BigAndSmall.ColorSettingDef>
    <defName>BS_CustomGlobalB</defName>
    <color>
      <triggers><li>CustomColorBIsSet</li></triggers>
      <customColorB>(0,1,0)</customColorB>
    </color>
  </BigAndSmall.ColorSettingDef>

  <BigAndSmall.ColorSettingDef>
    <defName>BS_CustomGlobalC</defName>
    <color>
      <triggers><li>CustomColorCIsSet</li></triggers>
      <customColorC>(0,0,1)</customColorC>
    </color>
  </BigAndSmall.ColorSettingDef>
```
Here is an example snippet of how it can look in your material:
```xml
<colorA>
  <ideologyColor>true</ideologyColor>
  <altDefs><li>BS_CustomGlobalA</li></altDefs>
  <altsLate>
    <li>
      <triggers><li>HasForcedHairColorGene</li></triggers>
      <hairColor>true</hairColor>
    </li>
  </altsLate>
</colorA>
```
In the case of the above ColorA would be either...

1. The (shared) `Custom Global Color A`, if set. (referencing the xml above)
2. Forced Hair color (if such exists)
3. Ideology color.
   1. fallback on faction colour.

## Tagged Colours

```xml
<alts>
  <li>
    <customTagGraphicIsSet>
      <tag><BS_TailGraphics/></tag>
      <colorA>true</colorA>
    </customTagGraphicIsSet>
    <customClrTagA><BS_TailGraphics/></customClrTagA>
  </li>
</alts>
```
Adding the tag to something (the mod searches genes, hediffs, factions, etc., as mentioned)
```xml
<modExtensions>
  <li Class="BigAndSmall.HasCustomizableGraphics">
    <tag><BS_TailGraphics/></tag>
    <colorA>true</colorA>
    <colorB>true</colorB>
  </li>
</modExtensions>
```
If you want to give the custom tag a clean name you can do something like this:
```xml
<BigAndSmall.FlagStringData>
  <defName>BS_TailGraphics</defName>
  <label>tail</label>
  <flags>
    <BS_TailGraphics/>
  </flags>
</BigAndSmall.FlagStringData>
```