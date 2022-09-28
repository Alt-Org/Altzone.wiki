[Script Execution Order settings](https://docs.unity3d.com/Manual/class-MonoManager.html) on se paikka josta voi säätää skriptien lautaus (eli suoritus) järjestystä.  
Tämä on UNITYn tarjoaman tapa yrittää tuoda determinismiä asiaan joka vaikuttaa kaaokselta.

"The order applies to each category of event function separately, so Unity calls any [Awake](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Awake.html) functions it needs to invoke during a frame in the specified order and, later, calls any [Update](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Update.html) functions of active GameObjects in the same order."

Asian voi hoitaa kahdella tavalla, joko projektin asetusten kautta tai käyttämällä DefaultExecutionOrder [C# Attribuuttia](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/attributes/).