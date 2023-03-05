Tässä kuvataan pelin käyttämät paikaliset tiedostot ja niiden käyttötarkoitus.  
[Pelin-Tietovarastot](https://github.com/Alt-Org/Altzone/wiki/Pelin-Tietovarastot) sivulla on kuvattu lisää asiasta vähän eri näkökulmasta.

### Tuotanto

Pelin ja pelaajan tarvitsemat laitteella sijaitsevat (paikalliset) tiedostot.

#### UNITY PlayerPrefs

[PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html) pitää sisällään pelaajan paikalliset asetukset sekä mahdolliset tunisteet pilvipalveluiden käyttöön.  
Kaikilla jotka pääsevät fyysisesti käsiksi laitteeseen on mahdollisuus lukea ja muuttaa näitä tietoja vapaasti.

#### Muut paikalliset tiedostot

Tällä hetkellä ei ole muita paikallisia tiedostoja joita peli tarvitsisi toimiakseen tuotantoversiossa.

### Paikallinen testaus

Paikallista testausta varten voidaan laitteella pitää jotain tietoja jotka normaalisti olisivat pilvessä tai pelin serverillä.

Näitä voivat olla mm.

* Pelaajan omat pelihahmot
* Huonekalut
* Ryöstöä varten suunnitellun huoneet