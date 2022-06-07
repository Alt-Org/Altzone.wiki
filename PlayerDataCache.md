`PlayerDataCache` luokka pitää sisällään pelaajan paikalliset tiedot.  
Ne talletetaan pelaajan laitteelle.

Tällä hetkellä tiedot talletetaan UNITY [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html) luokan kautta.
```
PlayerPrefs.SetString(PlayerNameKey, PlayerName);
PlayerPrefs.SetInt(CharacterModelIdKey, CharacterModelId);
PlayerPrefs.SetInt(ClanIdKey, ClanId);
PlayerPrefs.SetString(PlayerGuidKey, PlayerGuid);
PlayerPrefs.SetInt(TermsOfServiceKey, IsTosAccepted ? 1 : 0);
PlayerPrefs.SetInt(IsDebugFlagKey, IsDebugFlag ? 1 : 0);
```

Katso myös [[RuntimeGameConfig]].