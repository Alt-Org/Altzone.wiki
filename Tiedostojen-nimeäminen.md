Tiedostojen nimeäminen on yksi softaprojektien vaikeimmimmistä asioista!  
[C# Code Style](https://github.com/Alt-Org/Altzone-Examples/wiki/C%23-Code-Style) sivulla on vähän käsitelty tätä asiaa itse ohjelmoijan kannalta mutta siinä ei käsitellä itse tiedostojen nimeämistä ja miten nimet käyttäytyvät eri tiedostojärjestelmissä.

### Upper Camel Case

Upper [Camel Case](https://wiki.c2.com/?CamelCase) eli [Pascal Case](https://wiki.c2.com/?PascalCase) on mielestäni selkein tapa hoitaa [kirjainkoko](https://en.wikipedia.org/wiki/Letter_(alphabet)#Upper_case_and_lower_case) tiedostojen nimissä.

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

Hankalin tilanne on kun haluaa muuttaa luokan nimen kirjainkokoa joka on samalla ko. tiedoston nimi.  
Tätä ei (uskoakseni) voi suoraan tehdä ohjelmointiympäristön refaktorointityökaluilla koska kirjainkoko ja sen säilyminen ei ole tämän toiminnon ongelma.

### Git case sensitivity

*Alla jotain otteita [tästä](https://docs.microsoft.com/en-us/azure/devops/repos/git/case-sensitivity?view=azure-devops) artikkelista.*

The Windows and macOS file systems are case-insensitive (but case-preserving) by default. Most Linux filesystems are case-sensitive. Git was built originally to be the Linux kernel's version control system, so unsurprisingly, it's case-sensitive.

**File and folder names**
On Linux, checking out a Git repo which contains both "File.txt" and "file.txt" is no problem. Those are distinct filenames. On Windows and macOS, checking out both files will result in the second one `overwriting` the first one. If two folders differ only by case, their contents will end up `mixed together` on case-insensitive filesystems.

**Fixing case conflicts**
One way to fix a repository with this problem is to check it out in a case-sensitive environment. Rename files and folders so they no longer conflict, then push those changes to the repository. Another approach is to use the command `git mv -f <conflicting name> <non-conflicting name>` for each conflict, being careful to use exact capitalization on both file names.

**Avoiding case conflicts**
It's good to avoid creating this situation in the first place.