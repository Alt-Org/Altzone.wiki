Pelin Komponenttien ([MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)) käyttö vaatii ymmärrystä niiden [elinkaaresta ajonaikana](https://docs.unity3d.com/Manual/ExecutionOrder.html).  
Varsinkin silloin kun komponenteilla on riippuvuuksia keskenään niin on pystyttävä synkronoimaan asiat siten että riippuvuudet saadaan täytettyä _oikeassa järjestyksessä_.  
Huomaa että `FixedUpdate`, `Update` ja `LateUpdate` ovat ehdottomasti vääriä paikkoja odottaa muita komponentteja ja näiden käyttö tähän tarkoitukseen kertoo että suunnittelu on vielä kesken.

| Käyttötapaus  | Huomiot
| ------------- | -------------
| "normaali"    | Jos ei ole mitään erityistä niin `Awake`, `OnEnable` ja `Start` ovat kaikki lähes samanarvoisia ja se on makuasia mitä haluaa käyttää
| "battle/photon" | Jos komponetti joutuu synkronoimaan tilansa muiden kanssa niin `IEnumerator` `Start` lienee helpoin tapa _odottaa_ muita
| "sub-battle" | Jos komponenti elinkaari on sellainen että se kytketään päälle ja sammutetaan usein niin `Awake`, `OnEnable` + `OnDisable` lienee selkein tapa toteuttaa päällä/pois tilan hallinta
| "ikkuna"    | Ikkunan sisällä olevalle komponentille `Awake`, `OnEnable` (+ `OnDisable`) lienee järkevin tapa jos komponentin täytyy olla tietoinen sen ulkopuolisista asioista jotka saattavat muuttua ajoaikana ikkunan sulkemisen ja uudelleen avaamisen välissä

### Update & Co.

Jos Update callback metodissa esiintyy **tilan** tarkistus jonka perusteella Update keskeytetään niin kyseessä on anti-pattern joka on hyvä esimerkki huonosta suunnitelusta.

```
private void Update()
{
    if (!isStateAllowed)
    {
        return;
    }
}
```

Jos Update callback metodissa esiintyy [UnityEngine.Object](https://docs.unity3d.com/Manual/class-Object.html) **null** tarkistus jonka perusteella Update keskeytetään niin kyseessä on anti-pattern joka on hyvä esimerkki huonosta suunnitelusta.

```
private void Update()
{
    if (_transform == null)
    {
        return;
    }
}
```

Samoin jos Update callback metodissa esiintyy [Object](https://docs.unity3d.com/ScriptReference/Object.html).Find tai [GameObject](https://docs.unity3d.com/ScriptReference/GameObject.html).Find alkuisia metodeita kyseessä on hyvä esimerkki huonosta suunnitelusta jos asioita ei voi etsiä tai hakea etukäteen eikä ole paikkaa mihin dynaamiset asiat rekisteröidään ja josta ne ovat haettavissa ajonaikana ilman kallista hakua.