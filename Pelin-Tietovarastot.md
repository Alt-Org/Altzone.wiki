Koitetaan kirjata tähän pelin käyttämät fyysiset tietovarastot.

| Nimi | Sijainti | omistaja | Varasto | Käyttötarkoitus | Koodiluokka |
| :--- | :------- | :------- | :------ | :-------------- | :---------- |
| | peli | | CharacterModelLoader.**cs** | Tämä on `defenssiluokka` | |
| | pilvi | klaani | ClanModelLoader.**cs** | Tämä on klaanin perustiedot (ja ehkä jäsenet) | |
| | peli | | FurnitureModelLoader.**cs** | Tämä on `huonekalu` | |
| | pilvi | pelaaja | CustomCharacterModels.**json** | Tämä on `pelihahmo` (ja hahmogalleria) | |
| | pilvi | klaani | RaidGameRoomModels.**json** | Tämä on huone tai `pelikenttä` | |
| | pilvi | klaani | InventoryItems.**json** | Klaanin varastossa olevat huonekalut | |
| | pelaaja | laite | [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html) | Pelaajan paikalliset asetukset | |

Jos Varasto on tiedoston nimi niin tiedosto on talletettu pelaajan laitteelle ko. nimellä [Application.persistentDataPath](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html) hakemistoon.  
Jos Varasto on C# kooditiedoston nimi, niin tiedot luodaan (väliaikaisesti) ko. luokassa.

Testejä varten on olemassa [TestData](https://github.com/Alt-Org/Altzone/tree/main/TestData) hakemisto johon voi laittaa testauksessa tarvittavia tiedostoja.