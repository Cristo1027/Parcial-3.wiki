## Estructura del Código

El código está organizado en varios archivos, cada uno de los cuales contiene una clase o funcionalidad específica. A continuación se describen las clases principales y sus responsabilidades.

## Clases y Funcionalidades

### Carta

- **Descripción**: Representa una carta con un color y un número.
- **Atributos**:
  - `color`: El color de la carta (ej. Rojo, Azul).
  - `numero`: El número de la carta (1-9).
- **Métodos**:
  - `Carta(std::string color, int numero)`: Constructor que inicializa la carta.
  - `getColor()`: Devuelve el color de la carta.
  - `getNumero()`: Devuelve el número de la carta.
  - `mostrar()`: Muestra la carta en la consola.

### Jugador

- **Descripción**: Representa a un jugador en el juego.
- **Atributos**:
  - `nombre`: El nombre del jugador.
  - `mano`: Un vector que contiene las cartas del jugador.
  - `puntos`: El puntaje acumulado del jugador.
- **Métodos**:
  - `Jugador(std::string nombre)`: Constructor que inicializa el jugador.
  - `jugarCarta(int indice)`: Permite al jugador jugar una carta.
  - `recibirCartas(const std::vector<Carta>& nuevas_cartas)`: Permite al jugador recibir múltiples cartas.
  - `mostrarMano()`: Muestra las cartas en la mano del jugador.

### Mazo

- **Descripción**: Representa un mazo de cartas.
- **Atributos**:
  - `cartas`: Un vector que contiene todas las cartas del mazo.
- **Métodos**:
  - `Mazo()`: Constructor que inicializa el mazo con cartas.
  - `barajar()`: Baraja las cartas en el mazo.
  - `repartirCartas(int cantidad)`: Reparte una cantidad específica de cartas a los jugadores.
  - `estaVacio()`: Verifica si el mazo está vacío.

### Tablero

- **Descripción**: Maneja la lógica del juego y el flujo de las rondas.
- **Atributos**:
  - `jugadores`: Un vector que contiene los jugadores en el juego.
  - `juegoFinalizado`: Indica si el juego ha terminado.
  - `turnoActual`: Indica qué jugador tiene el turno actual.
- **Métodos**:
  - `Tablero(const std::vector<Jugador>& jugadores)`: Constructor que inicializa el tablero.
  - `jugarRonda(int sockets[2])`: Maneja la lógica de una ronda del juego.
  - `juegoTerminado()`: Verifica si el juego ha terminado.
  - `mostrarPuntajes()`: Muestra los puntajes actuales de los jugadores.

### Servidor

- **Descripción**: Maneja las conexiones de los jugadores y la lógica del juego en el servidor.
- **Métodos**:
  - `start_server()`: Inicia el servidor y acepta conexiones de los jugadores.

### Cliente

- **Descripción**: Permite a los jugadores conectarse al servidor y jugar.
- **Métodos**:
  - `start_client()`: Inicia el cliente y permite al jugador interactuar con el juego.


![diagrama de clase 3](https://github.com/user-attachments/assets/a6cf6cc2-752b-4e55-bac2-2629d2c6417e)
