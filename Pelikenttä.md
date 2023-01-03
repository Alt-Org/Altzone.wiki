#### GameplayArea prefab

### Areenan koko
GameplayArea-prefabin inspectorissa määritellään pelikentän leveys ja korkeys world-koordinaatiston mittoja käyttäen.


### Kilvenkääntymisruudukko
Kilvenkääntymisruudukon koko määritetään antamalla ruutujen määrä pysty- sekä vaakasuunnassa.


### Liikkumisruudukko
Liikkumisruudukon koko määritetään antamalla kerroin, joka kertoo kuinka monta liikkumisruutua yhden kilvenkääntymisruudun sisään mahtuu per sivu. Eli kertoimen neliö (kerroin potenssiin kaksi) antaa liikkumisruutujen määrän yhden kilvenkääntymisruudun sisällä.


### Keskialue
Keskusalueen koko annetaan määrittämällä kuinka monta kilvenkääntymisruutua on sen korkeus.


### Seinäcolliderit
GameplayArean inspektorissa annetaan viittaukset lapsiobjekteista löytyville seinäcollidereille, jotta niiden koko voidaan määrittää annettujen mittojen mukaan.

Takaseinien colliderit voidaan asettaa toimimaan triggereinä `_isBackWallsTriggers` booleanin avulla.


### Muurinpalat
Muurinpalojen koko säädetään ohjelmallisesti vastaamaan yhtä kilvenkääntymisruudun korkeutta. Nykyisillä muurispriteillä niiden leveydeksi on kokeellisesti määritetty arvo `const float BrickSpriteWidth = 2.35f`


### Hahmojen aloituspaikat
Pelaajien aloituspaikat määritetään GameplayArean inspektorissa. (Tällä hetkellä liikkumisruudukon koordinaateilla)


### Diamonds
GameplayArean lapsiobjekteista löytyvien timanttien tarkoitus on estää ammuksen jäämistä pomppimaan keskelle kenttää niin, ettei kumpikaan joukkue yllä siihen.