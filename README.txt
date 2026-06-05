Práctica: Evaluativo Final

Luis Arturo Cruz Coria
Axel Johab Rodríguez Ortiz

Repositorio de GitHub: https://github.com/arturocruz-0503/Evaluativo-Final
Video demostrativo: https://youtu.be/rtgBK5kUcWY


Objetivo del proyecto

Simular el desarrollo y puesta en marcha de un centro ARCADE utilizando los conocimientos de
NFC/RFID y WiFi en el ESP32, cumpliendo con las siguientes características:

•   Desarrollar un videojuego funcional bajo cualquier lenguaje (Blackjack con Python/tkinter).
•   La ESP32 consultará la base de datos en búsqueda del ID obtenido con la tarjeta RFID o NFC.
•   Al obtener la respuesta de la base de datos, la ESP indicará al juego que puede iniciar.
•   Los puntos obtenidos tras haber jugado se enviarán a la ESP32.
•   La ESP32 enviará los puntos junto con el ID al servidor mediante métodos HTTP POST o PUT.
•   El servidor JS actualizará el puntaje acumulado del jugador en la base de datos.
•   Si el usuario no está registrado, el servidor creará automáticamente un registro genérico.
•   El proyecto se valida cuando todos los equipos comprueben el funcionamiento en sus propios
    juegos y en los juegos de los demás equipos.


Descripción del proyecto

El presente proyecto simula un centro ARCADE en el que el acceso al videojuego y el registro de
puntuaciones están controlados mediante tarjetas RFID/NFC. La arquitectura del sistema involucra
tres capas: hardware (ESP32 + PN532), software del juego (Python) e infraestructura del servidor
(macOS + Docker + SQL Server + Node.js).

En la capa de hardware, el ESP32 tiene un doble rol: actúa como lector RFID/NFC a través del
módulo PN532 (interfaz SPI), leyendo el UID de la tarjeta y consultando al servidor si ese ID
está registrado. Una vez que el juego termina, recibe los puntos obtenidos y los reenvía al
servidor mediante una petición HTTP POST o PUT a través de la red WiFi.

La infraestructura del servidor reside en una computadora con macOS. En ella corre un contenedor
Docker con Microsoft SQL Server (azure-sql-edge), que aloja la base de datos arcade_db. Un
servidor Node.js (Express) expone los endpoints REST para consultar IDs, actualizar puntajes y,
en caso de que el ID no exista, crear automáticamente un registro con datos genéricos.

El videojuego es un Blackjack desarrollado en Python con tkinter. Recibe los datos del jugador
(nombre y puntaje previo) una vez que el ESP32 obtiene autorización, y al finalizar devuelve los
puntos obtenidos para que el ESP32 los reporte al servidor. Cada victoria suma 100 puntos.
La validación final consiste en que el sistema funcione con los juegos de todos los equipos,
demostrando la interoperabilidad del servidor y la base de datos compartidos.


Archivos del proyecto

pn532_reader.ino    Firmware ESP32: lee UID por SPI, consulta al servidor y reporta puntos
blackjack_gui.py    Juego de Blackjack (tkinter). Acepta datos del jugador como parámetro
launcher.py         Script principal: serial → verificar BD → juego → actualizar BD


Componentes utilizados

Hardware:
•   Placa ESP32 (Dev Module)
•   Módulo PN532 (RFID/NFC, 13.56 MHz)
•   Tarjetas o llaveros RFID Mifare
•   Cables jumper
•   Cable USB

Software (Computadora A):
•   Arduino IDE con soporte ESP32 (Espressif)
•   Librería Adafruit PN532
•   Python 3.x con librerías: pyserial, pymssql, tkinter

Infraestructura (Computadora B — macOS):
•   Docker con imagen mcr.microsoft.com/azure-sql-edge
•   Node.js con Express, mssql, cors


Cableado SPI (PN532 → ESP32)

PN532 SCK  → GPIO 18
PN532 MISO → GPIO 19
PN532 MOSI → GPIO 23
PN532 SS   → GPIO  5
PN532 VCC  → 3.3V
PN532 GND  → GND


Lógica de funcionamiento del sistema

1. Lectura de tarjeta (ESP32)

Al encender el ESP32 se inicializa el bus SPI y se verifica la presencia del PN532. Una vez listo,
el módulo espera continuamente tarjetas ISO 14443A. Al detectar una, extrae el UID, lo convierte
a hexadecimal en mayúsculas y lo envía por Serial en formato UID:AABBCCDD.

2. Verificación del ID (launcher.py → servidor JS → BD)

El launcher escucha el puerto serial. Al recibir un UID, lo envía al servidor JS de la Computadora B
mediante GET /api/verificar/:uid. El servidor consulta la tabla puntuaciones:
    - Si existe: devuelve NAME_DISP, USR, SCORE.
    - Si no existe: crea un registro genérico y lo devuelve.

3. Lanzamiento del juego

Con los datos del jugador, el launcher lanza BlackjackApp(jugador=datos). La ventana muestra
el nombre y el puntaje acumulado previo. El jugador puede jugar tantas manos como desee.
Cada victoria suma 100 puntos a la sesión.

4. Reporte de puntos al servidor (ESP32 → POST/PUT)

Al cerrar la ventana, el launcher obtiene app.score y lo envía al servidor mediante
POST /api/actualizar_score con el cuerpo { id_rfid, puntos }.

5. Actualización en base de datos (servidor JS)

El servidor ejecuta:
    UPDATE puntuaciones SET SCORE = SCORE + @puntos, LAST_GAME = GETDATE()
    WHERE ID_RFID = @id_rfid

El puntaje se acumula permanentemente en la base de datos de la Computadora B.

6. Siguiente jugador

El launcher reabre el puerto serial y queda en espera del siguiente UID, permitiendo que el
sistema funcione de forma continua sin reiniciarse.


Estructura de la base de datos (Computadora B)

CREATE DATABASE arcade_db;
GO
USE arcade_db;
CREATE TABLE puntuaciones (
    ID        INT PRIMARY KEY IDENTITY(1,1),
    NAME_DISP VARCHAR(50),
    USR       VARCHAR(50),
    SCORE     INT,
    LAST_GAME DATETIME DEFAULT GETDATE(),
    ID_RFID   VARCHAR(50)
);


Configuración antes de ejecutar

En launcher.py ajustar:
    DB_SERVER   = 'IP_DE_COMPUTADORA_B'
    DB_PORT     = 1433
    DB_USER     = 'sa'
    DB_PASSWORD = 'CONTRASEÑA_SQL_SERVER'
    SERIAL_PORT = 'COM3'   (verificar con: python -m serial.tools.list_ports)

Instalar dependencias en Computadora A:
    python -m pip install pyserial pymssql

Ejecutar:
    python launcher.py


Troubleshooting

No se detecta el PN532:
    Verificar cableado SPI. Confirmar que VCC es 3.3V, no 5V.

Puerto COM no disponible:
    Ejecutar: python -m serial.tools.list_ports
    Ajustar SERIAL_PORT en launcher.py.

Error de conexión a la BD:
    Verificar que el puerto 1433 esté abierto en el firewall de Computadora B.
    Confirmar IP, usuario y contraseña en la sección CONFIGURACIÓN del launcher.

Login failed for user 'sa':
    Ejecutar en el SQL Server de Computadora B:
    ALTER LOGIN sa ENABLE;
    ALTER LOGIN sa WITH PASSWORD='TU_CONTRASEÑA';
