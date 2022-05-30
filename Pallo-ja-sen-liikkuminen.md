Pallo ja pallon liikkumisen synkronointi verkon yli ovat tämän pelin haastavin osuus!

### Asetukset

Pallon asetukset ovat keskitetysti tallessa `GameVariables` luokassa.

| Muuttuja | Selitys |
|:----------- |:------- |
| ballMoveSpeedMultiplier | Pallon nopeuden kerroin (1) |
| ballMinMoveSpeed | Pallon miniminopeus (1) |
| ballMaxMoveSpeed | Pallon maksinopeus (1) |
| ballLerpSmoothingFactor | Kerroin liikkeen pehmennykseen kun pallon sijaintia synkronoidaan verkon yli (2) |
| ballTeleportDistance | Jos pallon etäisyys edelliseen päivitykseen on tätä arvoa suurempi, pallo hyppää suoraan sinne minne pitää |

(1) Kaava: `todellinenNopeus = Mathf.Clamp(pyydettyNopeus, ballMinMoveSpeed, ballMaxMoveSpeed) * ballMoveSpeedMultiplier`

(2) Pallon liike synkronoidaan `Vector2.MoveTowards` API kutsulla johon voidaan soveltaa "liikkeen pehmennystä".

### Pallon liikkeellelähtö

Kun pallo lähtee liikkeelle peliin **ensimmäistä** kertaa niin pallon nopeus saadaan kaavalla:

linkovoima = `joukkueen yhteenlaskettu Attack` * `joukkueen jäsenten välinen etäisyys`

lähtönopeus = `lähettävän joukkueen linkovoima` - `vastaanottavan joukkueen linkovoima`

Seuraavilla kerroilla pallon nopeus on `lähettävän joukkueen linkovoima`.

Pallon suunta on aina kohti keskiviiva lähtien joukkueen takimmaisesta pelaajasta ja kulkien joukkueen etummaisen pelaajan kautta.

Pallo lähtee liikkeelle joukkueen etummaisen pelaajan keskipisteestä.