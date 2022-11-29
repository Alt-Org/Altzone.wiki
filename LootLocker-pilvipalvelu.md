Pelissä on käytössä `LootLocker` pilvipalvelu (Package Managerin kautta).

Pyrimme siihen että LootLocker voidaan kytkeä helposti pois päältä tarpeen mukaan.  
Tätä varten on C# define **USE_LOOTLOCKER**. Kaikki se koodi joka on suoraan riippuvainen LootLocker packagesta olisi hyvä laittaa e.m. definen taakse jotta peli voidaan buildata ilman LootLocker riippuvuutta.