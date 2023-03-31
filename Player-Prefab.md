### Verkon yli instantiointi
Battle-pelin käynnistyessä `PhotonPlayerDriverInstantiate` instantioi Photon prefabin `PlayerDriverPhoton`, joka sijaitsee `Resources`-kansiossa, jotta Photon voi instantioida sen jokaiselle pelaajalle erikseen.

Photon prefab vastaa kaikesta verkkoliikenteestä ja sen ohjaamisesta käsittelyyn paikallisesti ja tarvittaessa verkon yli. Tämä on myös vastuussa siitä että paikallinen pelaajan pelihahmo instantioidaan. Pelihahmoa hoitaa `PlayerActor`-luokka.
Photon prefabilla on lisäksi apuna `PlayerDriverState` joka on vastuussa pelihahmon tilasta ja sen muutoksista.


### Hahmojen kilvet

Hahmojen kilvet muodostetaan trigger box collidereista, ja hahmon koko on sidottu ruudukon kokoon niin, että yksi box collider vastaa yhtä ruutua. Jokaiselle box colliderille asetetaan kulma, jonka suuntaan ammus kimpoaa. Kun ammus osuu box collideriin, sen paikka ruudukolla tarkistetaan `GridManager`-luokalta ja ammus siirretään sen ruudun keskipisteeseen. Ammukselle annetaan uusi nopeus, jonka kulma lasketaan hahmon suhteellisesta rotaatiosta ja box colliderille asetetusta kulmasta. Collider otetaan pois päältä lyhyeksi aikaa osumisen jälkeen.

Tieto kilpeen osumisesta lähetetään `PlayerActor`-luokalle, joka pitää kirjaa kilven osumista. Hahmon Paksunahkaisuus (Resistance) kertoo kuinka monta osumaa kilpeen voi tulla ennen kuin kilpi vääntyy ja vaihtaa muotoa.

`ShieldPoseManager` vastaa kilven muodon vaihtumisesta. Kilven osumien laskemisessa ja muodon vaihtumisessa on pieni viive.

[Esimerkkejä kilvistä](https://docs.google.com/document/d/1EOWTF5spYInJW6r6o9Z8wFnvfYLtlBmj-MbYOhLFOzg/edit)