
***

# Funcionamiento del codigo del microcontrolador.
Esta seccion se centra en explicar como esta construido el codigo que utiliza el microcontrolador de nuestra zapatilla electronica remota. En este caso, implementamos el microcontrolador [ESP32 Dev Kit V1](https://randomnerdtutorials.com/esp32-pinout-reference-gpios/).
El codigo del ESP32 fue desarrollado a traves del IDE de Arduino y cuenta con el uso de las librerias: [`Wifi.h`](https://github.com/arduino-libraries/WiFi), [`Bluetooth.h`](https://github.com/espressif/arduino-esp32) y [`PubSubClient.h`](https://github.com/knolleary/pubsubclient).

***

## Indice:

[1. Idea y estructura del codigo.](https://github.com/RodrigoSturm14/Prueba_Git/wiki#1-idea-y-estructura-del-codigo)

[2. Explicacion del codigo.](https://github.com/RodrigoSturm14/Prueba_Git/wiki/Home/_edit#2-explicacion-del-codigo)

[3. Funciones.](https://github.com/RodrigoSturm14/Prueba_Git/wiki/Home/_edit#3-funciones)

[4. Codigo.](https://github.com/RodrigoSturm14/Prueba_Git/wiki/Home/_edit#4-codigo)

***

# 1. Idea y estructura del codigo

### Idea:
En general, el programa tiene el objetivo principal de recibir y leer los mensajes que se envian al Broker MQTT a traves de los topicos (o canales) a los que el ESP32 esta subscripto. De todas formas, para que el ESP32 pueda comunicarse con el broker, primero debe estar conectado a una red WiFi, a la que se puede acceder colocando el nombre y la contraseña WiFi al comienzo del programa. 

Tambien se puede pasar las credenciales de la red WiFi a traves de `bluetooth` al apretar el pulsador que incluye la zapatilla. Este boton inicia el emparejamiento bluetooth del MCU con algun dispositivo movil, a traves del cual se podra pasar los datos de la nueva red WiFi a la que se desea conectar.

### Estructura:
Para entender de manera sencilla la organizacion del codigo y el posicionamiento de las funciones utilizadas en el programa, a continuacion hay una estructura general _descendente_ del codigo:

*  **_--- Librerias._**

*  **_--- Depuracion._**

*  **_--- Declaracion de pines._**

*  **_--- Configuracion de variables de WiFi._**

*  **_--- Configuracion de variables del protocolo MQTT._**

*  **_--- Configuracion de variables de Bluetooth._**

*  **_--- Declaracion de funciones del programa._**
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

# 2. Explicacion del codigo.
### Librerias.
Este proyecto trabaja con las librerias de [`Wifi.h`](https://github.com/arduino-libraries/WiFi), [`Bluetooth.h`](https://github.com/espressif/arduino-esp32) y [`PubSubClient.h`](https://github.com/knolleary/pubsubclient). 

```C++
#include <WiFi.h>
#include <PubSubClient.h>
#include "BluetoothSerial.h"
```

### Depuracion.
El modo de depuracion o debug es una herramienta util que nos permite saber en que parte del programa el ESP32 esta cuando esta conectado al puerto serial de la computadora. Cuando el MCU no este conectado al puerto serial, para que funcione fluidamente hay que definir DEBUG como una constante igual a 0. En cambio si se estan realizando pruebas, DEBUG deberia definirse como una constante igual a 1.
```C++
#define DEBUG 0               // Cambiar el 0 por un 1 si se hacen pruebas con el ESP32 conectado al puerto serial.
```
### Declaracion de pines.
Declaracion de pines de los componentes output e input que tiene el proyecto.
```C++
#define PIN_BOTON 22
#define PIN_LED_V 23
#define PIN_LED_R 21
#define PIN_LED_ESP 2
#define PIN_RELAY_1 16
#define PIN_RELAY_2 15       // Cambiar a pin que se usa en la placa.
#define PIN_RELAY_3 17       // Cambiar a pin que se usa en la placa.
#define PIN_RELAY_4 18       // Cambiar a pin que se usa en la placa.
```
### Configuracion de variables del WiFi.

Las variables que necesita la libreria `WiFi.h` es el nombre y la contraseña de la red.

Cabe destacar que las librerias trabajan con Programacion Orientada a Objetos (POO), por esa razon, en esta parte del codigo se inicializa `espClient` como un _objeto_ de la _clase_ `WiFiClient`. 

A continuacion, tambien se define que `espClient` va a ser objeto de la clase `client` (la cual es la clase base para todas las llamadas del objeto WiFi, o sea `espClient`), y, en la misma linea, se inicializa _parcialmente_ `client(espClient)` como un cliente de la clase PubSubClient ?????????????????


```C++
WiFiClient espClient;                        // Definir espClient como un objeto de la clase WiFiClient
PubSubClient client(espClient);              // Definir espClient como objeto de la clase PubSubClient.
const char *ssid = "c6ea7c";                 // Nombre de la red WiFi.
const char *password = "271193841";          // Contraseña de la red WiFi.
```

> Nota: para mayor informacion a cerca del funcionamiento de las librerias, visite : [WiFi library](http://man.hubwiz.com/docset/Arduino.docset/Contents/Resources/Documents/www.arduino.cc/en/Reference/WiFi.html) - [PubSubClient Documentation](https://pubsubclient.knolleary.net/api)

### Configuracion de variables del protocolo MQTT.
En esta parte se declaran las variables para el protocolo MQTT.

En primer lugar, se debe declarar la direccion del broker MQTT, y el puerto que se utilizara; los puertos predeterminados que puede eschuchar el broker son el 1883, puerto de comunicacion no cifrado, y el 8883 para la comunicacion cifrada. Nuestro proyecto trabaja con el puerto 1883. Tambien se puede declarar el username y su contraseña para que el broker reconozca que el dispositivo conectado es de confianza.

En este apartado, tambien se declara la variable PAYLOADINT, la cual nos va a permitir almacenar los mensajes que provienen del broker en numeros enteros (cualquier palabra que se envie al broker, se va a almacenar como un 0 en PAYLOADINT, pero, si el mensaje es un numero, la variable va a almacenar ese numero en la variable).

```C++
const char *mqtt_broker = "****";            // Direccion del broker (SHIFTR, EMQX U OTRO BROKER).
const char *mqtt_username = "****";          // Username para autenticacion.
const char *mqtt_password = "****";          // Password para autenticacion.
const int mqtt_port = 1883;                  // Puerto MQTT sobre TCP.
int PAYLOADINT;
```

### Configuracion de variables de Bluetooth.

Luego, se declaran las variables pertenecientes al modulo bluetooth. En primer lugar, se declara `SerialBluetoothTerminal` como un objeto de la clase `BluetoothSerial` y se declaran `Nombre` y `Clave` como objetos del tipo String; en estas dos variables se a almacenar el nombre y la contraseña de la nueva red WiFi a la que se desea conectar, luego de haber presionado el boton. El nombre y la clave se van a pasar a traves de Bluetooth.

> Nota: Cabe resaltar que en esta version beta del proyecto, el traspase de las credenciales de la nueva red WiFi se realizaron a traves de la aplicacion movil [Serial Bluetooth Terminal](https://play.google.com/store/apps/details?id=de.kai_morich.serial_bluetooth_terminal&hl=es_AR&gl=US).

Por otro lado, tambien se delcara un par de variables del tipo booleano; el valor que obtengan estas variables van a permitir salir de un while loop mas adelante en el modo de configuracion Bluetooth de la nueva red WiFi.

Por ultimo, se definen `LengthN` y `LengthC` como variables del tipo entero; en estas se va almacenar la cantidad de caracteres que la variable `Nombre` (en LengthN) y `Clave` (en LengthC) vayan a tener. Estos datos ayudan a resolver un problema con la lectura de mensajes de la app [Serial Bluetooth Terminal](https://play.google.com/store/apps/details?id=de.kai_morich.serial_bluetooth_terminal&hl=es_AR&gl=US).

```C++
BluetoothSerial SerialBluetoothTerminal;
String Nombre, Clave;       // En Nombre y Clave se va a almacenar el nombre y la clave de la nueva red WiFi a la que se desea conectar luego de haber presionado el boton. El nombre y la clave se van a pasar a traves de Bluetooth.
bool salir_nombre = 0;      // Variable que permite salir del bucle while.
bool salir_clave = 0;       // Variable que permite salir del bucle while.
int LengthN, LengthC;       // Variable que permite saber cuantos caracteres tiene el nombre y la contrseña de la nueva red WiFi.
```

### Declaracion de funciones.

En esta parte, se declaran las funciones que simplifican y organizan el codigo.

[try_to_connect_WiFi_first();]()

[try_to_connect_WiFi_second();]()

[try_to_connect_MQTT();]()

[recibir_nombre_redwifi_bluetoothterminal();]()

[recibir_clave_redwifi_bluetoothterminal();]()

[output_input_pins_setup();]()

### void setup().

En la funcion `void setup()` primero se realiza la declaracion de pines de salida y de entrada con la funcion `output_input_pins_setup()`. Ademas, se inicia la comunicacion serial (si el modo depuracion esta activo) con `Serial.begin(115200)`.

Luego, se inicializan las funciones `try_to_connect_WiFi_first(ssid, password)` y `try_to_connect_MQTT(mqtt_broker, mqtt_port)`. El objetivo de la primera funcion es intentar conectarse a una red WiFi con `ssid` y `password` como los parametros input; el programa saldra de esta funcion cuando el MCU se halla conectado exitosamente a la red WiFi, o cuando se halla apretado el pulsador para cambiar de red WiFi.

Por otro lado, el objetivo de la segunda funcion es intentar conectarse al broker MQTT con los parametros de `mqtt_broker` (direccion del broker) y `mqtt_port` (puerto de comunicacion que utiliza el broker); el programa saldra de esta funcion cuando el MCU se halla conectado exitosamente al broker MQTT. En el caso de no se logre conectar al broker, el programa informara el estado en el que esta teniendo problemas el MCU para conectarse ([state()](https://pubsubclient.knolleary.net/api#state)).

```C++
void setup() {
  output_input_pins_setup();                          // Declaracion de pines output e input.
  if (DEBUG) {
    Serial.begin(115200);
    Serial.println("Estoy en el setup");
  }
  try_to_connect_WiFi_first(ssid, password);          // Intentara conectarse a la red WiFi.
  try_to_connect_MQTT(mqtt_broker, mqtt_port);        // Intentara conectarse al broker broker MQTT.
}
```

### void callback().

La funcion callback es una de las funciones mas importantes en este programa ya que es la funcion que enciende y apaga los dispositivos conectados a la zapatilla; la funcion recibe los mensajes de los topicos a los que el ESP32 esta subscripto y, dependiendo del mensaje que reciba, activa o desactiva los reles.

La funcion callback para activar o desactivar un solo toma se veria de esta forma:

> Nota: Este mismo proceso ocurre de la misma manera para los tomacorrientes restantes, ya que cada uno utiliza un topico diferente al resto.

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
    payload_string[length] = '\0';  // se le agrega un NULL TERMINATED al final de la string, ya que de esa forma el programa sabe en donde termina la string.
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

La libreria va a llamar esta funcion cuando un nuevo mensaje haya llegado desde el broker a traves de alguno de los topicos a los que el ESP32 este subscripto; de esta forma, los parametros input que tiene el callback, que son el topico (`char *topic`), el mensaje (`byte *payload`) y la cantidad de caracteres que tiene el mensaje (`unsigned int length`), van a sobrescribirse cada vez que se envie un mesaje a traves del canal / topico subscripto.

Los caracteres que poseen los mensajes que recibe el MCU desde el broker estan en formato ASCII, por lo tanto, si desde el broker se envia el caracter 1, la funcion callback recibira este caracter como un 49. Dentro de esta funcion, el valor en ASCII 49 se va a convertir nuevamente en el caracter 1 para que pueda ser utilizado en el resto del programa.

> Nota: Los caracteres ASCII de los mensajes los almacenara la variable `payload`, la cual es un [puntero]() (un array) que almacenara numeros enteros positivos hasta 255 (por esa razon se declara como datos del tipo byte), y guardara cada caracter en un espacio dentro de si misma. El espacio que tendra el puntero se determinara segun que tan largo sea el mensaje, es decir a traves del parametro de entrada `length` de la funcion callback.

```C++
void callback(char *topic, byte *payload, unsigned int length)
```

Dentro de la funcion, el programa primero debe determinar en que canal / topico se esta recibiendo el mensaje; esta tarea se realiza comparando el paramentro de entrada `topic` con los topicos a los que el ESP32 esta subscripto a traves de la funcion [strcmp()](https://www.delftstack.com/es/howto/arduino/arduino-strcmp/), la cual devolevera un 0 si los valores que se comparan son iguales. En el caso que el parametro de entrada `topic` sea igual a algun topico que estemos utilizando para controlar el estado de los tomacorrientes (`TOMA1`, `TOMA2`, `TOMA3` o `TOMA4`), el programa entrara en una funcion for que se encargara de transformar cada caracter ASCII del mensaje recibido en caracteres del tipo char.

```C++
            .   .   .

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

            .   .   .

```

La funcion for se encargara de convertir un dato a la vez, de tipo byte del puntero `payload` (datos que representan cada caracter del mensaje del broker en formato ASCII), en datos del tipo char para que podemos visualizar, manejar y leer de mejor manera los mensajes que se reciben desde el broker. Primero, el for inicializa la variable `i` y la iguala a 0. Luego, en el siguiente parametro se define que el for se repitira cuando `i` sea menor a la variable `length`, es decir que esta funcion se repitira segun la cantidad de caracteres que posea el mensaje recibido.

Cuando el programa entra por primera vez en la funcion for, el dato de tipo byte en la posicion 0 del puntero `payload` se convertira a un dato del tipo char mediante `(char)payload[i]`; aca se aplica la herramienta [casting](http://programacionnerd.blogspot.com/2012/05/c-conversiones-de-tipo-casting-en-c.html#:~:text=El%20casting%20o%20simplemente%20cast,cuando%20estos%20tipos%20sean%20compatibles.) la cual permite realizar este tipo de transformaciones. Luego, el programa regresara nuevamente al comienzo del for y la variable `i` sera igual a 1, por lo tanto se transformara el dato de la posicion 1 del puntero `payload`, y despues el dato de la posicion 2, 3, y asi sucesivamente hasta que `i` sea mayor a `length`. De esta forma, se transformaran los valores ASCII en letras, numeros o caracteres especiales que podamos leer y utilizar mas adelante en el programa.

Despues de este proceso, el programa debe transformar el mensaje en un numero entero para determinar si el tomacorriente debe cambiar de estado (el estado del tomacorriente va a cambiar si el mensaje es un 1 o un 0); para esto, se debe copiar el mensaje que se encuentra en la variable `payload` a la variable `payload_string` mediante la funcion [memcpy()](), y utilizar la funcion [atoi()](https://linuxhint.com/arduino-atoi-function/). 

En primer lugar se inicializa un array de tipo char que tendra la cantidad de caracteres segun lo indique la variable `length` mas un espacio adicional. Este espacio se adiciona ya que luego de copiar la las variables con la funcion `memcpy()`, se debe colocar al final del array un _null terminated_ para que hacerle saber al programa que el array termina en esa posicion. Por ultimo, se utiliza la funcion `atoi()` que tiene el objetivo de transformar el mensaje que tiene el array `payload_string`, el cual es el parametro de entrada de esta funcion, en un numero entero. A su vez, este numero entero se almacenara en la variable `PAYLOADINT`.

```C++
            .   .   .

    for (int i = 0; i < length; i++) {
      if (DEBUG) Serial.print((char)payload[i]);
    }
    char payload_string[length + 1];
    memcpy(payload_string, payload, length);
    payload_string[length] = '\0'; // se le agrega un NULL TERMINATED al final de la string, ya que de esa forma el programa sabe en donde termina la string.
    PAYLOADINT = atoi(payload_string);

            .   .   .
```

Luego, el programa se encargara de prender o apagar el tomacorriente con la variable `PAYLOADINT`; si esta variable tiene almacenado un uno, el relay se activara y se habilitara el tomacorriente, mientras que si la variable almacena un 0, el relay se desactiva y deshabilita el tomacorriente.

Por ultimo, en ambos condicionales, se enviara un mensaje al broker a traves de `client.publish()` para confirmarle al usuario de que el mensaje fue recibido y le enviara el estado en el que se encuentra el tomacorriente (prendido o apagado).

```C++
            .   .   .

if (DEBUG) {
      Serial.println();
      Serial.print("Payload as a integer:");
      Serial.print(PAYLOADINT);
      Serial.println();
      Serial.println("-----------------------");
    }

    if (PAYLOADINT == 1) {
      digitalWrite(PIN_RELAY_1, LOW);  // PRENDER RELAY 1
      client.publish("NOTIFICACION", "TOMA 1 ACTIVADO - ESP32");
    } else if (PAYLOADINT == 0) {
      digitalWrite(PIN_RELAY_1, HIGH);  // APAGAR RELAY 1
      client.publish("NOTIFICACION", "TOMA 1 DESACTIVADO - ESP32");
    }
  }

            .   .   .
```

### void loop().

El programa luego entrara en el void loop(), el cual cuenta varias tareas.

Por un lado el programa entrara a la funcion while en donde se hara la funcion [client.loop()](https://pubsubclient.knolleary.net/api#loop), la cual permitira recibir nuevos mensajes desde el broker constantemente, siempre y cuando el boton no este presionado y el ESP32 este conectado a la red WiFi.

Por otro lado, el programa saldra de aquel while si se presiona el boton,

```C++
void loop() {
  if (DEBUG) Serial.println("Estoy en el vloop");

  while (digitalRead(PIN_BOTON) == 1 && WiFi.status() == WL_CONNECTED) {  // EL PROGRAMA VA ENTRAR Y REPETIR EL WHILE SIMPRE Y CUANDO NO SE ESTE PRESIONANDO EL BOTON Y EL ESP32 ESTE CONECTADO A UNA RED WIFI.
    client.loop();
  }

  while (digitalRead(PIN_BOTON) == 0) {  // CUANDO SE PRESIONA EL BOTON, EL MODULO WIFI DEL ESP32 SE DESCONECTA Y COMIENZA LA CONFIGURACION POR BLUETOOTH.
    delay(500);
    if (DEBUG) Serial.println("WiFi desconectado, iniciando confg. Bluetooth..");
    WiFi.disconnect(true);  // TURN OFF WIFI
    WiFi.mode(WIFI_OFF);
    delay(900);
    SerialBluetoothTerminal.begin("ESP32test");  // Bluetooth device name
    if (DEBUG) Serial.println("Bluetooth activado, ahora puede emparejarlo con un dispositivo.");
    digitalWrite(PIN_LED_R, HIGH);
    delay(900);
    digitalWrite(PIN_LED_R, LOW);
  }

  while (!SerialBluetoothTerminal.connected()) {
    if (DEBUG) Serial.println("Connecting bluetooth..");
    digitalWrite(PIN_LED_R, HIGH);
    delay(900);
    digitalWrite(PIN_LED_R, LOW);
    delay(900);
    if (SerialBluetoothTerminal.connected()) {
      digitalWrite(PIN_LED_V, HIGH);
      delay(900);
      digitalWrite(PIN_LED_V, LOW);
      if (DEBUG) Serial.println("BLUETOOTH CONECTADO");
      SerialBluetoothTerminal.println("ESP32 CONECTADO");
    }
  }

  SerialBluetoothTerminal.println("Ingresar NOMBRE de la red WiFi: ");
  salir_nombre = 0;
  while (salir_nombre == 0) {  // CUANDO EL NOMBRE DE LA RED LLEGUE AL ESP, ESTE while VA A DAR FALSO ---> HASTA QUE EL ESP NO RECIBA ALGUN MENSAJE DEL Bluetooth Terminal, EL PROGRAMA NO VA A SALIR DEL while.
    Nombre.remove(0);
    recibir_nombre_redwifi_bluetoothterminal();
  }

  SerialBluetoothTerminal.println("Ingresar CLAVE de la red WiFi: ");
  salir_clave = 0;
  while (salir_clave == 0) {  // CUANDO LA CLAVE DE LA RED LLEGUE AL ESP, ESTE while VA A DAR FALSO ---> HASTA QUE EL ESP NO RECIBA ALGUN MENSAJE DEL Bluetooth Terminal, EL PROGRAMA NO VA A SALIR DEL while.
    Clave.remove(0);
    recibir_clave_redwifi_bluetoothterminal();
  }

  SerialBluetoothTerminal.print("NOMBRE red WiFi: ");
  SerialBluetoothTerminal.println(Nombre);
  SerialBluetoothTerminal.print("CLAVE red WiFi: ");
  SerialBluetoothTerminal.println(Clave);
  SerialBluetoothTerminal.println();
  SerialBluetoothTerminal.print("Configuracion completada.");
  delay(1000);
  SerialBluetoothTerminal.end();
  if (DEBUG) Serial.println("Bluetooth desconectado");
  delay(1000);
  // THE PROBLEM IS THAT ALL MESSAGES FROM THE Bluetooth Terminal App HAVE AT THE END OF EVERY STRING A "\n", SO IN ORDER TO HANDLE THE Nombre AND Clave VARIABLE, THE ESP HAVE TO REMOVE THAT \n FROM THE MESSAGE.
  LengthN = Nombre.length();                  // FIRST, THE ESP NEEDS TO KNOW HOW LONG OR HOW MANY CHARACTERS THE VARIABLE Nombre HAS WITH THE String Object FUNCTION CALLED .length() .
  Nombre = Nombre.substring(0, LengthN - 1);  // HERE THE ESP TAKE OUT THE PART OF THE MASSAGE THAT IS NEEDED TO CONNECT TO THE NEW WIFI NETWORK THANKS TO THE .substring() FUNCTION AND ITS PARAMETERS --- .substring(point_where_it_should_start, point_where_it_should_end) ---.
                                              // HERE, THE point_where_it_should_end (LengthN) IT IS THE LENGTH PARAMETER THE IT HAVE BEEN TAKEN BEFORE MINUS ONE (- 1) BECAUSE IN THE END OF THE MESSAGE WE KNOW THERE IS A \n, SO WE JUST WANT TO TAKE THE WHOLE MESSAGE BEFORE THAT \n.
  LengthC = Clave.length();                   // HERE, THE ESP REPEATS THE SAME PROCESS BUT WITH Clave MESSAGE.
  Clave = Clave.substring(0, LengthC - 1);

  try_to_connect_WiFi_second(Nombre, Clave);
  delay(1000);
  try_to_connect_MQTT(mqtt_broker, mqtt_port);
  delay(1000);
}
```


[ESP32_CODE_MAIN_MQTT_Working_V2.txt](https://github.com/RodrigoSturm14/Prueba_Git/files/11992391/ESP32_CODE_MAIN_MQTT_Working_V2.txt)
# 3. Funciones.
### [try_to_connect_WiFi_first()]()

Luego, se usa la funcion `try_to_connect_WiFi_first()` para intentar conectarse a la red WiFi.

La funcion trabaja con las variables declaradas anteriormente (`ssid` y `password`) como parametros de entrada, y utiliza la funcion `WiFi.begin()` para conectarse a la red.

La funcion cuenta con un while en el cual el programa no va a salir hasta que el ESP32 se conecte a la red WiFi (es decir cuando la funcion `WiFi.status()` devuelva el valor `WL_CONNECTED`) o hasta que se presione el pulsador (es decir cuando el pin del pulsador sea igual a 0). Si se presiona el pulsador, inicia la configuracion de las credenciales de la nueva red WiFi a la que se quiere conectar.

```C++
void try_to_connect_WiFi_first(String w_name, String w_password) {

  WiFi.begin(ssid, password);                          // El ESP32 va a intentar conectarse con las credenciales del WiFi ya establecidas en el programa.

  while (WiFi.status() != WL_CONNECTED && digitalRead(PIN_BOTON) == 1) { // El programa no va a salir de este while hasta que se conecte a la red WiFi o 
    if (DEBUG) Serial.println("Conectando a red WiFi..");                // hasta que se presione el pulsador. Si se presiona el pulsador, inicia la 
    digitalWrite(PIN_LED_R, HIGH);                                       // configuracion de las credenciales de la nueva red WiFi a la que se quiere 
    delay(900);                                                          // conectar.
    digitalWrite(PIN_LED_R, LOW);
    delay(900);
  }
}
```
### [try_to_connect_WiFi_second()]()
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
# 4. Codigo.

Programa completo:

```C++
#include <WiFi.h>
#include <PubSubClient.h>
#include "BluetoothSerial.h"

// ---------  Depuracion  ---------
#define DEBUG 0 // Cambiar el 0 por un 1 si se hacen pruebas con el esp conectado al puerto serial.

// ---------  Componentes OUTPUT & INPUT de Control  ---------
#define PIN_BOTON 22
#define PIN_LED_V 23
#define PIN_LED_R 21
#define PIN_LED_ESP 2
#define PIN_RELAY_1 16
#define PIN_RELAY_2 15  // Cambiar a pin que se usa en la placa.
#define PIN_RELAY_3 17  // Cambiar a pin que se usa en la placa.
#define PIN_RELAY_4 18  // Cambiar a pin que se usa en la placa.
bool button_state;

// ---------  WiFi & Broker MQTT  ---------
WiFiClient espClient;                                         // Definir espClient como un objeto de la clase WiFiClient
PubSubClient client(espClient);                               // Definir espClient como objeto de la clase PubSubClient.
const char *ssid = "c6ea7c";                                  // Nombre de la red WiFi.
const char *password = "271193841";                           // Contraseña de la red WiFi.
const char *mqtt_broker = "prueba-fablocal.cloud.shiftr.io";  // Direccion del broker (SHIFTR, EMQX U OTRO BROKER).
const char *mqtt_username = "prueba-fablocal";                // Username para autenticacion.
const char *mqtt_password = "BfCZIqyLhsBGzDZ5";               // Password para autenticacion.
const int mqtt_port = 1883;                                   // Puerto MQTT sobre TCP.
int PAYLOADINT;

// ---------  Bluetooth  ---------
BluetoothSerial SerialBluetoothTerminal;
String Nombre, Clave;   // En Nombre y Clave se va a almacenar el nombre y la clave de la nueva red WiFi a la que se desea conectar luego de haber presionado el boton. El nombre y la clave se van a pasar a traves de Bluetooth.
bool salir_nombre = 0;  // Variable que permite salir del bucle while.
bool salir_clave = 0;   // Variable que permite salir del bucle while.
int LengthN, LengthC;   // Variable que permite saber cuantos caracteres tiene el nombre y la contrseña de la nueva red WiFi.

void try_to_connect_WiFi_first(String w_name, String w_password) {

  WiFi.begin(ssid, password);  // El ESP va a intentar conectarse con las credenciales del WiFi ya establecidas en el programa.

  while (WiFi.status() != WL_CONNECTED && digitalRead(PIN_BOTON) == 1) {
    if (DEBUG) Serial.println("Connecting to WiFi..");
    digitalWrite(PIN_LED_R, HIGH);
    delay(900);
    digitalWrite(PIN_LED_R, LOW);
    delay(900);
  }
}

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

void try_to_connect_MQTT(String mqtt_url_broker, int mqtt_puerto) {

  if (WiFi.status() == WL_CONNECTED) {
    if (DEBUG) Serial.println("Connected to the WiFi network");  // Si el ESP logro conectarse a la red WiFi, intntara conectarse al broker MQTT.
    digitalWrite(PIN_LED_V, HIGH);
    delay(900);
    digitalWrite(PIN_LED_V, LOW);
    client.setServer(mqtt_broker, mqtt_port);
    client.setCallback(callback);

    while (!client.connected()) {
      String client_id = "esp32-client-";
      client_id += String(WiFi.macAddress());
      if (DEBUG) Serial.printf("The client ------ %s ------ connects to the public mqtt broker\n", client_id.c_str());  // here the macAddress of the esp32 (which is a unique identifier for the esp32) is printed in the string variable client_id. then client_id is passed to a char arrays with the function c_str().

      if (client.connect(client_id.c_str(), mqtt_username, mqtt_password)) {  // here the esp32 will try to connect with the broker
        if (DEBUG) Serial.println("Public emqx mqtt broker connected");
      } else {
        if (DEBUG) {
          Serial.print("failed with state ");
          Serial.print(client.state());
        }
        delay(2000);
      }
    }

    // --- Funciones Publish & Subscribe ---
    client.publish("TOMA1", "Hola Shiftr y Celular soy ESP32 :] , escribiendo en TOMA1.");
    client.subscribe("TOMA1");
    client.subscribe("TOMA2");
    client.subscribe("TOMA3");
    client.subscribe("TOMA4");
  }
}

String recibir_nombre_redwifi_bluetoothterminal() {
  if (SerialBluetoothTerminal.available()) {
    salir_nombre = 1;
    Nombre = SerialBluetoothTerminal.readStringUntil('\n');
    if (DEBUG) {
      Serial.println("-------");
      Serial.println(Nombre);
      Serial.println("-------");
    }
  }
  return Nombre;
}

String recibir_clave_redwifi_bluetoothterminal() {
  if (SerialBluetoothTerminal.available()) {
    salir_clave = 1;
    Clave = SerialBluetoothTerminal.readStringUntil('\n');
    if (DEBUG) {
      Serial.println("-------");
      Serial.println(Clave);
      Serial.println("-------");
    }
  }
  return Clave;
}

void output_input_pins_setup() {
  pinMode(PIN_RELAY_1, OUTPUT);
  pinMode(PIN_RELAY_2, OUTPUT);
  pinMode(PIN_RELAY_3, OUTPUT);
  pinMode(PIN_RELAY_4, OUTPUT);
  digitalWrite(PIN_RELAY_1, HIGH);  // RELAY 1 APAGADO.
  digitalWrite(PIN_RELAY_2, HIGH);  // RELAY 2 APAGADO.
  digitalWrite(PIN_RELAY_3, HIGH);  // RELAY 3 APAGADO.
  digitalWrite(PIN_RELAY_4, HIGH);  // RELAY 4 APAGADO.
  pinMode(PIN_LED_V, OUTPUT);
  pinMode(PIN_LED_R, OUTPUT);
  pinMode(PIN_LED_ESP, OUTPUT);
  pinMode(PIN_BOTON, INPUT);
}

void setup() {
  // --- Setup pines Input & Output ---
  output_input_pins_setup();
  Serial.begin(115200);
  if (DEBUG) Serial.println("Estoy aca");
  // --- Conectar a WiFi & Conectar a Broker MQTT ---
  try_to_connect_WiFi_first(ssid, password);
  try_to_connect_MQTT(mqtt_broker, mqtt_port);
}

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
    payload_string[length] = '\0'; // se le agrega un NULL TERMINATED al final de la string, ya que de esa forma el programa sabe en donde termina la string.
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
    client.publish("TOMA1", "TOMA 1 ACTIVADO - ESP32");
  }

  else if (strcmp(topic, "TOMA2") == 0) {
    digitalWrite(PIN_LED_ESP, HIGH);
    delay(500);
    digitalWrite(PIN_LED_ESP, LOW);
    if (DEBUG) {
      Serial.print("Message arrived in topic: ");
      Serial.println(topic);
      Serial.print("Message:");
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
      digitalWrite(PIN_RELAY_2, LOW);  // PRENDER RELAY 2.
    } else if (PAYLOADINT == 0) {
      digitalWrite(PIN_RELAY_1, HIGH);  // APAGAR RELAY 2.
    }
    client.publish("TOMA2", "TOMA 2 ACTIVADO - ESP32");
  }

  else if (strcmp(topic, "TOMA3") == 0) {
    digitalWrite(PIN_LED_ESP, HIGH);
    delay(500);
    digitalWrite(PIN_LED_ESP, LOW);
    if (DEBUG) {
      Serial.print("Message arrived in topic: ");
      Serial.println(topic);
      Serial.print("Message:");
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
      digitalWrite(PIN_RELAY_3, LOW);  // PRENDER RELAY 3.
    } else if (PAYLOADINT == 0) {
      digitalWrite(PIN_RELAY_3, HIGH);  // APAGAR RELAY 3.
    }
    client.publish("TOMA3", "TOMA 3 ACTIVADO - ESP32");
  }

  else if (strcmp(topic, "TOMA4") == 0) {
    digitalWrite(PIN_LED_ESP, HIGH);
    delay(500);
    digitalWrite(PIN_LED_ESP, LOW);
    if (DEBUG) {
      Serial.print("Message arrived in topic: ");
      Serial.println(topic);
      Serial.print("Message:");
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
      digitalWrite(PIN_RELAY_4, LOW);  // PRENDER RELAY 4.
    } else if (PAYLOADINT == 0) {
      digitalWrite(PIN_RELAY_4, HIGH);  // APAGAR RELAY 4.
    }
    client.publish("TOMA4", "TOMA 4 ACTIVADO - ESP32");
  }
}

void loop() {
  if (DEBUG) Serial.println("Estoy en el vloop");

  while (digitalRead(PIN_BOTON) == 1 && WiFi.status() == WL_CONNECTED) {  // EL PROGRAMA VA ENTRAR Y REPETIR EL WHILE SIMPRE Y CUANDO NO SE ESTE PRESIONANDO EL BOTON Y EL ESP32 ESTE CONECTADO A UNA RED WIFI.
    client.loop();
  }

  while (digitalRead(PIN_BOTON) == 0) {  // CUANDO SE PRESIONA EL BOTON, EL MODULO WIFI DEL ESP32 SE DESCONECTA Y COMIENZA LA CONFIGURACION POR BLUETOOTH.
    delay(500);
    if (DEBUG) Serial.println("WiFi desconectado, iniciando confg. Bluetooth..");
    WiFi.disconnect(true);  // TURN OFF WIFI
    WiFi.mode(WIFI_OFF);
    delay(900);
    SerialBluetoothTerminal.begin("ESP32test");  // Bluetooth device name
    if (DEBUG) Serial.println("Bluetooth activado, ahora puede emparejarlo con un dispositivo.");
    digitalWrite(PIN_LED_R, HIGH);
    delay(900);
    digitalWrite(PIN_LED_R, LOW);
  }

  while (!SerialBluetoothTerminal.connected()) {
    if (DEBUG) Serial.println("Connecting bluetooth..");
    digitalWrite(PIN_LED_R, HIGH);
    delay(900);
    digitalWrite(PIN_LED_R, LOW);
    delay(900);
    if (SerialBluetoothTerminal.connected()) {
      digitalWrite(PIN_LED_V, HIGH);
      delay(900);
      digitalWrite(PIN_LED_V, LOW);
      if (DEBUG) Serial.println("BLUETOOTH CONECTADO");
      SerialBluetoothTerminal.println("ESP32 CONECTADO");
    }
  }

  SerialBluetoothTerminal.println("Ingresar NOMBRE de la red WiFi: ");
  salir_nombre = 0;
  while (salir_nombre == 0) {  // CUANDO EL NOMBRE DE LA RED LLEGUE AL ESP, ESTE while VA A DAR FALSO ---> HASTA QUE EL ESP NO RECIBA ALGUN MENSAJE DEL Bluetooth Terminal, EL PROGRAMA NO VA A SALIR DEL while.
    Nombre.remove(0);
    recibir_nombre_redwifi_bluetoothterminal();
  }

  SerialBluetoothTerminal.println("Ingresar CLAVE de la red WiFi: ");
  salir_clave = 0;
  while (salir_clave == 0) {  // CUANDO LA CLAVE DE LA RED LLEGUE AL ESP, ESTE while VA A DAR FALSO ---> HASTA QUE EL ESP NO RECIBA ALGUN MENSAJE DEL Bluetooth Terminal, EL PROGRAMA NO VA A SALIR DEL while.
    Clave.remove(0);
    recibir_clave_redwifi_bluetoothterminal();
  }

  SerialBluetoothTerminal.print("NOMBRE red WiFi: ");
  SerialBluetoothTerminal.println(Nombre);
  SerialBluetoothTerminal.print("CLAVE red WiFi: ");
  SerialBluetoothTerminal.println(Clave);
  SerialBluetoothTerminal.println();
  SerialBluetoothTerminal.print("Configuracion completada.");
  delay(1000);
  SerialBluetoothTerminal.end();
  if (DEBUG) Serial.println("Bluetooth desconectado");
  delay(1000);
  // THE PROBLEM IS THAT ALL MESSAGES FROM THE Bluetooth Terminal App HAVE AT THE END OF EVERY STRING A "\n", SO IN ORDER TO HANDLE THE Nombre AND Clave VARIABLE, THE ESP HAVE TO REMOVE THAT \n FROM THE MESSAGE.
  LengthN = Nombre.length();                  // FIRST, THE ESP NEEDS TO KNOW HOW LONG OR HOW MANY CHARACTERS THE VARIABLE Nombre HAS WITH THE String Object FUNCTION CALLED .length() .
  Nombre = Nombre.substring(0, LengthN - 1);  // HERE THE ESP TAKE OUT THE PART OF THE MASSAGE THAT IS NEEDED TO CONNECT TO THE NEW WIFI NETWORK THANKS TO THE .substring() FUNCTION AND ITS PARAMETERS --- .substring(point_where_it_should_start, point_where_it_should_end) ---.
                                              // HERE, THE point_where_it_should_end (LengthN) IT IS THE LENGTH PARAMETER THE IT HAVE BEEN TAKEN BEFORE MINUS ONE (- 1) BECAUSE IN THE END OF THE MESSAGE WE KNOW THERE IS A \n, SO WE JUST WANT TO TAKE THE WHOLE MESSAGE BEFORE THAT \n.
  LengthC = Clave.length();                   // HERE, THE ESP REPEATS THE SAME PROCESS BUT WITH Clave MESSAGE.
  Clave = Clave.substring(0, LengthC - 1);

  try_to_connect_WiFi_second(Nombre, Clave);
  delay(1000);
  try_to_connect_MQTT(mqtt_broker, mqtt_port);
  delay(1000);
}
```

### Hola, esta es mi wiki

1. `Codigo` de prueba en mi wiki.

```C++
<sup></sup>
```