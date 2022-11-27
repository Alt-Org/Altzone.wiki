Tästä kuvataan Battle pelihahmoa ja sen toteutusta sekä riippuvuudet pelihahmon malleista (model).  
Nämä ovat puhtaasti tiedon talletusta varten joten näiden käsittelyn logiikka ja säännöt on kuvattu toisaalla.

![](https://github.com/Alt-Org/Altzone/blob/main/Doc/pelihahmo.gif)

| Luokan nimi | Pelisuunnitelman nimi |
|:----------- |:------- |
| CharacterClassModel | Defenssiluokka |
| ICustomCharacterModel | "_defenssipiirakka ui_" |
| IBattleCharacter | Pelihahmo |


#### PlayerDataCache

Pelaajan `valittu pelihahmo` on tallessa `IPlayerDataCache` oliossa (rajapinta).
Sen voi noutaa ja tallettaa

    var playerDataCache = RuntimeGameConfig.Get().PlayerDataCache;
    var characterModelId = playerDataCache.CustomCharacterModelId;
    ...
    characterModelId = _<uusi tieto tulee jostain>_;
    playerDataCache.CharacterModelId = characterModelId;
    ...
    var battleCharacter = playerDataCache.CurrentBattleCharacter;

#### BattleCharacter

`IBattleCharacter` on varsinainen Battle pelissä käytettävä olio (rajapinta) josta on luettavissa pelihahmon ominaisuudet peliä varten.
Sen voi noutaa

    var battleCharacterId = _<tieto tulee jostain>_;
    var battleCharacter = _store.GetBattleCharacter(battleCharacterId);

Pelin ja sen määrittelyjen kontekstissa tätä kutsutaan nimellä `pelihahmo`.  
_Pelihahmoa ei voi muuttaa suoraan vaan se tehdään pelihahmon kustomoinnin kautta ("defenssipiirakka ui")!_

#### CustomCharacterModel

`CustomCharacterModel` luokka on olemassa pelihahmon kustomointia varten.
Näitä voi hakea ja tallettaa

    var customModels = _store.GetAllCustomCharacterModels();
    ...
    var customModelId = _<tieto tulee jostain>_;
    var customModel = _store.GetCustomCharacterModel(customModelId);
    <muutetaan olion tietoja>
    _store.Save(customModel);
    ...
    var newCustomModel = new CustomCharacterModel(...);
    _store.Save(newCustomModel);

#### CharacterClassModel

`CharacterClassModel` luokka on olemassa pelihahmoa edustavan '_luokan_' tietoja varten.
Näitä voi hakea

    var models = _store.GetAllCharacterClassModels();
    ...
    var modelId = _<tieto tulee jostain>_;
    var model = _store.GetCharacterClassModel(modelId);

Pelisäännöissä tätä kutsutaan nimellä `defenssiluokka`.  
Defenssiluokka on ajonaikana vain luettavissa ja muutokset tähän tehdään ennen kuin peli buildataan.

#### Koodiesimerkit

    private IStorefront _store;
    ...
    _store = Storefront.Get();

#### Testaus

Tähän liittyviä UNITY EditMode testejä löytyy: `StorefrontTest` ja `CustomCharacterModelsTest`.