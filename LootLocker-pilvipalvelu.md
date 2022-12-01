Pelissä on käytössä `LootLocker` pilvipalvelu (Package Managerin kautta).

LootLockerin käyttö vaatii jonkin verran etukäteissuunnittelua ja näkemyksen miten tätä palvelua halutaan käyttää.  
Tällä sivulla on kuvattu palvelun käytön tekninen osuus ottamatta kantaa miten sitä käytetään itse pelissä.

Pyrimme siihen että LootLocker voidaan kytkeä helposti pois päältä tarpeen mukaan.  
Tätä varten on C# define **USE_LOOTLOCKER**. Kaikki se koodi joka on suoraan riippuvainen LootLocker packagesta olisi hyvä laittaa e.m. definen taakse jotta peli voidaan buildata ilman LootLocker riippuvuutta.

#### Tietosuoja ja pelaajasta kerättävät tiedot

Pelaajalle annetaan yksikäsitteinen tunniste jolla pelaaja tunnistetaan LootLocker palvelussa.  
Pelajasta talletetaan hänen itse itselleen antama nimimerkki sekä mahdollisesti pelaamisesta ja pelin edistymisestä kerättyjä tietoja.

#### LootLocker käyttö

`Altzone.Scripts.Service.LootLocker` nimiavaruus sisältää luokat joiden kautta pelistä voi käyttää LootLocker palveluita.

#### LootLocker toteutus

`Prg.Scripts.Service.LootLocker` nimiavaruus sisältää varsinaisen LootLocker integraation.

#### PlayerDataCache

`PlayerDataCache` luokassa on tallessa pelaaajan tunniste jolla pelaaja on kytketty LootLocker palveluun.

Jos pelaaja haluaa siirtää LootLocker tilinsä toiseen laitteeseen tämä olisi mahdollista UpdatePlayerGuid metodilla.  
_(tämä vaatii erillisen oman määrityksen ja toteutuksen.)_

#### API Keys

LootLocker API Keys ja muu konfiguraatio löytyy [LootLockerin oman Hallintakäyttöliitymän kautta](https://console.lootlocker.com/).

Avaimet ja muu 'salassa pidettävät' tiedot talletetaan UNITY asset tiedostoihin ja luetaan sieltä ajonaikana tarvittaessa.  
Katso `MenuLootLocker`.