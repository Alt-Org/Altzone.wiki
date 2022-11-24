`Huom! Tämä sivu koskee vanhentunutta versiota vuodelta 2022`

FMOD Studio on ohjelmisto jolla voi tehdä musiikkia esimerkiksi peleille.

~~[FMOD for Unity](https://assetstore.unity.com/packages/tools/audio/fmod-for-unity-161631#description) on UNITY plugin jota tässä käytetään.~~  
2022-08-17 päätös poistaa FMOD plugin pelistä ja siirtyä normaaleihin UNITY ääniin.

[Unity Integration 2.02](https://fmod.com/resources/documentation-unity?version=2.02&page=welcome.html) ohje. Huomaa että linkki on FMOD versio sidonnainen.  
FMOD version voi tarkistaa UNITY Editorssa valikosta `FMOD`->`Setup Wizard`.

### FMOD Version 2.02.07 - May 26, 2022

Nyt käytössä on FMOD Version 2.02.07.  
Sen pitäisi käynnistyä ja toimia ongelmitta ilman mitään muita tiedostoja kuin mitä versionhallintaan on laitettu.

### FMOD for Unity riippuvuus

`FMOD for Unity` plugin on voitava poistaa kokonaan (koodia muuttamatta) ilman että peli kärsii muuten kuin että ääniä ei tule.  
Siis pelin on toimittava kun FMOD for Unity plugin on poistettu.

Yleensä tämä hoidetaan koodissa siten että käytetään sopivaa `#define` määrittelyä ottamaan mukaan valinnainen (kolmannen osapuolen) toiminnallisuus. Esimerkiksi `USE_FMOD`, jos se ei ole jo tämän kirjaston käytössä.

Leveissä tämä tarkoittaa että kaikki musiikin soittamiseen liittyvä on ladattava epäsuorasti jos käytetään UNITY GameObject tai Prefab komponentteja.

### FMOD ja versionhallinta

FMOD saattaa muuttaa "itsekseen" joitakin sen omia asetuksia lennossa tai esim. buildatessa.  
Nämä muutokset pitää submittaa versionhallintaan silloin kun se on tarpeellista - muuten ne kannattaa peruuttaa.