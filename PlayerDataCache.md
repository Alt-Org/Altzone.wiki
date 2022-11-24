`PlayerDataCache` luokka pitää sisällään pelaajan paikalliset tiedot (jotka muuttuvat shteellisen harvoin).  
Nämä talletetaan pelaajan laitteelle.  
Laitteelle talletetaan muitakin tietoja mutta tyypillisesti JSON muodossa tai salakirjoitettuna tarpeen mukaan.

Tällä hetkellä tiedot talletetaan UNITY [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html) luokan kautta.
```
PlayerPrefs.SetString(PlayerPrefKeys.PlayerName, PlayerName);
PlayerPrefs.SetInt(PlayerPrefKeys.CharacterModelId, CharacterModelId);
PlayerPrefs.SetInt(PlayerPrefKeys.ClanId, ClanId);
PlayerPrefs.SetString(PlayerPrefKeys.PlayerGuid, PlayerGuid);
PlayerPrefs.SetInt(PlayerPrefKeys.TermsOfService, (int)_language);
PlayerPrefs.SetInt(PlayerPrefKeys.IsTosAccepted, IsTosAccepted ? 1 : 0);
PlayerPrefs.SetInt(PlayerPrefKeys.IsDebugFlag, IsDebugFlag ? 1 : 0);
```

Katso myös [[RuntimeGameConfig]].