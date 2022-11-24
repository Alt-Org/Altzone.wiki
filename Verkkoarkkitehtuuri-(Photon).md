`Huom! Tämä sivu koskee vanhentunutta versiota vuodelta 2022`

Tässä kuvataan lyhyesti Photon verkkoarkkitehtuuri.

### Lobby

Lobbyssä (level) luodaan huone peliä varten ja loput pelaajat liityvät siihen.  
Kun kaikki on valmista niin peli käynnistetään.  
Kun peli päättyy niin pelaajat siirtyvät katsomaan lopputuloksen.

Leveleiden lataus on kätevintä hoitaa käyttämällä:
* `PhotonNetwork.AutomaticallySyncScene = true` (1)
* `PhotonNetwork.LoadLevel("battle")`
* `PhotonNetwork.LoadLevel("game over")`

_(1) tällä on tosin se ikävä sivuvaikutus että Master Client ei voi poistua toiseen leveliin "ottamatta mukaan" kaikkia muita pelaajia ilman kikkailua._

Huoneen ja pelaajien tiedot välitetään [Photon Custom Properties](https://doc.photonengine.com/en-us/pun/current/gameplay/synchronization-and-state#custom_properties) välityksellä. Avaimien nimet ja muut tähän liittyvät vakiot löytyvät [PhotonBattle](https://github.com/Alt-Org/Altzone/blob/main/Assets/Altzone/Scripts/Battle/PhotonBattle.cs) luokasta.

#### Huoneen tiedot

| Avain | Tyyppi | Selitys |
|:----- |:------ |:------- |
| "pc" | int | Pelaajien lukumäärä
| "tb" | str | "Sinisen" tiimin nimi
| "tr" | str | "Punaisen" tiimin nimi

#### Pelaajien tiedot

| Avain | Tyyppi | Selitys |
|:----- |:------ |:------- |
| "pp" | int | Pelaajan pelipaikan tunnus (numero)
| "mk" | int | Pelaajan pelihahmon tunnus

#### Pelin lopputuloksen tiedot (huoneessa)

| Avain | Tyyppi | Selitys |
|:----- |:------ |:------- |
| "wt" | int | Voiton syy (tyyppi)
| "tw" | int | Voittaneen joukkueen tunnus (numero)
| "t1" | int | "Sinisen" tiimin tulos
| "t2" | int | "Punaisen" tiimin tulos

Pelaajan pelipaikan tunnus (numero) ja sen merkitys
| Avain | Selitys | Lisäselitys |
|:----- |:------- |:----------- |
| 1 | Pelajaa 1 | Tiimi 1
| 2 | Pelajaa 2 | Tiimi 1
| 3 | Pelajaa 3 | Tiimi 2
| 4 | Pelajaa 4 | Tiimi 2
| 0 | Vieras | Odottaa pelipaikkaa
| 10 | Tarkkailija | Seuraa peliä


Joukkueen tunnus (numero)
| Avain | Selitys |
|:----- |:------- |
| 0 | Tuntematon
| 1 | "Sininen" joukkue
| 2 | "Punainen" joukkue

Voiton syy (tyyppi)
| Avain | Selitys |
|:----- |:------- |
| 0 | Tuntematon
| 1 | Pistevoitto
| 2 | Luovutusvoitto
| 3 | Tasapeli

### Battle

Battle (levelissä) tapahtuu varsinainen pelaaminen.  
Kun peli päättyy niin lopputulos päivitetään pelaajat siirtyvät katsomaan sen.

### Game Over

Game Over (levelissä) näytetään pelin lopputulos.

### Verkkoviiveen testaus

[test_PhotonLagSimulationGui](https://github.com/Alt-Org/Altzone/tree/test_PhotonLagSimulationGui) haara sisältää [PhotonLagSimulationGui.cs](https://doc.photonengine.com/en-us/pun/current/troubleshooting/photon-lag-simulation-gui) ja testi levelin lagin simuloimiseen ja testaukseen.

### Kuva luokista

Battle.Test verkkopelinkoodi on toteutettu seuraavien luokkien ja rajapintojen avulla:
* `IGameplayManager` vastaa pelaajien "kirjanpidosta".
* `IPlayerDriver` on komentorajapinta jonka kautta pelihahmot saadaan tekemään haluttuja asioita.
* `PlayerDriverState` on apuluokka joka osaa käsitellä monimutkaisemmat pelaajan tilaan liittyvät asiat kuin PlayerDriver.
* `IPlayerActor` on vastuussa pelihahmon visuaalisesta osuudesta.
* `IPlayerActorCollision` välittää törmäykset PlayerActor luokasta PlayerDriver luokalle jotta se voikäsitellä ne.


![Kuva](https://github.com/Alt-Org/Altzone-Examples/blob/main/Doc/AltzonePlayerClasses.jpg)