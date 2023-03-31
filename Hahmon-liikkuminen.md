Koska liikkumisen ajoitukset lähetetään verkon yli niin tarvittaessa käytetään aikaa `PhotonNetwork.time` luokasta jotta kaikilla pelaajilla on sama tieto ajasta.

### Toimintaperiaate

Liikkumisen toteutuksella yritetään häivyttää verkkoviive ("lagi") siten että se näkyy kaikilla pelaajilla mahdollisimman samalla tavalla.

Normaalisti kun Pelaaja A liikkuu niin pelaaja B näkee tämän liikkeen vasta verkkoviiveen X ms jälkeen. Tyypillisesti X on muutama kymmenen milliseksuntia ja pahimmillaan muutama sata millisekuntia.

### Liikkumisen toimintaperiaate yksinkertaistettuna:
1) Pelaaja A klikkaa ruutua, johon haluaa liikkua.
2) Mikäli A:n hahmo ei ole vapaa liikkumaan, liikkumista ei suoriteta.
3) GridManagerilta tarkastetaan voiko A:n hahmo liikkua kyseiseen ruutuun.
4) Hahmon liikkumisen ajankohta lasketaan `PhotonNetwork.time + _movementDelay` ja lähetetään kaikille clienteille tieto, milloin liikkuminen alkaa.
5) Muut pelaajat vastaanottavat liikkumiskäskyn verkkoviiven jälkeen ja alkavat odottamaan kunnes kellonaika on sovittu.
5) Hahmon liikkuttaminen alkaa sovitulla kelloajalla (tai heti jos kellonaika on jo mennyt).

### IPlayerDriver

Metodi `void MoveTo(Vector2 targetPosition)` joka vastaa liikkumiskäskyn vastaanottamisesta (IPlayerInputHandler toteutukselta) ja lähettää RPC-liikkumiskäskyn kaikille.

### GridPos

Uusi tietotyyppi `GridPos(int row, int col)` jota käytetään ruudukon koordinaattien antamiseen. Ruudukon ensimmäinen ruutu (0, 0) sijaitsee vasemmassa alakulmassa.

### PlayerDriverPhoton

Metodi `MoveDelayedRpc(int row, int col, double movementStartTime)`, laskee jokaisella clientilla paikallisesti kuinka paljon viivettä liikkumisen suoritusajankohtaan on jäljellä ja muuttaa liikkumisen GridPos-tietotyypiksi. Kutsuu `IPlayerDriverState.DelayedMove(GridPos gridPos, float moveExecuteDelay)`-metodin.

### IPlayerActor

Boolean `IsBusy`, jota käytetään tarkistuksessa voiko pelaaja lähettää liikkumispyynnön.

### IPlayerDriverState

Metodi `void DelayedMove(GridPos gridPos, float moveExecuteDelay)` joka vastaa siitä että liikkumiselle annettu viive tapahtuu. Se tehdään käyttämällä `DelayTime(GridPos gridPos, float waitTime)`-coroutinea.

Metodi `void IsWaitingToMove(bool isWaitingToMove)` jolle kerrotaan odotetaanko vastausta liikkumispyynnölle.

Boolean `bool CanRequestMove` jolta voidaan tarkistaa saako pelaaja tehdä liikkumispyynnön. Liikkumispyyntö voidaan tehdä, mikäli pelaaja ei ole liikkeessä eikä odota vastausta aiemmin tehtyyn liikkumispyyntöön.

`Update`-metodissa seurataan hahmon (`PlayerActor`) etäisyyttä muihin hahmoihin ja lähetetään kääntymiskäsky `PlayerActor.SetRotation(float angle)` mikäli toinen hahmo on oman vaikutusalueen sisällä.

### GridManager

Uusi rajapinta ja toteutus IGridManager vastaa tarvittavista koordinaatistomuunnoksista sekä kirjanpidosta onko ruutu vapaa vai varattu.

Metodi `Vector2 GridPositionToWorldPoint(GridPos gridPos)` laskee annetun ruudun sijainnin world-koordinaatistossa.

Metodi `GridPos WorldPointToGridPosition(Vector2 targetPosition)` laskee annetun world-koordinaattipisteen sijainnin ruudukolla.

Metodi `bool IsMovementGridSpaceFree(GridPos gridPos, int teamNumber)` kertoo onko annettu paikka ruudukossa vapaana.
