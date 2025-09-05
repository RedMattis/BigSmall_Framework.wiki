# Babies

## Baby birth count
How many babies the pawn will birth. Each list entry is one random outcome of equal weigh.

Combining it with "sizeByAgeMult" is a good idea to shrink down the babies and make their size more plausible for the mother.

It his highly advised to combine large baby counts with "Baby Start Age". A mother will NOT have time to feed over half a dozen babies.

```xml
<babyBirthCount>
  <li>1</li>
  <li>2</li>
  <li>2</li>
  <li>3</li>
</babyBirthCount>
<sizeByAgeMult>
  <points>
    <li>(3, 0.75)</li>
    <li>(8, 1)</li>
  </points>
</sizeByAgeMult>
```

## Baby Start Age
Controls what biological (not chronical) age the baby starts at.

Setting this to 3 or 10 is a good way to handle races with newborn which a more capable than human babies. 

**If making robots** it is advisable to set this to **20** or more. RimWorld (especially modded) can behave a bit strange if you try to make a 0-year colonist behave as an adult.

```xml
<babyStartAge>20</babyStartAge>
```

# Pregnancy Speed
Speeds up pregnancy. Mostly for genes since custom races can simply define the pregnancy time in their ThingDef.

```xml
<pregnancySpeedMultiplier>2.25</pregnancySpeedMultiplier>
```