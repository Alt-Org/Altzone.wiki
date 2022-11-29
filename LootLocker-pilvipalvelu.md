Pelissä on käytössä `LootLocker` pilvipalvelu (Package Managerin kautta).

Pyrimme siihen että LootLocker voidaan kytkeä helposti pois päältä tarpeen mukaan.  
Tätä varten on C# define **USE_LOOTLOCKER**. Kaikki se koodi joka on suoraan riippuvainen LootLocker packagesta olisi hyvä laittaa e.m. definen taakse jotta peli voidaan buildata ilman LootLocker riippuvuutta.

#### LootLocker käyttö

`Altzone.Scripts.Service.LootLocker` nimiavaruus sisältää luokat joiden kautta pelistä voi käyttää LootLocker palveluita.

#### LootLocker toteutus

`Prg.Scripts.Service.LootLocker` nimiavaruus sisältää varsinaisen LootLocker integraation.

#### API Keys

LootLocker API Keys ja muu konfiguraatio löytyy [LootLockerin oman Hallintakäyttöliitymän kautta](https://console.lootlocker.com/).

Avaimet ja muu 'salassa pidettävät' tiedot talletetaan UNITY asset tiedostoihin ja luetaan sieltä ajonaikana tarvittaessa.  
Talletus tapahtuu UNITY Editorin Window menun kautta ja varsinaiset API key tiedot on kovakoodattu `MenuLootLocker` luokkaan joka on käytettävissä vain Editorissa.