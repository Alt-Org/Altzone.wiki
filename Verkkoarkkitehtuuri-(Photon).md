Tässä kuvataan lyhyesti Photon verkkoarkkitehtuuri.

### Lobby

Lobbyssä luodaan huone peliä varten ja loput pelaajat liityvät siihen. Kun kaikki on valmista niin peli käynnistetään.

Käynnistys on kätevintä hoitaa käyttämällä:
* `PhotonNetwork.AutomaticallySyncScene = true`
* `PhotonNetwork.LoadLevel("battle")`

Huoneen ja pelaajien tiedot välitetään Battle-leveliin `Photon Custom Properties` välityksellä.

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

#### Pelin lopputuloksen tiedot

| Avain | Tyyppi | Selitys |
|:----- |:------ |:------- |
| "tw" | int | Voittaneen joukkueen tunnus
| "t1" | int | "Sinisen" tiimin tulos
| "t2" | int | "Punaisen" tiimin tulos

### Battle

### Game Over