Laitan tähän ylös muistiin pari juttua jotka voivat olla mielenkiintoista luettavaa jos pohtii kunnollista ScrollView + Swipe toteutusta.

ONGELMA: Jos meillä on ScrollViewin sisällä toinen ScrollView niin swipe navigoinnin näkökulmasta tulee ongelma mikä liikkuu sormen (pointterin) alla.

Fiksummat ovat keksineet vastauksen tähän ja se on luettavissa [täältä](https://github.com/Haruma-K/FancyCarouselView?tab=readme-ov-file#use-with-scroll-view).

Esimerkki:

Meillä on `hissi` (vertical scroll bar) ja sen sisällä `lossi` (horizontal scroll bar).
Kun sormi on lossin päällä ja sormea liikutetaan ylös/alas niin lossi ei liiku koska sitä komennetaan vasemmalla/oikealle liikkeillä. Mutta hissi liikkuu koska lossin velvollisuus on propagoida sormien liikkeet ylöspäin komponentti-hierarkiassa sen isäntä-komponenteille jotta ne voivat myös prosessoida ne.  
Siis aivan ymmärrettävä ja järkevä protokolla käyttöliittymässä.

GitHub gist: [A nested ScrollRect for Unity](https://gist.github.com/Josef212/8d296acdd4f457e39e0c13fbc9ec007e).

Muutenkin tämä vaikuttaa aika fiksulta systeemiltä, ainoa ikävä juttu on että se on tehty vanhalle Unity Input Systeemille ☹️

[Fancy Carousel View](https://github.com/Haruma-K/FancyCarouselView)  
[Fancy Scroll View](https://github-com.translate.goog/setchi/FancyScrollView?_x_tr_sl=ja&_x_tr_tl=en&_x_tr_hl=en-US).
