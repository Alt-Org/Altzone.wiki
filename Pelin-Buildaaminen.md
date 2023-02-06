Tälle sivulle yleiset ohjeet Pelin Buildaamiseksi.

Peli buildataan komentoriviltä.  
1. Komentorivi build skripti jolla build tehdään luodaan UNITY Editorista menukomennolla:  
Window->ALT-Zone->Build->Create Build Script
2. UNITY Editori pitää sulkea jotta buildin voi tehdä.
3. Build skripti on Windows bat tiedosto jonka nimi on muotoa `m_BuildScript_<PLATFORM>.bat` ja joka tallatetaan UNITY projektin kotihakemistoon.

Tuetut PLATFORM arvot ovat: **Android** (Google Play, aab), **Win64** (Windows, exe) ja **WebGL** (selain).

Huomio! UNITY versiopäivityksen jälkeeen build skripti on luotava uudestaan jotta se osaa käyttää oikeata UNITY versiota.

### Erityiset ohjeet

* [Android-Build](https://github.com/Alt-Org/Altzone/wiki/Android-Build)
* [WebGL-Build](https://github.com/Alt-Org/Altzone/wiki/WebGL-Build)
* [Photon-Build-Version](https://github.com/Alt-Org/Altzone/wiki/Photon-Build-Version)