`Huom! Tämä sivu koskee vanhentunutta versiota vuodelta 2022`

Pelaajan prefabi(t)

Pelaajan prefabeille on useita vaatimuksia sekä toiminnallisuuden että testattavuuden näkökulmista.  
Toiminnalliset vaatimukset pelimekaniikan osalta löytyvät pääosin [GDD:stä](https://docs.google.com/document/d/1RXXiOBJcNjPKxR5r0DbW24In67UErUZX4qc8tm7NxCw/edit#heading=h.yi8gsjoxvg0z).

Tällä sivulla luetellaan enemmänkin vaatimuksia ja niiden toteutuksia UNITY Editorin ja siinä testauksen näkökulmasta.

## Vaatimuksia pelaajan ja kilven rakenteelle

![](https://github.com/Alt-Org/Altzone-Examples/blob/main/Doc/player_and_shield_variations.gif).
![](https://github.com/Alt-Org/Altzone-Examples/blob/main/Doc/player_and_shield_variations_2.gif).

Pelaajalla ja kilvellä on kummallakin 5 eri muotoa jotka toimivat pareittain kuvan mukaan.  
Jokaiselle muodolle on oma grafiikka ja collider sekä pelaajalle (1) että kilvelle (2). Kilven näkyvyys riippuu pelin tai pelaajan tilasta.

### Pelaajan tila (mode) pelissä

Pelaaja voi olla joistakin näistä eri tiloista pelin aikana.

| Päätila               | L | Liikkuminen | Pääcollider | Kilpicollider | Selitys |
|:--------------------- | - |:-----------:|:-----------:|:-------------:|:------- |
| Haamu (super ghosted) | S | Kyllä | -- | -- | Pelaajan alkutila silloin kun pallo laitetaan peliin (1) |
| Haamu (ghosted)       | g | Kyllä | -- | -- | Pelaajan tila jos pallo osuu päähän tai kilpeen |
| Normaali (normal)     | n | Kyllä | on | (2) | Pelaajan normaali pelitila aina kun pallo  poistuu pelaajan pelialueelta |
| Ryöstö (raid ghosted) | R | -- | -- | --- | Pelaaja on aloittanut ryöstön. |
| Ryöstö (raid return)  | o | -- | -- | --- | Pelaaja on lopettanut ryöstön. |
| Poistunut (3)         | - | -- | -- | --- | Tahallinen tai tahaton pelaajan poistuminen, verkkovirhe tms. |

Poissa Käytöstä
| Jäätynyt (frozen)     | F | -- | on | (2) | Pelaaja on jäätynyt kun pallo saapuu pelaajan pelialueelle. Voi laittaa päälle Persistent Game Settingseistä. |
|:--------------------- | - |:-----------:|:-----------:|:-------------:|:------- |

L = Tilan lyhenne  
(1) Super Ghosted tila estää Frozen tilaan menemisen. Tämä siksi että pallo (haluaa) pakottaa pelaajat aina Frozen tilaan kun pallo tulee pelaajan joukkueen pelialueelle.  
(2) Kilpicollider tila riipppuu pelaajan etäisyydestä tiimin toiseen pelaajaan. Jos tiimissä on yksi pelaaja niin Kilpicollider voidaan "pakottaa" päälle testausta varten [[RuntimeGameConfig]] asetuksista.  
(3) Tämä ei ole varsinaisesti tila koska siitä ei pääse pois (toistaiseksi).

Erikoistilat voivat olla "päällekkäisiä" normaalitilojen kanssa.

Pelaaja voi jäätyneenä ollessan lamaantua.  
Kun lamaannus loppuu niin pelaaja palaa takaisin jäätyneeseen tilaan jos pallo on vielä pelaajan puolella, muuten normaalitilaan. On myös mahdollista että pallo osuu uudestaan lamaantuneeseen pelaajaan ennen kuin tämä ehtii toipua lamaannuksesta.

| Erikoistila | Liikkuminen | Pääcollider | Kilpicollider | Selitys |
|:----------- |:-----------:|:-----------:|:-------------:|:------- |
| Lamaantunut (stunned)  | -- | (1) | (1) | Pelaaja on lamaantunut 3 sek kun pallo osuu täysin kääntyneeseen kilpeen |

(1) Collider tila riipppuu päätilasta, erikoistila ei vaikuta tähän lainkaan.

## Pelaaja jää näkyviin (muissa instanseissa) vaikka hän poistuu pelistä

Pelaaja voi poistua pelistä tarkoituksella tai esim. verkkovirheen takia. Peli ei saa päättyä muilta pelaajilta tähän vaan heidän on voitava jatkaa peliä tavalla tai toisella.

## Pelin aloitus ja pallon uudelleen aloitus

Pelin aloitusta ja pallon uudelleen aloitusta on voitava testata yhdellä, kahdella ja useammalla pelaajalla paikallisesti ja verkossa.

## Verkon yli instantiointi

Verkon yli instantiointi tapahtuu kolmen prefabin "ketjussa" koska vaatimuksena on se että pelaajan "avatar" jää kentälle vaikka pelaaja poistuu pelistä.

**(1)** Itse levelissä on oltava yksi prefab joka käynnistää instantioinnin. Tämän hoitaa `PlayerDriverPhoton` luokka.  
Koska instantiointi tapahtuu `PhotonNetwork.Instantiate` API kutsulla niin tähän tarvitaan sen prefabin nimi joka instantioidaan jokaiselle pelaajalle verkon yli. Tämä prefab sijaitsee `Resources` kansiossa jotta Photon voi instantioida sen jokaiselle pelaajalle erikseen.

**(2)** Photon prefab (`IPlayerDriver`) vastaa kaikesta verkkoliikenteestä ja sen ohjaamisesta käsittelyyn paikallisesti ja tarvittaessa verkon yli.  
Tämä on myös vastuussa siitä että paikallinen pelaajan pelihahmo instantioidaan. Pelihahmoa hoitaa `PlayerActor` tai `PlayerActor2` luokka.  
Koska `IPlayerDriver` on tilaton komentorajapinta _pelaamiseen_ niin sillä on tukena `IPlayerDriverState` joka on vastuussa pelihahmon tilasta ja sen muutoksista.

**(3)** Paikallinen prefab (`IPlayerActor`) vastaa paikallisen pelaajan pelihahmon toiminnasta.

Huomaa että *paikallinen pelaaja* voi tarkoittaa fyysistä ihmistä joka pelaa tätä peliä että pelissä olevaa "ohjelmallista paikallista pelaajaa" joka on vastuussa oman paikallisen pelihahmon liikuttamisesta jne. *Analogia lienee kuitenkin vahva.*

## Testaus

Testausta varten on levelit `te-test-player-offline` ja `te-test-player-online`.

Paikallista testausta varten on oma luokka `PlayerDriverStatic` ja tähän liittyvät vastaavat prefabit jotta pelihahmoa voi testata "ilman verkkoa".

Huomaa että normaalisti Player Prefab instanssi otetaan `RuntimeGameConfig.Prefabs.GetPlayerPrefab` kautta mutta testausta varten tämän voi asettaa itse haluamakseen `PlayerDriver` prefabeissa (DebugSettings.playerPrefab).