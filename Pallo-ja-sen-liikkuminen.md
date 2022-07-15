Pallo ja pallon liikkumisen synkronointi verkon yli ovat tämän pelin haastavin osuus!

### Asetukset

Pallon yleiset asetukset ovat keskitetysti tallessa `GameVariables` `(Ball)` luokassa.

| Muuttuja | Selitys |
|:----------- |:------- |
| ballMoveSpeedMultiplier | Pallon nopeuden kerroin |
| ballMinMoveSpeed | Pallon miniminopeus |
| ballMaxMoveSpeed | Pallon maksinopeus |
| ballLerpSmoothingFactor | Kerroin liikkeen pehmennykseen kun pallon sijaintia synkronoidaan verkon yli |
| ballTeleportDistance | Jos pallon etäisyys edelliseen päivitykseen on tätä arvoa suurempi, pallo hyppää suoraan sinne minne pitää |
| ballIdleAccelerationStartDelay | Palloon nopeuden kiihdytyksen viive ensimmäisen pää-/tiiliosuman jälkeen (sekuntia) |
| ballIdleAccelerationInterval | Palloon nopeuden kiihdytyksen toiston viive (sekuntia) |
| ballIdleAccelerationMultiplier | Palloon nopeuden kiihdytyksen (suhteellinen) kerroin |

#### Pallon nopeuden kaava

todellinenNopeus = `Mathf.Clamp(pyydettyNopeus, ballMinMoveSpeed, ballMaxMoveSpeed) * ballMoveSpeedMultiplier`

Huom! Verkkopelissä pallon liike synkronoidaan `Vector2.MoveTowards` API kutsulla johon voidaan soveltaa "liikkeen pehmennystä" käyttäen `Time.deltaTime * ballLerpSmoothingFactor` kerrointa niissä instansseissa jotka vain seuraavat pallon liikettä ja `rigidbody.isKinematic` = false.


### Pallon liikkeellelähtö

Battle pelin yleiset asetukset ovat keskitetysti tallessa `GameVariables` `(Battle)` luokassa.

| Muuttuja | Selitys |
|:----------- |:------- |
| ballSlingshotPower | Pallon linkovoima |

Pelaajan yleiset asetukset ovat keskitetysti tallessa `GameVariables` `(Player)` luokassa.

| Muuttuja | Selitys |
|:----------- |:------- |
| playerAttackMultiplier | Pelaajan Attack ominaisuuden kerroin |

Linkovoimaa käytetään pallon nopeuden laskemiseen.

linkovoima = `ballSlingshotPower` * `joukkueen yhteenlaskettu Attack` * `playerAttackMultiplier` * `joukkueen jäsenten välinen etäisyys`

Kun pallo lähtee liikkeelle peliin **ensimmäistä** kertaa niin pallon nopeus saadaan kaavalla:

lähtönopeus = `lähettävän joukkueen linkovoima` - `vastaanottavan joukkueen linkovoima`

**Seuraavilla** kerroilla pallon nopeus on lasketaan vain lähettävän joukkueen tiedoista.

lähtönopeus = `lähettävän joukkueen linkovoima`

Pallon suunta on aina kohti keskiviivaa lähtien joukkueen takimmaisesta pelaajasta ja kulkien joukkueen etummaisen pelaajan kautta.

Pallo lähtee liikkeelle joukkueen etummaisen pelaajan keskipisteestä.

#### Pohdintaa

Kentänpuoliskon maksimikoko on K=8 ja L=9 ilman että pelaajan liikkumista on rajoitettu.  
Jos pelaajat voivat liikkua toistensa päälle niin pelaajien maksimietäisyys voi olla ~12 ja minimietäisyys ~0. Keskimääräinen etäisyys olisi 6.  
Rajoitetun kentän korkeus voisi olla esim. K=5,71 jolloin pelaajien maksimietäisyys olisi 10,65.

Pelihahmon pienin Attack on 1 ja suurin on 9.  
Siten joukkueen teoreettinen suurin linkovoima olisi `(9 + 9) * 12 =` **216** ja rajoitetun kentän suurin `(9 + 9) * 10 =` **180**.  
Pienin linkovoima olisi teoriassa nolla mutta käytännössä noin `(1 + 1) = ` **2** koska pelaajat eivät osu toistensa päälle absoluuttisen tarkasti.  
Keskimääräinen linkovoima olisi `(5 + 5) * 6 =` **60**.

Pallon pienin liikkumisnopeus on **1** ja suurin **9**.  
Linkovoima voisi vaihdella maksimissaan välillä **2 - 180** ja keskimäärin ehkä noin **4 - 90** mutta jopa `(9 + 9) * 6 =` **108**.