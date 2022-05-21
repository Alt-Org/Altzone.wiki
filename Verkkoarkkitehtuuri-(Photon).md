Tässä kuvataan lyhyesti Photon verkkoarkkitehtuuri.

### Lobby

Lobbyssä (level) luodaan huone peliä varten ja loput pelaajat liityvät siihen. Kun kaikki on valmista niin peli käynnistetään. Kun peli päättyy niin pelaajat siirtyvät katsomaan lopputuloksen.

Leveleiden lataus on kätevintä hoitaa käyttämällä:
* `PhotonNetwork.AutomaticallySyncScene = true`
* `PhotonNetwork.LoadLevel("battle")`
* `PhotonNetwork.LoadLevel("game over")`

Huoneen ja pelaajien tiedot välitetään [Photon Custom Properties](https://doc.photonengine.com/en-us/pun/current/gameplay/synchronization-and-state#custom_properties) välityksellä.

#### Huoneen tiedot

| Avain | Tyyppi | Selitys |
|:----- |:------ |:------- |
| "pc" | int | Pelaajien lukumäärä
| "tb" | str | "Sinisen" tiimin nimi
| "tr" | str | "Punaisen" tiimin nimi

#### Pelaajien tiedot

| Avain | Tyyppi | Selitys |
|:----- |:------ |:------- |
| "pp" | int | Pelaajan pelipaikan tunnus
| "mk" | int | Pelaajan pelihahmon tunnus

#### Pelin lopputuloksen tiedot (huoneessa)

| Avain | Tyyppi | Selitys |
|:----- |:------ |:------- |
| "tw" | int | Voittaneen joukkueen tunnus
| "t1" | int | "Sinisen" tiimin tulos
| "t2" | int | "Punaisen" tiimin tulos

### Battle

Battle (levelissä) tapahtuu varsinainen pelaaminen.

### Game Over

Game Over (levelissä) näytetään pelin lopputulos.