UNITY komponentttien (`MonoBehaviour`) näkökulmasta koitamme pitää arkkitehtuurin mahdollisimman yksinkertaisena jotta koodin ymmärrettävyys ja ylläpidettävyys pysyy korkealla tasolla.

### IPlayerDriver

Tämä rajapinta on vastuussa "komentojen" vastaanottamisesta, paikallisen tilan ylläpitämisestä ja tilan päivittämisestä verkon yli muille instansseille.

### IPlayerActor

Tämä rajapinta on vastuussa paikallisen tilan visualisoinnista.

### Test Driven Development (TDD)

Koitamme mukailla TDD metodologiaa siten että kaikki `IPlayerDriver` API kutsut ovat testattavissa UNITY Editorissa joko offline tai online moodissa.

#### Offline testaus

Tässä voidaan testata yhden pelaajan toimintaa.  
Vaihtoehtoisesti voidaan lisätä leveliin staattisia pelihahmoja jolloin voidaan testata jotain moninpelin ominaisuuksia "yksinpeli" moodissa.  
Mm. tiimin toimintaanliittyviä asioita voi mahdollisesti testata helpommin tai nopeammin näin.

#### Online testaus

Tässä voidaan testata yhden tai tyypillisesti useamman pelaajan toimintaa joko toisiaan vastaan tai tiiminä.  
Levelissä ei voi olla staattisia pelihahmoja (ainakaan vielä) mutta tämä mahdollistaisia bottien kanssa testaamisen.

### Avoimia asioita

`Collider2D` käsittely on vielä määrittelemättä miten se kannattaa parhaiten tehdä.