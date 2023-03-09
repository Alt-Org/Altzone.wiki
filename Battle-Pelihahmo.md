**HUOMIO!**
Tämä sivu on osittain vanhentunut WebGL yhteensopivuusmuutosten takia.  
Käsitemalli on suunnilleen samanlainen, lähinnä jotain nimiä/tietotyyppejä on saattanut vaihtua paremmin asiaa kuvaaviksi.

Tästä kuvataan Battle pelihahmoa ja sen toteutusta sekä riippuvuudet pelihahmon malleista (model).  
Nämä ovat puhtaasti tiedon talletusta varten joten näiden käsittelyn logiikka ja säännöt on kuvattu toisaalla.  
_Huomaa että luokan nimeä käytetään horjuvasti ilman isoa **I** kirjainta tai sen kanssa. Iso I viittaa sanaan **Interface**._

![](https://github.com/Alt-Org/Altzone/blob/main/Doc/pelihahmo.gif)

| Luokan nimi | Pelisuunnitelman nimi |
|:----------- |:------- |
| CharacterClassModel | Defenssiluokka |
| ICustomCharacterModel | "_defenssipiirakka ui_" |
| IBattleCharacter | Pelihahmo |
| IPlayerDataCache | Pelin paikalliset asetukset |
| PlayerPrefab | Pelihahmon prefab |


#### PlayerDataCache

Pelaajan `valittu pelihahmo` on tallessa `IPlayerDataCache` olion (rajapinta) takana jossain...
Sen voi noutaa ja tallettaa

    var playerDataCache = GameConfig.Get().PlayerDataCache;
    var customCharacterModelId = playerDataCache.CustomCharacterModelId;
    ...
    playerDataCache.SetCustomCharacterModelId(<uusi pelihahmon id>);
    ...
    playerDataCache.SetClanId(<uusi klaanin id>);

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

#### PlayerPrefab

PlayerPrefab pitää sisällään referenssin pelaajan pelihahmon prefabiin.

    var playerDataCache = GameConfig.Get().PlayerDataCache;
    var customCharacterModelId = playerDataCache.CustomCharacterModelId;
    var battleCharacter = _store.GetBattleCharacter(customCharacterModelId);

    var prefabId = battleCharacter .PlayerPrefabId;
    var playerPrefabs = GameConfig.Get().PlayerPrefabs;
    var playerPrefab = playerPrefabs.GetPlayerPrefab(prefabId);

#### Koodiesimerkit

    private IStorefront _store;
    ...
    _store = Storefront.Get();

#### Testaus

Tähän liittyviä UNITY EditMode testejä löytyy: `ConfigTests` ja `ModelsTests` hakemistoista.