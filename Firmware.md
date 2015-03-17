# Firmware

## Descripcion

El firmware del dispositivo está estructurado bajo el árbol de directorios presentado en el siguiente [link](https://github.com/agalbachicar/mp3player/tree/master/Firmware/Player_v1_0/src).

Explicación de las APIs:

* [api/api_capi](https://github.com/agalbachicar/mp3player/tree/master/Firmware/Player_v1_0/src/api/api_capi): librería de periféricos para el LPC1769 otorgada por la cátedra de Técnicas Digitales II en la UTN FRBA.

* [api/configuration_server](https://github.com/agalbachicar/mp3player/tree/master/Firmware/Player_v1_0/src/api/configuration_server): bloque de código encargado de configurar en la Flash interna del microcontrolador la configuración de red.

* [api/containers](https://github.com/agalbachicar/mp3player/tree/master/Firmware/Player_v1_0/src/api/containers): buffers circulares.

* [api/fat_elmchanfs](https://github.com/agalbachicar/mp3player/tree/master/Firmware/Player_v1_0/src/api/fat_elmchanfs): sistema de archivos FAT32 codificado por Elm Chan. Para más información visitar el siguiente [link](http://elm-chan.org/fsw/ff/00index_e.html).

* [api/lcd](https://github.com/agalbachicar/mp3player/tree/master/Firmware/Player_v1_0/src/api/lcd): bloque de código encargado de manejar el pantalla, a nivel texto pero gráfica, Winstar de 128x64 px.

* [api/network](https://github.com/agalbachicar/mp3player/tree/master/Firmware/Player_v1_0/src/api/network): código que permite levantar la interfaz de red y configurar el stack [LwIP](http://savannah.nongnu.org/projects/lwip/).

* [api/player](https://github.com/agalbachicar/mp3player/tree/master/Firmware/Player_v1_0/src/api/player): es el core de la aplicación a nivel API. Contiene las interfases que definen el comportamiento del reproductor y la implementación con la fuente de información particular.

* [api/protocol](https://github.com/agalbachicar/mp3player/tree/master/Firmware/Player_v1_0/src/api/protocol): protocolo montado sobre sockets UDP para comunicarse con el servidor de audios .mp3.

* [api/sd](https://github.com/agalbachicar/mp3player/tree/master/Firmware/Player_v1_0/src/api/sd): wrapper del sistema de archivos FAT32.

* [api/sta013](https://github.com/agalbachicar/mp3player/tree/master/Firmware/Player_v1_0/src/api/sta013): driver para controlar el chip [STA013](http://www.rpi.edu/dept/ecse/mps/6526-STA013_AppNote.pdf) que es el driver que convierte el archivo .mp3 y lo convierte a datos I2S para enviar a un DAC que permita la conversión de PCM a una tensión analógica.

* [api/timer](https://github.com/agalbachicar/mp3player/tree/master/Firmware/Player_v1_0/src/api/timer): wrapper para utilizar los timers del microcontrolador por interrupciones o no, con eventos suscribibles.

### Aplicación

La aplicación en sí está separada en archivos según su funcionalidad. Así se tiene:

* [appApplication.h](https://github.com/agalbachicar/mp3player/blob/master/Firmware/Player_v1_0/src/app/inc/appApplication.h) y [appApplication.c](https://github.com/agalbachicar/mp3player/blob/master/Firmware/Player_v1_0/src/app/src/appApplication.c): son los archivos que contienen los tipos principales y manejan el flujo del programa principal. Gestiona las entradas, y el control del reproductor. Además envía los mensajes a la pantalla. En líneas generales controla la aplicación en cuestión.

* [appHandler.h](https://github.com/agalbachicar/mp3player/blob/master/Firmware/Player_v1_0/src/app/inc/appHandler.h) y [appHandler.c](https://github.com/agalbachicar/mp3player/blob/master/Firmware/Player_v1_0/src/app/src/appHandler.c): no se utilizan y se pueden descartar. La función original es que se coloquen los eventos de la aplicación aquí.

* [appConfigr.h](https://github.com/agalbachicar/mp3player/blob/master/Firmware/Player_v1_0/src/app/inc/appConfig.h): contiene las configuraciones generales de la aplicación, tamaño de buffers, etc.

* [appInit.h](https://github.com/agalbachicar/mp3player/blob/master/Firmware/Player_v1_0/src/app/inc/appInit.h) y [appInit.c](https://github.com/agalbachicar/mp3player/blob/master/Firmware/Player_v1_0/src/app/src/appInit.c): se inicializan todas las APIs que se van a utilizar. Se toman todos los recursos.

* [FreeRTOSConfig.h](https://github.com/agalbachicar/mp3player/blob/master/Firmware/Player_v1_0/src/app/inc/FreeRTOSConfig.h): configuración del sistema operativo FreeRTOS.

* [main.c](https://github.com/agalbachicar/mp3player/blob/master/Firmware/Player_v1_0/src/app/src/main.c): es el archivo principal que llama a la inicializacion de todas las APIs y luego arranca el scheduler.
 
### Reproductor

### LCD

### Protocolo

### STA013

### Librerías Externas

### FAQs