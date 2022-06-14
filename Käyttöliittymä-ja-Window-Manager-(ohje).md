Tässä yksinkertainen ohje pelin käyttöliittymän tekemiseen Window Managerin kanssa (avulla).  
Window Manager on se komponentti joka vastaa että voidaan siirtyä ikkunasta ja levelistä toiseen ja haluttaessa takaisin.

### Scenes

Scenes kansiossa on tyypillisesti pelin levelit (scene).
Jokaiselle levelille tarvitaan oma määrittely `SceneDef` jonka kautta voidaan ladata haluttu leveli tarvittaessa.

### Windows

Windows kansiossa on tyypillisesti "ikkunat". Ikkuna on normaalisti prefab ja Window Manageri osaa näyttää sen (tarvittaessa instantioimalla) ja aktivoimalla sen. Testausta varten ikkuna prefab voidaan liittää suoraan leveliin.  
Jokaiselle ikkunalle tarvitaan oman `WindowDef` määrittely jotta Window Manageri osaa avata ja sulkea ikkunan.

### DefaultWindow

Jokaisessa levelissä on hyvä olla `DefaultWindow` komponentti jotta levelin ensimmäinen ikkunan saadaan avattua automaattisesti kun leveli käynnistetään.