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

* Puerto Personalizado: 2222/TCP (puerto no estándar para mitigar escaneos y ataques automatizados de fuerza bruta).

* Reglas de Red: Permiso de ingreso en el firewall al puerto personalizado 2222/TCP de forma permanente.

* Política de SELinux: Inclusión del puerto 2222/TCP dentro de la etiqueta de contexto

## Despliegue y configuración del servicio SSH

1. Se activa el inicio del servicio con el inicio de la máquina con el comando `sudo systemctl enable sshd`
2. Se inicia el servicio con el comando `sudo systemctl start sshd`
3. Por seguridad se cambia el puerto predeterminado por un puerto diferente para esto se sigue los siguientes pasos:
    1. Se realiza una copia de seguridad del archivo de configuración que se encuentra en la ruta `/etc/ssh/sshd_config` para esto se utiliza el comando `sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak`
    2. Se modifica el puerto en el archivo de configuración con el comando `sudo nano /etc/ssh/sshd_config` en este archivo se desmarca la línea del puerto y se cambia el puerto predeterminado (22) por un puerto personalizado por ejemplo 2222, se guardan los cambios con la combinación Ctrl + O, se presiona Enter para confirmar, y Ctrl + X para salir.

## Aseguramiento Seguridad SELinux/Firewal

1. Se autoriza el nuevo puerto de SSH en el SELinux con el comando `sudo semanage port -a -t ssh_port_t -p tcp 2222`
2. Se agrega de forma permanente el puerto en el firewall con el comando `sudo firewall-cmd --add-port=2222/tcp --permanent`
3. Se recarga la configuración del firewall con el comando `sudo firewall-cmd --reload`

## Pruebas de Aceptación y Troubleshooting