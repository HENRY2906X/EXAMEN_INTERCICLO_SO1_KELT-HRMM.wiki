# 04 SSH/SCP

## Arquitectura y requisitos

### Arquitectura
* Servidor Linux CentOS ejecutando el servicio
* Cliente Terminal de administración en la estación cliente utilizando un cliente SSH
* Dirección IP estática asignada al servidor en la interfaz de red

### Requisitos
* Sistema Operativo base en este proyecto CentOS Stream 10
* Paquetes necesarios:
    * Openssh-server
    * Firewall-cmd
* Credenciales de un usuario con shell funcional y activa en el servidor

### Requisitos de Red y Parametrización de Seguridad
* Puerto Predeterminado: 22/TCP (utilizado en el arranque base inicial).

* Puerto Personalizado: 2027/TCP (puerto no estándar para mitigar escaneos y ataques automatizados de fuerza bruta).

* Reglas de Red: Permiso de ingreso en el firewall al puerto personalizado 2222/TCP de forma permanente.

* Política de SELinux: Inclusión del puerto 2027/TCP dentro de la etiqueta de contexto

## Despliegue y configuración del servicio SSH

1. Se activa el inicio del servicio con el inicio de la máquina con el comando `sudo systemctl enable sshd`
2. Se inicia el servicio con el comando `sudo systemctl start sshd`
3. Por seguridad se cambia el puerto predeterminado por un puerto diferente para esto se sigue los siguientes pasos:
    1. Se realiza una copia de seguridad del archivo de configuración que se encuentra en la ruta `/etc/ssh/sshd_config` para esto se utiliza el comando `sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak`
    2. Se modifica el puerto en el archivo de configuración con el comando `sudo nano /etc/ssh/sshd_config` en este archivo se desmarca la línea del puerto y se cambia el puerto predeterminado (22) por un puerto personalizado por 2027, se guardan los cambios con la combinación Ctrl + O, se presiona Enter para confirmar, y Ctrl + X para salir.

## Aseguramiento Seguridad SELinux/Firewal

1. Se autoriza el nuevo puerto de SSH en el SELinux con el comando `sudo semanage port -a -t ssh_port_t -p tcp 2027`
2. Se agrega de forma permanente el puerto en el firewall con el comando `sudo firewall-cmd --add-port=2027/tcp --permanent`
3. Se recarga la configuración del firewall con el comando `sudo firewall-cmd --reload`

## Pruebas de Aceptación y Troubleshooting
### Conexión mediante SSH
1. Se abre la terminal de MobaxTerm y se selecciona la sesión de SSH
2. Se inicia con la dirección del servidor y las credenciales del usuario
3. Se observa la conexión correcta del servidor SSH
    * <img width="818" height="233" alt="image" src="https://github.com/user-attachments/assets/2fd51c4e-21c3-444f-b893-28a14aca302c" />


### Envío y Descarga de ficheros y directorios mediante SCP 

* **Envío de ficheros**
    * Para el envío de ficheros se usa la siguiente estructura de comnado `scp -P 2027 "logopag.png" helikamel8@192.168.18.164:/home/helikamel8`
        * -P es el puerto a usar; "logopag.png", es el nombre del archivo va entre comillas; se agrega el usuario y su dirección; después de los 2 puntos se agrega la ruta de directorios donde se va a enviar el archivo.

* **Descarga de archivos o ficheros**
    * Para la descarga de ficheros del servidor se usa la siguiente estructura de comando `scp -P 2027 helikamel8@192.168.18.164:/home/helikamel8/"archivo_centos.txt" .`
        * Después del puerto se agrega el usuario y su dirección; se agregan dos puntos y se escribe la ruta del archivo en los directorios del servidor

* Imagen representativa de la práctica
    * <img width="1202" height="216" alt="image" src="https://github.com/user-attachments/assets/1797aaf1-9f30-47de-a5b4-f037efa492ed" />

