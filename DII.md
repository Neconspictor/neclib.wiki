Instances are used in Gothic as a blueprint for creating objects. 
E.g. the state of item objects isn't stored in savegames (except instance name and amount). Instead the instance is used to initialize the item. This approach of using instances has several advantages, but it makes it difficult to implement features that require dynamic changes for specific items. 


DII (**D**ynamic **I**tem **I**nstances) tries to bypass this limitation by allowing you to create item instances at runtime and store them automatically into the savegame. 

In the following sections you find information about new externals allowing you to acces DII features within daedalus code.


***

````
FUNC INT DII_AddProxy (var string sourceInstanceName, var string targetInstanceName) 

Setups a new so-called 'proxy'. The function returns 'TRUE' if a proxy was successfully established.
The idea of a proxy is that items having a specific item instance should be initialized with another item instance. 
So effecticely, the item 'has' the other item instance.
````

You might ask yourself 'for what is that useful?'. For example let us assume, you have created a new item instance from a dagger that should be an enchanted version of your dagger. You also want to last this effect for a few minutes only. When the effect vanishes you want your enchanted dagger to be modified back to a normal dagger. 
If you can locate the enchanted dagger, you actually don't need a proxy, because it is sufficient to change the item's properties and you are done. But, it could be that the user drops the enchanted dagger and changes the world (e.g. from khorinis to mine valley). The item is than stored in the savegame and when the world is entered again, the item will still have the instance of the enchanted dagger. Even if the enchantment shouldn't be active anymore.
By setting up a proxy from your enchanted dagger to the normal dagger you ensure that the dagger will be initialized correctly.

TODO: explain not allowed circles
***
