Tälle sivulle voidaan kerätä tietoja Pelin Analytiikka kirjastoista, jos sellainen joskus halutaan ottaa käyttöön.

Ensimmäiseksi tulee mieleen [GameAnalytics](https://gameanalytics.com/) ([hinnasto](https://gameanalytics.com/pricing/)) joka on yksi vanhimmista jonka tiedän ja ainakin ennen vanhaan toimi erinomaisesti ilman kuukausimaksua.  
Tästä minulle ei ole moitteen sanaa sanottavana.

Toinen varteenotettava vaihtoehto on [UNITY Analytics](https://unity.com/products/unity-analytics) ([hinnasto](https://gameanalytics.com/pricing/)) joka ainakin ennen vanhaan toimi kovin hitaasti ja tiedot päivittyivät aika verkkaisesti itse pelistä analytiika käyttöliitymään ja tietojen määrä oli jotenkin rajattua.  
Uudemmat versiot voivat olla joka suhteessa parempia?

***
## GameAnalytics huomioita

GameAnalytics avaimet (Game key, Secret key) on hallittava siten että tuotantoavaimia ei viedä versionhallintaan ja ne avaimet jotka viedään versionhallintaan eivät aiheuta ongelmia vaikka joku alkaa käyttää niitä omiin tarkoituksiinsa.  
![Clipboard_06-19-2024_01](https://github.com/Alt-Org/Altzone/assets/44498878/be28bace-4fec-4e80-9161-a7cc1e7b22a0)

Esimerkki avaimista joita käytetään vain testaamiseen.  
Varsinaiset tuontantoavaimet kannattaa nmimetä siten että niiden käyttötarkoitus käy selvästi ilmi.  
![2024-06-19_w_3125](https://github.com/Alt-Org/Altzone/assets/44498878/2ac3e341-6912-4948-a34a-de82505eda2f)

Siis UNITYn GameAnalytics asetuksissa voi huoletta käyttää näitä avaimia koska niitä ei ole tarkoitettu käytettäväksi kun tehdään pelistä tuotantobuildi.

Itselläni on se käytäntö että jokaista testattavaa alustaa (platform) varten on oma Demo peli (game) ja sitten on vielä erikseen testipenkki jossa voi testata muita (teknisempiä) asioita kuin varsinaista analytiikan keräämnistä.

## GameAnalytics tuontanto buildit

Tuotanto buildeja varten on joko manuaalisesti (omin käsin) tai automaattisesti laitettava (salassapidettävät) GameAnalytics tuotantoavaimet UNITYn GameAnalytics asetuksiin.  
Ja pidettävä huolta että näitä ei vahingossakaan laiteta versionhallintaan.

Nykyisessä build systeemissä kaikki tuotantobuildien avaimet säilytetään oletuksena näin:  
`SecretKeys=.\etc\secretKeys`  
SecretKeys hakemiston polku kertoo mistä tarvittavat tiedostot löytyvät. Suhteellinen polku viittaa projektin hakemistoon.

Tässä hakemistossa on kaikki ne avaimet joita tarvitaan tietyn paltfomin buildin tekemiseen.
GameAnalytics asetuksen `GameAnalyticsOptions.txt` nimisessä tiedostossa.

Esimerkki tiedoston sisällöstä (ilman avaimia):
````
# prefix is UnityEditor.BuildTarget enum, password are found in GameAnalytics dashboard
Android_gameKey=e1********cf
Android_secretKey=e1********0d
WebGL_gameKey=04********76
WebGL_secretKey=39********5f
StandaloneWindows64_gameKey=9e********0b
StandaloneWindows64_secretKey=fa********a1
````