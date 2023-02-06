Tähän tulee miten Battle peli käynnistetään eli pelaajat pääsevät pelaaman sitä tavalla tai toisella.  
Sekä miten käynnissä olevaan peliin voi liittyä katselijaksi.

Pelisuunnitelmassa on vaatimuksena että jos pelaaja lopettaa niin pelihahmo jää edelleen peliin näkymään eikä katoa itsekseen (kuten Photon tekee oletusarvoisesti).

Samoin pitää varmistaa että jos Master Client lopettaa niin peli voi jatkua tästä huolimatta kaikissa tilanteissa ja joku muu pelajaa jatkaa automaattisesti Master Clientin roolissa saumattomasti.  
Eritysesti _PhotonNetwork.AutomaticallySyncScene_ (true) käyttö on tarkistettava sillä jos Master Client vaihtaa sceneä niin muut pelaajat seuraavat perässä, paitsi virhetilanteissa kun Master Client putoaa pois verkosta Photon pelastaa tilanteen.

Katso myös [Pelin Raid Käynnistäminen](https://github.com/Alt-Org/Altzone/wiki/Pelin-Raid-K%C3%A4ynnist%C3%A4minen).