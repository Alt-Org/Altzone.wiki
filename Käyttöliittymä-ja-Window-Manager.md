Käyttöliittymä ja Window Manager on tehty itse ja löytyy [Prg.Scripts.Common.Unity.Window](https://github.com/Alt-Org/Altzone/tree/main/Assets/Prg/Scripts/Common/Unity/Window) `namepsace`n alta.

## Käyttöliittymän alustus

Käyttöliittymän alustus on tällä hetkellä määrittelemätön ja voi aiheuttaa hankaluuksia sen osalta missä järjestyksessä eri asiat alustetaan tai käynnistetään tai ovat käytettävissä.  
Syynä tähän on se että UNITY itse ei ota tähän kantaa kovin vahvasti muuta kuin yksittäisten komponenttien osalta ja ainoa tietämäni UNITYn tarjoama resepti ratkaista komponettien välinen suoritusjärjestys on käyttää [Script Execution Order settings](https://docs.unity3d.com/Manual/class-MonoManager.html) asetuksia. Me emme käytä tätä!  
Ja ainoa poikkeus on itse `Window Manager` joka on merkitty oletusarvon "yläpuolelle".