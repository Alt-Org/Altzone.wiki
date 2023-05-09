# ShieldDiamonds
![Näyttökuva 2023-05-08 125216](https://user-images.githubusercontent.com/104754157/236794357-7922d065-e8f1-49e7-b36f-78633303c289.jpg)

Kun MasterClientillä pallo osuu kilpeen, jos pallossa olevassa PickupDiamondsBall koodissa olevan TeamNumber muuttujan arvo on eri, kuin tämän koodin TeamNumber muuttuja, kutsutaan PickupDiamondsBall koodin TeamNumberChange funktiota ja lähetetään sille tämän koodin TeamNumber muuttuja.

# PickupDiamondsBall
### Muuttujat
![Näyttökuva 2023-05-08 144540](https://user-images.githubusercontent.com/104754157/236815682-2811e62d-308a-4f48-9b6c-5ac1523c78c6.jpg)

AlphaDiamondsText ja AlphaDiamondsText2 on Alpha-tiimin timanttilaskurit, ja BetaDiamondsText ja BetaDiamondsText2 on Beta-tiimin timanttilaskurit.
View on pallon PhotonView-komponentti. TeamDiamonds ja TeamDiamonds2 on pallon TeamNumber-muuttujaa vastaavat timanttilaskurit. 
TeamDiamondCount ja TeamDiamondCount2 on pallon TeamNumber-muuttujaa vastaavat timanttilaskuri-koodit. TeamNumber on pallon sen hetkinen tiiminumero. 
Private muuttujat DiamondText ja DiamondText2 ovat TeamNumber-muuttujaa vastaavat timanttilaskurien teksti-komponentit.

### TeamNumberChange ja TeamNumberChangeRPC
![Näyttökuva 2023-05-09 114430](https://user-images.githubusercontent.com/104754157/237043788-8badba5a-56c6-45b2-b6e6-f57943e5112b.jpg)

Kun pallo osuu pelaajaan(kilven etu-osaan), jonka TeamNumber on eri, kuin pallon, suoritetaan TeamNumberChange funktio. Funktiossa kutsutaan TeamNumberChangeRPC funktiota ja lähetetään sille TeamNumberParam, jonka arvo on palloon osuneen pelaajan TeamNumber. 
TeamNumberChangeRPC funktiossa pallon TeamNumber saa TeamNumberParam:in arvon. Sitten kutsutaan DiamondCounterChange funktiota, jossa pallo saa oikeat timanttilaskuri komponentit uuden TeamNumber:in perusteella.

### OnTriggerEnter2D
![Näyttökuva 2023-05-09 120530](https://user-images.githubusercontent.com/104754157/237049058-157dc5a9-124c-42d1-822c-3e18e3223079.jpg)

Kun pallo osuu timanttiin, jos pallo on osunut jo pelaajaan(eli TeamNumber > 0) suoritetaan oikea koodi-lohko timantin tagin perusteella. 
Lohkossa MasterClient kutsuu DiamondForBallRPC funktiota ja kertoo sille kerätyn timantin timanttilajin, lähettämällä sille DiamondType:n.
DiamondForBallRPC lisää kerätyn timantin oikeaan laskuriin DiamondTypen perusteella. Tämän jälkeen timantti tuhotaan.