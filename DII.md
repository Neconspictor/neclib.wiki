Instances are used in Gothic as a blueprint for creating objects. 
E.g. the state of item objects isn't stored in savegames (except instance name and amount). Instead the instance is used to initialize the item. This approach of using instances has several advantages, but it makes it difficult to implement features that require dynamic changes for specific items. 


**_DII_** (**D**ynamic **I**tem **I**nstances) tries to bypass this limitation by allowing you to create item instances at runtime and store them automatically into the savegame. 

In the following sections you find information about the functions and usage of **_DII_**.

## Naming

* **_dii_** = dynamic item instance
* **_diis_** = dynamic item instances


## Instance Names

Normally if you use instances in daedalus, these instances get translated into an index into the parser's symbol table. Thus, it is possible to use functions like **_CreateInvItems_** directly with the index (instance id).
Through patches or by using **_DII_** the actual index can differ from time to time. Thus, if you use diis you shouldn't store their instance id (e.g. by using PermMem) but always their instance name. 
Otherwise it could happen that you unintentionally specify a different symbol resulting in undefined behaviour.
Therefore, in order to encourage you, most **_DII_** functions expect the instance name and not the actual instance id.


## DII_USER_DATA

neclib stores for each dii additional memory you can use for storing some data specific for a dii.
````
const int DII_USER_DATA_INTEGER_AMOUNT = 1;
const int DII_USER_DATA_STRING_AMOUNT = 1;

CLASS DII_USER_DATA
{
	// At first the integer members
	var int ints [DII_USER_DATA_INTEGER_AMOUNT];
	
	//next the string members
	// string arrays don't work properly; 
	// you cannot pass string array members (like myStrings[2])to functions or 
	// use it in an assignment expression on the right side.
	var string exampleString;
};
````

You can change the constants **_DII_USER_DATA_INTEGER_AMOUNT_** and **_DII_USER_DATA_STRING_AMOUNT_** to your likings, but keep in mind that the number of integer variables defined in **_DII_USER_DATA_** has to match **_DII_USER_DATA_INTEGER_AMOUNT_** and the number of string variables has to match **_DII_USER_DATA_STRING_AMOUNT_**.
Additionally it is mandatory to declare all integer variables _before_ the string variables.
It is up to you if you use single variables or arrays but string arrays have some limitations.

**Note:** The **_DII_USER_DATA_** object is for the dii and not for each item having the dii as instance! 

**Note:** The **_DII_USER_DATA_** object is stored into the savegame for each dii. If the user tries to load a savegame with a different sized **_DII_USER_DATA_** class layout than specified in the parsed scripts the savegame will be rejected.
This is important if you create a patch for your modification and the patch changes the class layout of **_DII_USER_DATA_**. In this case, old savegames can't be loaded anymore! But if the old savegame didn't store any diis, the savegame won't be rejected. Thus it is possible to add **_DII_** with a patch.

**Recommendation:** If you need a varying **_DII_USER_DATA_** class layout use **_PermMem_** and store the handle in **_DII_USER_DATA_**.

## New Externals

### DII_AddProxy
````
FUNC INT DII_AddProxy (var string sourceInstanceName, var string targetInstanceName); 

Setups a new so-called 'proxy'. The function returns 'TRUE' if a proxy was successfully established.
The idea of a proxy is that items having a specific item instance should be initialized with another item instance. 
So effecticely, the item 'has' the other item instance.
````

You might ask yourself 'for what is that useful?'. Let us assume you have created a new item instance from a dagger that should be an enchanted version of your dagger. You also want to last this effect for a few minutes only. When the effect vanishes you want your enchanted dagger to be modified back to a normal dagger. 
If you can locate the enchanted dagger, you actually don't need a proxy, because it is sufficient to change the item's properties and you are done. But, it could be that the user drops the enchanted dagger and changes the world (e.g. from khorinis to mine valley). The item is than stored in the savegame and when the world is entered again, the item will still have the instance of the enchanted dagger. Even if the enchantment shouldn't be active anymore.
By setting up a proxy from your enchanted dagger to the normal dagger you ensure that the dagger will be initialized correctly.

The return result of DII_AddProxy specifies if the proxy was established successfully. A reason to fail is that the new proxy would create a circle in proxying, resulting in an endless proxying loop. E.g. you have instances A, B and C. At first you proxy A -> B, than you proxy C -> A. This two proxies are fine. But if you now try to add a proxy from B to C the function DII_AddProxy will fail since an endless loop would occur (proxy chain: A->B->C->A->...).

**Example:**
````
if (DII_AddProxy("my_enchanted_dagger", "ItMw_1h_Vlk_Dagger")) {
  // proxy established
} else {
  // proxy not established
};
````

***

### DII_GetInstanceID

````
FUNC INT DII_GetInstanceID(var string instanceName); 

Returns the instance id for an instance name.
````

This function is just a wrapper for **_MEM_GetSymbolIndex_** for specifying the intention increasing code readability.

**Example:**
````
var int instanceID;
instanceID = DII_GetInstanceID("ItMw_1h_Vlk_Dagger");
````

***

### DII_GetSymbolName
````
FUNC STRING DII_GetSymbolName(var int symbolIndex); 

Returns the symbol name for a symbol index.
If symbolIndex is not a valid parser symbol index, the empty string "" will be returned.
````

Useful for retrieving the instance name from an instance id.

**Example:**
````
var string instanceName;
instanceName = DII_GetSymbolName(ItMw_1h_Vlk_Dagger);
````

***

### DII_ApplyInstanceChangesToAll

````
func void DII_ApplyInstanceChangesToAll(var string instanceName); 

Reinitializes all items in the world that have a specific instance name.
````

Useful if you have changed a dii and want to propagate the changes to all items in the world.

**Example:**
````
var C_Item itm; itm = ...;
var string myDii; myDii = ...;
DII_UpdateInstance(myDii, itm);
DII_ApplyInstanceChangesToAll(myDii);
````


***
### DII_CreateNewItem 

````
FUNC C_ITEM DII_CreateNewItem (var string instanceName); 

Creates a new item with a given instance name.

````
Utility function for conveniently creating an item you can use as a blueprint for a new dii.
If the created item isn't needed anymore, you should delete it using **DII_DeleteItem** in order to avoid memory leaks.

**Example:**
````
var C_Item itm; itm = DII_CreateNewItem(DII_GetSymbolName(ItMw_1h_vlk_dagger));
````

***
### DII_CreateNewInstance 

````
FUNC STRING DII_CreateNewInstance (var c_item itm); 

Creates a new dii. New items initialized by this dii will have the same properties 
as the specified c_item (itm).
The returned string is the instance name of the newly created dii and will be unique.

````

**Example:**
````
var C_Item itm; itm = DII_CreateNewItem(DII_GetSymbolName(ItMw_1h_vlk_dagger));
itm.name = "Enchanted Dagger";
var string dii; dii = DII_CreateNewInstance (itm):
````

***
### DII_CreateNewInstanceStr 

````
FUNC INT DII_CreateNewInstanceStr (var c_item itm, var string instanceName);

Creates a new dii. New items initialized by this dii will have the same properties 
as the specified c_item (itm). 'instanceName' specifies the instance name
the new created dii should have.

The return result specifies whether the dii was sucessfully created.
FALSE will be returned if there already exists a symbol named 'instanceName'.

````

**Example:**
````
var C_Item itm; itm = DII_CreateNewItem(DII_GetSymbolName(ItMw_1h_vlk_dagger));
itm.name = "Enchanted Dagger";
if (DII_CreateNewInstance (itm, "My_Enchanted_Dagger")) {
 // dii sucessfully created
} else {
 // dii was not sucessfully created.
};
````

***
### DII_DeleteItem 

````
func void DII_DeleteItem (VAR C_ITEM itm);

Deletes an item previously created by DII_CreateItem. 

````

**Example:**
````
var C_Item itm; itm = DII_CreateNewItem(DII_GetSymbolName(ItMw_1h_vlk_dagger));
DII_DeleteItem(itm);
````

***

### DII_IsDynamic

````
FUNC INT DII_IsDynamic(var c_item itm);

Checks if an item has a dynamic item instance.

````

**Example:**
````
var C_Item itm; itm = ...;
if (DII_IsDynamic(itm)) {
// ...
};
````
***

### DII_IsInstanceDynamic

````
FUNC INT DII_IsInstanceDynamic(var string instanceName);

Checks if an instance name represents a dii.

````

**Example:**
````
var string name; name = ...;
if (DII_IsInstanceDynamic(name)) {
// ...
};
````

***

### DII_RemoveProxy

````
FUNC void DII_RemoveProxy (var string sourceInstanceName);

Removes a proxy associated with instance 'sourceInstanceName'.

````

**Example:**
````
var string name; name = ...;
DII_RemoveProxy(name);
````

***

### DII_UpdateInstance

````
func INT DII_UpdateInstance(var string instanceName, var c_item itm);

Updates the properties of a dii. New created items of 'instanceName' will
have the same properties as itm (except flags like equipped state, the instance id and amount).

The return result specifies whether the instance was sucessfully updated.

````

**Example:**
````
var C_Item itm; itm = ...;
var string name; name = ...;
if (DII_UpdateInstance(name, itm)) {
// ...
};
````

***

### DII_GetUserData 

````
FUNC DII_USER_DATA DII_GetUserData (var string instanceName);

Provides user data for a dii.

If 'instanceName' is not a valid dii the returned DII_USER_DATA  will be the null object.

````

**Example:**
````
var string name; name = ...;
var DII_USER_DATA data; data = DII_GetUserData (name);
````

***

### DII_ChangeInstanceForAll

````
func void DII_ChangeInstanceForAll(var string sourceInstanceName, var string targetInstanceName);

Changes the instance id of items in the current world (includes inventory, container and slot items).
'sourceInstanceName' is the name of the instance for which the items should be changed and 
'targetInstanceName' specifies the new instance for the items.

````

**Example:**
````
// changes all daggers to axes
DII_ChangeInstanceForAll("ItMw_1h_vlk_dagger", "ItMw_1h_Vlk_Axe");
````