# Inroducción
Al instalar OctoPrint directamente en la tarjeta microSD de una Raspberry Pi, solo es posible administrar una impresora a la vez, solo es posible administrar una impresora a la vez, desaprovechando los recursos del dispositivo y sus puertos USB. El uso de la CPU no supera el 5% y la memoria rodea el 30%, incluyendo el consumo del SO. Instalando varios contenedores con octoprint se busca aprovechar mejor el hardware y permitir la administración de varias impresoras sin adquirir mas dispositivos.

**Nota:** Este tutorial está dirigido a personas con conocimientos básicos de Linux; se asume que saben trabajar desde consola y conectarse por SSH, sin embargo, se incluyen indicaciones para orientar a quienes necesiten investigar más sobre el tema.

# Instalación
Para el momento de escribir esta wiki, se trabajó con una Raspberry Pi 3B+, alcanzando el rendimiento descrito anteriormente; si se trabaja con versiones superiores, se podrían administrar mas impresoras simultáneamente, siempre que se moitoree el rendimiento para no sobrecargar el sistema.

## Entorno de trabajo
La instalación del entorno es válida para instalar cualquier sistema con dockers, luego de levantar los contenedores empiezan los procedimientos especificos para Octoprint.

### Instalación Raspberry Pi OS lite (64 bits)
Se recomienda instalar directamente desde Raspberry Pi imager (también se puede descargar una imagen e instalar con Balena Etcher o similar). 
En "Elegir SO", entrar en "Raspberry Pi (other) y buscar "Raspberry Pi Lite (64 bits)". Es importante que sea la versión lite para trabajar desde la terminal.

**Importante:** Al instalar desde Raspberri Pi Imager y presionar "Siguiente" en la primera pantalla, entrar a la opción de "Editar ajustes" para configurar un nombre de usuario y contraseña del usuario administrador, configurar una conexión wifi, establecer los ajustes regionales y en la pestaña "Servicios", habilitar la opción de SSH. Todo esto para que quede preconfigurado después de la instalación.

Luego de instalar el SO en tu microSD e iniciar la Raspberry, conectarse a la terminal directamente en tu dispositivo o desde una conexión SSH. Si no tienes experiencias con terminales o SSH, te recomendamos lo segundo para pegar los códigos y comandos desde el portapapeles; Putty es un buen cliente SSH y permite guardar las direcciones para volver a conectarse de manera fácil y rápida.

### Instalación de Docker y Docker-Compose
Instalar Docker ingresando estas lineas a la terminal:  
`curl -fsSL https://get.docker.com | sh`  
`sudo usermod -aG docker $USER`

y Docker Compose:  
`sudo apt install -y docker-compose`

Cierra sesión o reinicia el dispositivo con `sudo reboot`.

## Contenedores

Creamos el directorio y el archivo yml respectivamente para instalar los contenedores.  
`mkdir -p ~/octoprint && cd ~/octoprint`  
`nano docker-compose.yml` 

**Nota:** El directorio `octoprint` fue creado dentro de la carpeta de usuario, pero se puede usar cualquier directorio dentro del sistema para usar algún orden o estándar específico.

Dentro del archivo [docker-compose.yml](../blob/main/docker-compose.yml), agregar el siguiente código con la información de los contenedores:


```yaml
version: '3'

services:
  octoprint_1:
    image: octoprint/octoprint
    container_name: octoprint_1
    restart: unless-stopped
    ports:
      - "5000:5000"   # Web UI de la primera instancia
      - "8080:8080"   # Stream de la primera cámara
#    devices:
#      - "/dev/ttyUSB0:/dev/ttyUSB0"   # Primera impresora
#      - "/dev/video0:/dev/video0"     # Primera cámara
    volumes:
      - "./octoprint_1/config:/octoprint"
    environment:
      - ENABLE_MJPG_STREAMER=true
      - MJPG_STREAMER_INPUT=-y -n -r 640x480

  octoprint_2:
    image: octoprint/octoprint
    container_name: octoprint_2
    restart: unless-stopped
    ports:
      - "5001:5000"   # Web UI de la segunda instancia
      - "8081:8080"   # Stream de la segunda cámara
#    devices:
#      - "/dev/ttyUSB1:/dev/ttyUSB1"   # Segunda impresora
#      - "/dev/video1:/dev/video1"     # Segunda cámara
    volumes:
      - "./octoprint_2/config:/octoprint"
    environment:
      - ENABLE_MJPG_STREAMER=true
      - MJPG_STREAMER_INPUT=-y -n -r 640x480
```

Según el archivo yml, tenemos 2 servicios de octoprint, uno para cada impresora y cada uno con una webcam para aprovechar los 4 puertos USB; el archivo puede ser modificado agregando mas servicios para mas impresoras quitando cámaras, expandiendo los puertos USB, etc.

Iniciamos los contenedores con `docker-compose up -d`, esto descarga la imagen de octoprint y los ejecutará.


**Nota:** Las lineas relacionadas a `devices` están comentadas, si los contenedores se levantan sin conectar los dispositivos, deben quedar así o saltará un error; octoprint se puede ejecutar sin problemas, hacer configuraciones, instalar plugins y luego modificar el archivo yml para descomentar las lineas sin perder datos.

## Octoprint
Ahora es posible acceder a la interfaz web de OctoPrint ingresando la dirección IP en el navegador, seguida del puerto correspondiente: _`direccion_ip:5000`_ para el primer contenedor y _`direccion_ip:5001`_ para el segundo.  
Ahora se debe configurar Octoprint, crear usuarios, crear los perfiles de las impresoras, instalar plugins etc.

 
**Nota 1:** Si los contenedores fueron levantados sin conectar los dispositivos (con las secciones `devices` comentadas), puedes descomentar las líneas del archivo yml y volver a levantar los contenedores con `docker-compose down` y `docker-compose up -d`.  

**Nota 2:** Puedes detener los contenedores que no estés usando para ahorrar recursos con `docker stop NOMBRE_CONTENEDOR` y volver a iniciarlo con `docker start NOMBRE_CONTENEDOR`; para ver los nombres de los contenedores y saber cuales están activos, ingresar `docker ps`.

Según el archivo yml, la cámara se accede desde el puerto 8080 y 8081 para el segundo contenedor, si el sistema no reconoce automáticamente la dirección en la configuración inicial de la interfaz web, se puede agregar manualmente en _Octoprint Settings -> Classic Webcam_ añadiendo la dirección `http://tu_direccion_ip:8080/?action=stream` en Stream URL.

Lo mejor es configurar de a un contenedor a la vez, para asegurar que el sistema reconoce los dispositivos USB; se pueden verificar los nombres que agregaste en el archivo yml escribiendo en la terminal `ls /dev/ttyUSB*` para la impresora y `ls /dev/video*` para la cámara; si tienen algún nombre distinto, se debe cambiar en el archivo y finalmente bajar y levantar los contenedores.


# Configuraciones adicionales
## Agregar función de apagado y reinicio a la interfaz web
Como los sistemas están en contenedores, no tienen acceso directo a las configuraciones o funciones del host, por esta razón no se configuran automáticamente en la instalación o configuración inicial.  
Para que el contenedor pueda ejecutar instrucciones sobre el host, se le otorgará su propia conexión ssh con un par de claves pública-privada.

### Obtener claves
Entrar al contenedor con `docker exec -it octoprint_1 bash` (recordar que _octoprint_1_ es el nombre del contenedor).  
Ejecutar `ssh-keygen -t rsa -b 4096` para crear el par de claves, dejar vacía la solicitud de directorio y de contraseña (solo presionar _Enter_)  

Las claves deberían quedar guardadas por defecto en _/root/.ssh/id_rsa_.  

### Compartir claves
Copiar la clave pública al host con `ssh-copy-id user@tu_direccion_ip` reemplazando _user_ por tu usuario y _tu_direccion_ip_ por la dirección del host.   No salir todavía del contenedor.

Si no ha ocurrido ningún problema, el contenedor debería tener acceso por SSH sin ingreso de contraseña.  

Probar ingreso con `ssh user@tu_direccion_ip`.  

Debería aparecer la shell del host, pero recordar que esa terminal se está ejecutando "remotamente" dentro del contenedor. Ingresar `exit` para volver al contenedor y nuevamente `exit` para volver al host original.

### Configuración final
Ahora, en la interfaz gráfica de Octoprint, ingresar a _OctoPrint Settings -> Server_ y en la sección _Commands_ agregar en cada campo el comando correspondiente:

Restart OctoPrint: `ssh user@tu_direccion_ip docker restart octoprint_1`  
Restart system: `ssh user@tu_direccion_ip sudo reboot`  
Shutdown system: `ssh user@tu_direccion_ip sudo poweroff`

El contenedor ya puede apagar y reiniciar el sistema. _Restart OctoPrint_ reinicia el contenedor sin reiniciar el dispositivo, importante si otros contenedores se están ejecutando y solo necesitas reiniciar uno.

**Nota:** Si se hacen modificaciones que obligan a volver a montar los contenedores, se debe volver a aplicar esta configuración desde el principio.



# Comandos útiles  
sudo nmcli device wifi connect "SSID" password "PASSW"