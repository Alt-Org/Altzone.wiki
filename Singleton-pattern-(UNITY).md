UNITY Singleton pattern on kätevä tapa löytää tarvittava palvelu tms.

Koska haluamme olla valmiita myös kun "UNITY Domain Reloading is disabled" ([lisätietoja](https://github.com/Alt-Org/Altzone-Examples/wiki/UNITY-'Enter-Play-Mode'-settings)) niin käytämme alla olevan esimerkin mukaista tapaa.

        [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
        private static void SubsystemRegistration()
        {
            // Manual reset if UNITY Domain Reloading is disabled.
            _instance = null;
        }

        private static IAudioManager _instance;

        public static IAudioManager Get()
        {
            return _instance ??= UnitySingleton.CreateStaticSingleton<UnityAudioManager>();
        }
