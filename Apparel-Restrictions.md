When creating races whether using genes or not you often want to limit what they can wear for a number of reasons.

For example if you're using a custom body-shape you might want to only permit clothing you have art for, or perhaps you are making a hulking monster that can only wear belts and headgear?

## `ApparelRestriction`
This is a property on the PawnExtension. What follows here is a snippet from the NekoHarpy Sample Mod.

As with most PawnExtension nodes you can have several PawnExtensions on the same character without issues. A character could combine apparel restriction racial properties with those of genes for example.

```xml
<apparelRestrictions>
<tags>
  <allowlist>
    <li>Warcasket</li>
    <li>Barbarian</li>
  </allowlist>
</tags>
<apparelLayers>
  <blacklist>
    <!-- Nekoharpies can't fit inside power armor! -->
    <li>Shell</li>
  </blacklist>
</apparelLayers>
<bodyPartGroups>
  <blacklist>
    <li>FullHead</li>
  </blacklist>
</bodyPartGroups>
```

## Quick-options
You can declare `<noClothes>true</noClothes>`, `noArmor`, `absolutelyNothing` or `exceptNudistFriendly` as quick ways to prevent wide categories of apparel.

Apparel excluded via the quick options can be overriden with "allowlists" if you need to get specific items through.

## Filter
You can filter apparel based on `tags`, `apparelLayers`, and `bodyPartGroups`.

If you absolutely don't want a particular apparel to be used, put it in the "banlist" since this will prevent the setting being overridden by genes or hediffs.

If an apparel item fails filtering the player will be informed when trying to equip the item. It will also be automatically removed from the pawn.

If a raider should happen to somehow still spawn with the item it will get deleted silently, while player-controlled pawns will drop it on the floor.

See [Blacklisting and Whitelisting](https://github.com/RedMattis/BigSmall_Framework/wiki/Blacklisting-and-Whitelisting-via-filter-lists) for an explanation on filters.

## Apparel without the proper tags
If a piece of apparel lacks the tags you want then it is easy to patch it onto them with an "Always Success" patch like the below.

Example of safely adding a new "BS_RoyalAndIdeologyHats" tag to apparel without them.
```xml
  <Operation Class="PatchOperationAdd">
  <success>Always</success>
  <xpath>Defs/ThingDef[defName="Apparel_CrownStellic" or defName="Apparel_Crown" or defName="Apparel_Tailcap" or defName="Apparel_VisageMask"]/apparel[not(tags)]</xpath>
  <value>
    <tags/>
  </value>
</Operation>

<Operation Class="PatchOperationAdd">
  <success>Always</success>
  <xpath>Defs/ThingDef[defName="Apparel_CrownStellic" or defName="Apparel_Crown" or defName="Apparel_Tailcap" or defName="Apparel_VisageMask"]/apparel/tags</xpath>
  <value>
    <li>BS_RoyalAndIdeologyHats</li>
  </value>
</Operation>
```