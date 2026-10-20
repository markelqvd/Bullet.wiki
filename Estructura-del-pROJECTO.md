## ABulletGameMode 
Es el árbitro del nivel. Cuenta los enemigos vivos, decide la victoria o la derrota y reinicia el nivel.
## ABulletPlayerController 
Cambia la posesión entre el tirador y la bala, intercambia los Input Mapping Contexts y gestiona el HUD.
## ABulletShooterCharacter 
Es el tirador en tercera persona. Se encarga del movimiento, agacharse, apuntar con zoom y pedir el disparo al Controller.
## ABulletProjectilePawn 
Es la bala. Controla el vuelo, la detección de impactos, los estados de vuelo y redirección y su propia cámara.
## ABulletEnemyCharacter 
contiene los puntos débiles, muere con ragdoll y avisa al GameMode.
## UWeakPointComponent  
Es un punto débil enganchado a un socket, con material emisivo. Al recibir la bala, avisa a su enemigo.