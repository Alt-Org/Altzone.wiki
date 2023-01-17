Koitetaan kirjata tähän pelin käyttämät fyysiset tietovarastot.

| Nimi | Sijainti | Käyttötarkoitus |
| :--- | :------- | :-------------- |
| X | CharacterModelLoader.**cs** | X |
| X | ClanModelLoader.**cs** | X |
| X | FurnitureModelLoader.**cs** | X |
| X | CustomCharacterModels.**json** | X |
| X | RaidGameRoomModels.**json** | X |
| X | InventoryItems.**json** | X |
| X | [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html) | X |

Jos Sijainti on tiedoston nimi niin tiedosto on talletettu pelaajan laitteelle ko. nimellä [Application.persistentDataPath](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html) hakemistoon.  
Jos Sijainti on C# kooditiedoston nimi, niin tiedot luodaan (väliaikaisesti) ko. luokassa.

Testejä varten on olemassa [TestData](https://github.com/Alt-Org/Altzone/tree/main/TestData) hakemisto johon voi laittaa testauksessa tarvittavia tiedostoja.