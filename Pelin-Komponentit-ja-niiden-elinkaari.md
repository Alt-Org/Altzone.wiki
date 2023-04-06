Pelin Komponenttien ([MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)) käyttö vaatii ymmärrystä niiden [elinkaaresta ajonaikana](https://docs.unity3d.com/Manual/ExecutionOrder.html).  
Varsinkin silloin kun komponenteilla on riippuvuuksia keskenään niin on pystyttävä synkronoimaan asiat siten että riippuvuudet saadaan täytettyä _oikeassa järjestyksessä_.  
Huomaa että `FixedUpdate`, `Update` ja `LateUpdate` ovat ehdottomasti vääriä paikkoja odottaa muita komponentteja ja näiden käyttö tähän tarkoitukseen kertoo että suunnittelu on vielä kesken.

| Käyttötapaus  | Huomiot
| ------------- | -------------
| "normaali"    | Jos ei ole mitään erityistä niin `Awake`, `OnEnable` ja `Start` ovat kaikki samanarvoisia ja se on lähes makuasia mitä haluaa käyttää
| "battle/photon" | Jos komponetti joutuu synkronoimaan tilansa muiden kanssa niin `IEnumerator` `Start` lienee helpoin tapa _odottaa_ muita
| "sub-battle" | Jos komponenti elinkaari on sellainen että se kytketään päälle ja sammutetaan usein niin `Awake`, `OnEnable` ja `OnDisable` lienee selkein
| "ikkuna"    | Ikkunan sisällä olevalle komponentille `Awake`, `OnEnable` ja `OnDisable` on ainoa mahdollinen tapa jos komponentin täytyy olla tietoinen se ulkoisista asioista jotka saattavat muuttua ajoaikana