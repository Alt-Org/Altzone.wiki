**Tervetuloa [Altzone](https://github.com/Alt-Org/Altzone) wikiin!** Huomasithan myös **[[123 Pikaohje]]** sivun?

**Koitamme dokumentoida tähän wikiin tietoja itse pelistä - lähinnä koodareiden ja kenttäsuunnittelijoiden näkökulmasta**.

Koodi, prefab ja levelit ja niiden yhteistoiminta. Miten niitä säädetään, mitä ne tekee ja miksi ne on olemassa jne.

Koodin on suositeltavaa laittaa linkki sille WIKI sivulle, johon asiat liittyvät (jollain tavalla) toisiinsa. Esimerkiksi `doc comments` osioon:
```
/// <remarks>
/// WIKI page: https://github.com/Alt-Org/Altzone/wiki/Player-Prefab
/// </remarks>
```

_Taulukko:_ [HAHMOT ja niiden kuvaukset (+ värit)](https://docs.google.com/spreadsheets/d/1GBlkKJia89lFvEspTzrq_IJ3XXfCTRDQmB4NrZs-Npo/edit#gid=0)
| Nimi | Defenssi | Speed | Resistance | Attack | Defence |
|:---- |:-------- |:-----:|:----------:|:------:|:-------:|
| Koulukiusaaja | Desensitisation | 5 | 9 | 10 | 3 |
| Vitsiniekka | Deflection | 12 | 3 | 6 | 4 |
| Pappi | Introjection | 8 | 5 | 7 | 4 |
| Taiteilija | Projection | 7 | 2 | 12 | 5 |
| Hodariläski | Retroflection | 6 | 7 | 5 | 9 |
| Älykkö | Egotism | 9 | 2 | 9 | 5 |
| Tytöt | Confluence | 8 | 6 | 5 | 6 |

[Altzone-Examples wiki](https://github.com/Alt-Org/Altzone-Examples/wiki) pitää sisällään enemmän yleistä tietoa tästä projektista ja sen prosesseista yms.