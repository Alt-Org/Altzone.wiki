Pieni UNITY Tag ohje

UNITY Tag vertailu tehdään **aina** käyttämällä [CompareTag](https://docs.unity3d.com/2021.3/Documentation/ScriptReference/GameObject.CompareTag.html) metodia!

**Esimerkki**  
if (otherGameObject.CompareTag(_Tags.BlueTeam_)) ...

[UnityConstants.cs](https://github.com/Alt-Org/Altzone/blob/main/Assets/Scripts/UnityConstants.cs)  
`UnityConstants` nimiavaruudessa on `Tags` niminen luokka johon generoidaan tagien nimet jotta ei tarvitse käyttää [tagin nimeä hipsuissa](https://www.tutorialspoint.com/csharp/csharp_constants.htm#:~:text=String%20literals%20or%20constants%20are,separating%20the%20parts%20using%20whitespaces.) (string literal).

UNITY valikosta `Window -> ALT-Zone -> Util -> Generate UnityConstants.cs` voi generoida tämän tiedoston jos muuttaa UNITY tagejä.

Jos koodissa näkyy `gameObject.tag` niin siihen on oltava hyvää syy.  
Näin äkkiseltään keksin kaksi hyvää syytä:
* tagin debug lokitus
* tagin generointi ohjelmallisesti

**Esimerkki**  
Koska meillä on tällä hetkellä yksi prefab kaikille pelaajille ja pelaajan tiimi tunnistetaan tagistä niin se asetaaan prefabin instantioinnin jälkeen.
```
var avatarHeadTag = _playerDriver.TeamNumber == PhotonBattle.TeamBlueValue ? Tags.BlueTeam : Tags.RedTeam;
_avatarPose = new PoseManager(_settings._avatar.Avatars, avatarHeadTag);
...
avatar.tag = tag;
```