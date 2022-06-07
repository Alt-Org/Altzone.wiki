`RuntimeGameConfig` luokka pitää sisällään kaikki pelin asetukset yhdestä paikasta saatavilla.

UNITY Editorissa tämä pitäisi löytyä Project välilehdellä: `Assets->Altzone->Resources->PersistentGameSettings`.  
Koodissa `RuntimeGameConfig.Get()` metodilla.

- **IsFirsTimePlaying**
- GameFeatures **Features**
- GameConstraints **GameConstraints**
- GameVariables **Variables**
- GamePrefabs **Prefabs**
- GameInput **Input**
- PlayerDataCache [[PlayerDataCache]]
