Tässä yksinkertainen ohje pelin käyttöliittymän rakennuspalikoista Window Managerin kanssa.  
Window Manager on se komponentti joka vastaa että voidaan siirtyä ikkunasta ja levelistä toiseen ja haluttaessa takaisin.

Jotta ikkunoiden ja leveleiden konfigurointi olisi mahdollisimman joustavaa niin Window Manageri käyttää epäsuoria viittauksia sekä ikkunoihin ja leveleihin. Tämä mahdollistaa ikkunan tai levelin vaihtamisen ilman että nappuloita jotka vievät "sinne" ei tarvitse muuttaa jos ikkuna tai leveli vaihdetaan toiseksi (koska vain viittaus korjataan). Ohjelmoijat saattavat käyttää termiä "_handle_" kun puhutaan epäsuorasta viittauksesta.

### Scenes

Scenes kansiossa on tyypillisesti pelin levelit (scene).
Jokaiselle levelille tarvitaan oma määrittely `SceneDef` (handle) jonka kautta voidaan ladata haluttu leveli tarvittaessa.

### Windows

Windows kansiossa on tyypillisesti "ikkunat". Ikkuna on normaalisti prefab ja Window Manageri osaa näyttää sen (tarvittaessa instantioimalla) ja aktivoimalla sen. Testausta varten ikkuna prefab voidaan liittää suoraan leveliin.  
Jokaiselle ikkunalle tarvitaan oman `WindowDef` (handle) määrittely jotta Window Manageri osaa avata ja sulkea ikkunan.

#### Leivänmurut

Window Manageri pitää kirjaa avatuista ikkunoista "leivänmurut ketjussa".  
Tämä mahdollistaa siirtymisen takaisin "edelliseen" ikkunaan.

#### Is Pop Out Window

Jos ikkuna johon siirrytään ei kuulu normaaliin ikkunoiden "leivänmurut ketjuun" niin se merkitään `Is Pop Out Window` ikkunaksi.

### DefaultWindow

Jokaisessa levelissä on hyvä olla `DefaultWindow` komponentti jotta levelin ensimmäinen ikkunan saadaan avattua automaattisesti kun leveli käynnistetään.

### NaviButton

`NaviButton` komponentin avulla voidaan määrittää minkä ikkunan nappula avaan kun sitä painetaan.  
NaviButton vaatii UNITY `Button` komponentin toimiakseen.

### BackButton

`BackButton` komponentin avulla siirrytään takaisin edelliseen ikkunaan (tarvitsematta tietää mikjä se on).  
NaviButton vaatii UNITY `Button` komponentin toimiakseen.

### MenuUi

`MenuUi` kansion alla on suurin osa pelin käyttöliittymää joka ei liity itse pelaamiseen.

### Lobby

Lobby on hyvä esimerkki miten kolmen ikkunan "systeemi" ja navigointi on rakennettu.  
Lobby koostuu kolmesta ikkunasta:
* Lobby
* Valinnainen pelihahmon valinta
* Pelin aloittaminen tai siihen liittyminen

Nämä ikkunat löytyvät Assets\Lobby\Prefabs\Windows hakemistosta.

| Prefab nimi | Window handle |
|:---- |:------- |
| InLobby | window-1-InLobby |
| InChooseModel | window-2-InChooseModel |
| InRoom | window-3-InRoom |

Ikkunoissa on käytetty sekä NaviButton että BackButton komponentteja navigointiin. Samoin Escape näppäin ja puhelimen Back button toimivat kuten voi olettaa.

Lobby koostuu yhdestä levelistä joka löytyy Assets\Lobby\Scenes hakemistosta.

| Level nimi | Level handle |
|:---- |:------- |
| 70-Example-Lobby | scene-Lobby |
