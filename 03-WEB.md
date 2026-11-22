# Servidor de página web http con Apache

## Arquitectura y requisitos

### Arquitectura

* Servidor Linux CentOS ejecutando el demonio httpd
* Cliente navegador web con http
* Direccionamiento IP, IP estática configurada en la interfaz del servidor


### Requisitos

* Sistema Operativo base, para este servicio usaremos CentOS Stream 10
* Paquetes necesarios
    * Http y http-tools
    * firewall-cmd
* Directorio de Raíz Web: `/var/www/html`
* Usuario con permisos de administración delegados.

### Requisitos de red

* Puertos de red en enlistados en las reglas del firewall: 80/tcp y 443/tcp

## Despliegue y configuración del servicio

### Activación de servicio

1. Se activa el inicio del servicio con el inicio de la máquina con el comando `sudo systemctl enable httpd`
2. Se inicia el servicio con el comando `sudo systemctl start httpd`

### Personalización de la página predeterminada de Apache

1. Se crea una copia de seguridad de la página predeterminada de Apache que se encuentra en la dirección `/usr/share/httpd/noindex/index.html` con el comando `sudo cp /usr/share/httpd/noindex/index.html /usr/share/httpd/noindex/index.html.bak`
2. Se edita por bloques con el comando `sudo nano /usr/share/httpd/noindex/index.html` se recomienda agregar el nombre del editor y cambiar la imagen
    1. Para editar la imagen del logo se edita la línea donde se encuentra la imagen en formato Base64 y se coloca "/image", se agrega la imagen a la ruta `/var/www/html/image`
    2. Se otorgan permisos globales de lectura para el uso de la imagen con el comando `sudo chmod 644 /usr/share/httpd/noindex/image`

### Creación de página web personalizada
1. Se crea el archivo `index.html` y se agrega el código **html** de una pagina web, para esta práctica se replicado la apariencia de una web de streaming de películas y series.
2. Se envía el o los archivos de la pagina web (`index.html & sesion.html`) a la carpeta home del usuario del servidor mediante el protocolo SCP de conexión SSH
3. Desde la carpeta home copiamos los archivos `.html` a la dirección respectiva en `/var/www/html/` con el comando `sudo cp /home/helikamel8/* /var/www/html/`
4. Se configuran los permisos para que se puedan leer los archivos con el comando `sudo chmod -R 755 /var/www/html/`

## Aseguramiento Seguridad SELinux/Firewall

### Configuración del Firewall y SELinux

1. Se da permiso en el firewall de forma permanente con el comando `sudo firewall-cmd --add-service=http --permanent`
2. Se recarga el servicio del firewall para activar la regla con el comando `sudo firewall-cmd --reload`
3. Se asigna el contexto de seguridad HTTP adecuado a los recursos ubicados en la raíz web con el comando `sudo chcon -R -t httpd_sys_content_t /var/www/html/`
 
## Pruebas de Aceptación y Troubleshooting

### Casos de Prueba y Validación
