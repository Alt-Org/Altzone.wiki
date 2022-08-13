Credits (Tietoja Pelistä ikkunan) prefab ohje.

### Toteutus

`CreditsTextScroller.cs` toteutaa tämän toiminnallisuuden.

Toimanta perustuu [Rect.Overlaps](https://docs.unity3d.com/ScriptReference/Rect.html) metodiin siten että verrataan scrollLimiter ja scrollableCreditText neliöiden (rect) päällekkäisyyttä. Niin kaun kun neliöt ovat päällekkäin teksti saa scrollata alaspäin ja muuten scrollaus aloitetaan restartPosition määräämästä kohdasta (jolloin em. neliöt pitää olla päällekkäin että scrollaus voi alkaa uudestaan).  
_Tehtävän voisi todennäköisesti hoitaa tehokkaammin vertaamalla y-koordinaatteja sopivista objekteista sopivassa koordinaatossa (viewport, ui tai world)._

**Huomaa** että scrollableCreditText alla pitää sisällään tämän pelin varsinaisen _Tietoja Pelistä_ tekstin.

### Scrolling Settings

Näillä asetuksilla voi säätää kuinka nopeasti teksti scrollaa ja kuinka nopeasti scrollaus kiihtyy maksiminopeuteen.

### Input Settings

Tähän tarvitaan button tyyppinen input action joka seuraa hiiren/kosketusnäytön alas/ylös "klikkauksia".  
Tähän löytyy valmis `DefaultInputActions` jossa on sopiva `UI/CLick` input action valmiiksi configuroituna.

### UI Settings

Varsinainen käyttöliittymä on tehty käyttäen UNITY `Scroll View` toiminnallisuutta.

| Nimi | Tyyppi | Selitys
|:---- |:-------- |:--------
| scrollRect | ScrollRect | Varsinainen `Scroll View` komponentti
| scrollLimiter | RectTransform | Scrollaus tapahtuu tämän neliön sisällä ja alkaa alusta jos scrollattava sisältö poistuu tältä alueelta
| contentRoot| RectTransform | scrollattavan sisällön _juuri_ jonka alle varsinainen sisältö laitetaan siinä olevaan tesktikenttään
| scrollableCreditText | RectTransform | scrollattavan tekstin _juuri_
| restartPosition | RectTransform | paikka josta scrollaus alkaa os scrollattava sisältö poistuu alueelta

#### scrollableCreditText

Tämä komponentti saattaa olla haastava saada toimimaan siten että teksti rivittyy oikein, sopivasti muuttelemalla erilaisia säätöjä se kyllä onnistuu (koskematta itse tekstin rivitykseen).  
Tämä komponentti tarvitsee `Content Size Fitter` komponentin toimiakseen jotta tekstikomponentti säätää automaattisesti oman korkeutensa annetun tekstin mukaan. Jos tämän poistaa niin korkeussäädön voi tehdä myös käsin.

Tämän komponentin "alle" voi laittaa muita komponentteja "oman maun mukaan" ja säätää ne käsin oikeilleen paikoille aina tekstimuutosten jälkeen.

### Idea toteutukselle

Idea toteutukselle löytyy [Scrolling UI Text](http://www.badunity.com/scrolling-text-ui/) sivulta.