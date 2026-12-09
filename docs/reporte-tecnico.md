# Reporte técnico: AWS Multi-Region Infrastructure

**Autor:** Ángel David González Guadarrama  
**Plataforma:** Amazon Web Services  
**Regiones:** Norte de Virginia (`us-east-1`) y Ohio (`us-east-2`)

## 1. Introducción

En este proyecto desarrollé una infraestructura en AWS distribuida en dos regiones: Norte de Virginia y Ohio. La implementación integra redes virtuales, subredes públicas y privadas, tablas de rutas, gateways NAT, grupos de seguridad, servidores EC2 y bases de datos MySQL mediante Amazon RDS.

La distribución regional permite separar los recursos de cada entorno y contar con una instancia principal de base de datos en Norte de Virginia y una réplica en Ohio.

## 2. Objetivo

Diseñar y documentar una infraestructura multirregional en AWS, organizando los recursos de red, servidores y bases de datos para disponer de un entorno principal y otro secundario.

## 3. Distribución de la infraestructura

| Recurso | Norte de Virginia | Ohio |
|---|---|---|
| Región | `us-east-1` | `us-east-2` |
| VPC | `NorteVirginiaP-vpc` | `OhioP-vpc` |
| CIDR IPv4 | `10.0.0.0/18` | `10.11.0.0/18` |
| Instancias EC2 | 4 Windows Server | 4 Ubuntu Server |
| Zonas de disponibilidad | `us-east-1a`, `us-east-1b` | `us-east-2a`, `us-east-2b` |
| Base de datos | MySQL principal | MySQL réplica |

## 4. Redes virtuales y segmentación

### 4.1 VPC de Norte de Virginia

La VPC `NorteVirginiaP-vpc` utiliza el bloque IPv4 `10.0.0.0/18`. Dentro de esta red organicé subredes públicas y privadas distribuidas entre `us-east-1a` y `us-east-1b`. La consola muestra, además, cinco subredes identificadas como `RDS-Pvt-subnet-1` a `RDS-Pvt-subnet-5`, agrupadas mediante `RDS-Pvt-rt`.

| Subred | Tipo | CIDR |
|---|---|---|
| `NorteVirginiaP-subnet-public1-us-east-1a` | Pública | `10.0.10.0/24` |
| `NorteVirginiaP-subnet-public2-us-east-1b` | Pública | `10.0.11.0/24` |
| `NorteVirginiaP-subnet-private1-us-east-1a` | Privada | `10.0.20.0/24` |
| `NorteVirginiaP-subnet-private2-us-east-1b` | Privada | `10.0.21.0/24` |

Las cinco subredes adicionales para RDS se distribuyen en bloques `/25` dentro del direccionamiento de la VPC.

### 4.2 VPC de Ohio

La VPC `OhioP-vpc` utiliza el bloque IPv4 `10.11.0.0/18`. También cuenta con dos subredes públicas y dos privadas, distribuidas entre `us-east-2a` y `us-east-2b`.

| Subred | Tipo | CIDR |
|---|---|---|
| `OhioP-subnet-public1-us-east-2a` | Pública | `10.11.10.0/24` |
| `OhioP-subnet-public2-us-east-2b` | Pública | `10.11.11.0/24` |
| `OhioP-subnet-private1-us-east-2a` | Privada | `10.11.20.0/24` |
| `OhioP-subnet-private2-us-east-2b` | Privada | `10.11.21.0/24` |

Para RDS se creó el grupo de subredes `ohio-rds-subnet-group`, que utiliza las dos subredes privadas de Ohio.

## 5. Tablas de rutas y gateways NAT

En Norte de Virginia se identifican tablas de rutas para las subredes públicas, privadas y las subredes destinadas a RDS. Entre los nombres visibles se encuentran `NorteVirginiaP-rtb-public`, `NorteVirginiaP-rtb-private1-us-east-1a`, `NorteVirginiaP-rtb-private2-us-east-1b` y `RDS-Pvt-rt`.

En Ohio se observan `OhioP-rtb-public`, `OhioP-rtb-private1-us-east-2a` y `OhioP-rtb-private2-us-east-2b`.

También desplegué un NAT Gateway público en cada región. Ambos aparecen en estado `Available`. Esta configuración permite que los recursos privados tengan salida hacia servicios externos cuando sus tablas de rutas dirigen el tráfico hacia el NAT Gateway correspondiente.

## 6. Instancias EC2

La infraestructura incluye ocho instancias EC2, cuatro por región.

### Norte de Virginia

| Instancia | Sistema | Zona de disponibilidad |
|---|---|---|
| `WindowsServer-1` | Windows Server | `us-east-1a` |
| `WindowsServer-2` | Windows Server | `us-east-1b` |
| `WebServerWindows-1` | Windows Server | `us-east-1a` |
| `WebServerWindows-2` | Windows Server | `us-east-1b` |

### Ohio

| Instancia | Sistema | Zona de disponibilidad |
|---|---|---|
| `UbuntuServer` | Ubuntu Server | `us-east-2b` |
| `UbuntuServer (Secondary)` | Ubuntu Server | `us-east-2a` |
| `WebServerLinux-1` | Ubuntu Server | `us-east-2a` |
| `WebServerLinux-2` | Ubuntu Server | `us-east-2b` |

Las instancias se distribuyen entre dos zonas de disponibilidad en cada región para organizar los servidores por función y ubicación.

## 7. Grupos de seguridad

Separé las reglas de acceso según el tipo de servidor y servicio. Las reglas de entrada que se configuraron incluyen: 

| Grupo | Servicio | Protocolo | Puerto | Origen configurado |
|---|---|---|---:|---|
| `WindowsServer-SG` | RDP | TCP | 3389 | IP administrativa individual (`/32`) |
| `WebServer-SG` | HTTP | TCP | 80 | `0.0.0.0/0` |
| `WebServer-SG` | HTTPS | TCP | 443 | `0.0.0.0/0` |
| `LinuxServer-SG` | SSH | TCP | 22 | IP administrativa individual (`/32`) |
| `WebServerLinux-SG` | SSH | TCP | 22 | IP administrativa individual (`/32`) |
| `WebServerLinux-SG` | HTTP | TCP | 80 | `0.0.0.0/0` |
| `rds-ec2-1` | MySQL/Aurora | TCP | 3306 | Grupo de seguridad `ec2-rds-1` |

Con esta separación, la administración remota, el tráfico web y el acceso a la base de datos utilizan reglas específicas.

## 8. Amazon RDS y replicación regional

### 8.1 Instancia principal en Norte de Virginia

La instancia `databasenortevirginiaprivate` está disponible en `us-east-1a` y tiene el rol **Principal**. Su configuración es la siguiente:

| Propiedad | Configuración |
|---|---|
| Motor | MySQL Community `8.4.11` |
| Clase | `db.t4g.micro` |
| CPU y memoria | 2 vCPU y 1 GiB RAM |
| Almacenamiento | 20 GiB SSD `gp2` |
| Cifrado | Habilitado |
| Clave KMS | `aws/rds` |
| Escalado automático | Habilitado |
| Límite máximo de almacenamiento | 1000 GiB |
| Multi-AZ | Deshabilitado |
| Database Insights | Estándar |

### 8.2 Réplica en Ohio

La instancia de Ohio aparece disponible con el rol **Réplica**, en la zona `us-east-2a`. Se utiliza MySQL Community `8.4.11`, clase `db.t4g.micro`, 2 vCPU, 1 GiB RAM y almacenamiento de 20 GiB SSD `gp2`. El cifrado y el escalado automático están habilitados, con límite máximo de 1000 GiB. Multi-AZ se encuentra deshabilitado.

El grupo de subredes `ohio-rds-subnet-group` incluye las subredes privadas `OhioP-subnet-private1-us-east-2a` (`10.11.20.0/24`) y `OhioP-subnet-private2-us-east-2b` (`10.11.21.0/24`).

### 8.3 Funcionamiento de la replicación

La instancia principal recibe las operaciones de escritura y la réplica regional mantiene una copia de los datos mediante replicación asíncrona. Debido a este funcionamiento, puede existir un pequeño retraso entre la confirmación de una escritura en Virginia y su disponibilidad en Ohio.

Si la instancia principal deja de estar disponible y se decide continuar el servicio desde Ohio, el procedimiento consiste en promover la réplica para convertirla en una instancia independiente con capacidad de lectura y escritura. Después se actualiza el endpoint de conexión utilizado por la aplicación para que apunte a la instancia promovida.

## 9. Almacenamiento y respaldos

RDS utiliza almacenamiento SSD `gp2` de 20 GiB en cada región. El cifrado está habilitado mediante la clave administrada `aws/rds` y el escalado automático permite ampliar el almacenamiento hasta 1000 GiB.

Por separado, las instancias EC2 utilizan volúmenes EBS `gp3`. En Norte de Virginia se observan volúmenes de 5 GiB, 10 GiB y 20 GiB; en Ohio se observan volúmenes de 12 GiB, 17 GiB y 27 GiB. Los registros visibles muestran 3000 IOPS y rendimiento de 125 MiB/s.

En la configuración de la instancia principal se muestran copias de seguridad automatizadas con retención de un día e instantáneas disponibles.

## 10. Conclusión

Con este proyecto implementé una infraestructura AWS distribuida en Norte de Virginia y Ohio. La solución integra VPC independientes, segmentación de subredes, tablas de rutas, gateways NAT, grupos de seguridad y ocho servidores EC2 con Windows Server y Ubuntu.

La parte de datos incorpora una instancia MySQL principal en Norte de Virginia y una réplica en Ohio, ambas administradas mediante Amazon RDS. Esta distribución permite mantener los recursos organizados por región y contar con una base de datos secundaria para apoyar la continuidad del servicio.

La arquitectura reúne los componentes principales de una infraestructura multirregional y sirve como base para seguir realizando pruebas de replicación, acceso a los servicios y recuperación ante contingencias.

## 11. Evidencias

Las capturas que acompañan este reporte se encuentran en la carpeta [`evidence/`](../evidence/README.md). Ahí se documentan las VPC, instancias EC2, subredes, tablas de rutas, NAT Gateways, grupos de seguridad, configuración de RDS y volúmenes EBS.
