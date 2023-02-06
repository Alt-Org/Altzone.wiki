Tämä on Raid minipelin kuvaus tekijöitä varten.

#### Pelikentän data

Testidataa löytyy: [TestData\ClanGameRoomModels.json](https://github.com/Alt-Org/Altzone/blob/main/TestData/ClanGameRoomModels.json).

Tuotantodatan hakemisto on `Application.persistentDataPath` hakemistossa nimellä `ClanGameRoomModels.json`.

#### Huonekalut

Huom! Varsinaista paikkaa ja kirjanpitoa huonekaluille ei ole olemassa. Tällä hetkellä ladataan muutama kovakoodattu huonekalu ilman että niillä kaikilla olisi prefab olemassa.  
[Pelin Tietovarastot](https://github.com/Alt-Org/Altzone/wiki/Pelin-Tietovarastot) sivulla on lisätietoja tästä aiheesta.

Pelissä käytettävät huonekalut voi lukea: Storefront.Get().GetAllFurnitureModels() jne.  
Jokainen huonekalu tietää mikä on sen oman prefabin nimi: FurnitureModel.PrefabName.  
Huonekalun voi instantioida peliin:

            var model = _store.GetFurnitureModel(1);
            var gameObject = model.Instantiate(null);

Huonekalujen prefabit talletetaan `Resources/Prefabs/Furniture` kansioon jotta ne voidaan ladata ohjelmallisesti ajan aikana.  
Tämän kansion nimi on vaihdettavissa `GameSettings/Constants/Furniture Prefab Folder` asetuksesta.
    