**Tervetuloa [Altzone](https://github.com/Alt-Org/Altzone) wikiin!** Huomasithan myös **[[123 Pikaohje]]** sivun?

**Koitamme dokumentoida tähän wikiin tietoja itse pelistä - lähinnä koodareiden, graafikoiden ja kenttäsuunnittelijoiden näkökulmasta**.  
Koodi, graafiset assetit, prefabit ja levelit sekä niiden yhteistoiminta. Miten niitä säädetään, mitä ne tekee ja miksi ne on olemassa jne.

[Altzone-Examples wiki](https://github.com/Alt-Org/Altzone-Examples/wiki) pitää sisällään enemmän yleistä tietoa tästä projektista ja sen prosesseista yms.

_Taulukko:_ [HAHMOT ja niiden kuvaukset (+ värit)](https://docs.google.com/spreadsheets/d/1GBlkKJia89lFvEspTzrq_IJ3XXfCTRDQmB4NrZs-Npo/edit#gid=0)
| Nimi | Defenssi | Speed | Resistance | Attack | Defence |
|:---- |:-------- |:-----:|:----------:|:------:|:-------:|
| Koulukiusaaja | Desensitisation | 3 | 9 | 7 | 3 |
| Vitsiniekka | Deflection | 9 | 3 | 3 | 4 |
| Pappi | Introjection | 5 | 5 | 4 | 4 |
| Taiteilija | Projection | 4 | 2 | 9 | 5 |
| Hodariläski | Retroflection | 3 | 7 | 2 | 9 |
| Älykkö | Egotism | 6 | 2 | 6 | 5 |
| Tytöt | Confluence | 5 | 6 | 2 | 6 |
| Min | &nbsp; | 3 | 2 | 2 | 3 |
| Max | &nbsp; | 9 | 9 | 9 | 9 |
| Delta | &nbsp; | 6 | 7 | 7 | 6 |

Koodiin on suositeltavaa laittaa linkki sille WIKI sivulle, johon asiat liittyvät (jollain tavalla) toisiinsa. Esimerkiksi `doc comments` osioon:
```
/// <remarks>
/// WIKI: https://github.com/Alt-Org/Altzone/wiki/Player-Prefab
/// </remarks>
```