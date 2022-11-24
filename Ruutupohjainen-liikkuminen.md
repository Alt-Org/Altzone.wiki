`Huom! Tämä sivu koskee vanhentunutta versiota vuodelta 2022`

Suunnitelma "Ruutupohjainen liikkuminen" toteuttamiseksi.  
Koska liikkumisen ajoitukset lähetetään verkon yli niin tarvittaessa käytetään aikaa `PhotonNetwork.time` luokasta jotta kaikilla pelaajilla on sama tieto ajasta.

### Toimintaperiaate

"Ruutupohjainen liikkuminen" yksi tarkoitus on häivyttää verkkoviive ("lagi") siten että se näkyy kaikilla pelaajilla mahdollisimman samalla tavalla.

Normaalisti kun Pelaaja A liikkuu niin pelaaja B näkee tämän liikkeen vasta verkkoviiveen X ms jälkeen. Tyypillisesti X on muutama kymmenen milliseksuntia ja pahimmillaan muutama sata millisekuntia.

Toimintaperiaate yksinkertaistettuna:
1) Pelaaja A lähettää liikkumispyynnön Master Clientina toimivalle pelaajalle.
2) Master Client tarkistaa onko ruutu vapaana ja laskee pyynnön lähetyshetken ja muuttujana annetun viiveen perusteella millä hetkellä liikkumisen aloitus tapahtuu.
3) Master Client lähettää liikkumiskäskyn kaikille pelaajille (myös itselleen) jossa kerrotaan se kellon aika jolloin liikkumisen pitää alkaa.
4) Pelaaja B vastaanottaa liikkumiskäskyn verkkoviiven jälkeen ja alkaa odottamaan kunnes kellonaika on sovittu.
5) Pelaaja B aloittaa pelaajan A pelihahmon liikkuttamisen sovitulla kelloajalla (tai heti jos kellonaika on jo mennyt).

### Pelaajan liikkuminen

Pelaajan liikkuminen tapahtuu kahdessa eri tilanteessa:
- pelin aloituksessa kun pelaaja siirretään oikealle pelipaikalle
- pelin aikana kun paikallinen pelaaja tai botti liikuttaa pelaajaa kun se on sallittua

### Photon Master Client

Photon Master Client vastaa kaikesta liikkumiseen liittyvästä päätöksenteosta ja varsinaisten liikkumiskäskyjen jakamistesta kaikille pelaajille (instansseille).  
Paikallisen pelaajan vastuulla on pyytää lupa liikkumiseen.  
Kun Master Client päättää että liiikuminen on sallittua, se lähettää viestin kaikille pelaajille että liikuta pelihahmoa **paikkaan x,y** kun Photon serverin **aika on z**.

### IPlayerDriver

Uusi metodi `void SendMoveRequest(GridPos gridPos)` joka vastaa ruutupohjaisen liikkumiskäskyn vastaanottamisesta (IPlayerInputHandler toteutukselta) ja lähettää RPC-liikkumispyynnön Master Clientille.

### GridPos

Uusi tietotyyppi `GridPos(int row, int col)` jota käytetään ruudukon koordinaattien antamiseen. Ruudukon ensimmäinen ruutu (0, 0) sijaitsee vasemmassa alakulmassa. Kun pelaajan kamera on käännetty, (0, 0) sijaitsee oikeassa yläkulmassa.

### PlayerDriverPhoton

Uusi metodi `ProcessMoveRequestRpc(int row, int col, PhotonMessageInfo info)`, joka tarkistaa Grid Managerilta onko ruutu vapaana. Mikäli ruutu on vapaa, se varataan ja lähetetään kaikille clienteille RPC-liikkumiskäsky `MoveDelayedRpc(int row, int col, double movementStartTime)`-metodille, jolle kerrotaan myös mihin aikaan liikkumisen pitäisi alkaa.

Uusi metodi `MoveDelayedRpc(int row, int col, double movementStartTime)`, laskee jokaisella clientilla paikallisesti kuinka paljon viivettä liikkumisen suoritusajankohtaan on jäljellä ja kutsuu `IPlayerDriverState.DelayedMove(int row, int col, float moveExecuteDelay)`-metodin.

### IPlayerActor

Uusi boolean `IsBusy`, jota käytetään tarkistuksessa voiko pelaaja lähettää liikkumispyynnön.

### IPlayerDriverState

Uudet metodit `void DelayedMove(int row, int col, float moveExecuteDelay)` ja `void DelayedMove(GridPos gridPos, float moveExecuteDelay)` jotka vastaavat siitä että liikkumiselle annettu viive tapahtuu. Se tehdään käyttämällä `DelayTime(GridPos gridPos, float waitTime)`-coroutinea.

Uusi metodi `void IsWaitingToMove(bool isWaitingToMove)` jolle kerrotaan odotetaanko vastausta liikkumispyynnölle.

Uusi `bool CanRequestMove` jolta voidaan tarkistaa saako pelaaja tehdä liikkumispyynnön. Liikkumispyyntö voidaan tehdä, mikäli pelaaja ei ole liikkeessä eikä odota vastausta aiemmin tehtyyn liikkumispyyntöön.

PlayerDriverState tallentaa ruudun, johon pelaaja on viimeksi liikkunut muuttujaan `GridPos _savedGridPosition`, ja kutsuu `IGridManager.SetSpaceFree(GridPos gridPos)` vapauttaakseen ruudun kun uuteen ruutuun liikkuminen alkaa.

Lisätään ResetState metodiin uusi parametri `IPlayerActor playerActor` jotta PlayerDriverState voi antaa liikkumiskäskyn IPlayerActorille. ResetState vastaa myös myös pelaajan liikuttamisesta ruutuihinsa pelin alkaessa.

### GridManager

Uusi rajapinta ja toteutus IGridManager vastaa tarvittavista koordinaatistomuunnoksista sekä kirjanpidosta onko ruutu vapaa vai varattu.

Metodi `Vector2 GridPositionToWorldPoint(GridPos gridPos, bool isRotated)` laskee annetun ruudun sijainnin world-koordinaatistossa. Tarvitsee laskeakseen tiedon, onko kamera käännetty.

Metodi `GridPos WorldPointToGridPosition(Vector2 targetPosition, bool isRotated)` laskee annetun world-koordinaattipisteen sijainnin ruudukolla. Tarvitsee myös tiedon, onko kamera käännetty.

Metodit `void SetSpaceFree(GridPos gridPos)` ja `void SetSpaceFree(int row, int col)` kutsutaan kun halutaan vapauttaa paikka ruudukosta.

Metodit `void SetSpaceTaken(GridPos gridPos)` ja `void SetSpaceTaken(int row, int col)` kutsutaan kun halutaan varata paikka ruudukosta.

Metodi `bool GridFreeState(int row, int col)` kertoo onko annettu paikka ruudukossa vapaana.

### Näppäimistötuki

Näppäimistötuki on otettu pois päältä silloin, kun ruudukkopohjainen liikkuminen on käytössä.

### Testaaminen

PlayerDriverTest luokkaan "**Test Settings**" osioon lisätään uudet muuttujat:
- public bool `_isGridMovement`
- public double `_gridMovementDelay` = 100

jotta voidaan testata uusi `IPlayerDriverState.DelayedMove(GridPos gridPos, float moveExecuteDelay)` kutsu.