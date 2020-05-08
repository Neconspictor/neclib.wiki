# Requirements
* Gothic II: Night of the Raven
* Report Patch 2.6 [https://www.worldofgothic.de/dl/download_278.htm](https://www.worldofgothic.de/dl/download_278.htm)
* modkit [https://www.worldofgothic.de/dl/download_94.htm](https://www.worldofgothic.de/dl/download_94.htm)
* modkit update v2.6a [https://www.worldofgothic.de/dl/download_99.htm](https://www.worldofgothic.de/dl/download_99.htm)
* Gothic Starter Update [https://www.worldofgothic.de/dl/download_168.htm](https://www.worldofgothic.de/dl/download_168.htm)
* Ikarus 1.2.1 [https://github.com/Lehona/Ikarus/releases](https://github.com/Lehona/Ikarus/releases)
* LeGo 2.5 or newer [https://github.com/Lehona/LeGo/releases](https://github.com/Lehona/LeGo/releases)
* A bit of general knowledge about Gothic modding :)

# Installation

## 2.1 General

Extract the neclib.zip at a temporary folder. After extracting you will have the following content
* _work
* demo
* Levitation
* System
* Telekinesis
* Gothic-add.src
* Perception-add.d
* Startup-add.d

Move _**_work**_ and _**System**_ folder to your Gothic II installation root folder.
In a clean Gothic 2 installation with installed modkit there won't be any file conflicts.
Assure that you **do not overwrite** any files of yours.

Open the file _**_work/data/Scripts/Content/Gothic.src**_
* add _**neclib\Header.src**_ after _**LeGo/Header.src**_ and _**AI/AI_INTERN/Focus.d**_

## 2.2 Levitation
If you don't use that module you can skip this section.

Copy the content of the _**'extracted neclib.zip'/Levitation/Anims**_ folder to _**_work/data/Anims**_ 

Copy _**Spell_Levitation.d**_ from _**'extracted neclib.zip'/Levitation**_ to _**_work/data/Scripts/Content/AI/Magic/Spells**_

Open _**_work/data/Scripts/Content/_intern/Constants.d**_ :
* Increase _**MAX_SPELL**_ by one
* Define a new integer constant _**SPL_Levitation**_ and give it the value of the highest defined SPL_* constant plus one.

     In a clean gothic installation it would look as followed now:
```
...
const int SPL_Reserved_99			= 99;
const int SPL_Levitation			= 100;
		
const int MAX_SPELL				= 101;
```

* To the end of the array _**spellFxInstanceNames**_ add a new entry:


````
"Levitation"
````

* To the end of the array _**spellFxAniLetters**_ add a new entry:

````
"SUM"
````

Open _**_work/data/Scripts/Content/AI/Magic/Spell_ProcessMana.d**_:
* Add the following to the function _**Spell_ProcessMana**_
````
if (activeSpell == SPL_Levitation				)	{	return	Spell_Logic_Levitation	(manaInvested);	};
````
Open the file _**_work/data/Scripts/Content/Story/Text.d**_
* Add
````
const string NAME_SPL_Levitation			= "Levitation"; // translate hat to your target language
````
* add to the end of the array _**TXT_SPELLS**_
````
"Levitation" // translate hat to your target language
````

Open the file _**'extracted neclib.zip'/Levitation/IT_Runen-add.d**_ and copy the content to the file _**_work/data/Scripts/Content/Items/IT_Runen.d**_

Open the file _**'extracted neclib.zip'/Levitation/IT_Scrolls-add.d**_ and copy the content to the file _**_work/data/Scripts/Content/Items/IT_Scrolls.d**_	

Open the file _**'extracted neclib.zip'/Levitation/VisualFxInst-add.d**_ and copy the content to the file _**_work/data/Scripts/System/VisualFX/VisualFxInst.d**_	

The levitation spell should be fully funcional, now. Fell free to change the spell to your liking. 👍 

## 2.3. Telekinesis
If you don't use that module you can skip this section.

Copy _**Spell_Telekinesis.d**_ from _**'extracted neclib.zip'/Telekinesis**_ to _**_work/data/Scripts/Content/AI/Magic/Spells**_

Open _**_work/data/Scripts/Content/_intern/Constants.d**_
* Increase _**MAX_SPELL**_ by one
* Define a new integer contant _**SPL_Telekinesis**_ and give it the value of the highest defined SPL_* constant plus one
* In a clean gothic installation it would look as followed now:
````
...
const int SPL_Reserved_99			= 99;
const int SPL_Telekinesis			= 100;

const int MAX_SPELL				= 101;
````
* To the end of the array _**spellFxInstanceNames**_ add a new entry
````
"Telekinesis"
````
* To the end of the array _**spellFxAniLetters**_ add a new entry
````
"HEA"
````

**NOTE:** You can use other animations as well, **but** it is necessary that the animation
has a state that ends with **'Cast'**. This is necessary since the the function **_Spell_Cast_Telekinesis_**
only gets called if a state transition to a ****Cast**-animation is defined. As an example, here is a new animation
that uses the existing icecube animation and extends it with a **'**Cast'**-animation, making it compatible with the Telekinesis spell:
````
// Telekinesis

ani			("t_MagRun_2_TlkCast"		1	"s_TlkCast"		0.1 0.0 M.	"Hum_MagPetrify_M01.asc"	F	1	26)
ani			("s_TlkCast"				1	"s_TlkCast"		0.0 0.0 M.	"Hum_MagPetrify_M01.asc"	F	27	101	FPS:10)
ani			("t_TlkCast_2_Stand"		1	""				0.0 0.1 M.	"Hum_MagPetrify_M01.asc"	F	102	124)

ani			("t_TlkCast_2_TlkShoot"		1	"s_TlkShoot"	0.0 0.0 M.	"Hum_MagPetrify_M01.asc"	F	101	101	FPS:10)
ani			("s_TlkShoot"				1	"s_TlkShoot"	0.0 0.0 M.	"Hum_MagPetrify_M01.asc"	F	101	101	FPS:10)
ani			("t_TlkShoot_2_Stand"		1	""				0.0 0.1 M.	"Hum_MagPetrify_M01.asc"	F	102	124)
````

***


Open _**_work/data/Scripts/Content/AI/Magic/Spell_ProcessMana.d**_
* Add the following to the function _**Spell_ProcessMana**_
````
if (activeSpell == SPL_Telekinesis				)	{	return	Spell_Logic_Telekinesis	(manaInvested);	};
````
Open _**_work/data/Scripts/Content/AI/Magic/Spell_ProcessMana_Release.d**_
* Add the following to the function _**Spell_ProcessMana_Release**_ before the `return SPL_SENDSTOP;` statement
````
if (activeSpell == SPL_TELEKINESIS		)	{	return	SPL_SENDCAST;	};
````

Open the file _**_work/data/Scripts/Content/Story/Text.d**_
* add
````
const string NAME_SPL_Telekinesis			= "Telekinese"; // translate hat to your target language
````
* add to the end of the array _TXT_SPELLS_
````
"Telekinese" // translate hat to your target language
````

If your neclib version is >= 1.0.4 open the file _**_work/data/Scripts/Content/AI/Human/C_Human/C_IsTakenItemMyPossession.d**_
* add after 
````
// ------ wenn item in meinem Portalraum (oder Raum von befreundeter Gilde) genommen wurde ------
	if (C_NpcIsBotheredByPlayerRoomGuild(self))
	|| (Wld_GetPlayerPortalGuild() == GIL_PUBLIC)
	{
		return TRUE;
	};
````
this piece of code:
````
    // Check room of item
    // created by mud-freak: https://forum.worldofplayers.de/forum/threads/1555267-RELEASE-neclib?p=26389325&viewfull=1#post26389325
    ExternalAcceptVobs();
    portalguild = Npc_GetPortalGuild(itm);
    ExternalDenyVobs();

    if ((portalguild > GIL_NONE)
    && ((slf.guild == portalguild) || (Wld_GetGuildAttitude(slf.guild, portalguild) == ATT_FRIENDLY)))
    || (portalguild == GIL_PUBLIC) {
        return TRUE;
    };
````





Open the file _**'extracted neclib.zip'/Telekinesis/IT_Runen-add.d**_ and copy the content to the file _**_work/data/Scripts/Content/Items/IT_Runen.d**_

Open the file _**'extracted neclib.zip'/Telekinesis/IT_Scrolls-add.d**_ and copy the content to the file _**_work/data/Scripts/Content/Items/IT_Scrolls.d**_

Open the file _**'extracted neclib.zip'/Telekinesis/VisualFxInst-add.d**_ and copy the content to the file _**_work/data/Scripts/System/VisualFX/VisualFxInst.d**_

The telekinesis spell should be fully funcional, now. Fell free to change the spell to your liking. 👍 

# Library initialization

neclib is a dynamic linked runtime library (dll) and thus has to be loaded, before it can be used.
It is important that the library gets loaded and initialized before a new game is started/a savegame is loaded.
A suitable place for initialization is the main menu and thus the function _**InitPerceptions()**_ located at _**Content/AI/AI_intern/Perception.d**_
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

Some modules need initialization in _**INIT_Global**_ (located at _**Content/Story/Startup.d**_) after you have initialized Ikarus and Lego. For that call
````
NEC_INIT_GLOBAL();
````

# Validation

To ensure that the library works as expected, it is recommended to start gothic with enabled zSpy (log level at 5).
Enable Information messages and set the text filter to _**neclib**_. This way only log messages of neclib will appear.
If not all of your modules could initialized, you will receive some form of an error message. If everything works fine you will see the following message after main menu is loaded:
````
neclib: All modules have been hooked.
````

Start a new game and after the world is loaded you should receive the following message:
````
neclib: NEC_INIT_GLOBAL: initialized.
````

If you receive both messages, neclib is sucessfully installed.

You're done! Have fun 👍 