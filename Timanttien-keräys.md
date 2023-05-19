### Muuttujat
![Näyttökuva 2023-05-19 123800](https://github.com/Alt-Org/Altzone/assets/104754157/98b04a85-74c5-4e29-ad2f-e50622d4ac08)

TeamDiamonds ja TeamDiamonds2 on tiimin timanttilaskurit(Alpha/BetaDiamondsText). TeamDiamondCount ja TeamDiamondCount2 on tiimin timanttilaskurien koodit. PlayerDriverPhotons on lista playerdriverphotoneista scenessä, ja se on vain niin pitkä, kuin sen pitää olla, jotta PlayerActor löytää sitä vastaavan PlayerDriverPhoton-objektin, jonka PlayerDriverPhoton-koodi tulee arvoksi PlayerDriverPhoton muuttujaan. 
PlayerActor on pelaajan(PlayerActor-objektin) PlayerActor-koodi. View on PlayerDriverPhoton-objektin PhotonView-komponentti. OwnDiamonds1 on pelaajan keräämät vihreät timantit (pallon keräämiä timantteja ei lasketa). TeamNumber on pelaajan tiiminumero. EventSender on RaiseEventin kutsuja, jonka arvo on PlayerActor-koodin SeePlayerName-muuttuja. Private muuttujat DiamondText ja DiamondText2 on tiimin timanttilaskurien teksti-komponentit. Private muuttuja PickupEvent on timantin keräystä varten tehdyn RaiseEventin event-koodi.

### Start
![Näyttökuva 2023-05-10 110339](https://github.com/Alt-Org/Altzone/assets/104754157/88d33c6c-ac7d-455a-b118-2d7ba7dce0f4)

PlayerDriverPhotons listaan lisätään sillä hetkellä scenessä olevat PlayerDriverPhoton-objektit. Ne käydään läpi foreach-loopissa, jossa View ja PlayerDriverPhoton saa arvokseen oikeat komponentit. Tämä varmistetaan vertailemalla PlayerActor-koodin SeePlayerName muuttujaa PlayerDriverPhoton-koodin PlayerName muuttujaan. Kun PlayerActor(pelaaja) instantioidaan sceneen, se saa SeePlayerName:n arvon sen luoneelta PlayerDriverPhoton-objektilta. Foreach:in jälkeen PhotonView:in avulla saadaan oikea tiiminumero, jolla saadaan oikeat timanttilaskurit.

### OnTriggerEnter2D
![Näyttökuva 2023-05-10 124040](https://github.com/Alt-Org/Altzone/assets/104754157/6681b897-3377-475d-8607-5c37ab9d2163)

Kun pelaaja osuu timanttiin suoritetaan oikea koodi-lohko timantin tagin perusteella. Lohkossa MasterClient lähettää RaiseEventissä tiedon lähettäjästä ja kerätyn timantin DiamondType:n. Tämän jälkeen timantti tuhotaan.

### OnEvent(RaiseEvent)
![Näyttökuva 2023-05-19 123833](https://github.com/Alt-Org/Altzone/assets/104754157/1cbade72-c397-4dbb-9222-a2fc14929f8d)

Alussa katsotaan onko OnEvent:tiin saapunut event-koodi sama, kuin PickupEvent. Sitten otetaan EventSender ja DiamondType pois content-listasta.
Varmistetaan, että koodia suorittaa vain EventSender ja suoritetaan oikea koodi lohko DiamondType:n perusteella. Lohkossa lisätään kerätty timantti oikeaan timanttilaskuriin. Ylemmässä lohkossa OwnDiamons1 lisätään 1 timantti. Tätä tarvitaan ShieldDiamonds-koodissa.

Vinkkinä vielä RaiseEventin opetteluun: RaiseEventTest-koodista löytyy kaikki, mitä ymmärtääkseni tarvitaan RaiseEventin tekoon, eli jos siitä poistaa jotain, se ei todennäköisesti toimi.