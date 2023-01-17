Koitetaan kirjata tähän pelin käyttämät fyysiset tietovarastot.

| Käsite | Sijainti | omistaja | Varasto | Käyttötarkoitus | Koodiluokka |
| :----- | :------- | :------- | :------ | :-------------- | :---------- |
| Defenssiluokka | peli | peli | CharacterModelLoader.**cs** | Defenssiluokat | [CharacterClassModel](https://github.com/Alt-Org/Altzone/blob/main/Assets/Altzone/Scripts/Model/CharacterClassModel.cs) |
| Klaani | pilvi | klaani | ClanModelLoader.**cs** | Klaanin perustiedot (ja ehkä jäsenet) | [ClanModel](https://github.com/Alt-Org/Altzone/blob/main/Assets/Altzone/Scripts/Model/ClanModel.cs) |
| Huonekalu | peli | peli | FurnitureModelLoader.**cs** | Huonekalut | [FurnitureModel](https://github.com/Alt-Org/Altzone/blob/main/Assets/Altzone/Scripts/Model/FurnitureModel.cs) |
| Pelihahmo | pilvi / laite | pelaaja | CustomCharacterModels.**json** | Pelihahmot (ja hahmogalleria) | [ICustomCharacterModel](https://github.com/Alt-Org/Altzone/blob/main/Assets/Altzone/Scripts/Model/ICustomCharacterModel.cs) |
| Huone | pilvi | klaani | RaidGameRoomModels.**json** | Huoneet tai pelikentät | [RaidGameRoomModel](https://github.com/Alt-Org/Altzone/blob/main/Assets/Altzone/Scripts/Model/RaidGameRoomModel.cs) |
| Varasto | pilvi | klaani | InventoryItems.**json** | Klaanin varastossa olevat huonekalut | [InventoryItem](https://github.com/Alt-Org/Altzone/blob/main/Assets/Altzone/Scripts/Model/InventoryItem.cs) |
| Asetukset | laite | pelaaja | [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html) | Pelaajan paikalliset asetukset | [IPlayerDataCache](https://github.com/Alt-Org/Altzone/blob/main/Assets/Altzone/Scripts/Config/IPlayerDataCache.cs) |

Jos Varasto on tiedoston nimi niin tiedosto on talletettu pelaajan laitteelle ko. nimellä [Application.persistentDataPath](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html) hakemistoon.  
Jos Varasto on C# kooditiedoston nimi, niin tiedot luodaan (väliaikaisesti) ko. luokassa.

Testejä varten on olemassa [TestData](https://github.com/Alt-Org/Altzone/tree/main/TestData) hakemisto johon voi laittaa testauksessa tarvittavia tiedostoja.