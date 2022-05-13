`RuntimeInitializeOnLoadMethod` attribuuttia käytetään latamaan tiettyjä luokkia ennen muita.  
Tyypillisesti tätä tarvitaan "systeemitason" toimintoja varten.

## RuntimeInitializeLoadType.BeforeSceneLoad

BeforeSceneLoad käytetään tyypillisesti latamaan systeemitason palveluja koko sovelluksen elinkaaren ajaksi tai tukemaan debuggausta.

## RuntimeInitializeLoadType.SubsystemRegistration

SubsystemRegistration käytetään sovelluskehityksessä resetoimaan luokan staattinen tila oletusarvoon jos `UNITY Domain Reloading` on poistettu käytöstä.