Tälle sivulle yleiset ohjeet Pelin Buildaamiseksi.

### Buildaaminen

Buildin voi ajaa tarvittaessa niin monta kertaa kuin haluaa ilman että se vaikutttaa muuhun kuin buildin lopputulokseen.  
Jos build epäonistuu niin m_Build_**PLATFORM**.log nimisessä tiedostossa on buildin 'raportti' josta voi koittaa katsoa miksi buildi ei onistunut.  
Ensimmäinen edellytys on tietysti että peli voi käynistää UNITY Editorissa että se on mahdollista buildata.

Peli buildataan komentoriviltä.  
1. Komentorivi build skripti jolla build tehdään luodaan UNITY Editorista menukomennolla:  
`Window->ALT-Zone->Build->Create Build Script`.
2. UNITY Editori pitää sulkea tämän jälkeen jotta buildin voi tehdä.
3. Build skripti on Windows bat tiedosto jonka nimi on muotoa `m_BuildScript_<PLATFORM>.bat` ja joka talletetaan UNITY projektin kotihakemistoon.

Tuetut PLATFORM arvot ovat: **Android** (Google Play, aab), **Win64** (Windows, exe) ja **WebGL** (selain, vaatii web serverin).

**Buildin lopputulos** luodaan projektin kotihakemistoon nimellä `build<PLATFORM>`.

Huomio! UNITY versiopäivityksen jälkeeen build skripti on luotava uudestaan jotta se osaa käyttää oikeata UNITY versiota.

#### Buildin automaattinen kopinti

Buildin jälkeen sen tulos (hakemisto) voidaan automaatisesti kopioida toisen hakemistoon alihakemistoksi tarpeen mukaan.  
`m_BuildScript_CopyOutput.bat` luodaan automaattisesti ainakin WebGL buildin mukana samalla kun build skripti jolla tehdään.  
Tähän liittyy kopioinnin tuloshakemiston määrittely `m_BuildScript_CopyOutput.env` tiedoston perusteella.

##### m_BuildScript_CopyOutput.env

Tämä tiedosto on normaali [.env](https://smartmob-rfc.readthedocs.io/en/latest/2-dotenv.html) tiedosto jossa on yksi määrittely mihin hakemistoon build output hakemisto kopioidaan sellaisenaan [robocopy](https://ss64.com/nt/robocopy.html) apuohjelmalla käyttäen /PURGE optiota joka poistaa tuloshakemistosta kaikki ylimäärääräiset tiedostot joita buildin hakemistossa ei ole mukana.

_tbd_

### Platform ja peliin mukaan otettavat levelit (scenet)

Katso UNITY Editorissa menukomennolla `File->Build Settings...` että **Platform** ja **Scenes in Build** ovat oikein.

### Pelin versionumerointi

Pelin versionumero laitetaan normaalisti UNITY Editorista käsin.

UNITY Editorissa menukomennolla `Edit->Project Settings...` kohta **Player** ja Version.

Android buildissa tämän lisäksi alempana **Other Setting** ja **Identification** taytyy vaihtaa Bundle Version Code jos buildi on menossa Google Play kauppaan asti.

Build scriptit lisäävät pelin "_Photon_" versionumeroon Android "_Bundle Version Code_" arvon jotta buildatut pelit pysyvät keskenään yhteensopivina jos koodiin tai pelin logiikkaan on tehty muutoksia. Muutokset talletetaan `BundleVersionCode.cs` tiedostoon joka on hyvä pitää versionhallinnassa.

Tämä käytäntö voidaan muuttaa siinä vaiheessa kun tulee tarvetta hallita versionumerointia paremmin.

### Erityiset ohjeet

* [Android-Build](https://github.com/Alt-Org/Altzone/wiki/Android-Build)
* [WebGL-Build](https://github.com/Alt-Org/Altzone/wiki/WebGL-Build)
* [Photon-Build-Version](https://github.com/Alt-Org/Altzone/wiki/Photon-Build-Version)