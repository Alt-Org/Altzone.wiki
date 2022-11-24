`Huom! Tämä sivu koskee vanhentunutta versiota vuodelta 2022`

`IGameplayManager` rajapinnan takana oleva toteutus on vastuussa seuraavista viesteistä kun ollaan huoneessa.

Viestien semantiikkaa ei ole määritelty kunnolla koska näillä ei ole vielä vaatimuksia. Alla oleva ei ole kovin hyvin tehty tai välttämättä palvele pelin tuntemattomia vaatimuksia.  
*Sorppa, tekstit alle tuli vahingossa enkuksi koska ajattelen koodin englanniksi*.

### PlayerJoined

### PlayerLeft

### TeamCreated

Fired when first player for a team joins. Actually this is not a team (which requires two players to be fully functional).

### TeamUpdated

Obviously when second player for a team joins. This is a fully functional team.

### TeamBroken

Obviously when one team member leaves. We have again a *not a team* team.  
*Note that when last team member leaves the team disappears silently*.

### TeamsAreReadyForGameplay

This should be fired when we have two fully functioning teams but in practice this depends how things are configured for gameplay.  
*Currently this is fired only in Photon Online mode because of the way it is implemented (using P2P). If we need this for testing in Offline mode we have to figure out something else to fire it*.