`Huom! Tämä sivu koskee vanhentunutta versiota vuodelta 2022`

UNITY komponentttien (`MonoBehaviour`) näkökulmasta koitamme pitää arkkitehtuurin mahdollisimman yksinkertaisena jotta koodin ymmärrettävyys ja ylläpidettävyys pysyy korkealla tasolla.

### IPlayerDriver

Tämä rajapinta on vastuussa "komentojen" vastaanottamisesta, paikallisen tilan ylläpitämisestä ja tilan päivittämisestä verkon yli muille instansseille.

Komentaa "omaa" IPlayerActor toteutusta joko välittömästi tai verkon yli kierrätettynä viestin laadusta riippuen.

#### PlayerDriverState

PlayerDriverState luokka pitää sisällään sen osan logiikasta joka on "liian monimutkainen" IPlayerDriver rajapinnan käsiteltäväksi.  
Tämä luokka ohjaa takaisin päin vain omaa driver toteutusta.

Avustaa driver toteutusta pelihahmon alustamisessa kuntoon kun peli alkaa.

Avustaa driver toteutusta kilpi- ja päätörmäysten hallinnassa.

### IPlayerActor

Tämä rajapinta on vastuussa paikallisen tilan visualisoinnista. IPlayerDriver toteutus on vastuussa käskyjen antamisesta ja mahdolisista tilakyselyistä.

### IPlayerActorCollision

Tämä rajapinta on vastuussa collider eventtien käsittelemisestä. Tyypillisesti IPlayerActor toteutus käsittelee collider eventit ja lähettää ne tänne.

### Test Driven Development (TDD)

Koitamme mukailla TDD metodologiaa siten että kaikki `IPlayerDriver` API kutsut ovat testattavissa UNITY Editorissa joko offline tai online moodissa.

#### Offline testaus

Tässä voidaan testata yhden pelaajan toimintaa.  
Vaihtoehtoisesti voidaan lisätä leveliin staattisia pelihahmoja jolloin voidaan testata jotain moninpelin ominaisuuksia "yksinpeli" moodissa.  
Mm. tiimin toimintaanliittyviä asioita voi mahdollisesti testata helpommin tai nopeammin näin.

#### Online testaus

Tässä voidaan testata yhden tai tyypillisesti useamman pelaajan toimintaa joko toisiaan vastaan tai tiiminä.  
Levelissä ei voi olla staattisia pelihahmoja (ainakaan vielä) mutta tämä mahdollistaisi bottien kanssa testaamisen.

### Avoimia asioita

`Collider2D` käsittely on vielä määrittelemättä miten se kannattaa parhaiten tehdä.