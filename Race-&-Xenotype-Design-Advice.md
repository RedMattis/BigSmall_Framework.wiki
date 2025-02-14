_Okay, so an Astrates is strong enough to tear through armoured steel which requires about 100'000 PSI if we assume the 40K tanks are really poor quality. A regular human can muster about 100 PSI._

_In conclusion an Astartes should have "Melee-damage +100000 %", right? Astartes are pretty low tier compared to someone like Lord Marneus though!_

Actually. Vanilla's Archotech Arms are described as being able to tear Plasteel, and those are less deadly than a regular hammer. What is up with that? Is Tynan `Incapable of Math`?

# RimWorld is a World of Icons
This is a world where 5 rats are a lethal threat, cows are pushovers, and humans can go into a prolonged fist-fight against a berserk elephant.
![image](https://github.com/user-attachments/assets/c2e98ab6-cd22-4a74-aefb-92c5809d823f)
_(Source: Wikipedia commons)_

When it comes to RimWorlds mechanics _and_ art think of it as a **board-game** caricature of 'a simulation game'.

Think less of what something realistically does and more about the "feeling" you want it to evoke with the content of your mod.

# Gameplay
The first step when making anything is always to check how Ludeon does it. Find their data files and search them with a program like Visual Studio Code.

## Numerical Balance
* Space Marine? Hussars are "World of Icon" Space Marines, so reference and compare to them
* Making an extremely powerful Ultra-tech rail-gun? Compare it to the charge lance.
* WW2 rifle? Compare it to the Bolt-Action and Assault Rifle.

It can be tempting to do your theme "justice" by inflating numbers, but ultimately all this does is risk making content from vanilla RimWorld and other mods become irrelevant when your mod is active and make it harder for users to justify adding it to modpacks with those mods.

That's not to say Ludeon's balance is always spot on either, but it gives you somewhere to start.

## General Balance
Whatever you design try to add clear and relevant strengths and weaknesses.

* Vampires are powerful but fear ~~garlic~~ fire, and need blood to thrive.
* Genies are good crafters and researchers but suboptimal in other fields.
* Giants are powerful but hungry and their might combined with bad-tempered mood makes them risky to keep around.
* Grenades are powerful but prone to friendly fire.

Ideally you want a clear identity for your designs so players go "Oh, a genie! I needed a proper crafter!", or "An Ogre? Giant meat-wall with a club. Good.".

***

It is best to avoid **Jack of All Trades** designs for several reasons:

* Hard for players to gauge how to use them.
* Crowds out specialised options
* Harder to balance as a developer.
* Generally doesn't lend itself to interesting gameplay.

E.g. an industrial craftable 3-short burst rifle with a bayonet competes and may crowd out melee weapons, assault rifles, and battle rifles with little effort or thought from the player's end.

# Art
When making RimWorld art keep the idea of "Icon" and "Background" in mind. Important "Icons" should be easily identified while less important background should avoid distracting from the icons.

## Art Detail
Small objects och characters work best when kept simple. The important thing is to make them "pop" and be easily identifiable, and adding a lot of contrasting detail on a small objects often causes issues here.

Larger thing on the other hand can benefit from more detail if they are important enough that them standing out is a positive thing. (E.g. characters, over-sized weapons).

In game development the term "Texel Density" is often used and that thinking Applies for RimWorld as well: Basically the resolution and density of a texture should be relative to how large it will be viewed on the screen.

Hero assets like characters can afford more detail and contrasts while background should avoid it so that hero assets pop better.

## Art Texturing
The important thing when texturing is making the right things "pop" and stand out.

**Hero assets** like characters often have a fairly bold outline and sometimes inner black lines. Relatively speaking they can be quite detailed. Characters are important, and this makes them stand out.

**Buildings**, resources, and less important elements generally avoid inner black lines except to indicate holes in the object.

**Background** elements like grass and trees often have a background-blending faded outline if at all. Background elements shouldn't be confused for "icons" like characters or important buildings. Try to keep them muted.

## Art Scale
_Say you want to put **Godzilla** in the game, or a Zentradi for your mecha mod, should you make them 10-50x the size of a human?_

Rats in RimWorld are enormous and Cows are tiny. Don't try to scale things realistically. Think of them like icons.

***

For very **small** creatures like pixies I'd suggest not making them smaller than human babies, or taking Zelda-like approaches such as making them a ball of light with wings poking out. Scaling them to a tiny size will make them look cluttered or hard to spot.

***

Creatures are at most 1 tile **big**, and making them render more than twice that both conflicts with how RimWorld handles scale and more importantly leads to busy overlapping icons.

A good way to "fake" size is to change the size of the head. A small head on a larger body will make the character appear big and lumbering, while a big head relative to the body makes them look smaller.