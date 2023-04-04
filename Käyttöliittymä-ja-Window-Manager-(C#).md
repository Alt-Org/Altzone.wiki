Käyttöliittymä ja Window Manager on tehty itse ja löytyy [MenuUi.Scripts.Window](https://github.com/Alt-Org/Altzone/tree/main/Assets/MenuUi/Scripts/Window) `namespace`n alta.

## Käyttöliittymän protokolla ikkunan avaamiseen ja sulkemiseen

Ikkuna _avataan_ sanomalla [GameObject.SetActive](https://docs.unity3d.com/ScriptReference/GameObject.html)(`true`).  
Ja vastaavasti _suljetaan_ sanomalla [GameObject.SetActive](https://docs.unity3d.com/ScriptReference/GameObject.html)(`false`).

## Käyttöliittymän alustus

Käyttöliittymän alustus on tällä hetkellä määrittelemätön ja voi aiheuttaa hankaluuksia sen osalta missä järjestyksessä eri asiat alustetaan tai käynnistetään tai ovat käytettävissä.  
Syynä tähän on se että UNITY itse ei ota tähän kantaa kovin vahvasti muuta kuin yksittäisten komponenttien osalta ja ainoa tietämäni UNITYn tarjoama resepti ratkaista komponettien välinen suoritusjärjestys on käyttää [Script Execution Order settings](https://docs.unity3d.com/Manual/class-MonoManager.html) asetuksia. Me emme käytä tätä!  
Ja ainoa poikkeus on itse `Window Manager` joka on merkitty oletusarvon "yläpuolelle".

## Käyttöliittymän käynnistys

Esimerkki.
```
(1) [WindowManager.Awake] Awake
(2) [DefaultWindow.OnEnable] OnEnable WindowDef: 'GameOverBattle'
(3) [WindowManager.CreateWindow] CreateWindow [window-55-game-over-battle] WindowDef: 'GameOverBattle'
(4) [GameOverController.OnEnable] GameOverBattle(Clone)
(5) [GameOverView.Reset] GameOverBattle(Clone)
(6) [WindowManager.Show] Show WindowDef: 'GameOverBattle'
(7) [NaviButton.Start] ContinueButton
(8) [NaviButton.Start] RestartButton
```

1. WindowManager käynnistyy
2. DefaultWindow käynnistyy - tämä on vastuussa levelin ensimmäisen ikkunan avaamisesta
3. WindowManager luo ikkunan prefabista (koska sitä ei ole oelmassa)
4. Prefabissa oleva Controller käynnistyy - huomaa että ikkunan alustus on vielä täysin tekemättä
5. Controller pyytää View Reset - huomaa että ikkunan alustus on vielä täysin tekemättä
6. WindowManager "näyttää" ikkunan
7. Ensimmäinen Button komponentti käynnistyy
8. Toinen Button komponentti käynnistyy

Huomioita.  
Kohta 4. tapahtuu kun prefab on instantioitu ja ikkunan alustuslogiikka lähtee heti käyntiin - vaikka ikkunaa itse asiassa ei ole vielä kertaakaan "näytetty".  
Kohta 6. Nyt vasta ikkuna oikeasti "näytetään".  
Kohta 7. Ikkunassa olevat komponentit alkavat alustaa itseään - harmillisen paljon myöhässä!  