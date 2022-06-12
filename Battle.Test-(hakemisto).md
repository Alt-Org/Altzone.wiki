Battle.Test (hakemisto ja nimiavaruus) on tarkoitettu Battle pelin ominaisuuksien testaamiseen yksittäin ja integroidusti tarpeen mukaan.

### Leveleitä

* te-room-player-test - *vanhan* pelin testi
* te-test-player-fmod - FMOD plugin testi
* te-test-player-offline - staattinen pallon ja pelihahmojen (1-4) testi
* te-test-player-online - dynaaminen pelaajien ja pelin toiminnallisuuden testi
* te-test-trail-renderer - UNITY [Trail Renderer](https://docs.unity3d.com/2020.3/Documentation/ScriptReference/TrailRenderer.html) teleport testi

### Prefabeja

* BallManagerTest -  pallon (`BallManager`) API rajapinnan testaus
* PlayerDriverTest - `PlayerDriver` API rajapinnan testaus
* RoomLoaderTest - Photon huoneen luonti testaukseen
* StartTheBallTest - pallon (ja pelaajien) pelimekaniikan testausta, mm. pelin aloittaminen ja uudelleenaloittaminen
* TeamDriverTest - pelieventtien testausta ja pallon käynnistys `StartTheBallTest` avulla