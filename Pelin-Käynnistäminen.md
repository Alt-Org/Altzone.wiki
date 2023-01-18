### Pelin Käynnistäminen Ensimmäisellä Kerralla
Peli tarvitsee toimiakseen **[[Pelin Tietovarastot]]**, joista osa luodaan pelin ensimmäisellä käynnistyskerralla:
1) `CustomCharacterModels.json`
2) `InventoryItems.json`
3) `RaidGameRoomModels.json`

Nämä tiedostot sijaitsevat meillä [TestData](https://github.com/Alt-Org/Altzone/tree/main/TestData) hakemistossa ja ne kopioidaan [Application.persistentDataPath](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html) hakemistoon. Kopioinnin hoitaa **[[BootLoader]]**