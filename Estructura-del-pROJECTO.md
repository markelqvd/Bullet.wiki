## ABulletGameMode (hereda de AGameModeBase; Blueprint BP_BulletGameMode) 
Es el árbitro del nivel. Cuenta los enemigos vivos, decide la victoria o la derrota y reinicia el nivel.
## ABulletPlayerController (APlayerController; BP_BulletPlayerController) 
Cambia la posesión entre el tirador y la bala, intercambia los Input Mapping Contexts y gestiona el HUD.
## ABulletShooterCharacter (ACharacter; BP_Shooter) 
Es el tirador en tercera persona. Se encarga del movimiento, agacharse, apuntar con zoom y pedir el disparo al Controller.
## ABulletProjectilePawn (APawn; BP_BulletProjectile) 
Es la bala. Controla el vuelo, la detección de impactos, los estados de vuelo y redirección y su propia cámara.
## ABulletEnemyCharacter (ACharacter; BP_Enemy_*) 
contiene los puntos débiles, muere con ragdoll y avisa al GameMode.
## UWeakPointComponent (USphereComponent; se añade dentro de cada BP_Enemy_*) 
Es un punto débil enganchado a un socket, con material emisivo. Al recibir la bala, avisa a su enemigo.