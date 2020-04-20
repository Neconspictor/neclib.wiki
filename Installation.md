Neclib installation instructions

# Requirements

* Ikarus 1.2.1
* LeGo 2.x

# Installation

## 2.1 General

Extract the neclib.zip at a temporary folder. After extracting you will have three folders
* _work
* System
* Levitation
* Telekinesis

Move __work_ and _System_ folder to your Gothic II installation root folder.
In a clean Gothic 2 installation with installed modkit there won't be any file conflicts.
Assure that you **do not overwrite** any files of yours.

Open the file __work/data/Scripts/Content/Gothic.src_
* add _**Nec\Header.src**_ after _**LeGo/Header.src**_ and _**AI/AI_INTERN/Focus.d**_

## 2.2 Levitation installation instructions
If you don't use that module you can skip this section.

Copy the content of the _'extracted neclib.zip'/Levitation/Anims/_compiled_ folder to __work/data/Anims/_compiled_ 

Copy the content of the _'extracted neclib.zip'/Levitation/Anims/Levitation_ folder to __work/data/Anims/Levitation_

Copy _Spell_Levitation.d_ from _'extracted neclib.zip'/Levitation_ to __work/data/Scripts/Content/AI/Magic/Spells_

Open _work/data/Scripts/Content/_intern/Constants.d :
* Increase _MAX_SPELL_ by one
* Define a new integer constant _SPL_Telekinesis_ and give it the value of the highest defined SPL_* constant plus one.

     In a clean gothic installation it would look as followed now:
```
...
const int SPL_Reserved_99			= 99;
const int SPL_Levitation			= 100;
		
const int MAX_SPELL				= 101;
```

* To the end of the array _spellFxInstanceNames_ add a new entry:


````
"Levitation"
````

* To the end of the array _spellFxAniLetters_ add a new entry:

````
"SUM"
````

Open __work/data/Scripts/Content/AI/Magic/Spell_ProcessMana.d_:
* Add the following to the function _Spell_ProcessMana_
````
if (activeSpell == SPL_Levitation				)	{	return	Spell_Logic_Levitation	(manaInvested);	};
````
Open the file _work/data/Scripts/Content/Story/Text.d
* Add
````
const string NAME_SPL_Levitation			= "Levitation";
````
* add to the end of the array _TXT_SPELLS_
````
"Levitation"
````

Open the file _'extracted neclib.zip'/Levitation/IT_Runen-add.d_ and copy the content to the file __work/data/Scripts/Content/Items/IT_Runen.d_

Open the file _'extracted neclib.zip'/Levitation/IT_Scrolls-add.d_ and copy the content to the file __work/data/Scripts/Content/Items/IT_Scrolls.d_	

Open the file _'extracted neclib.zip'/Levitation/VisualFxInst-add.d_ and copy the content to the file __work/data/Scripts/System/VisualFX/VisualFxInst.d_	

The levitation spell should be fully funcional, now. Fell free to change the spell to your liking. 👍 

## 2.3. Telekinesis installation instructions
If you don't use that module you can skip this section.

Copy _Spell_Telekinesis.d_ from _'extracted neclib.zip'/Telekinesis_ to __work/data/Scripts/Content/AI/Magic/Spells_

Open _work/data/Scripts/Content/_intern/Constants.d
* Increase _MAX_SPELL_ by one
* Define a new integer contant _SPL_Telekinesis_ and give it the value of the highest defined SPL_* constant plus one
* In a clean gothic installation it would look as followed now:
````
...
const int SPL_Reserved_99			= 99;
const int SPL_Telekinesis			= 100;

const int MAX_SPELL				= 101;
````
* To the end of the array _spellFxInstanceNames_ add a new entry
````
"Telekinesis"
````
* To the end of the array _spellFxAniLetters_ add a new entry
````
"HEA"
````

Open __work/data/Scripts/Content/AI/Magic/Spell_ProcessMana.d_
* Add the following to the function _Spell_ProcessMana_
````
if (activeSpell == SPL_Telekinesis				)	{	return	Spell_Logic_Telekinesis	(manaInvested);	};
````
Open __work/data/Scripts/Content/AI/Magic/Spell_ProcessMana_Release.d_
* Add the following to the function _Spell_ProcessMana_Release_ before the `return SPL_SENDSTOP;` statement
````
if (activeSpell == SPL_TELEKINESIS		)	{	return	SPL_SENDCAST;	};
````

Open the file _work/data/Scripts/Content/Story/Text.d
* add
````
const string NAME_SPL_Telekinesis			= "Telekinese";
````
* add to the end of the array _TXT_SPELLS_
````
"Telekinese"
````

Open the file _'extracted neclib.zip'/Telekinesis/IT_Runen-add.d_ and copy the content to the file __work/data/Scripts/Content/Items/IT_Runen.d_

Open the file _'extracted neclib.zip'/Telekinesis/IT_Scrolls-add.d_ and copy the content to the file __work/data/Scripts/Content/Items/IT_Scrolls.d_

Open the file _'extracted neclib.zip'/Telekinesis/VisualFxInst-add.d_ and copy the content to the file __work/data/Scripts/System/VisualFX/VisualFxInst.d_

The telekinesis spell should be fully funcional, now. Fell free to change the spell to your liking. 👍 

# Library initialization

neclib is a dynamic linked runtime library (dll) and thus has to be loaded, before it can be used.
It is important that the library gets loaded and initialized before a new game is started/a savegame is loaded.
A suitable place for initialization is the main menu and thus the function _InitPerceptions()_ located at _Content/AI/AI_intern/Perception.d_
can be leveraged. 
Ikarus has to be loaded before, so call `MEM_InitAll();` at first.

After that you can initialize neclib by calling 
````
NEC_InitPerceptions(my-flags);
````
`my-flags` is a collection of modules you want to use from neclib (similar to LeGo initialization).
The following flags are supported:
````
NEC_DII		// Dynamic Item Instances (DII) module
NEC_LEVITATION	// Levitation spell module
NEC_TELEKINESIS	// Telekinesis spell module
````
So if you want to use DII and Levitation you would call `NEC_InitPerceptions(NEC_DII | NEC_LEVITATION);`
With `NEC_InitPerceptions(NEC_ALL);` you can initializes all modules conveniently. 
That is equivalent to writing `NEC_InitPerceptions(NEC_DII | NEC_LEVITATION | NEC_TELEKINESIS);`.

Some modules need initialization in _INIT_Global_ (located at _Content/Story/Startup.d_) after you have initialized Ikarus and Lego. For that call
````
NEC_INIT_GLOBAL();
````

You're done! Have fun 👍 