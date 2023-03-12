Kerätään tälle sivulle reseptejä miten tehdään kätevästi tiettyjä pieniä asioita joita tarvitaan siellä täällä mutta joiden toteutus ei ole välttämättä itsestään selvää.  
On myös hyvä olla selvillä miten [Order of execution for event functions](https://docs.unity3d.com/Manual/ExecutionOrder.html) toimii.  
Varsinkin OnEnable ja Start menee helposti sekaisin ja/tai niiden semantiikka unohtuu.

### Rinnakkaisuus eli (näennäisesti) asynkroninen koodi

UNITYssä voi käyttää kolme eri tapaa hoitaa rinnakkaisuus:
* [MonoBehaviour.StartCoroutine](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)
* [Action<T> Delegate](https://learn.microsoft.com/en-us/dotnet/api/system.action-1?view=net-7.0) eli callback 'funktio'
* [Asynchronous programming](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/async-scenarios) ja erityisesti [async/await pattern](https://en.wikipedia.org/wiki/Async/await) joka valitettavasti ei toimi WebGl alustalla/buildeissa.

#### Odottaminen (Coroutine)

Tyypillinen tapa odottaa coroutinessa on:  
> yield return new **WaitUntil**(() => EHTO_ON_TOSI);

Esimerkiksi:  
yield return new **WaitUntil**(() => PhotonNetwork.InRoom);

#### Odottaminen (callback)

Jos ollaan coroutinessa niin pattern on esim. näin:
> PlayerData playerData = null;  
> store.GetPlayerData(playerGuid, p => playerData = p);  
> yield return new **WaitUntil**(() => playerData != null);

Normaali esimerkki:
````
private void OnEnable()
{
    _view.Reset();
    var gameConfig = GameConfig.Get();
    var playerSettings = gameConfig.PlayerSettings;
    var playerGuid = playerSettings.PlayerGuid;
    var store = Storefront.Get();
    store.GetPlayerData(playerGuid, playerData =>
    {
        _view.PlayerName = playerData?.Name ?? "Player?";
        _view.ClanName = "Clan?";
    });
}
````

Huomaa että kaikissa tapauksissa koodin suoriruts ei ole trivaalista ylhäältä alas rivi riviltä sillä callback kutsuissa/vastauksissa osa koodista suoritetaan myöhemmin tyypillisesti kokonaan eri framella jonkin ajan päästä.  
Samoin testi- ja tuotantoympäristöissä sekä eri alustoilla (desktop, puhelin ja selain) voi olla eroja jotka vaikuttavat koodin ajoitukseen jolloin ei voi luottaa että ajoitukset ovat aina samanlaiset kuin omassa testissä.

### Photon

#### PhotonNetwork.InRoom

Missään levelissä ei ole 100% taattua että ollaan huoneessa kun skripti käynnistyy.

### Huoneeseen liittyminen

Huoneeseen liittymisen logiikka ja tarkistukset voi olla mm. tässä käänteisessä järjestyksessä:

* if (PhotonNetwork.**InRoom**) -> valmista tuli, nyt ollaan huoneessa

* if (PhotonNetwork.**OfflineMode**) -> tämän voi ottaa huomioon tarvittaessa
> * PhotonNetwork.`JoinRandomRoom` on nopeampi ja kätevämpi testauksessa

* if (ClientState.**PeerCreated** || ClientState.**Disconnected**) -> Photon on valmis luomaan yhteyden
> * PhotonNetwork.`NickName` <- tarkista että annettu
> * PhotonNetwork.`ConnectUsingSettings` <- yhdistä serverille

* if (ClientState.**ConnectedToMasterServer**) -> Photon on valmis liittymään Lobbyyn
> * PhotonNetwork.`JoinLobby` <- yhdistä Lobbyyn

Kun päästään Lobbyyn saadaan viesti:

* **OnJoinedLobby** (testauksessa)
> * PhotonNetwork.`JoinOrCreateRoom` <- testauksessa kätevää

* **OnJoinedLobby** (tuotannossa)
> * PhotonNetwork.`AutomaticallySyncScene` <- tämä pitää ottaa huomioon arkkitehtuurin suunnittelussa
> * PhotonNetwork.`SerializationRate` <- tällä voi mahdollisesti vaikuttaa lagiin
> * PhotonNetwork.`CreateRoom` <- luodaan halutunlainen huone