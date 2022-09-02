Suunnitelma "Ruutupohjainen liikkuminen" toteuttamiskeksi.  
Koska liikkumisen ajoitukset lähetetään verkon yli niin tarvittaessa käytetään aikaa `PhotonNetwork.time` luokasta jotta kaikilla pelaajilla on sama tieto ajasta.

### IPlayerDriver

Uusi metodi `void MoveTo(int row, int col)` joka vastaa ruutupohjaisen liikkumiskäskyn vastaanottamisesta (IPlayerInputHandler toteutukselta).

Uusi metodi `void IPlayerDriver.MoveTo(int row, int col, double movementStartTime)` joka vastaa ruutupohjaisen liikkumiskäskyn antamisesta IPlayerActor toteutukselle.

### IPlayerActor

Uusi metodi `void MoveTo(Vector2 targetPosition, double movementStartTime)` joka vastaa ruutupohjaisen liikkumiskäskyn toteutuksesta annetulla ajan hetkellä.

### IPlayerDriverState

Uusi metodi `void MoveTo(int row, int col)` joka vastaa ruutupohjaisen liikkumisen logiikasta käyttäen apunaan IGridManager toteutusta.

### GridManager

Uusi rajapinta ja toteutus IGridManager voisi vastata tarvittavista koordinaatistomuunnoksista sekä kirjanpidosta onko ruutu vapaa vai varattu.

### Näppäimistötuki

Näppäimistöllä voi liikkua vain yhden ruudun kerrallaan koska näppäimillä ei voi osoittaa "kauemmaksi" ja mahdollisen viiveen takia on aina odotettava lupa siirtyä. Jos näppäintä pitää pohjassa niin liikkuminen tapahtuu aina ruutu kerrallaam jolloin liikkumisesta tullee vähän nykivää.