# Fish Arcade Game

Juego arcade de escritorio en Java Swing basado en la mecánica de "come o serás comido": manejas un pez que tiene que crecer comiendo comida y peces más pequeños, mientras esquiva a los que son más grandes que él.

## Cómo se juega

- Empiezas con tamaño 5. El objetivo es llegar a tamaño 50.
- Cada bolita de comida te hace crecer 1.
- Los peces **verdes** son más pequeños que tú: si te los comes, creces lo que medían.
- Los peces **rojos** son de tu tamaño o mayores: si los tocas, se acaba la partida.
- Cuanto más grande es un pez, más rápido nada.

**Controles:** flechas del teclado o W A S D, o mueve el ratón. Pulsa **P** para pausar.

## Aspectos técnicos

- **Arquitectura MVC:** el `Modelo` contiene toda la lógica y no depende de Swing; avisa al `Controlador` mediante una interfaz de oyente.
- **Programación concurrente:**
  - Un hilo principal de juego que mueve al jugador, comprueba choques y pide repintar a unos 60 fotogramas por segundo.
  - Hilos que generan peces y comida en momentos aleatorios.
  - Un hilo propio para cada pez enemigo.
  - Listas compartidas protegidas con `synchronized`.
- **Pausa global** con un monitor (`wait` / `notifyAll`) que detiene todos los hilos a la vez.
- **Sonido:** música de fondo en bucle y efectos (comer, ser comido, victoria) reproducidos en hilos aparte para no bloquear el juego.

## Tecnologías

Java · Swing · Java Sound API · Hilos (`Runnable`, `synchronized`, `wait`/`notifyAll`)

## Cómo ejecutarlo

1. Clona el repositorio:
   ```bash
   git clone https://github.com/estebanmartagon47/fish-arcade-game.git
   ```
2. Ábrelo en Eclipse (o en cualquier IDE de Java).
3. Ejecuta la clase `es.studium.peces.Principal`.

## Estructura

```
src/
├── es/studium/peces/
│   ├── Principal.java        # Punto de entrada
│   ├── Modelo.java           # Lógica del juego e hilos
│   ├── Vista.java            # Ventana principal
│   ├── Controlador.java      # Teclado, ratón y eventos del modelo
│   ├── PanelBienvenida.java  # Pantalla inicial con las reglas
│   ├── PanelJuego.java       # Dibujo del acuario
│   ├── Pez.java, Jugador.java, PezEnemigo.java, Comida.java
│   ├── Pausa.java            # Monitor para pausar todos los hilos
│   └── Sonido.java           # Música y efectos
└── sonidos/                  # Archivos .wav
```

## Autor

Esteban Martagón Ávalos
