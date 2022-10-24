Raid Wiki
Raid (=Ryöstö) ohje sisältää tietoa Ryöstöstä, mihin pelaaja voi siirtyä Battle-tilasta ja siihen takaisin. Raid toimii Battle:n aikana omalla kankaallaan Battlen päällä, ja pelaaja voi itse päättää siirtyykö Raid:sta takaisin Battle:en. Raid keskeytyy kun pelaaja saavuttaa maksimimäärän Lootia tai avaa pommin, (+tai kun säkki tulee täyteen lootista ja säkki hajoaa) joita on piilotettu Gridiin.
RaidManagerScript huolehtii Raidissa tapahtuvista toiminnoista. Se voidaan liittää Grid-peliobjektiin tai Tilemap-peliobjektiin, mutta yhdenmukaisuuden vuoksi se on hyvä pitää Grid-objektissa.

Raid-kansiosta löytyvät myös paletit ja palettien palat (=Tilemaps)
-Palettes-kansiosta löytyvät kootut tilepalette:t, joista löytyvät kootut TilePalletit
-Tiles-kansiosta löytyvät kaikki TilePaletteihin liitetyt palat ja kuvat
> Tiles-kansio pitää sisällään erikseen olevan kansion (=ColorTilePalettePieces), josta löytyvät värilliset numeroikonit, joissa palat sisältävät värikoodin lisäksi myös itse numeron. Näitä käytetään pääasiassa vain Field_Script:n ’Tile Number X’. Unity käyttää oletuksena 1x1x1 hexagoneissa 64x55 pikseliä, joten tilet täytyy muokata sen mukaisesti. Vastaavasti jos hexagonin kokoa muutetaan Grid:ssa, niin tämä ei enää päde.
Spriteja on helppo muokata suoraan editorissa, ja etenkin koon muokkaaminen on helppoa Spriten inspectorissa: Sprite Mode>Pixels Per Unit. Tämä on oletuksena lisätyille asseteille 100, ja se on hyvä muokata vastaamaan projektin määrittämää kokoa.

Raid:ssa tulee käyttää sen omaa kameraa (=RaidCamera)
Raid toimii MainCameran alla, ja siihen sovelletaan MainCameran koordinaatteja kun halutaan yhdistää solun sijainti ja hiiren/kosketuksen kohta.

Kaikki Raid:iin liityvät scriptit ja cs.tiedostot löytyvät kansiosta Raid>Scripts

RaidManagerista löytyvät toiminnallisuudet:
-Hiiren/kosketuksen lokaation suhde Minefieldiin, ja Player InputSystem. Hiiren sijainti täytyy muuttaa koodissa vastaamaan worldPositionia. Lisäksi on huomattava, että UNITY:n editorissa kameran komponentiesta tulee huolehtia siitä, että projektointi on ortograafinen. (2D Grid 3D projektissa). Tästä löytyy hyvä tutoriaali netistä: https://youtu.be/5NTmxDSKj-Q
-Variables Unityn editorissa, joilla saadaan Bombs, Loot, ja Hexat näkyviin (show Bombs, Loot, Hexas). HUOM! Tämä tarkoitettu käytettäväksi vain kehitysvaiheessa, eikä näitä tule soveltaa ja integroida lopulliseen tuotteeseen tai pelitestaukseen.
-Säädettävyys Gridin kokoon (hexagonien määrä), Minefield height, Minefield width
-Säädettävyys Pommien määrään (number of bombs)
-Säädettävyys Lootin määrään (number of test loot)

Kaikki sijoittelu tapahtuu Start-metodissa, ja näin ollen rajatut testaukset toiminnallisuuksille voi olla helpointa muuttaa tässä metodissa. Update on tarkoitettu pysyvän kevyenä ja siksi siitä löytyvät oikeastaan vain hiireen/kosketukseen liittyvät toiminnallisuudet.
-Minefield:n generointiin, eli tyhjien hexagonien luomiseen (GenerateHexas)
-Pommien sattumanvaraiseen sijoitteluun luotuihin hexagoneihin (GenerateBombs)
-Lootin sattumanvaraiseen sijoitteluun luotuihin hexagoneihin (GenerateTestLoot), joissa ei ole vielä pommia
-Neutraalien hexagonien sijoitteluun
-Laskentatoiminnallisuus (CalculateBombs), mikä laskee hexagonin ympärillä olevien pommien määrän, ja luo sen mukaan hexagonille sen mukaisen numeroikonin.(GenerateNumbers)
-Paljastus (Reveal), mikä kääntää ja paljastaa piilotetun hexan tyypin (Bomb, Neutral, Number, Loot)
-Räjähdys (Detonate), mikä huolehtii siitä, että mikäli pelaaja avaa pommin sisältävän hexan, Raid päättyy, ja pelaaja siirtyy takaisin Battleen.
-Myös alustettu pommien sijoittelu loottien ympärille löytyy Esim. GenerateBombsNextToLootTop. (40% todennäköisyydellä viereisiin soluihin tulee pommi).
-Flag-toiminnallisuus alustettu, eli mahdollisuus merkata solu paljastamatta sen sisältöä ja räjäyttämättä mahdollista pommia sen alla.
-Flood-toiminnallisuus, mikä huolehtii siitä, että pelaajan avatessa neutraalin solun, paljastuu myös tietyn alueen sisällä muut neutraalit solut ja numerosolut. Alue on säädettävissä myös inspectorissa, mutta 2 on ollut järkevin radius tähän mennessä.
Käytännössä RaidManager toimii yhden booleanini alla (raidIsOver), mikä muuttuu räjähdyksessä tai pelaajan saavuttaessa maksimaalisen Lootin. Tähän lisäyksenä vielä, että peli päättyy myös jos säkki tulee liian täyteen.
Grid-peliobjektissa on UNITY:n oma Grid-komponentti, josta voidaan muuttaa solujen muotoa ja kokoa. Nämä on kuitenkin hyvä pitää asetuksissa 1x1x1, ja Cell Layout (muoto) Hexagon.

RaidManager saa ohjeet Hexojen luomiseen Hexa_Struct.cs:stä, jossa määritellään Hexojen rakennusohjeet:
-Hexat ovat jotakin näistä tyypeistä (enum Type): Neutral, Bomb, Number, tai Loot

Field_Script huolehtii hexojen piirtämisestä ja niiden muuttamisesta paljastetuksi ja paljastamattomaksi.
Field_Scriptissä on lisäksi ohjeet Hexa struct-rakenteen muokkaamisesta vastaamaan gridin vaatimuksia (x,y / int) , eli Hexa_Struct[,]state.
Field_Script on liitettynä Tilemap-peliobjektiin, mikä puolestaan on Grid-peliobjektin child.
Field_Script:ssä on myös määritetty piirrettävät ikonit, joita tulee käyttää. Tämä voidaan tehdä manuaalisesti Unity editorissa asettamalla halutut TilePalette palat niille varattuhin ja nimettyihin objekteihin (Tile unrevealed > Hexa_Unrevealed, Tile Number 1 > Hexa_Number_1TilePalette_Piece).
Kun Tilepalette palat ovat vakioituneet voidaan niiden asettaminen edellä mainittuihin referenssiruutuihin (assign reference) tehdä RaidManagerScript:ssa, jolloin manuaalista asettelua (DragNDrop) ei vaadita. Lähtökohtaisesti kuitenkin on varmempaa suorittaa tämä manuaalisesti!
Pommien numerot on värikoodattu miinaharavasta tutuilla väreillä helpottamaan pelaamista ja selkeyttämään pommien määrää. Näin myös säästetään hexojen rajallista pinta-alaa, kun muita merkintöjä ei tarvitse sisällyttää niihin.

Värikoodit menevät näin:
1 pommia = sininen
2 pommia = vihreä
3 pommia = punainen
4 pommia = turkoosi
5 pommia = tummanpunainen
6 pommia = violetti
7 pommia = tummanpunainen
8 pommia = violetti

Lootin määrä on merkitty keltaisella numerolla, joten sitä on hyvin hankala sekoittaa pommeja ilmoittaviin numeroihin. Tämän lisäksi Lootin ilmaisevat keltaiset numerot ovat aina hexojen oikealla puoliskolla ja pommien numerot vasemmalla.
Mikäli viereisissä hexoissa ei ole Lootia, mutta vähintään yksi pommi, merkitään hexa vain pommin numerolla, eli pelaaja näkee heti jos paljastettu hexa ei ole keltainen (loot värikoodi). Sama toisin päin eli mikäli pommeja ei ole läsnä ja vähintään yksi loot, on paljastettu numero erehtymättömästi keltainen.
Kaikki pommien numerot ovat mustia ja loottien numerot keltaisia, ja ne erotetaan tosistaan jakavalla viivalla! Myös 0 numerot! Tämä saattaa vaihtua kun graafikot ovat tehneet lopulliset tilepiecet.
Tuotantovaiheessa (build) siitä vastaava taho voi tarkastaa, että tilepiece referenssit vastaavat alla mainittua:

HUOM! Tilepiece referenssit liitetään jatkossa kaksivärisiä paloja käyttäen (keltainen, musta) ja oikean referenssikohdan voi löytää TileMap objektista. Kohdat on merkitty ensin lootin määränä ja sen perässä pommien määränä. Apua sijoitteluun voi katsoa 2D_Raid_Test_Scenestä, missä käytetään alkuperäisiä värikoodeja miinaharavasta!

Ennen kun tuodut palat voidaan liittää Field_Scriptin osoittamiin objekteihin, ne täytyy lisätä osaksi TilePallettia! Katso ohjeet tähän alta kohdasta ’Palojen lisääminen Tilepallettiin’.



HUOM! Palojen lisääminen Tilepallettiin:
Kun TilePaletteen lisätään paloja, ne on tallentamisen jälkeen ensin muutettava tekstuurityypiltään (=Texture Type) muotoon Sprite 2D and UI. Tämän voi tehdä valitsemalla ensin importatun palan ja inspector:ssa muokattava, jonka jälkeen lisäksi klikattava ’Apply’, jolloin Unity luo importatulle palalle (yleensä PNG.tiedosto) oman sprite asset-palan, jotka tulee sijoitella erikseen niille kuuluviin kansioihin. Unity nimittäin sijoittaa luodut palat oletuksena Tiles-kansioon.

Unityn docs aiheesta: https://docs.unity3d.com/Manual/Tilemap-CreatingTiles.html

Raid:n testaus ja kehittäminen tapahtuu Unity projektissa Assets>Raid>Test>2D_Raid_Test_Scene.
Kaikki RaidManager-scriptin variablet ovat vapaasti vaihdettavissa.

Mikäli kyseessä on 3D Raid, testaaminen tapahtuu Unity projektissa
Assets>Raid>Test>Raid-Test-Scene

Ohjeita ja vinkkejä kehittämiseen löytyy myös ALT-projektin Discordista Koodaus#ryöstö ja sen kanavan ketjusta: ryöstö-muistiinpanot ja linkit.
Kaikki linkit on hyvä listata myös projektin Wikiin.

Valmiit Raid Scenen buildit tehdään sille varattuun osoitteeseen: Assets>Raid>Builds.
Tämä toimii osoitteena Level Designerille, joka kokoaa buildit  ja liittää Raid-Scenen buildin mukaan luotuihin tuotteisiin.


