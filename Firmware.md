# Firmware

## Descripcion

El firmware del dispositivo está estructurado bajo el árbol de directorios presentado en el siguiente [link](https://github.com/agalbachicar/mp3player/tree/master/Firmware/Player_v1_0/src).

Explicación de las APIs:

* api/api_capi: librería de periféricos para el LPC1769 otorgada por la cátedra de Técnicas Digitales II en la UTN FRBA.

* api/configuration_server: bloque de código encargado de configurar en la Flash interna del microcontrolador la configuración de red.

* api/containers: buffers circulares.

* api/fat_elmchanfs: sistema de archivos FAT32 codificado por Elm Chan. Para más información visitar el siguiente [link](http://elm-chan.org/fsw/ff/00index_e.html).

* api/lcd: bloque de código encargado de manejar el pantalla, a nivel texto pero gráfica, Winstar de 128x64 px.

* api/network: código que permite levantar la interfaz de red y configurar el stack [LwIP](http://savannah.nongnu.org/projects/lwip/).

* api/player: es el core de la aplicación a nivel API. Contiene las interfases que definen el comportamiento del reproductor y la implementación con la fuente de información particular.

* api/protocol: protocolo montado sobre sockets UDP para comunicarse con el servidor de audios .mp3.

* api/sd: wrapper del sistema de archivos FAT32.

* api/sta013: driver para controlar el chip [STA013](http://www.rpi.edu/dept/ecse/mps/6526-STA013_AppNote.pdf) que es el driver que convierte el archivo .mp3 y lo convierte a datos I2S para enviar a un DAC que permita la conversión de PCM a una tensión analógica.

* api/timer: wrapper para utilizar los timers del microcontrolador por interrupciones o no, con eventos suscribibles.

### Aplicación

### Reproductor

### LCD

### Protocolo

### STA013

### Librerías Externas

### FAQs