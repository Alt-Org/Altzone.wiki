Pelaajan prefabi(t)

Pelaajan prefabeille on useita vaatimuksia sekä toiminnallisuuden että testattavuuden näkökulmista.  
Toiminnalliset vaatimukset pelimekaniikan osalta löytyvät pääosin [GDD:stä](https://docs.google.com/document/d/1RXXiOBJcNjPKxR5r0DbW24In67UErUZX4qc8tm7NxCw/edit#heading=h.yi8gsjoxvg0z).

Tällä sivulla luetellaan enemmänkin vaatimuksia ja niiden toteutuksia UNITY Editorin ja siinä testauksen näkökulmasta.

### Pelaaja jää näkyviin (muissa instanseissa) vaikka hän poistuu pelistä

Pelaaja voi poistua pelistä tarkoituksella tai esim. verkkovirheen takia. Peli ei saa päättyä muilta pelaajilta tähän vaan heidän on voitava jatkaa peliä tavalla tai toisella.

### Pelin aloitus ja pallon uudelleen aloitus

Pelin aloitusta ja pallon uudelleen aloitusta on voitava testata yhdellä, kahdella ja useammalla pelaajalla paikallisesti ja verkossa.