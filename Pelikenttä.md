### Areenan koko
GameplayArea-prefabin inspectorissa määritellään pelikentän leveys ja korkeus world-koordinaatiston mittoja käyttäen.


### Ruudukko
Peliruudukon koko annetaan ruutujen määrällä korkeus- ja leveyssuunnassa. `GridOverlay`vastaa ruudukon piirtämisestä pelin alettua.


### Keskialue
Keskialueen koko annetaan määrittämällä kuinka monta ruutua on sen korkeus.


### Seinäcolliderit
GameplayArean inspectorissa annetaan viittaukset lapsiobjekteista löytyville seinäcollidereille, jotta niiden koko voidaan määrittää annettujen mittojen mukaan.


### Muurinpalat
Muurille annetaan korkeus ruutujen määrässä. Nykyisillä muurispriteillä niiden leveydeksi on kokeellisesti määritetty arvo `const float BrickSpriteWidth = 2.35f`. Lisäksi muurinpaloille määritetään, kuinka monta ammuksen osumaa ne kestävät.


### Hahmojen aloituspaikat
Pelaajien aloituspaikat määritetään GameplayArean inspektorissa. (Tällä hetkellä liikkumisruudukon koordinaateilla)


### Diamonds
GameplayArean lapsiobjekteista löytyvien timanttien tarkoitus on estää ammuksen jäämistä pomppimaan keskelle kenttää niin, ettei kumpikaan joukkue yllä siihen.