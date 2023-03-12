Tähän tulee miten Battle peli käynnistetään eli pelaajat pääsevät pelaaman sitä tavalla tai toisella.  
Sekä miten käynnissä olevaan peliin voi liittyä katselijaksi.

Pelisuunnitelmassa on vaatimuksena että jos pelaaja lopettaa niin pelihahmo jää edelleen peliin näkymään eikä katoa itsekseen (kuten Photon tekee oletusarvoisesti).

Samoin pitää varmistaa että jos Master Client lopettaa niin peli voi jatkua tästä huolimatta kaikissa tilanteissa ja joku muu pelajaa jatkaa automaattisesti Master Clientin roolissa saumattomasti.  
Eritysesti _PhotonNetwork.AutomaticallySyncScene_ (true) käyttö on tarkistettava sillä jos Master Client vaihtaa sceneä niin muut pelaajat seuraavat perässä, paitsi virhetilanteissa kun Master Client putoaa pois verkosta Photon pelastaa tilanteen.

Katso myös [Pelin Raid Käynnistäminen](https://github.com/Alt-Org/Altzone/wiki/Pelin-Raid-K%C3%A4ynnist%C3%A4minen).  
Katso myös [Koodi Reseptejä](https://github.com/Alt-Org/Altzone/wiki/Koodi-Reseptej%C3%A4).

_Pohdintaa_

Tässä voisi myös miettiä sitä vaihtoehtoa että "Lobby" ja "Battle" integroidaan samaan sceneen jolloin ei tarvitse luottaa PhotonNetwork.AutomaticallySyncScene asetukseen ja on yksi murhe vähemmän.

Samalla kun scenen lataaminen ja sen verkon yli synkronointi jää pois on ehkä helpompi keskittyä siihen miltä pelin aloitus näyttää visuaalisesti koska kaikki on jo aika valmiina sillä hetkellä kun Master Client käynnistää pelin.

Toki tarvitaan joukko managereita pitämään homma hanskassa.

Vanhassa Battle0:ssa oli seuraavat managerit:  
~~~~
  GameScoreManager : MonoBehaviour, IGameScoreManager
  PlayerManager : MonoBehaviour, IPlayerManager
  BallManager : MonoBehaviourPunCallbacks, IBallManager, IBallCollision, IPunObservable
~~~~

Tämän lisäksi pelin käynnistämistä ja testaamista varten oli `StartTheBallTest`, `TeamDriverTest` ja `UiEventListenerTest` jotka osasivat laittaa lingon ja pallon peliin haluttaessa.

Sanoisin että BallManager oli nimenä vähän liioitteleva, ehkä handler olisi paremmin kuvannut tätä roolia toteutuksessa.

Asioita jotka voisivat olla riittävän isoja vaatiakseen oman managerin voisi olla:

* Context, keskuspaikka kaiken muun löytämiseen ja hakemiseen.
* Lobby / Match Making tarvitaan että saadaan pelaajat sekä katselijat huoneseen
* Game Manager tarvitaan hoitamaan että peli käynnistyy ja peli sujuu vaatimusten mukaisesti
* Player Manager tarvitaan jotta voidaan löytää eri pelaajat ja tiimit plein elinkaaren aikana

Raid "minipelin" integraatio on sitten vielä erikseen pohdittava.  
Sehän voi olla oma ikkuna tai prefab yhtä hyvin (tai helpommin) kuin oma scene.