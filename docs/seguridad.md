# Seguridad de red

## 1. Organización de los grupos de seguridad

Configuré grupos de seguridad distintos para administrar los servidores Windows y Linux, publicar los servidores web y permitir la conexión con MySQL. Las reglas de entrada observadas son las siguientes:

| Grupo | Tipo de tráfico | Protocolo | Puerto | Origen |
|---|---|---|---:|---|
| `WindowsServer-SG` | RDP | TCP | 3389 | IP administrativa `/32` |
| `WebServer-SG` | HTTP | TCP | 80 | `0.0.0.0/0` |
| `WebServer-SG` | HTTPS | TCP | 443 | `0.0.0.0/0` |
| `LinuxServer-SG` | SSH | TCP | 22 | IP administrativa `/32` |
| `WebServerLinux-SG` | SSH | TCP | 22 | IP administrativa `/32` |
| `WebServerLinux-SG` | HTTP | TCP | 80 | `0.0.0.0/0` |
| `rds-ec2-1` | MySQL/Aurora | TCP | 3306 | Grupo `ec2-rds-1` |

## 2. Función de las reglas

- **RDP, puerto 3389:** administración remota de los servidores Windows.
- **SSH, puerto 22:** administración remota de los servidores Ubuntu y Linux.
- **HTTP, puerto 80:** acceso a los servicios web.
- **HTTPS, puerto 443:** acceso web mediante conexión cifrada.
- **MySQL, puerto 3306:** comunicación con las instancias de base de datos.

## 3. Separación de accesos

Las reglas de administración utilizan un origen individual con máscara `/32`, mientras que los puertos web permiten solicitudes desde cualquier dirección IPv4. El acceso a MySQL se realiza mediante referencia a un grupo de seguridad, en lugar de abrir el puerto 3306 a todo internet.

Esta distribución separa el tráfico administrativo del tráfico destinado a los usuarios y de la comunicación entre los servidores y la base de datos.
