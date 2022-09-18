Suunnitelma "Ruutupohjainen liikkuminen" toteuttamiskeksi.  
Koska liikkumisen ajoitukset lähetetään verkon yli niin tarvittaessa käytetään aikaa `PhotonNetwork.time` luokasta jotta kaikilla pelaajilla on sama tieto ajasta.

### Pelaajan liikkuminen

Pelaajan liikkuminen tapahtuu kahdessa eri tilanteessa:
- pelin aloituksessa kun pelaaja siirretään oikealle pelipaikalle
- pelin aikana kun paikallinen pelaaja tai botti liikuttaa pelaajaa kun se on sallittua

### Photon Master Client

Photon Master Client vastaa kaikesta liikkumiseen liittyvästä päätöksenteosta ja varsinaisten liikkumiskäskyjen jakamistesta kaikille pelaajille (instansseille).  
Paikallisen pelaajan vastuulla on pyytää lupa liikkumiseen.  
Kun Master Client päättää että liiikuminen on sallittua, se lähettää viestin kaikille pelaajille että liikuta pelihahmoa **paikkaan x,y** kun Photon serverin **aika on z**.

### IPlayerDriver

Uusi metodi `void MoveTo(int row, int col)` joka vastaa ruutupohjaisen liikkumiskäskyn vastaanottamisesta (IPlayerInputHandler toteutukselta).

Uusi metodi `void IPlayerDriver.MoveTo(int row, int col, double movementStartTime)` joka vastaa ruutupohjaisen liikkumiskäskyn antamisesta IPlayerActor toteutukselle.

### IPlayerActor

Uusi metodi `void MoveTo(Vector2 targetPosition, double movementStartTime)` joka vastaa ruutupohjaisen liikkumiskäskyn toteutuksesta annetulla ajan hetkellä.

### IPlayerDriverState

Uusi metodi `void MoveTo(int row, int col)` joka vastaa ruutupohjaisen liikkumisen logiikasta käyttäen apunaan IGridManager toteutusta.

Tällä hetkellä PlayerDriverState ei tiedä IPlayerActor rajapintaa koska se ei tarvitse sitä.  
Lisätään ResetState metodiin uusi parametri `IPlayerActor playerActor` jotta PlayerDriverState voi antaa liikkumiskäskyn suoraan tarvittaessa.

### GridManager

Uusi rajapinta ja toteutus IGridManager voisi vastata tarvittavista koordinaatistomuunnoksista sekä kirjanpidosta onko ruutu vapaa vai varattu.

### Näppäimistötuki

Näppäimistöllä voi liikkua vain yhden ruudun kerrallaan koska näppäimillä ei voi osoittaa "kauemmaksi" ja mahdollisen viiveen takia on aina odotettava lupa siirtyä. Jos näppäintä pitää pohjassa niin liikkuminen tapahtuu aina ruutu kerrallaam jolloin liikkumisesta tullee vähän nykivää.

### Testaaminen

PlayerDriverTest luokkaan "**Test Settings**" osioon lisätään uudet muuttujat:
- public bool `_isGridMovement`
- public double `_gridMovementDelay` = 100

jotta voidaan testata uusi _IPlayerDriver.MoveTo(row, col, movementStartTime)_ kutsu.