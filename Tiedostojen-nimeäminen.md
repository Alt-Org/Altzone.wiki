Tiedostojen nimeäminen on yksi softaprojektien vaikeimmimmistä asioista!  
[C# Code Style](https://github.com/Alt-Org/Altzone-Examples/wiki/C%23-Code-Style) sivulla on vähän käsitelty tätä asiaa itse ohjelmoijan kannalta mutta siinä ei käsitellä itse tiedostojen nimeämistä ja miten nimet käyttäytyvät eri tiedostojärjestelmissä.

### Upper Camel Case

[Upper Camel Case](https://wiki.c2.com/?CamelCase) on mielestäni selkein tapa hoitaa [kirjainkoko](https://en.wikipedia.org/wiki/Letter_(alphabet)#Upper_case_and_lower_case) tiedostojen nimissä.

### Tiedostojärjestelmät

Eri käyttöjärjestelmät ja niiden tiedostojärjestelmät käsittelevät tiedostojen nimiä eri tavoilla. Tämä voi aiheuttaa joskus hankaluuksia kun toimitaan hajautetusti ja eri versionhallintajärjestelmien kanssa.

Tiedostojen nimet voivat olla joko *case-sensitive* tai *case-insensitive* ja tiedostojärjestelmä voi olla joko *case-preserving* tai *not case-preserving*. Katso [tästä](https://en.wikipedia.org/wiki/Case_sensitivity#In_filesystems) artikelista lisää.

### Kirjainkoon vaihto

Tiedoston tai hakemiston nimen kirjainkoon vaihto ei ole triviaali toimenpide koska sekä käyttöjärjestelmän (tiedostojärjestelmän) ja versionhallinnan pitää pitää pysyä synkassa ja ymmärtää toimenpide samalla tavalla. Tätä ei välttämättä ole helppo saavuttaa (ellei tiedä miten versionhallinta toimii).

Helpoin tapa (KISS) vaihtaa nimi turvallisesti ja yksikäsitteisesti on tehdä se kahdessa vaiheessa ja commitoida muutokset joka välissä:
1. Anna tiedostolle tai hakemistolle väliaikainen nimi.
2. Commit.
3. Anna tiedostolle tai hakemistolle haluttu uusi nimi oikealla kirjainkoolla.
4. Commit.
5. Push.

Hanakalin tilanne on kun haluaa muuttaa luokan nimen joka on samalla ko. tiedoston nimi.