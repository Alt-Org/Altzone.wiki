Koitetaan kirjata tähän pelin käyttämät fyysiset tietovarastot.

| Nimi | Sijainti | Käyttötarkoitus |
| :--- | :------- | :-------------- |
| X | CharacterModelLoader.**cs** | Tämä on defenssiluokka |
| X | ClanModelLoader.**cs** | Tämä on klaanin perustiedot (ja ehkä jäsenet) |
| X | FurnitureModelLoader.**cs** | Tämä on huonekalu |
| X | CustomCharacterModels.**json** | Tämä on pelihahmo (ja hahmogalleria) |
| X | RaidGameRoomModels.**json** | Tämä on huone tai pelikenttä |
| X | InventoryItems.**json** | Klaanin varastossa olevat huonekalut |
| X | [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html) | Pelaajan paikalliset asetykset |

Jos Sijainti on tiedoston nimi niin tiedosto on talletettu pelaajan laitteelle ko. nimellä [Application.persistentDataPath](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html) hakemistoon.  
Jos Sijainti on C# kooditiedoston nimi, niin tiedot luodaan (väliaikaisesti) ko. luokassa.

Testejä varten on olemassa [TestData](https://github.com/Alt-Org/Altzone/tree/main/TestData) hakemisto johon voi laittaa testauksessa tarvittavia tiedostoja.