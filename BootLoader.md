`BootLoader` luokka lataa ne sovelluksen (tuki)palvelut joita tarvitaan sovelluksessa mutta eivät ole niin isoja että olisivat täysin autonomisia ja riippumattomia latausjärjestyksestä.

BootLoaderin kautta palvelut voidaan käuynniistää kontrolloidusti ja halutussa järjestyksessä että riippuvuudet pysyvät kunnossa.

Tällä hetkellä lokitus lienee tärkein palvelu joka konfiguroidaan ja käynnistetään täältä.