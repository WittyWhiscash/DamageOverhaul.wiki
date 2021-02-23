# Changing the Damage Type of a Source of Damage

This is only slightly more complex than adding a damage type, if not just as easy. In this case, let's make it so whenever you or an entity falls and takes fall damage, they take our new Poison damage from the [previous tutorial](https://github.com/WittyWhiscash/DamageOverhaul/wiki/Add-a-New-Damage-Type) when they fall.

Navigate to your config directory, find the `damageoverhaul` folder, and open the file named `damageSources_vanilla.yaml`. In this file, it might look something like this, but much longer:
```yaml
damageSourceDatabase:
  anvil:
    bludgeoning:
      damageCondition: ~
      modifier: 1.0
  cactus:
    piercing:
      damageCondition: ~
      modifier: 1.0
  cramming:
    bludgeoning:
      damageCondition: ~
      modifier: 1.0
  dragonBreath:
    magic:
      damageCondition: ~
      modifier: 0.5
    fire:
      damageCondition: ~
      modifier: 0.5
  drown:
    wither:
      damageCondition: ~
      modifier: 1.0
...
```
Now, this may look a whole lot more intimidating, but once you understand the format of how this works, this should feel much less intimidating than it did before.

This right here is an entry in the database, in this case, for the `dragonBreath` damage source:
```yaml
dragonBreath:
    magic:
      damageCondition: ~
      modifier: 0.5
    fire:
      damageCondition: ~
      modifier: 0.5
```
This defines what damage the dragon's breath does. It may still seem a little cryptic.

Let's break it down even further, as there are two entries within the `dragonBreath` damage source, those being `magic` and `fire`. Let's take a look at the `magic` entry:
```yaml
magic:
      damageCondition: ~
      modifier: 0.5
```
Okay. So this little entry refers to what is called in code as a "Damage Attribute." You'll be seeing a lot of these in the context of this mod. To explain these values further:
- `magic:` refers to the *registry name* of the damage type we are defining. In this case, we are defining the Magic (`magic`) damage type.
- `damageCondition: ~` is typically ONLY used in defining entity resistances. We define an empty value here with `~` as we are not using this specific value in this database. You can find more on entity resistances here.
- `modifier: 0.5` is the amount of the whole damage source, in decimal percent (0.5 = 50%, 0.25 = 25%...), in which this source deals damage. 

This should help you understand what to modify. Say we want to change the Magic (`magic`) definition so instead it does Slashing (`slashing`) damage. It should be as simple as changing the line in which we define magic as such:
```diff
dragonBreath:
-   magic:
+   slashing:
      damageCondition: ~
      modifier: 0.5
    fire:
      damageCondition: ~
      modifier: 0.5
```
Back to our example, we wanted to change it so fall damage does Poison (`poison`) damage. In the case of fall damage, it's not cryptic to understand what entry we need to modify. In this case, there's an entry called `fall`, which is perfect for what we want.
```yaml
fall:
    bludgeoning:
      damageCondition: ~
      modifier: 0.75
    piercing:
      damageCondition: ~
      modifier: 0.25
```
However, there's a problem. What happens if we want it to do all Poison (`poison`) damage? I mean, we could change Bludgeoning (`bludgeoning`) so it reads `poison`, but that still leaves the `piercing` damage attribute there. The solution is that we can remove the lines corresponding to `piercing`, and change the modifier value (recall that modifiers are percentages in decimal form) to 1.0.
```diff
fall:
-   bludgeoning:
+   poison:
      damageCondition: ~
-     modifier: 0.75
+     modifier: 1.0
-   piercing:
-     damageCondition: ~
-     modifier: 0.25   
```
In the end, your entry should now look like this:
```yaml
fall:
    poison:
      damageCondition: ~
      modifier: 1.0
```
In the case where we want to add another damage type, like perhaps making falling damage deal 50% Bludgeoning (`bludgeoning`) damage, 25% Piercing (`piercing`) damage, and 25% Poison (`poison`) damage, we have to add another damage attribute to the fall damage entry. Adding an attribute looks a lot like this:
```diff
fall:
    bludgeoning:
      damageCondition: ~
-     modifier: 0.75
+     modifier: 0.5
    piercing:
      damageCondition: ~
      modifier: 0.25
+   poison:
+     damageCondition: ~
+     modifier: 0.25
```
The end result should look like this:
```yaml
fall:
    bludgeoning:
      damageCondition: ~
      modifier: 0.5
    piercing:
      damageCondition: ~
      modifier: 0.25
    poison:
      damageCondition: ~
      modifier: 0.25
```