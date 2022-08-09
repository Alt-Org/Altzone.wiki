UNITY Singleton pattern on kätevä tapa löytää tarvittava palvelu tms.

Koska haluamme olla valmiita myös kun "UNITY Domain Reloading is disabled" ([lisätietoja](https://github.com/Alt-Org/Altzone-Examples/wiki/UNITY-'Enter-Play-Mode'-settings)) niin käytämme alla olevan esimerkin mukaista tapaa.

    public static class AudioManager
    {
        [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
        private static void SubsystemRegistration()
        {
            // Manual reset if UNITY Domain Reloading is disabled.
            _audioManager = null;
        }

        private static IAudioManager _audioManager;

        public static IAudioManager Get()
        {
            if (_audioManager == null)
            {
                _audioManager = UnityExtensions.CreateGameObjectAndComponent<FmodAudioManager>(nameof(FmodAudioManager), true);
            }
            return _audioManager;
        }
    }