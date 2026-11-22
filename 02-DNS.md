# Implementación de servidor DNS
## 01 Arquitectura y Requisitos 
### Arquitectura 
* Servidor Linux CentOS ejecutando el servicio
* Cliente Terminal de administración en la estación cliente utilizando un cliente SSH
* Dirección IP estática asignada al servidor en la interfaz de red
### Requisitos 
* Sistema Operativo base en este proyecto CentOS Stream 10
* Paquetes necesarios:
    * bind
    * bind-utils
    * Firewall-cmd
* Credenciales de un usuario con shell funcional y activa en el servidor
### Requisitos de RED
* Direccionamiento IP:
    * IP del Servidor DNS: 192.168.18.164/24 (Interfaz enp0s3).
    * Red / Subred: 192.168.18.0/24 (Zona inversa: 18.168.192.in-addr.arpa).
    * Registros a resolver: Servidor principal (ns1.kher.edu / kher.kher.edu) y alias para el servicio SSH (ssh.kher.edu) apuntando a 192.168.18.164.
* Puertos utilizados:
    * 53/UDP: Consultas DNS estándar.
    * 53/TCP: Transferencias de zona y consultas de gran tamaño.

## 02 Despliegue y configuración
### Despliegue
1. Creación de copias de seguridad de archivos de configuración
    1. Se genera una copia de seguridad de los archivos de configuración con el siguiente comando:
        1. `sudo cp /etc/named.conf /etc/named.conf.bak`
2. Edición de archivo de configuración agregando la IP del servidor en nuestra red
    1. Se configura con el siguiente comando: `sudo nano /etc/named.conf`
    2. Se agrega nuestra ip y dominio en los bloques correspondientes:
        1. El bloque quedaría así con la IP del servidor
        ```text
        options {
            listen-on port 53 { 127.0.0.1; 192.168.18.164; };
            listen-on-v6 port 53 { ::1; };
            directory "/var/named";
            dump-file "/var/named/data/cache_dump.db";
            statistics-file "/var/named/data/named_stats.txt";
            memstatistics-file "/var/named/data/named_mem_stats.txt";
            secroots-file "/var/named/data/named.secroots";
            recursing-file "/var/named/data/named.recursing";
            allow-query { localhost; 192.168.18.0/24; };

            recursion yes;
            dnssec-validation auto;

            managed-keys-directory "/var/named/dynamic";
            geoip-directory "/usr/share/GeoIP";

            pid-file "/run/named/named.pid";
            session-keyfile "/run/named/session.key";

            include "/etc/crypto-policies/back-ends/bind.config";
        };
    3. Se agrega al final del archivo las rutas para los archivos de zona directa e inversa
        1. El codigo a ecribir al final del archivo es:
        ```text
        zone "kher.edu" IN {
        type master;
        file "kher.edu.fwd";
        allow-update { none; };
        };

        zone "18.168.192.in-addr.arpa" IN {
        type master;
        file "kher.edu.rev";
        allow-update { none; };
        };
3. Creación de la Zona Directa (`/var/named/kher.edu.fwd`):
    1. Crear el archivo con `sudo nano /var/named/kher.edu.fwd`
        1. Escribir el bloque con nuestro dominio añadido:
        ```text
        $TTL 86400
        @   IN  SOA     ns1.kher.edu. admin.kher.edu. (
                        2026111901  ; Serial
                        3600        ; Refresh
                        1800        ; Retry
                        604800      ; Expire
                        86400 )     ; Minimum TTL

        ; Servidores de nombres
        @       IN  NS      ns1.kher.edu.

        ; Registros A (Nombre -> IP)
        ns1     IN  A       192.168.18.164
        kher    IN  A       192.168.18.164

        ; Alias CNAME para el servicio SSH
        ssh     IN  CNAME   kher.kher.edu.
4. Creación de la Zona Inversa (`/var/named/kher.edu.rev`):
    1. Crear el archivo con `sudo nano /var/named/kher.edu.rev`
        1. Escribir el bloque con el dominio añadido y los alias para nuestros servicios activos
        ```text
       $TTL 86400
       @   IN  SOA     ns1.kher.edu. admin.kher.edu. (
                       2026112001  ; Serial
                       3600        ; Refresh
                       1800        ; Retry
                       604800      ; Expire
                       86400 )     ; Minimum TTL

       ; Servidores de nombres
       @       IN  NS      ns1.kher.edu.

       ; Registros PTR (Último octeto de 192.168.18.164 -> Nombre)
       164     IN  PTR     ns1.kher.edu.
       164     IN  PTR     KHER.kher.edu.
       164     IN  PTR     ssh.kher.edu.
5. Asignación de permisos y validación de sintaxis
    1. Se otorgan los permisos necesarios para que el demonio `named` pueda ejecutarse correctamente
        1. Este comando `sudo chown root:named /var/named/kher.edu.fwd /var/named/kher.edu.rev` cambia el grupo propietario del archivo.
        2. Este comando `sudo chmod 640 /var/named/kher.edu.fwd /var/named/kher.edu.rev` permite cmbiar los permisos del usuario proncipl del servidor.
6. Puesta en marcha del servidor
    1. Se activa el servicio DNS para iniciar con el servidor, para esto se usa el comando `sudo systemctl enable named`
    2. Se inicia el servicio con el comando `sudo systemctl satart naed`

## 03 seguramiento Seguridad SELinux/Firewall
### Firewall
1. Se agrega el servicio en la reglas del firewall, esto habilita automáticamente los puertos 53 /tcp y 53/udp
    1. `sudo firewall-cmd --add-service=dns --permanent`
    2. `sudo firewall-cm --reload`

### SELINUX
1. Restaura los contextos de seguridad `named_zone_t` en los archivos nuevos de `/var/named/` y verifica el estado de SELinux:
    1. `sudo restorecon -Rv /var/named/`
    2. Verificar que los archivos cuenten con el contexto correcto `ls -Z /var/named/kher.edu.*`

## 04 Pruebas de Aceptación y Troubleshooting
### Conexión cliente servidor 
1. Conexión exitosa entre cliente (windows) y servidor (Centos)
    1. Conexión y detección activa del servidor DNS con el comando `nslookp` en Windows PowerShell
        * <img width="507" height="242" alt="image" src="https://github.com/user-attachments/assets/5ed3a407-48a2-4794-a637-0d3c0ed241cb" />
    2. Conexión exitosa mediante [[http|03 WEB]] enlazado desde el dominio `kher.kher.edu`
        * <img width="1867" height="775" alt="image" src="https://github.com/user-attachments/assets/8d6a2bd4-931c-4a48-b73a-d0f27d59c0d9" />
    3. Conexión correcta por [[SSH|04 SSH SCP]] usando el dominio `ssh.kher.edu`
        * <img width="818" height="233" alt="image" src="https://github.com/user-attachments/assets/3ea7925e-873b-48bb-a5cf-af8cd083b40d" />
    4. Envío y descarga de archivos mediante [[SCP|04 SSH SCP]] usando el mismo dominio `ssh.kher.edu`
        * <img width="1202" height="216" alt="image" src="https://github.com/user-attachments/assets/d83a03d6-d86c-4ebe-9aac-45417510a24a" />

### Contingencia ante posibles errores
* Fallo de resolución desde el cliente externo (`No such host is known`):
    * Causa: El adaptador de red del cliente aún apuntaba al servidor DNS del router externo en lugar del servidor DNS local `192.168.18.164`, además de mantener registros en la caché DNS local.
    * Solución: Se asignó `192.168.18.164` como servidor DNS preferido en las propiedades IPv4 del cliente y se vació la caché local ejecutando `ipconfig /flushdns` en una consola con privilegios de administrador, logrando resolver el dominio y establecer la sesión SSH.