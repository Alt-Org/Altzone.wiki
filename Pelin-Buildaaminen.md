Tälle sivulle yleiset ohjeet Pelin Buildaamiseksi.

Peli buildataan komentoriviltä.  
1. Komentorivi build skripti jolla build tehdään luodaan UNITY Editorista menukomennolla: `Window->ALT-Zone->Build->Create Build Script`.
2. UNITY Editori pitää sulkea tämän jälkeen jotta buildin voi tehdä.
3. Build skripti on Windows bat tiedosto jonka nimi on muotoa `m_BuildScript_<PLATFORM>.bat` ja joka talletetaan UNITY projektin kotihakemistoon.

Tuetut PLATFORM arvot ovat: **Android** (Google Play, aab), **Win64** (Windows, exe) ja **WebGL** (selain, vaatii web serverin).

Buildin tulos luodaan projektin kotihakemistoon nimellä build**PLATFORM**.

Huomio! UNITY versiopäivityksen jälkeeen build skripti on luotava uudestaan jotta se osaa käyttää oikeata UNITY versiota.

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