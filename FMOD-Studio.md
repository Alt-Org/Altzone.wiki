FMOD Studio on ohjelmisto jolla voi tehdä musiikkia esimerkiksi peleille.

[FMOD for Unity](https://assetstore.unity.com/packages/tools/audio/fmod-for-unity-161631#description) on UNITY plugin jota tässä käytetään.

[Unity Integration 2.02](https://fmod.com/resources/documentation-unity?version=2.02&page=welcome.html) ohje. Huomaa että linkki on FMOD versio sidonnainen.  
FMOD version voi tarkistaa UNITY Editorssa valikosta `FMOD`->`Setup Wizard`.

### FMOD Version 2.02.07 - May 26, 2022

Nyt käytössä on FMOD Version 2.02.07.  
UNITY import ei ole 100% kattava vaan siitä on jätetty pois tarpeettomaksi katsomiani asioita.  Nämä ovat lähinnä sellasia alustoja joita emme tue tällä hetkellä.

Ilmeisesti FMOD käynnistyy ja toimii lähes ongelmitta, alussa tulee muutama varoitus tyhjistä hakemistoista ensimmäisellä kerralla käynnistettäessä.  
*A meta data file (.meta) exists but its folder 'Assets/Plugins/FMOD/Cache' can't be found, and has been created. Empty directories cannot be stored in version control.*  
*A meta data file (.meta) exists but its folder 'Assets/StreamingAssets/FMOD' can't be found, and has been created. Empty directories cannot be stored in version control*  
Lisäksi saattaa tulla virhe: *ArgumentException: An item with the same key has already been added. Key: tvOS* jonka voi myös ohittaa.

Jos tulee virhe: *[FMOD] RuntimeBankModel::openFile : Failed to open file 'C:/Work/github/altzone/Altzone_a/Assets/StreamingAssets/Master.strings.bank'*  niin käynnistä UNITY uudestaan!