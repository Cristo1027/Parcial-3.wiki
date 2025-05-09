## Cómo Jugar

1. **Iniciar el Servidor**: Ejecuta el servidor en una terminal.
2. **Iniciar el Cliente**: Ejecuta el cliente en otra terminal.
3. **Conexión**: Los jugadores se conectan al servidor.
4. **Juego**: Los jugadores eligen cartas para jugar en cada ronda. El servidor determina el ganador de la ronda y actualiza los puntajes.

## Compilación y Ejecución

1. **Compilación**: Usa un compilador de C++ para compilar los archivos. Por ejemplo:

   ```bash
   g++ -o juego main.cpp cliente.cpp server.cpp jugador.cpp mazo.cpp tablero.cpp carta.cpp
   ```

2. **Ejecución**:
   - Para iniciar el servidor:

     ```bash
     ./juego
     ```

   - Para iniciar el cliente, ejecuta el mismo comando en otra terminal y selecciona la opción para iniciar el cliente.