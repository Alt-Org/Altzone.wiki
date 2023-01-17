Koitetaan kirjata tähän pelin käyttämät fyysiset tietovarastot.

| Käsite | Sijainti | omistaja | Varasto | Käyttötarkoitus | Koodiluokka |
| :----- | :------- | :------- | :------ | :-------------- | :---------- |
| Defenssiluokka | peli | | CharacterModelLoader.**cs** | Defenssiluokat | CharacterClassModel |
| Klaani | pilvi | klaani | ClanModelLoader.**cs** | Klaanin perustiedot (ja ehkä jäsenet) | ClanModel |
| Huonekalu | peli | | FurnitureModelLoader.**cs** | Huonekalut | FurnitureModel |
| Pelihahmo | pilvi | pelaaja | CustomCharacterModels.**json** | Pelihahmot (ja hahmogalleria) | ICustomCharacterModel |
| Huone | pilvi | klaani | RaidGameRoomModels.**json** | Huoneet tai pelikentät | RaidGameRoomModel |
| Varasto | pilvi | klaani | InventoryItems.**json** | Klaanin varastossa olevat huonekalut | InventoryItem |
| Asetukset | pelaaja | laite | [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html) | Pelaajan paikalliset asetukset | IPlayerDataCache |

Jos Varasto on tiedoston nimi niin tiedosto on talletettu pelaajan laitteelle ko. nimellä [Application.persistentDataPath](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html) hakemistoon.  
Jos Varasto on C# kooditiedoston nimi, niin tiedot luodaan (väliaikaisesti) ko. luokassa.

Testejä varten on olemassa [TestData](https://github.com/Alt-Org/Altzone/tree/main/TestData) hakemisto johon voi laittaa testauksessa tarvittavia tiedostoja.