
***

# Funcionamiento del codigo del microcontrolador.
Esta seccion se centra en explicar como esta construido el codigo que utiliza el microcontrolador de nuestra zapatilla electronica remota. En este caso, implementamos el microcontrolador [ESP32 Dev Kit V1](https://randomnerdtutorials.com/esp32-pinout-reference-gpios/).
El codigo del ESP32 fue desarrollado a traves del IDE de Arduino y cuenta con el uso de las librerias: [`Wifi.h`](https://github.com/arduino-libraries/WiFi), [`Bluetooth.h`](https://github.com/espressif/arduino-esp32) y [`PubSubClient.h`](https://github.com/knolleary/pubsubclient).

***

## Indice:

[1. Idea y estructura del codigo.](https://github.com/RodrigoSturm14/Prueba_Git/wiki#1-idea-y-estructura-del-codigo)

[2. Funcionamiento del codigo y de sus partes.]()
   - Librerias.
   - Depuracion.
   - Configuracion WiFi & Broker .
   - Protocolo MQTT.
   - Modo configuracion Bluetooth.

## 1. Idea y estructura del codigo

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

## 2. Funcionamiento del codigo y de sus partes.

## Welcome to the Prueba_Git wiki!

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