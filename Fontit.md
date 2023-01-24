Tälle sivulle dokumentoidaan tässä projektissa käytetyt fontit.

Fontteja käytetään pelissä ja mahdollisesti muissa peliin liittyvissä oheismateriaaleissa.

**Fontit:**
[Work Sans](https://fonts.google.com/specimen/Work+Sans) 

Unity -> Käytetään tekstin komponentina TextMesh Pro:ta, Huom. EI Legacy Text!


## **Pikaohje uusien fonttien lisäämiseen**
[Youtube esimerkki video](https://www.youtube.com/watch?v=gMd0xDEFE20)

### Fontin lisääminen hakemistoon
Formaatti - Type True Font (.tff) tai Open Type Font (.otf)

Jos kyseessä on netistä ladattu fontti niin ennen fontin lataamista tarkista sen käyttöehdot! **Ehdottomasti** CC0 lisenssi tai Free for Commercial Use.

Uudet fontit lisätään Unity projektiin alustavasti kansioon Assets => TextMesh Pro => Fonts, johon fontille nimetään oman niminen kansio. Lisääminen tapahtuu raahaamalla fontti tiedoston kansioon. Jos ladatun fontin mukana tuli OFL-dokumentti lisääthän sen myös fontin kanssa kansioon. HUOM! Sama koskee lisenssitiedostoa!

### Fontin käyttöön otto

Jotta .tff tai .otf tiedostona tuotu fontti saadaan otettua käyttöön niin se pitää muuttaa ensin fontti assetiksi. Hakemalla Unityn yläpalkista Windows=>TextMeshPro=>FontAssetCreator ja raahaamalla .tff/.otf tiedoston Source Font File palkkiin ja painamalla Generate Font Atlas saadaan luotua tarvittava fontti assetti.

Kuvassa esimerkkinä toivottu kansio rakenne, johon on käyty lisäämässä .tff muodossa halutut fontit ja avattuna Font Asset Creator.

![Fontti esimerkki](https://user-images.githubusercontent.com/103247122/214368117-2951e87c-dfd9-43fb-9edb-515dc39b0d42.PNG)

Hienoa, nyt fontin pitäisi olla valmis käytettävissä! :)

### Kansion sisällön viimeistely

Unity todennäköisesti luo uuden fontti assetin samaan kansioon, missä .tff/.otf sijaitsee. Suositeltavaa siirtää tämä fontti assetti Assets=>TextMeshPro=>Resources=>Fonts&Materials alle oman nimiseen kansioon.

![Fontti esimerkki 2](https://user-images.githubusercontent.com/103247122/214369986-5a194b99-fc0a-40b9-8f5c-af47e295464a.PNG)

