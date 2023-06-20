
***

# Funcionamiento del codigo del microcontrolador.
Esta seccion se centra en explicar como esta construido el codigo que utiliza el microcontrolador de nuestra zapatilla electronica remota. En este caso, implementamos el microcontrolador [ESP32 Dev Kit V1](https://randomnerdtutorials.com/esp32-pinout-reference-gpios/).
El codigo del ESP32 fue desarrollado a traves del IDE de Arduino y cuenta con el uso de las librerias: [`Wifi.h`](https://github.com/arduino-libraries/WiFi), [`Bluetooth.h`](https://github.com/espressif/arduino-esp32) y [`PubSubClient.h`](https://github.com/knolleary/pubsubclient).

***

## Indice:

[1. Idea y estructura del codigo.](https://github.com/RodrigoSturm14/Prueba_Git/wiki#1-idea-y-estructura-del-codigo)

[2. Conexion a red WiFi.](https://github.com/RodrigoSturm14/Prueba_Git/wiki#2-conexion-a-red-wifi)

[3. Conexion a broker MQTT.](https://github.com/RodrigoSturm14/Prueba_Git/wiki#3-conexion-a-broker-mqtt)

[4. Acceder a una nueva red WiFi a traves de Bluetooth.](https://github.com/RodrigoSturm14/Prueba_Git/wiki#4-acceder-a-una-nueva-red-wifi-a-traves-de-bluetooth)

***

# 1. Idea y estructura del codigo

### Idea:
En general, el programa tiene el objetivo principal de recibir y leer los mensajes que se envian al Broker MQTT a traves de los topicos (o canales) a los que el ESP32 esta subscripto. De todas formas, para que el ESP32 pueda comunicarse con el broker, primero debe estar conectado a una red WiFi, a la que se puede acceder colocando el nombre y la contraseña WiFi al comienzo del programa. 

Tambien se puede pasar las credenciales de la red WiFi a traves de `bluetooth` al apretar el pulsador que incluye la zapatilla. Este boton inicia el emparejamiento bluetooth del MCU con algun dispositivo movil, a traves del cual se podra pasar los datos de la nueva red WiFi a la que se desea conectar.

### Estructura:
Para entender de manera sencilla la organizacion del codigo y el posicionamiento de las funciones utilizadas en el programa, a continuacion hay una estructura general _descendente_ del codigo:

*  **_--- Librerias_**

*  **_--- Declaracion de pines_**

*  **_--- Configuracion de variables del WiFi & del protocolo MQTT_**

*  **_--- Variables del modulo Bluetooth_**

*  **_--- Declaracion de funciones del programa_**
     - try_to_connect_WiFi_first();
     - try_to_connect_WiFi_second();
     - try_to_connect_MQTT();
     - recibir_nombre_redwifi_bluetoothterminal();
     - recibir_clave_redwifi_bluetoothterminal();
     - output_input_pins_setup();
     - callback();

* **void setup()**
   - output_input_pins_setup();
   - try_to_connect_WiFi_first();
   - try_to_connect_MQTT();

* **void loop()**
   - client.loop();
     - callback();
   - WiFi.disconnect(true);
   - recibir_nombre_redwifi_bluetoothterminal();
   - recibir_clave_redwifi_bluetoothterminal();
   - try_to_connect_WiFi_second();
   - try_to_connect_MQTT();

***

# 2. Conexion a red WiFi.
Para conectarse a una red WiFi, el ESP32 necesita el nombre (`ssid`) y la contraseña (`password`) WiFi de la red. Ademas, se necesita definir definir `espClient` como un objeto de la clase WiFiClient y como objeto `client` de la clase PubSubClient.
```C++
WiFiClient espClient;                                         // Definir espClient como un objeto de la clase WiFiClient
PubSubClient client(espClient);                               // Definir espClient como objeto `client` de la clase PubSubClient.
const char *ssid = "******";                                  // Nombre de la red WiFi.
const char *password = "******";                              // Contraseña de la red WiFi.
```
> Nota: las variables `ssid` y `password` estan declaradas como const char ya que la libreria WiFi trabaja con esos tipos de parametros.

<sup>----------------------------------------------------------------------------------------------------------------------------------------------</sup>

### - Funcion `try_to_connect_WiFi_first()` y `try_to_connect_WiFi_second()`

Luego, se usa la funcion `try_to_connect_WiFi_first()` para intentar conectarse a la red WiFi.

La funcion trabaja con las variables declaradas anteriormente (`ssid` y `password`) como parametros de entrada, y utiliza la funcion `WiFi.begin()` para conectarse a la red.

La funcion cuenta con un while en el cual el programa no va a salir hasta que el ESP32 se conecte a la red WiFi (es decir cuando la funcion `WiFi.status()` devuelva el valor `WL_CONNECTED`) o hasta que se presione el pulsador (es decir cuando el pin del pulsador sea igual a 0). Si se presiona el pulsador, inicia la configuracion de las credenciales de la nueva red WiFi a la que se quiere conectar.

```C++
void try_to_connect_WiFi_first(String w_name, String w_password) {

  WiFi.begin(ssid, password);  // El ESP32 va a intentar conectarse con las credenciales del WiFi ya establecidas en el programa.

  while (WiFi.status() != WL_CONNECTED && digitalRead(PIN_BOTON) == 1) { // El programa no va a salir de este while hasta que se conecte a la red WiFi o 
    if (DEBUG) Serial.println("Conectando a red WiFi..");                // hasta que se presione el pulsador. Si se presiona el pulsador, inicia la 
    digitalWrite(PIN_LED_R, HIGH);                                       // configuracion de las credenciales de la nueva red WiFi a la que se quiere 
    delay(900);                                                          // conectar.
    digitalWrite(PIN_LED_R, LOW);
    delay(900);
  }
}
```
Asimismo, cuando la configuracion de la nueva red WiFi halla terminado, el programa va a usar la funcion `try_to_connect_WiFi_second()`, con las nuevas variables de nombre y contraseña de la red, las cuales van a ser los parametros de entrada para esta funcion.
```C++
void try_to_connect_WiFi_second(String w_name, String w_password) {

  const char *nombre = Nombre.c_str();  // El ESP copia el nombre de la nueva red WiFi sin el caracter NEWLINE (\n) con la funcion .c_str(), almacenandola en la variable nombre.
  const char *clave = Clave.c_str();    // Lo mismo pasa con la variable clave. -- Para que la funcion WiFi.begin() reconozca estas variables, tienen que ser del tipo const char *. --
  if (DEBUG) {
    Serial.println("....");
    Serial.println(nombre);
    Serial.println("....");
    Serial.println("....");
    Serial.println(clave);
    Serial.println("....");
  }
  WiFi.begin(nombre, clave);

  while (WiFi.status() != WL_CONNECTED && digitalRead(PIN_BOTON) == 1) {
    if (DEBUG) Serial.println("Connecting to WiFi..");
    digitalWrite(PIN_LED_R, HIGH);
    delay(900);
    digitalWrite(PIN_LED_R, LOW);
    delay(900);
  }

  if (WiFi.status() == WL_CONNECTED) {
    if (DEBUG) Serial.println("Connected to the WiFi network");
    digitalWrite(PIN_LED_V, HIGH);
    delay(900);
    digitalWrite(PIN_LED_V, LOW);
  }
}
```
# 3. Conexion a broker MQTT.

# 4. Acceder a una nueva red WiFi a traves de Bluetooth.


### Hola, esta es mi wiki

1. `Codigo` de prueba en mi wiki.

```C++
#include <WiFi.h>
#include <PubSubClient.h>
void setup() {
  // --- Setup pines Input & Output ---
  output_input_pins_setup();
  Serial.begin(115200);
  if (DEBUG) Serial.println("Estoy aca");
  // --- Conectar a WiFi & Conectar a Broker MQTT ---
  try_to_connect_WiFi_first(ssid, password);
  try_to_connect_MQTT(mqtt_broker, mqtt_port);
}
```

2. Otro codigo de pruaba en mi wiki.
```C++
void callback(char *topic, byte *payload, unsigned int length) {  // here the message from the broker is trasmitted to the esp32 with the variable payload

  if (strcmp(topic, "TOMA1") == 0) {
    digitalWrite(PIN_LED_ESP, HIGH);
    delay(500);
    digitalWrite(PIN_LED_ESP, LOW);
    if (DEBUG) {
      Serial.print("Message arrived in topic: ");
      Serial.println(topic);
      Serial.print("Message: ");
    }
    for (int i = 0; i < length; i++) {
      if (DEBUG) Serial.print((char)payload[i]);
    }
    char payload_string[length + 1];
    memcpy(payload_string, payload, length);
    payload_string[length] = '\0';
    PAYLOADINT = atoi(payload_string);
    if (DEBUG) {
      Serial.println();
      Serial.print("Payload as a integer:");
      Serial.print(PAYLOADINT);
      Serial.println();
      Serial.println("-----------------------");
    }

    if (PAYLOADINT == 1) {
      digitalWrite(PIN_RELAY_1, LOW);  // PRENDER RELAY 1
    } else if (PAYLOADINT == 0) {
      digitalWrite(PIN_RELAY_1, HIGH);  // APAGAR RELAY 1
    }
  }
}
```