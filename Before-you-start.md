This is a collection of useful tidbits and gotchas worth reading before you start making a race. At least read the gotchas and pitfalls section.

## There is no shame in copying
Look at how other races, genes, and similar features are set up in other mods. The best way to learn how to create a race is to look at someone doing something similar.

## Gotchas and pitfalls
This lists some common issues and problems to watch out for.

### Age of newly created robots
RimWorld is very hard-coded when it comes to ages in a number of places, and other mods often check ages directly when figuring out their behaviour. For this reason it is best not to give robots a **biological** age of 0.

If you spawn your robots at age 20  or more you will make your life a lot easier. You can set the **babyStartAge** to 20 to instantly age them up to 20 if something would otherwise try to spawn them as babies.