[Script Execution Order settings](https://docs.unity3d.com/Manual/class-MonoManager.html) on se paikka josta voi säätää skriptien lautaus (eli suoritus) järjestystä.  
Tämä on UNITYn tarjoaman tapa yrittää tuoda determinismiä asiaan joka vaikuttaa kaaokselta.

"The order applies to each category of event function separately, so Unity calls any [Awake](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Awake.html) functions it needs to invoke during a frame in the specified order and, later, calls any [Update](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Update.html) functions of active GameObjects in the same order."

Asian voi hoitaa kahdella tavalla, joko projektin **Script Execution Order** asetusten kautta tai käyttämällä DefaultExecutionOrder [C# Attribuuttia](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/attributes/).

Asialle on myös muutama ohjelmointitekninen vaihtoehto, kuten alla.

**_Vaihtoehto 1_**

        private IBallManager _ballManager;
        
        private IEnumerator Start()
        {
            yield return new WaitUntil(() => (_ballManager ??= Context.BallManager) != null);
            ...
Sama ehkä paremmin ymmärrettävällä (mutta vanhanaikaisella) tavalla ilmaistuna.

        private IEnumerator Start()
        {
            for (;;)
            {
                _ballManager = Context.BallManager;
                if (_ballManager != null)
                {
                    break;
                }
                yield return null;
            }
            ...


**_Vaihtoehto 2_**

Tehdään levelin käynnistystä varten oma "manageri" joka aktivoi halutut skriptit annetussa järjestyksessä.  
Esimerkiksi kuten Examples repon [RoomLoader.cs](https://github.com/Alt-Org/Altzone-Examples/blob/main/Assets/Battle/Scripts/Battle/Room/RoomLoader.cs).