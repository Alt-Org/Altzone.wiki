Koitetaan kirjata tähän pelin käyttämät fyysiset tietovarastot.

### WebGL yhteensopivuus refaktorointi

WebGL yhteensopivuus rajoittaa/tarkoittaa että  'rinnakkaiset' ja/tai 'asynkroniset' asiat on hoidettava joko [StartCoroutine](https://docs.unity3d.com/ScriptReference/MonoBehaviour.StartCoroutine.html) tai callback tyyliin.  
Tällä hetkellä suurin osa tietovarastoista on tämän takia 'rikki'.

### Tietovarastot

| Käsite | Sijainti | omistaja | Varasto | Käyttötarkoitus | Koodiluokka | Serveriluokka |
| :----- | :------- | :------- | :------ | :-------------- | :---------- | :---------- |
| Pelaaja | pilvi laite | pelaaja | --- | Pelaajan ominaisuudet, omaisuus jne. | [PlayerData](https://github.com/Alt-Org/Altzone/blob/main/Assets/Altzone/Scripts/Model/Poco/Player/PlayerData.cs) | --- |
| Pelihahmo | pilvi laite | pelaaja | PlayerCustomCharacterModels .**json** | Pelaajan omistamat pelihahmot (hahmogalleria) | [ICustomCharacterModel](https://github.com/Alt-Org/Altzone/blob/main/Assets/Altzone/Scripts/Model/ICustomCharacterModel.cs) | --- |
| Huone | pilvi laite | pelaaja | PlayerGameRoomModels .**json** | Pelaajan luomat huoneet (pelikentät) | [IRaidGameRoomModel](https://github.com/Alt-Org/Altzone/blob/main/Assets/Altzone/Scripts/Model/IRaidGameRoomModel.cs) | --- |
| Klaani | pilvi | klaani | ClanModelLoader .**cs** | Klaanin perustiedot (jäsenet, äänestykset, jne.) | [ClanData](https://github.com/Alt-Org/Altzone/blob/main/Assets/Altzone/Scripts/Model/Poco/Clan/ClanData.cs) | IClan |
| Huone | pilvi | klaani | GameClanGameRoomModels .**json** | Klaanin omistamat huoneet (pelikentät) | [IRaidGameRoomModel](https://github.com/Alt-Org/Altzone/blob/main/Assets/Altzone/Scripts/Model/IRaidGameRoomModel.cs) | --- |
| Varasto | pilvi | klaani | GameInventoryItems .**json** | Klaanin varastossa olevat huonekalut | [IInventoryItem](https://github.com/Alt-Org/Altzone/blob/main/Assets/Altzone/Scripts/Model/IInventoryItem.cs) | --- |
| Huonekalu | peli | peli | FurnitureModelLoader .**cs** | Pelissä olevat huonekalut | [IFurnitureModel](https://github.com/Alt-Org/Altzone/blob/main/Assets/Altzone/Scripts/Model/IFurnitureModel.cs) | --- |
| Defenssiluokka | peli | peli | CharacterModelLoader .**cs** | Pelissä olevat defenssiluokat | [CharacterClass](https://github.com/Alt-Org/Altzone/blob/main/Assets/Altzone/Scripts/Model/Poco/Game/CharacterClass.cs) | ICharacterClass |
| Asetukset | laite | pelaaja | [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html) | Pelaajan paikalliset asetukset | [IPlayerSettings](https://github.com/Alt-Org/Altzone/blob/main/Assets/Altzone/Scripts/Config/IPlayerSettings.cs) | --- |

Jos Varasto on tiedoston nimi niin tiedosto on talletettu pelaajan laitteelle ko. nimellä [Application.persistentDataPath](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html) hakemistoon.  
Jos Varasto on C# kooditiedoston nimi, niin tiedot on kovakoodattu ja luodaan (väliaikaisesti) ko. luokassa.

Testejä varten on olemassa [TestData](https://github.com/Alt-Org/Altzone/tree/main/TestData) hakemisto johon voi laittaa testauksessa tarvittavia tiedostoja.

### Pelin assetit

| Nimi | Selitys |
| :--- | :------- |
| Pelihahmo | Pelihahmon prefabit voivat sijaita missä tahansa ja ne kytketään pelin tietovarastoihin Assets/Altzone/Resources/[GameSettings](https://github.com/Alt-Org/Altzone/blob/main/Assets/Altzone/Scripts/Config/ScriptableObjects/GameSettings.cs)/PlayerPrefabs luokan kautta |
| Huonekalu | Huonekalujen prefabit talletetaan kansioon Assets/Altzone/Resources/Prefabs/[Furniture](https://github.com/Alt-Org/Altzone/tree/main/Assets/Altzone/Resources/Prefabs/Furniture) halutulla nimellä |

### Tietovarastot ja pelin assetit

Jotkin tietovarastojen tiedot kytketään pelissä mukana tuleviin assetteihin (tyypillisesti prefab) jotta käyttöliittymässä voidaan näyttää tietovarastojen tietoja eri tarkoituksiin.

Tällä hetkellä meillä on [GameSettings](https://github.com/Alt-Org/Altzone/blob/main/Assets/Altzone/Scripts/Config/GameConfig.cs) asetuksissa esimerkkinä kaksi vaihtoehtoista tapaa tehdä tämä kytkentä.

`PlayerPrefabs` luokassa on taulukko johon Editorissa raahataan halutut prefabit haluttuun paikkaan. Tällöin koodin tai muun konfiguraation pitää tietää oikea **taulukon indeksi** kun se pyytää halutun assetin, tässä tapauksessa pelihahmon prefabin Battle pelin pelaamista varten. Tämä tieto (indeksi) on laitettu `ICustomCharacterModel` rajapinnan PlayerPrefabId kenttään.

`FurnitureModel` luokassa kytkentä model objektin ja halutun assetin välillä tehdään **prefabin nimellä**. FurnitureModel itse osaa ladata oman assettinsa, tässä tapauksessa huonekalun prefabin sen näyttämistä varten.