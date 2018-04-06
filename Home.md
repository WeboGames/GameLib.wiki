Welcome to the GameLib wiki!

We hope to illustrate how to get started with using GameLib into your project. The main components of the library will be explained by way of examples.

At the moment of writing GameLib provides some very basic functionality that hopefully and speed development / can be improved upon. The first three features provided are: text resource management, save file management and inventory management.

## Text Resources

The Resources namespace provides you with one main class: Serializable. By inheriting Serializable you can create your own resources classes to be loaded from disk. Serializable defines three basic public fields: id, name and description and a series of static functions to handle loading, copying and search.

Resource descriptions are handled in the json format and parsed thanks to the JSON.Net library.

An example of use could be weapon descriptions:
```C#
class Weapon : Serializable 
{
    public float Damage;
    public int ClipSize;
    // Example of how to handle non serializable fields (i.e. such as Unity3D objects).
    [NonSerialized]
    public SomeComplexClass MyObject; 
}
```

Extending Serializable allows you to use Serializable.LoadDescriptions to parse a string into a List\<T\> where T must inherit Serializable:

```C#
var jsonString = "[...]";
var weapons = Serializable.LoadDescriptions<Weapon>(jsonString);
```

The source of the json string can be of any type, such as a Unity3D TextAsset. Serializable.Clone allows you to perform a deep copy of any Serializable object you may have loaded:

```C#
var newObject = Serializable.Clone(weapons[3]);
```

## Game State Persistence

The Persistence namespace defines two main classes: Persistence and SaveFile. 

### Save Files 

SaveFile defines the save file location to be a folder called by default "Saves/" in the same directory as your executable, a file extension ".dat". The static function GetSavefileLocation (SetSavefileLocation) provides easy access to the currently configured directory. Likewise, the static functions GetSavefileExtension (SetSavefileExtension) allow for the modification of the used file extension.

It's important to note however that the SaveFile class is completely optional and is intended only to facilitate consistent naming schemes.

### Persistence

Persistence defines the functions Save, Load and GetSaveFiles. 

- void Save\<T\>(List\<T\>, string) requires that T have the attribute System.Serializable and a savefile name (can be generated using SaveFile). This function serializes the given list with the given name under the currently configured directory.
- List\<T\> Load(string) has the same constraint: T must have the attribute System.Serializable. It loads the given file location into a list of type T.
- List<SaveFiles> GetSaveFiles() currently supports only two patterns for save file names: "_world.dat" and "_player.dat". It will generate a list of savefiles found under the currently configured directory that match any of these patterns.

## Inventory

The main goal of the Inventory namespace is to provide inventory functionality regardless of your choice of engine. There are three main classes to keep into consideration: Item, ItemBundle and Inventory.

### Item

The Item class is a basic resource description containing the bare minimun information necessary to describe what a typical Item in a video game would look like. It defines properties such as price, rarity, ownership and weight among others. The main goal of this class is to contain information described in JSON resources and as such it inherits from Serializable.

Among the properties in Item Stackable and MaxBundleSize might not be immediately self explanatory:
- Stackable: whether this Item can be grouped into bundles in the inventory or if a single item occupies a single bundle.
- MaxBundleSize: how many copies of a stackable item can be contained in a bundle.

### Item Bundle

A bundle represents a grouping of items in an inventory slot. It provides the functions necessary to add, pop and remove items from a bundle as well the possibility of merging bundles together or verifying if items can be added. In order to add items to a bundle the item / bundle to be added must:
- Be of the same type of those already in the bundle.
- Be stackable.
- Not surpass the maximum number of items allowed in the bundle.

### Inventory

An inventory represents a list of item bundles with a series of constraints. An inventory object:
- Has a limited number of available bundles.
- Has a maximum allowed weight.

It defines functions that allow to:
- Add items to an inventory.
- Remove items from an inventory.
- Check the possibility of adding an item to an inventory.
- Getting a specific item bundle from an inventory.
- Removing items from a specific bundle.
- etc.

These three classes allow for the management of items regardless of UI components.

### Crafting (v0.1.2)

The Blueprint class allows you to contain a list of Tuples<int, int> representing item ids and amount necessary and a single Tuple<int, int> representing the craftable item. With the methods Match(List<IItemBundle> ingredients) and Craft(List<IItemBundle> ingredients) you can verify and craft correspondingly against a given list of items. Furthermore signatures for List<Tuple<int, int>> are also supported.

### Currency (v0.1.2)

The Wallet class allows for simple interaction with Items and ItemBundles when buying and selling them as well as checking current balance against a desired item / bundle.