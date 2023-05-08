### DiamondDisappearRPC
![Näyttökuva 2023-05-05 154142](https://user-images.githubusercontent.com/104754157/236461771-553e0e12-18c2-4969-8383-0aba5f73bdbf.jpg)

Startissa otetaan DiamondDisappear koodi spawnerista, ja laitetaan timantti siellä olevaan listaan. MasterClient kutsuu Disappear funktiota, ja aloittaa ajastimen. Kun ajastin on kulunut, koodi kutsuu DiamondDisappear koodissa olevaa DiamondDestroy funktiota. 

### DiamondDisappear
![Näyttökuva 2023-05-05 154450](https://user-images.githubusercontent.com/104754157/236461693-5bd74312-d87e-4d11-b9f3-f64d7d06d8c3.jpg)

Funktio kutsuu DisappearRPC funktiota joka poistaa kaikki tyhjät alkiot(element) timanttilistasta, ja jos listassa on vielä timantteja, se tuhoaa niistä ensimmäisen ja poistaa sen listasta.