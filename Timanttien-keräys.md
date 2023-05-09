### Muuttujat
![Näyttökuva 2023-05-09 154714](https://github.com/Alt-Org/Altzone/assets/104754157/1fd8fb6b-2f02-42cf-a6ea-f8cbee180008)

TeamDiamonds ja TeamDiamonds2 on tiimin timanttilaskurit(Alpha/BetaDiamondsText). TeamDiamondCount ja TeamDiamondCount2 on tiimin timanttilaskurien koodit. PlayerDriverPhotons on lista playerdriverphotoneista scenessä, ja se on vain niin pitkä, kuin sen pitää olla, jotta PlayerActor löytää sitä vastaavan PlayerDriverPhoton-objektin, jonka PlayerDriverPhoton-koodi tulee arvoksi PlayerDriverPhoton muuttujaan. 
PlayerActor on pelaajan(PlayerActor-objektin) PlayerActor-koodi. View on PlayerDriverPhoton-objektin PhotonView-komponentti. 
TeamNumber on pelaajan tiiminumero. EventSender on RaiseEventin kutsuja, jonka arvo on PlayerActor-koodin SeePlayerName-muuttuja. Private muuttujat DiamondText ja DiamondText2 on tiimin timanttilaskurien teksti-komponentit. Private muuttuja PickupEvent on timantin keräystä varten tehdyn RaiseEventin "koodi".
