# Install the plugin
Put the plugin jar on the `plugins` folder of your Paper server.  On first launch, two folders will be generated inside ItemCreator's folder: `items` and `recipes`.

# Add a custom item
1. In the `items` folder, create a folder and name it with your namespace (e. g. your server name, here `example`). This folder will contain your items.
1. To add an item, make a YML file inside your namespace folder named with the id of your custom item (e. g. `my_cool_item.yml`) . Your ItemCreator folder structure should look like this:
```
📁 ItemCreator
|- 📁 items
|  |- 📁 example
|  |  |- 📄 my_cool_item.yml
|  |  |- 📄 another_cool.item.yml
|- 📁 recipes
```
3. Your custom item is already created! Start your server, and as OP execute `/ic give example:my_cool_item`. You should have you custom item now!
1. ... maybe you want more. Let's customize it! Open the item's file and add some attributes:

`plugins/ItemCreator/items/example/my_cool_item.yml`
```yml
name: "<rainbow>My really super cool item!</rainbow>" # the name of the item
model: 12345 # what model should be used for custom_model_data in your resource pack
lore:
  - "Check this out!"
  - "My item is so <bold>cool</bold>!"
  - "😎"
```
  Save this, reload your server (don't use `/reload`) and give yourself a new item: It should now have a custom name and lore!

![Screenshot of Minecraft with a renamed item](https://github.com/user-attachments/assets/70b86763-b638-4dd7-acad-0f565eab1e60)

Check every available attributes on the documentation. (WIP)

# Add a custom recipe
You can also add custom recipes that uses your custom item.
1. In the `recipes` folder, create a YML file named with the id of your recipe (e. g. `my_cool_item.yml`).
1. We will make a recipe with a Nether Star surrounded by diamonds, and it will give the super item. Add this in you file:
`/plugins/ItemCreator/recipes/my_cool_item.yml`
```yml
type: shaped # the recipe type: can be shaped, shapeless, stonecutter...
shape: # the shape of the recipe, one letter represents one ingredient type
  - "ddd"
  - "dNd"
  - "ddd"
shapedIngredients:
  d: diamond
  N: nether_star
result:
  item: example:my_cool_item
```
3. Reload your server, and check your new craft.

![A screenshot of Minecraft, showing a crafting table with a custom recipe](https://github.com/user-attachments/assets/79bc8024-21e1-4050-9438-dd2ab3ec1b66)

4. Check the documentation (WIP) to discover the others recipe types.
