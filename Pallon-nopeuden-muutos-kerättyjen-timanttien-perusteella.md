## ShieldDiamonds

### Muuttujat
![Näyttökuva 2023-05-19 114915](https://github.com/Alt-Org/Altzone/assets/104754157/425c8fdc-ef79-45c5-9404-81763e1c1b11)

Attack on pelaajan Attack statsi, joka olisi tarkoitus ottaa jostain tallesta. NewBallSpeed on Attack statsi + timanttien osuus. BallHandlerTest on pallon koodi, jonka tämä koodi saa Startissa. 

### Koodi
![Näyttökuva 2023-05-19 120017](https://github.com/Alt-Org/Altzone/assets/104754157/2aca7df4-b8a6-4b78-b287-d56f210f0a9d)

Koodi pitää ottaa pois kommenteista, jos sitä haluaa jatkaa. NewBallSpeed saa arvokseen Attack-statsin + 30.osa pelaajan keräämistä vihreistä timanteista (pallolla kerättyjä timantteja ei lasketa tähän). Sitten kutsutaan BallHandlerTest-koodin NewSpeed funktio, ja lähetetään sille NewBallSpeed.

### NewSpeed (BallHandlerTest)
![Näyttökuva 2023-05-19 122203](https://github.com/Alt-Org/Altzone/assets/104754157/06faf296-9ac1-46cd-b703-f5212a62f8cc)

Koodi pitää ottaa pois kommenteista, jos sitä haluaa jatkaa. Pallon rigidbodyn nopeus muutetaan kertomalla Pallon alkuperäinen nopeus NewBallSpeed:illä. StartBallSpeed saa arvonsa, kun pallo laukaistaan.


