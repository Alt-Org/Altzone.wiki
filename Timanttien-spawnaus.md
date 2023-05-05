Scenessä on 4 timanttispawneria, joissa on photonview komponentti ja SpawnDiamondBounds scripti, joka hoitaa spawnaamisen:

![Altzone - 30-Battle - Windows, Mac, Linux - Unity 2021 3 16f1 Personal _DX11_ 4 5 2023 13 27 53](https://user-images.githubusercontent.com/104754157/236179320-46da9895-f702-45da-b97a-b8ece4671eec.png)

# Muuttujat
![Näyttökuva 2023-05-04 135000](https://user-images.githubusercontent.com/104754157/236183783-ed901dab-b74f-4ddd-a78c-98aebeb381ba.jpg)

DiamondObject ja DiamondObject2 ovat timanttilajit jota halutaan spawnata. Diamond on spawnattava timantti. SpawnPoints-objektin childobjectit on paikat joihin voi spawnata. SpawnPoint on korkein spawni-paikka. SpawnSpace on väli, joka koodissa laitetaan spawni-paikkojen väliin Y-akselilla. 
Min- ja MaxSpawnTime:n väliltä valitaan randomilla milloin seuraava timantti spawnataan, eli kuvassa 5-10 sekunnin väliltä. MaxChance on DiamondObject2 spawnaus todennäköisyys, eli 4 = 1/4 = eli 25% todennäköisyys. SpawnPointsArray:hin lisätään koodissa spawnauspaikat. Center ja Size vaikuttaa kuvassa näkyviin punaisiin gizmoihin, mutta ne on nykyään turhia. SpawnY on koodissa randomilla valittu spawni-paikka, johon timantti spawnataan. PlayerLimit on kuinka monta pelaajaa pitää olla scenessä, jotta spawnerit toimii. StartBool menee falseksi, kun pelaajat scenessä, jolloinka timanttispawnerit alkavat toimia. View on timanttispawnerin PhotonView-komponentti. Private muuttuja Chance on randomilla valittu numero 0-3 väliltä, ja jos se on 3 niin DiamondObject2 spawnataan. Private muuttuja LastSpawnY on viimeisin spawnipaikka.

# Koodi
### Start
![Näyttökuva 2023-05-05 125323](https://user-images.githubusercontent.com/104754157/236428012-4b7aaaf5-158f-435f-8bc9-2e36fd887f76.jpg)

Startissa spawni-paikat laitetaan listaan oikeilla väleillä, jonka jälkeen MasterClient kutsuu Spawndiamond funktiota, ja aloittaa ajastimen.

### SpawnDiamond
![Näyttökuva 2023-05-05 130202](https://user-images.githubusercontent.com/104754157/236429657-3fc48bc8-e051-4274-8539-ef5910c52b08.jpg)

Kun ajastin on kulunut, while-loopissa valitaan randomilla spawnipaikka ja varmistetaan, että se ei ole sama kuin viimeisin. Sitten tehdään DiamondRPC-kutsu, ja lähetetään SpawnY ja Chance muuttujat DiamondRPC funktioon, jolloin varmistetaan, että kaikki clientit spawnaavat oikean timantit oikeaan paikkaan.

### DiamondRPC
![Näyttökuva 2023-05-05 132002](https://user-images.githubusercontent.com/104754157/236433432-8b7a7581-b378-4f9d-82f2-c61d08c39c36.jpg)

Kun Pelaajat scenessä, valitaan spawnattava timanttilaji. Timantti spawnataan aikaisemmin randomilla valittuun paikkaan, laitetaan spawnerin childobjektiksi ja laitetaan timantti "päälle". Sitten Masterclientti kutsuu SpawnDiamond funktiota uudelleen ja laittaa taas ajastimen päälle.