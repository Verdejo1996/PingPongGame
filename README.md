# PingPong Planet

**Unity · C# · Wwise · PC**  
A playable table tennis prototype with timed serves, an AI opponent and planet-specific hazards.

Cada planeta cambia las condiciones del partido. En el hielo se puede ralentizar al rival y en el escenario de ciencia ficción aparecen portales. El primer jugador que llega a 11 puntos gana.

## Código para explorar

| Sistema | Implementación |
| --- | --- |
| [Saque](Assets/Scripts/GamePlay/PlayerServeController.cs) | La carga y la trayectoria de la pelota se calculan por separado. Al soltar la tecla, el golpe queda pendiente hasta que la pelota vuelve a la paleta. |
| [Rival](Assets/Scripts/GamePlay/IA_Controller.cs) | El oponente sigue la pelota con un tiempo de reacción configurable y limita su desplazamiento dentro de la cancha. |
| [Reglas](Assets/Scripts/GamePlay/BallRuleValidator.cs) | Valida los rebotes de la pelota durante el saque y el intercambio. |
| [Poderes](Assets/Scripts/PowerUps/Base_PowerUp.cs) | Una clase abstracta basada en `ScriptableObject` define el nombre, la duración, el icono y el método `Activate`. Un ejemplo es [Freeze](Assets/Scripts/PowerUps/Ice%20Planet/Freeze_PowerUp.cs). |
| [Audio](Assets/Scripts/GamePlay/AudioManager.cs) | Centraliza los eventos de Wwise para la música, los golpes y el ambiente de cada planeta. |

## Abrir en Unity

1. Cloná el repositorio con `git clone https://github.com/Verdejo1996/PingPongGame.git`.
2. En Unity Hub, abrí `PingPongGame/` con [Unity 2022.3.62f2](ProjectSettings/ProjectVersion.txt). Esperá a que se importen los recursos y las dependencias.
3. Abrí [`Menu.unity`](Assets/Scenes/Menu/Menu.unity) y presioná **Play**.

Elegí un planeta desde el mapa. Usá las **flechas** para moverte y apuntar. Mantené **Z** (topspin) o **X** (slice) para cargar el saque y soltá para golpear. Durante el intercambio, tocá la tecla del golpe cuando la pelota esté a tu alcance. **P** pausa el partido.

El repositorio incluye la [integración de Wwise](Assets/Wwise), el [proyecto de audio](PingPongGame_WwiseProject) y los [bancos de sonido](Assets/StreamingAssets/Audio/GeneratedSoundBanks). Si falta audio, revisá los bancos disponibles para la plataforma elegida.

## Pruebas manuales sugeridas

| Acción | Resultado esperado |
| --- | --- |
| Soltar la tecla de saque antes del final del lanzamiento. | La pelota completa el movimiento y recibe un único golpe cuando vuelve a la paleta. |
| Anotar el punto 11. | El partido termina y aparece el resultado. |
| Activar Freeze una vez y esperar a que termine. | El rival recupera su velocidad anterior. |

<details>
<summary>English · Setup and technical overview</summary>

Open `PingPongGame/` in Unity **2022.3.62f2**. Start with `Assets/Scenes/Menu/Menu.unity` and choose a planet. Use the arrow keys to move and aim. Hold and release **Z** for topspin or **X** for slice serves. Press **P** to pause. First to 11 wins.

Start the code review with `PlayerServeController` for serve timing, `IA_Controller` for opponent movement and `Base_PowerUp` for extensible power-ups. `AudioManager` posts Wwise events.

</details>

---

[Santiago Verdejo](https://github.com/Verdejo1996) · [LinkedIn](https://www.linkedin.com/in/santiago-programador/)
