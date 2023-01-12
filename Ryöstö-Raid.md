Tämä on Raid minipelin kuvaus tekijöitä varten.

#### Huonekalut

Huom! Varsinaista paikkaa ja kirjanpitoa huonekaluille ei ole olemassa. Tällä hetkellä ladataan muutama kovakoodattu huonekalu ilman että niillä kaikilla olsi prefab olemassa.

Pelissä käytettävät huonekalut voi lukea: Storefront.Get().GetAllFurnitureModels().  
Jokainen huonekalu tietää mikä on sen oman prefabin nimi: FurnitureModel.PrefabName.

Huonekalujen prefabit talletetaan `Resources/Prefabs/Furniture` kansioon jotta ne voidaan ladata ohjelmallisesti ajan aikana.  
Tämän kansion ninmi on muutettavissa `GameSettings/Constants/Furniture Prefab Folder` asetuksesta.
    