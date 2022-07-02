Ryöstön (raid) ja Taistelun (battle) integraation lyhyt ja alustava kuvaus

`Battle` on vastuussa pelin core loopista ja `Raid` kuuluu siihen oleellisena osana mutta ei ole vastuussa varsinaisista pelitapahtumista.

Ryöstö aikana `Raid` _ottaa haltuun_ paikallisen pelaajan syötteen (input) ja on vastuussa itse Ryöstöstä ja sen päättämisestä.  
Tänä aina `Battle` voi koska tahansa lopettaa Ryöstön tai muuttaa Ryöstön tilaa.

### Ryöstön tila

Ryöstön tilaa pidetään yllä `Battle` toimesta ja se välittää viestein tarvittavat tilamuutokset `Raid`ille.

`Raid` tarvitsee jotain tietoja toimiakseen autonomisesti ja jotta se voi integroitua muuhun peliin esimerkiksi muuttamaan pelaajien tai inventaarion tilaa. Nämä tiedot kulkevat alla kuvatuissa veisteissä ja rajapinnoissa.

| Nimi | Kuvaus
|:---- |:------
| IPlayerInfo| Pelaajan tiedot
| IRaidEvent | Rajapinta `Raid` komentamiseen 
| IBattleEvent| Paluukanava `Battle` tiedottamiseen
