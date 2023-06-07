Luotu 7.6.2023

#-etuliite edeltää scriptin nimeä

Ryöstössä ei ole käytössä databaseja, vaan 'te-test-raid-demo'-scenessä käytetyt muuttujat on esitetty koodissa projektin 'Raid'-kansiossa. Testauksen helpottamiseksi muuttujien arvoja voi muuttaa Unityn puolella hierarkian komponenttien, sekä prefabien inspectorin kautta. 


**--Käyttöliittymän elementit ja asettelu--** on toteutettu pääosin Unityssa, ei koodissa. Vain 'EndMenu'-komponenttiin on lisätty toiminnallisuuksia koodissa (painikkeet sovelluksesta poistumiseen ja '20-Lobby'-sceneen siirtyminen, sekä komponentin aktivointi (#Raid_LootTracking -> SetLootCount() ja #Raid_Timer -> Update()) ja deaktivointi (#Raid_Referenes -> Start()) 

**--Inventoryn toiminta--** perustuu luotuun listaan varastopaikoista, jonka jälkeen paikat alustetaan ja niihin syötetään haluttu data.
1) #Raid_InventoryPage -> List<Raid_InventoryItem> ListOfUIItems = new List<Raid_InventoryItem>(); 
2) #Raid_InventoryPage -> public void **InitializeInventoryUI** (int InventorySize)
3) #Raid_InventoryPage -> public void **SetInventorySlotData** (int InventorySize)

**--Pelaajan input--** käsitellään 'IPointerClickHandler'-rajapinnan sekä event actionin avulla. 
1) #Raid_InventoryItem -> public class Raid_InventoryItem : MonoBehaviour, **IPointerClickHandler**
2) #Raid_InventoryItem -> public event Action<Raid_InventoryItem> **OnItemClicked**;
3) #Raid_InventoryItem -> public void **OnPointerClick**(PointerEventData pointerData)
4) #Raid_InventoryPage -> public void **InitializeInventoryUI** (int InventorySize) -> UIItem.OnItemClicked += **HandleItemLooting**;
5) #Raid_InventoryPage -> public void **HandleItemLooting**(Raid_InventoryItem inventoryItem)