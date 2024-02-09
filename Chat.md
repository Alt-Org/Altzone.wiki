# Chat

Altzonen chat on rakennettu käyttäen [Photon Chat](https://www.photonengine.com/chat) palvelua. Photon Chat on Photon Engine -alustalla toimiva palvelu, joka mahdollistaa reaaliaikaisen viestinnän sovelluksissa ja peleissä. Chatin päätehtävä on toimia kommunikointialustana pelaajien ja klaanien välillä. Viestien lisäksi jokaisen viestin mukana lähetetään chat-viestiin liittyvä tunnetila. Tämä tunnetila ilmaistaan viestin ylälaidassa näkyvällä _emojilla_ ja viestin taustan muutoksena.

Chatin toteutus koostuu kolmesta pääosasta:
* [ChatListener.cs](https://github.com/Alt-Org/Altzone/blob/main/Assets/MenuUi/Scripts/Chat/ChatListener.cs)
* [ChatController.cs](https://github.com/Alt-Org/Altzone/blob/main/Assets/MenuUi/Scripts/Chat/ChatController.cs)
* [ChatPreviewController.cs](https://github.com/Alt-Org/Altzone/blob/main/Assets/MenuUi/Scripts/Chat/ChatPreviewController.cs)

## ChatListener

ChatListener toteuttaa Photon Chatin IChatClientListener-rajapinnan ja on se osa chattia, joka kommunikoi Photon Chatin kanssa. ChatListener yhdistää pelaajan Photonin palveluun päävalikon latauksen yhteydessä ja yhdistää pelaajan kolmeen chat-huoneeseen: Globaali, Klaani ja Maakohtainen. **Globaaliin chattiin** yhdistävät kaikki Altzonen pelaajat. **Klaanichat** määräytyy pelaajan klaanin mukaan. Jos pelaaja ei ole klaanissa, klaanichatin tilalla on klaanittomien chat. Tulevaisuudessa jos pelaajan sisäänkirjautuminen pakotetaan niin tämä chat voisi olla tyhjä. **Maakohtainen chat** määräytyy pelaajan valitseman pelin kielen mukaan (ei toteutettu).

ChatListenerin päätehtävä on yhdistää Photon Chattiin, vastaanottaa sen kautta lähetetyt viestit ja välittää ne eteenpäin ChatControllerille ja ChatPreviewControllerille viestien näyttämistä varten. Koska Photon Chat tuhoaa chat-huoneet ja niiden viestihistorian chat-huoneiden ollessa tyhjiä, **ChatListener lataa ja tallentaa chat-huoneiden viestihistorian Altzonen omaa serveriä käyttäen.**

## ChatController

ChatController on chatin osa, jonka tehtävänä on **näyttää viestit pelin chat-ikkunassa**. Chat-ikkunalla tarkoitetaan käyttöliittymän osaa, joka näyttää chatin kokonaisuudessaan, kun käyttäjä painaa käyttöliittymän alareunasta löytymää pientä chat-esikatselua. Pelaaja valitsee aktiivisena olevan chat-huoneen vaihtamalla chat-ikkunan chat-huonetta. Mobiililaitteiden suorituskyvyn huomioiden, chattiin ladataan kerralla vain 50 chat-viestiä. Jos chat-historiasta löytyy enemmän kuni 50 viestiä, niin pelaaja pystyy ladata vanhempia viestejä painamalla _Load More_-nappia.

## ChatPreviewController

ChatPreviewController **näyttää saapuneet viestit käyttöliittymän alalaidasta löytyvässä esikatselussa**. Esikatselussa näytetään vain sillä hetkellä aktiivisena olevan chatin viestit. Esikatselussa näytetyt viestit ovat lyhennettyjä versioita viestin sisällöstä, jotta ne mahtuvat rajattuun tilaan.

Chatin toteutus koostuu pääosin näistä kolmesta luokasta.