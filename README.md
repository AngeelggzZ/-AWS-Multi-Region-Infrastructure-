# AWS Multi-Region Infrastructure

**Proyecto de infraestructura en Amazon Web Services (AWS)**

**Autor:** Ángel David González Guadarrama  
**Regiones:** Norte de Virginia (`us-east-1`) y Ohio (`us-east-2`)

## Descripción

En este proyecto construí una infraestructura distribuida en dos regiones de AWS. Organicé los recursos en una VPC para Norte de Virginia y otra para Ohio, separé las subredes públicas y privadas, configuré tablas de rutas y gateways NAT, y preparé grupos de seguridad para administrar los servidores, publicar los servicios web y permitir el acceso a MySQL.

También incorporé Amazon RDS con MySQL: una instancia principal en Norte de Virginia y una réplica en Ohio. De esta manera, el proyecto integra recursos de red, cómputo, almacenamiento y bases de datos dentro de una arquitectura multirregional.

## Arquitectura general

| Componente | Norte de Virginia (`us-east-1`) | Ohio (`us-east-2`) |
|---|---|---|
| VPC | `NorteVirginiaP-vpc` | `OhioP-vpc` |
| CIDR de la VPC | `10.0.0.0/18` | `10.11.0.0/18` |
| Subredes de aplicación | 2 públicas y 2 privadas | 2 públicas y 2 privadas |
| Subredes RDS | 5 subredes privadas identificadas | Grupo RDS con 2 subredes privadas |
| NAT Gateway | 1, estado `Available` | 1, estado `Available` |
| Servidores EC2 | 4 Windows Server | 4 Ubuntu Server |
| Base de datos | MySQL principal | MySQL réplica |

## Distribución de servidores

En Norte de Virginia se encuentran las instancias `WindowsServer-1`, `WindowsServer-2`, `WebServerWindows-1` y `WebServerWindows-2`. En Ohio se encuentran `UbuntuServer`, `UbuntuServer (Secondary)`, `WebServerLinux-1` y `WebServerLinux-2`. Los servidores están distribuidos entre las zonas de disponibilidad `us-east-1a`, `us-east-1b`, `us-east-2a` y `us-east-2b`.

## Bases de datos

La instancia principal de RDS se identifica como `databasenortevirginiaprivate` y está desplegada en Norte de Virginia. La réplica regional se encuentra en Ohio y aparece con el identificador `ohio-rds-subnet-group`. Ambas utilizan MySQL Community 8.4.11, clase `db.t4g.micro` y almacenamiento de 20 GiB SSD de uso general `gp2`, con cifrado habilitado y escalado automático de almacenamiento.

La replicación permite mantener una copia de los datos en Ohio. La réplica de lectura recibe los cambios de forma asíncrona, por lo que puede existir un intervalo entre una escritura en la instancia principal y su reflejo en la región secundaria. Para utilizar Ohio como principal ante una contingencia, se realiza la promoción de la réplica y se actualiza el endpoint de conexión de la aplicación.

## Seguridad y conectividad

Configuré grupos de seguridad separados para Windows, Linux, servidores web y RDS. RDP (`3389`) y SSH (`22`) se utilizan para administración remota; HTTP (`80`) y HTTPS (`443`) permiten el acceso web; MySQL (`3306`) se limita al grupo de seguridad autorizado para la conexión con RDS.

Las VPC de las dos regiones mantienen direccionamientos privados diferentes. Los gateways NAT proporcionan salida a internet a los recursos de subredes privadas cuando las tablas de rutas los utilizan.

## Estructura del repositorio

```text
AWS-Multi-Region-Infrastructure/
├── README.md
├── .gitignore
├── docs/
│   ├── reporte-tecnico.md
│   ├── red-y-enrutamiento.md
│   ├── seguridad.md
│   ├── rds-y-replicacion.md
│   └── almacenamiento-y-respaldos.md
├── diagrams/
│   └── arquitectura-multirregional.mmd
└── evidence/
    ├── 01-vpc-norte-virginia.png
    ├── ...
    └── 21-volumenes-ebs-ohio.png
```

## Documentación

- [Reporte técnico](docs/reporte-tecnico.md)
- [Red y enrutamiento](docs/red-y-enrutamiento.md)
- [Grupos de seguridad](docs/seguridad.md)
- [RDS y replicación](docs/rds-y-replicacion.md)
- [Almacenamiento y respaldos](docs/almacenamiento-y-respaldos.md)
- [Diagrama de arquitectura](diagrams/arquitectura-multirregional.mmd)
- [Índice de evidencias](evidence/README.md)

## Evidencias

La carpeta `evidence/` reúne las capturas de la consola de AWS utilizadas para documentar las VPC, instancias EC2, subredes, tablas de rutas, NAT Gateways, grupos de seguridad, instancias RDS y volúmenes EBS.

## Objetivo del proyecto

El objetivo es contar con una infraestructura organizada en dos regiones, con servicios web y bases de datos distribuidos, de modo que la región de Ohio pueda funcionar como entorno secundario y apoyar la continuidad del servicio cuando sea necesario.
