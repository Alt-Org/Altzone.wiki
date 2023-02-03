`Photon Build Version` ([PhotonNetwork.GameVersion](https://doc.photonengine.com/pun/v2/getting-started/feature-overview#versioning_by_gameversion)) tarvitaan erottamaan ne pelin eri versiot toisistaan jotka eivät toimi keskenään syystä tai toisesta.

Tätä voidaan halutetessa käyttää erottamaan `development`, `testing` ja `production` versiot toisistaan.

Tällä hetkellä oletuksena käytetään pelin versiota ([Application.version](https://docs.unity3d.com/2021.3/Documentation/ScriptReference/Application-version.html)).

### Paikallinen testaus

Paikallista (tai rajoitettua) testausta varten peliin voi lisätä `Resources` kansioon LocalDevConfig assetin (ScriptableObject) jonka nimi on "_LocalDevConfig_".  
Menu Assets->Create->ALT-Zone->LocalDevConfig tekee sen.  
Täällä on kenttä `Photon Version Override` johon voi asettaa haluamansa versiotekstin jolla voi erottaa tämän testauksen muista pelaajista tai testaajista.