# Creating custom items

This wiki is work in progress and is just a quick prototype to know the structure it has to take. Anyways, documentation is real so it is helpful.

MPM allows you to create custom items of different types:
* Regular item (e.g. Iron ingot)
* Tool item
* and other WIP ones

## Textures
The textures of your items must be placed at "resources/textures/item/{name}.png".

## Registering
Note that you must register items onEnable, since MPM will not care about any items registered after the server has been fully loaded (Done message).

To register a regular item, you just have to register it like this:
```java 
Item.registerItem(this, "{name}", ItemData.simple());
```
You can change ItemData.simple() to ToolData if you want a Tool.

Now, we know that repeating this line 100 times is boring and verbose, so you can also register multiple items at once, there are multiple ways to do this, but a simple example with Kotlin would be: 

```kotlin
val items = mapOf("item1" to ItemData.simple(), "item2" to ToolData(bunchofdata))
Item.registerItems(this, items)
```

A simple idea with Java (and kotlin) would be using enums:
```java

public enum MyMaterials {
  ITEM1(ItemData.simple()),
  ITEM2(ToolData(bunchofdata));

  public ItemData itemData;
  MyMaterials(ItemData itemData);

  public Item getItem() {
    // Next section
  }
}

// Plugin class -> onEnable() 

for (MyMaterials m : MyMaterials.values()) {
  Item.registerItem(m.getName().toLowercase(), m.itemData)
}
```

## Getting items

After the server has loaded you can already get your items by accessing the item registry.

```java
Manager manager = Manager.getManager();
Registry<Item> items = manager.getItemRegistry();
Item item1 = items.get(this, "item1")
```

You can extrapolate that to any of the previous examples:

```kotlin
// Not recommended tbh, why would you do this having the registry?
val myItems = hashSetOf<String, Item>()
val reg = Manager.getManager().getItemRegistry()
items.forEach {
  myItems[it.key] = reg.get(this, it.key)
}
```
and
```java
public Item getItem() {
  // Tip: While not the safest practice, you can also use the name of your plugin. Might be removed to prevent unfortunate errors though.
  return Manager.getManager().getItemRegistry().get("myplugin", it.getName())
}
```
be aware that get() returns a Nullable Item (or whatever T of the Registry), so it might be handy to handle the case appropriately.