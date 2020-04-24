Instances are used in Gothic as a blueprint for creating objects. 
E.g. the state of item objects isn't stored in savegames (except instance name and amount). Instead the instance is used to initialize the item. This approach of using instances has several advantages, but it makes it difficult to implement features that require dynamic changes for specific items. 


DII (**D**ynamic **I**tem **I**nstances) tries to bypass this limitation by allowing you to create item instances at runtime and store them automatically into the savegame. 

In the following sections you find information about new externals allowing you to acces DII features within daedalus code.