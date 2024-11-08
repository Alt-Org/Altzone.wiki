Pikaohje projektin uusille tulokkaille...

Tämä sivu sisältää listan asioista joiden läpikäymisestä voi olla hyötyä kun alkaa tutustua tähän projektiin ja etsii tietoja miten toimia.

[[123-Pikaohje#ohjeita-ja-linkkejä-koodareille]]  
[[123-Pikaohje#ohjeita-ja-linkkejä-graafikoille-ja-muille]]  
[[123-Pikaohje#trello]]  
[[123-Pikaohje#linkkejä-projektin-resursseihin]]

### Projektin määritelmä

PROJEKTI on sarja ainutlaatuisia, monimutkaisia ja toisiinsa kytkeytyviä toimintoja, joilla on yksi tavoite tai päämäärä ja:
1. jotka pitää toteuttaa määrätyssä ajassa, 
2. määrätyllä budjetilla (resursseilla) ja 
3. määrättyjen spesifikaatioiden mukaan.
 
Yksi tapa toimia projektissa on kolmi- tai nelivaiheinen:
1. suunnitellaan mitä tehdään,
2. tehdään mitä on suunniteltu ja
3. tarkistetaan että tehty työ vastaa suunnitelmaa.
4. jos tarvetta, tarkennetaan suunnitelmaa iteratiivisesti ja palataan vaiheeseen 1.

#### Testaamisesta

Vaiheessa `0` pelintekijät ja sisäiset testaajat testaavaat peliä mahdollisimman kattavasti aina kun saadaan uusi ominaisuus valmiiksi.  
Vaiheessa `1` peliä testataan kokonaisuutena jossa arvioidaan täytääkö se pelilliset ja tekniset vaatimukset siten että se olisi julkaisukelpoinen seuraavaan vaiheeseen.  
Vaiheessa `2` peliä testataan joukolla ulkopuolisia testaajilla joiden avulla pyritään arvioimaan paremmin pelin menestysmahdollisuuksia tai puutteita.  
Vaiheessa `3` voidaan julkaista pelin ensimmäinen suljettu/avoin alpha/beta testi riippuen pelin valmiudesta kokonaisuutena.  
_Tämäkin on iteratiivinen prosessi_.

### Yleisiä periaatteita tämän pelin sisällöntuotantoon

"Mobile first" periaate tarkoittaa meillä kirjaimellisesti juuri sitä mitä se tarkoittaa. Tämähän on mobiilipeli!

*Pelin tekemiseen tarvitaan monenlaisia [osaajia](https://www.screenskills.com/job-profiles/browse/games/).  
Graafikot tekevät grafiikkaa ja koodarit koodia mutta kuka tekee sen pelin? Ja millä nimekkeellä tätä tekijää kutsutaan?*  
Wiki vastaus: [Level Designer](https://en.wikipedia.org/wiki/Video_game_development#Level_designer)!  
Tämä [video](https://www.youtube.com/watch?v=j48LtUkZRjU&t=164s) käyttää myös nimikkeitä "**artist**", "**level designer**" ja "**programmer**" jotka selvästi kertovat kolme tärkeintä roolia itse pelin tekemisessä. 
> A level designer is a person who creates [levels](https://en.wikipedia.org/wiki/Level_(computer_and_video_games)), challenges or missions for video games using a specific set of [programs](https://en.wikipedia.org/wiki/Computer_program).  
> Level designers work with both incomplete and complete versions of the game. Game programmers usually produce level editors and design tools for the designers to use. This eliminates the need for designers to access or modify game code.  
> Level designers often work with placeholders and prototypes aiming for consistency and clear layout before required artwork is completed.

"**Game designer**" on se henkilö joka vastaa suunnittelusta siten että kaikki tiimiläiset voivat toimia tehokkaasti yhteisen päämäärän hyväksi.

Sisältö on pääsääntöisesti visuaalista materiaalia vähän äänillä höystettynä. Koodia tarvitaan sen verran että nämä saadaan toimimaan halutusti.  
Mutta ilman tuota audio-visuaalista sisältöä on turha koodata eli mennään siinä järjestyksessä että peli-, kenttä-, graafiset- ja ääni-suunnittelijat tekevät työnsä niin pitkälle ilman koodia kuin katsovat sen käytännölliseksi (UNITY Editoriin asti) ja tässä kohtaa kutsutaan koodarit mukaan ja pohditaan yhdessä ratkaisuja ko. asian tekemiseen parhain päin. *Koodarit ovat palvelemassa sisällöntuotantoa parhaiden kykyjensä mukaan* :-)  
On myös hyvä konsultoida niitä henkilöitä etukäteen jotka tietävät UNITY Enginen mahdollisuudet ja rajoitukset ennen kuin suunnittelee mitään kovin haastavia asioita pelimekaniikan osalta.

### Ohjeita ja linkkejä koodareille

Varsinaista UNITY ohjetta ei kai ole, Examples Wikin [Development environment](https://github.com/Alt-Org/Altzone-Examples/wiki/Environment-and-workflow) sivulla koitetaan pitää tietoa käytettävästä UNITY versiosta.

Examples Wikin [C# Code Style](https://github.com/Alt-Org/Altzone-Examples/wiki/C%23-Code-Style) on jotain C# tyylin liittyviä ohjeita.

Varsinaista versionhallinta (Git, GitHub) ohjetta ei kai ole. *Jotain [pientä](https://github.com/Alt-Org/Altzone-Examples/wiki/Git-Policy) kuitenkin.*  
Kaikki lähdekoodi ja vastaava laitetaan versionhallintaan mieluiten [UTF-8 enkoodattuna](https://en.wikipedia.org/wiki/UTF-8)!

Arkkitehtuurikuvausta ei ole. [Examples Photon implementation](https://docs.google.com/document/d/1vF_BVJgU3YkrG6frxbeAaztZfXH5WyrSojQY-kmqSDg/edit#heading=h.5z85afb667rz) löytyy, mutta voi olla jo vähän vanhentunut.  
[Separation of concerns](https://en.wikipedia.org/wiki/Separation_of_concerns) on yksi hyvä vaatimus ja tavoite arkkitehtuurille. [Tästä](https://www.google.com/search?q=separation+of+concerns+architecture+principle&sxsrf=ALiCzsYmbG7YOhYjNWZxTXjUJkhWrQO2Fg%3A1656516236919&ei=jG68YofaN4GurgS7hoywBw&oq=architecture+of+separation+of+converns&gs_lcp=Cgdnd3Mtd2l6EAMYADIHCAAQRxCwAzIHCAAQRxCwAzIHCAAQRxCwAzIHCAAQRxCwAzIHCAAQRxCwAzIHCAAQRxCwAzIHCAAQRxCwAzIHCAAQRxCwA0oECEEYAEoECEYYAFAAWABg5SloAXABeACAAQCIAQCSAQCYAQDIAQjAAQE&sclient=gws-wiz) voi googlata lisää.

Vaatimusmäärittelyjä ei ole.  
[ALT zone - Peli Tekninen kuvaus](https://docs.google.com/document/d/1PZTU47ZveIxwEg3NViD_c1X_8wdSGCuZAmse-f6vqfk/edit#heading=h.qwkde55scz73) sisältää joitakin hyvin yleisiä pointteja.

Dokumentointiohjetta ei ole. Tärkeiden asioiden kirjaaminen juuri tähän Wikiin on suositeltavaa.

[GDD](https://docs.google.com/document/d/1RXXiOBJcNjPKxR5r0DbW24In67UErUZX4qc8tm7NxCw/edit#) on, mutta näyttää siltä että sen ylätunnistetta tai sisällysluetteloa ei juuri koskaan päivitetä.

#### Itse koodaaminen

Itse koodaaminen tapahtuu jo [Altzone](https://github.com/Alt-Org/Altzone) tai [Altzone-Examples](https://github.com/Alt-Org/Altzone-Examples) repoissa tapauksesta riippuen. Halutessaan voi myös tehdä isomman kokonaisuuden omaan branchiin ja mergetä se päähaaraan kun näin sovitaan tai siltä tuntuu.

**Uuden koodin tekemisessä** pyritään minimoimaan riippuvuudet ja pääsääntönä on että yksi selkeä kokonaisuus on omassa hakemistossaan jonka voi koska tahansa poistaa ilman että muut osat pelistä lakkaavat toimimasta.  
Koodin osalta tämä on aika suoraviivaista sillä kääntäjä pitää huolen ettei poista mitään käytössä olevaa.  UNITY assettien osalta tilanne taas on haastava koska näiden riippuvaisuuksien hallintaan ei ole kätevää keskitettyä tapaa vaan se on jokaisen oman harkinnan varassa että kaikki on oikeassa paikassa.

**Vanhan koodin ylläpitämisessä** on kaikkein tärkein että **muuttaa vain mitä on tarpeellista** ja **käyttää samaa koodin tyyliä** kuin alkuperäisessä toteutuksessa.

Kaikkein tärkein periaate on kirjoittaa **ymmärrettävää**, **ylläpidettävää** ja **itse itsensä dokumentoivaa** koodia.  
Koitetaan pääsääntöisesti suosia [coding without comments](https://www.google.com/search?q=coding+without+comments&oq=coding+without+comments&aqs=chrome..69i57j0i22i30l3.5648j0j1&sourceid=chrome&ie=UTF-8). *Tästä on kyllä paljon polemiikkia ja eri koulukuntia*.

### Ohjeita ja linkkejä graafikoille ja muille

[HAHMOT ja niiden kuvaukset (+ värit)](https://docs.google.com/spreadsheets/d/1GBlkKJia89lFvEspTzrq_IJ3XXfCTRDQmB4NrZs-Npo/edit#gid=0).

[Moodboard](https://app.milanote.com/1Nkfk41LMLl61V/alt-zone?p=iARIXgb4l3l).

[Kuvaruutusuunnitelma](https://docs.google.com/presentation/d/19do1K6SviYVTXB6ZBtLc_scAx4OiWbWdViIK3nbK3W4/edit?usp=sharing).

[ART Bibble](https://docs.google.com/presentation/d/1TC-Fi72R6XOchGXx--6ttHFvUbLEGfzT32yPXpDdwtc/edit?usp=sharing).


#### Ohjeita grafiikan tekemisestä yleensä

Ole kaikessa yhteyksissä Helenaan <3 jutellaan yhdessä <3
p. 0442407396 /discordin kautta saa myös hyvin kiinni

Graafikoiden palaverit kahdesti viikossa, ma ja to klo 12 discordissa

#### UNITY "in engine" grafiikat

*linkki ohjeeseen miten erilaiset graafiset assetit tuodaan peliin, mm. "UNITY import settings"*

#### Pelin äänimaailma

*linkki ohjeeseen odottaa päivitystä, varsinkin FMOD spesifiset jutut*

### Trello

Käytämme [Trelloa](https://trello.com/b/sGplEDog/alt-project-management) projektin johtamisen ja työnteon tukena. *Varsinaista prosessia eikä ohjetta Trellon käyttämiseen ei ole laadittu mutta [tässä on yksi mahdollisuus](https://docs.google.com/document/d/1I5QThvtUemuIkocLRr855CxUQ0MZJXE7rlphOrT4Sf4/edit#heading=h.vn25ynvq55cd) ja ainakin sen lukeminen voi auttaa paremmin ymmärtämään miten asiat voidaan hoitaa*.

Helena:  
> "minä olen sen kannalla että kukin määrittelee itse oman aikataulunsa jolla tekee, kunhan sen määrittelee"

Linkkeja Trellon hakuihin: [How To Search In Trello To Find Just About Anything](https://blog.trello.com/the-secrets-of-superior-trello-searches#:~:text=To%20access%20this%20functionality%2C%20click,%2C%20due%20dates%2C%20and%20keywords.) ja [Searching for cards (All boards)](https://support.atlassian.com/trello/docs/searching-for-cards-all-boards/).

[Cards assigned to me](https://trello.com/me/cards). _Jos on monta Trello Workspacea niin kannattaa tehdä erillinen [haku](https://trello.com/search?q=%40me%20-is%3Aarchived%20board%3A61c0660a200fc018482b0282)._

### Linkkejä projektin resursseihin

GitHub
* [Psyche's Royale Gaming ry](https://github.com/Alt-Org) GitHub sivut
* [Altzone](https://github.com/Alt-Org/Altzone) pelin varsinainen repo
* [Altzone-Examples](https://github.com/Alt-Org/Altzone-Examples) pelin "development" ja testaus repo uusille asioille
* [GitHub Pages](https://pages.github.com/) projektin GitHub sivut (joita ei juuri ylläpidetä)

Google dokumentit
* [ALT Files](https://drive.google.com/drive/folders/1a98UajsDh9eseAyq0BYvhBlzpWzXhENd)
* [Koodiosasto](https://drive.google.com/drive/folders/1ahUhtgUgMFhmb5LDexn1kmUMesMks98g)

Itse peli
* Android puhelimessa toimiva [viimeisin versio](https://play.google.com/store/apps/details?id=eu.altgame.altzone). *Pelin laataaminen omaan laitteeseen vähän vaihtelee riippuen miten ja mihin kanavaan jakelupaketti on konfiguroitu Google Play kaupassa*
* Selaimessa toimiva [viimeisin versio](https://altgame.eu/demo/Dropbox/tekstit/altgame/BuildWebGL/) pelistä. *UNITY ei takaa toimivuutta mobiililaitteilla (mutta kuulemma toimii)*

### Yleisiä ohjeita

Lyhyt artikkeli [[Tiedostojen-nimeäminen]].

*Googlaamalla löytää yleensä aika hyvin tietoa asiasta kuin asiasta* 😑

Eettisiä ohjeita ei ole.  
Eettinen ohjeisto ([Code of Conduct](https://opensource.guide/code-of-conduct/)) on organisaation itse itseään varten laatima dokumentti, joka ohjaa organisaation johdon ja työntekijöiden nykyistä ja tulevaa toimintaa kohti asetettuja tavoitteita

Lyhyt [ohje](https://docs.google.com/document/d/1aKVcjsfAUNSlj87DYhneNwa0iPksmVGe7XLsO4qTs5s/edit#heading=h.qwkde55scz73) dokumenttien kirjoittamiseen.

GitHub Wiki sivujen syntaksi [ohje](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).