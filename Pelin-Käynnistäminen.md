### Avoimia Asioita

Meillä on tälle hetkellä kaksi `TestData` hakemistoa! Olisi selkeämpää jos niitä olisi vain yksi jolloin tietää missä on ajantasalla olevat tiedot.

Pelin varsinaista ensimmäistä käynnistystä varten tarvitaan osa `TestData` hakemiston tiedostoista omassa "_ProductionData_" hakemistossa.  
Näihin kuuluu 
* kaikki pelin staattiset `model` määrittelyt jos ne on laitettu esim. JSON tiedostoihin
* pelin aloituksessa tarvittavat muut tiedostot esim. pelaajan paikallisen tilan osalta jos tiedostoja ei luoda lennossa (tyhjänä/kovakoodattuna)

Suunnitelma/määrittely miten peli käynistyy ja miten pelin käynistyminen näkyy itse pelaajalle puuttuu.

### Pelin Käynnistäminen Ensimmäisellä Kerralla
Peli tarvitsee toimiakseen **[[Pelin Tietovarastot]]**, joista osa luodaan pelaajan laitteelle ensimmäisellä käynnistyskerralla:
1) `CustomCharacterModels.json`
2) `InventoryItems.json`
3) `RaidGameRoomModels.json`

Nämä tiedostot sijaitsevat meillä [TestData](https://github.com/Alt-Org/Altzone/tree/main/TestData) hakemistossa ja ne kopioidaan pelaajan laitteelle [Application.persistentDataPath](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html) hakemistoon. Kopioinnin hoitaa **[[BootLoader]]**.

### Pelin Käynnistäminen Normaalisti

Pelin normaali käynnistäminen voidaan tehdä kun kaikki edellytykset (pelin ajonaikaiselle ympäristölle) on olemassa.

#### Vaatimukset Pelin Ajonaikaiselle Ympäristölle 

Peli voidaan suunnitella [KISS-periaatteen](https://fi.wikipedia.org/wiki/KISS-periaate) mukaan jolloin peli ei suotu käynnistymään jos kaikki vaatumkset pelin ajonaikaiselle ympäristölle eivät täyty.  
Tämähän on helppo toteuttaa mutta aika tylyä itse pelaajan näkökulmasta.

Toinen vaihtoehto on että peli käynnistyy mutta ne toiminnot jotka eivät ole käytettävissä (esim. verkko- tms. muun ongelman takia) on estetty ja merkitty "ei käytettävissä".  
Tämä on jo paljon haastavampaa koska käyttöliittymän täytyy osata adaptoitua toimintojen käytettävyyden mukaan. Tämä koskee lähinnä verkosta riippuvaisia palveluita.