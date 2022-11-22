Tättä kuvataan Battle pelihahmo ja sen toteutus ja riippuvuudet pelihahmon malleista (model).

### IPlayerDataCache

Pelaajan valitsema pelihahmo on tallessa `IPlayerDataCache` oliossa (rajapinta).
Sen voi noutaa

    var playerDataCache = RuntimeGameConfig.Get().PlayerDataCache;
    var characterModelId = playerDataCache.CharacterModelId;


#### IBattleCharacter

`IBattleCharacter` on varsinainen Battle pelissä käytettävä olio (rajapinta) josta on luettavissa pelihahmon ominaisuudet peliä varten.
Sen voi noutaa

    var characterModelId = _<tieto tulee jostain>_;
    var character = Storefront.Get().GetBattleCharacter(characterModelId);

#### CustomCharacterModel

`CustomCharacterModel` luokka on olemassa pelihahmon kustomointia varten.

#### CharacterModel

`CharacterModel` luokka on olemassa pelihahmon varsinaisia tietoja varten.
Näitä voi hakea

    var models = _store.GetAllCharacterModels();
    var model = _store.GetCharacterModel(modelId);
