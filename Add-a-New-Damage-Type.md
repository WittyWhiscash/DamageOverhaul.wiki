# Add a New Damage Type

For the most part, adding a new damage type is pretty simple and easy to implement into the database. In this example, we are going to add a damage type called "Poison". 

Navigate to your config directory, and find the folder named `damageoverhaul`. Within this folder, open up the file `damageTypes_vanilla.yaml`. You should be greeted with a file that looks similar to this:

```yaml
damageTypeRegistry:
  BLUDGEONING: bludgeoning
  SLASHING: slashing
  PIERCING: piercing
  MAGIC: magic
  FIRE: fire
  WITHER: wither
```

Adding our poison damage type is as simple as putting a line under the `WITHER: wither` at the same spacing from the left as the above line (YAML gets really picky about spacing, but it's what makes it so readable and easier to edit compared to something like JSON) that reads as such:
```diff
damageTypeRegistry:
  BLUDGEONING: bludgeoning
  SLASHING: slashing
  PIERCING: piercing
  MAGIC: magic
  FIRE: fire
  WITHER: wither
+ POISON: poison
```

Once implemented, it will exist in the database, and you'll be able to reference it by its registry name, which is the value on the right. In our case, the registry name we would reference it as is `poison`. Later wiki posts will show how to properly reference it. The value on the left is pretty irrelevant, but naming it the registry name capitalized is a very safe bet. 