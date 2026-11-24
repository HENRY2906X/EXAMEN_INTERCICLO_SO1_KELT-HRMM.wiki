# Personalización y Configuración del Entorno Base del Servidor Centos

## 01 Arquitectura y Requisitos

### Arquitectura
* Servidor CentOS Stream 10 sin interfaz gráfica 
* Clientes dentro de la misma RED
* Usuarios con permiso de administrador para su configuración

### Requisitos
* Sistema Operativo CentOS Stream 10 ejecuntando los servicios necesarios
* Paquetes necesarios
    * Bind y bind-utils
    * Httpd y httpd-utils
    * Openssh-server
    * Firewall-cmd
* Credenciales de un usuario con shell funcional y activa en el servidor

### Requisitos de RED
* Dirección IP asignada en la RED:
    * 192.168.18.164
* Puertos habilitados en el Firewall
    * 2027/tcp, 
    * Puertos incluidos en los servicios de DNS y HTTP

## 02 Despliegue y Configuración
### Instalación del Servidor y Paquetes requeridos
* Se instala de forma virtualizada el servidor seleccionando la instalación sin interfaz gráfica
* Se seleccionan los paquetes necesarios en su menú de herramientas
* Se configura una cuenta de usuario y se le da permisos de administrador
* Se configura la cuenta de Usuario root y se le asigna una contraseña
* Se termina la instalación y se reinicia la máquina virtual

### Personalización del nombre del host
* Se personaliza el nombre del Servidor con el siguiente proceso
    * Se agrega el nuevo nombre con `sudo hostnamectl set-hostname KHER`
    * Se reinicia el servicio de nombre de host con `sudo systemctl restart systemd-hostnamed`
    * Se recarga la terminal para ver los cambios con `exec bash`

### Activación y despliegue de servicios
* El proceso se detalla en sus respectivas páginas
    * [[DNS|02 DNS]]
    * [[HTTP|03 WEB]]
    * [[SSH SCP|04 SSH SCP]]

## 03 Aseguramiento Seguridad SELinux/Firewall

### Matriz de Puertos Firewall
| Servicio | Puerto | Dirección | Estado Firewall | Comando / Acción |
| :--- | :--- | :--- | :--- | :--- |
| **Servicio Personalizado** | 2027/TCP | Entrada | Permitido (`port=2027/tcp`) | `firewall-cmd --permanent --add-port=2027/tcp` |
| **DNS** | 53/TCP, 53/UDP | Entrada | Permitido (`service=dns`) | `firewall-cmd --permanent --add-service=dns` |
| **HTTP** | 80/TCP | Entrada | Permitido (`service=http`) | `firewall-cmd --permanent --add-service=http` |
| **Recarga de Configuración** | N/A | Local | Aplicado | `firewall-cmd --reload` |

## Matriz de Puertos y Contextos (SELinux)

| Servicio / Recurso | Puerto / Ruta | Tipo SELinux | Comando / Acción |
| :--- | :--- | :--- | :--- |
| **Puerto Personalizado (HTTP)** | 2027/TCP | `http_port_t` | `semanage port -a -t http_port_t -p tcp 2027` |
| **DNS** | 53/TCP, 53/UDP | `dns_port_t` | Permitido por defecto en la política estándar |
| **HTTP** | 80/TCP | `http_port_t` | Permitido por defecto en la política estándar |
| **Conexión de Red (HTTPD)** | Salida / Red | Booleano | `setsebool -P httpd_can_network_connect 1` |

## 04 Pruebas de Aceptación y Troubleshooting
* Demostración de personalización del Servidor 
    * Imagen demostrativa
    * <img width="818" height="512" alt="Screenshot 2026-11-19 215609" src="https://github.com/user-attachments/assets/296ca334-6e86-423e-84ac-fc778a1131f0" />

* Pruebas de aceptación y troubleshooting en sus respectivas páginas
    * [[DNS|https://github.com/HENRY2906X/EXAMEN_INTERCICLO_SO1_KELT-HRMM/wiki/02-DNS#04-pruebas-de-aceptaci%C3%B3n-y-troubleshooting]]
    * [[HTTP|https://github.com/HENRY2906X/EXAMEN_INTERCICLO_SO1_KELT-HRMM/wiki/03-WEB#04-pruebas-de-aceptaci%C3%B3n-y-troubleshooting]]
    * [[SSH SCP|https://github.com/HENRY2906X/EXAMEN_INTERCICLO_SO1_KELT-HRMM/wiki/04-SSH-SCP#pruebas-de-aceptaci%C3%B3n-y-troubleshooting]]
