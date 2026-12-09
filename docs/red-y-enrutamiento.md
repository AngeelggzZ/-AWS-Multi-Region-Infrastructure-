# Red y enrutamiento

## 1. Diseño de red

La infraestructura está organizada en dos VPC independientes. Norte de Virginia utiliza `10.0.0.0/18` y Ohio utiliza `10.11.0.0/18`. La separación de bloques IPv4 permite mantener un esquema de direccionamiento propio para cada región.

## 2. Norte de Virginia

VPC: `NorteVirginiaP-vpc`  
CIDR: `10.0.0.0/18`

| Subred | Tipo | CIDR | Zona |
|---|---|---|---|
| `NorteVirginiaP-subnet-public1-us-east-1a` | Pública | `10.0.10.0/24` | `us-east-1a` |
| `NorteVirginiaP-subnet-public2-us-east-1b` | Pública | `10.0.11.0/24` | `us-east-1b` |
| `NorteVirginiaP-subnet-private1-us-east-1a` | Privada | `10.0.20.0/24` | `us-east-1a` |
| `NorteVirginiaP-subnet-private2-us-east-1b` | Privada | `10.0.21.0/24` | `us-east-1b` |

También se muestran cinco subredes `RDS-Pvt-subnet-1` a `RDS-Pvt-subnet-5`, con bloques `/25`, agrupadas mediante `RDS-Pvt-rt`.

## 3. Ohio

VPC: `OhioP-vpc`  
CIDR: `10.11.0.0/18`

| Subred | Tipo | CIDR | Zona |
|---|---|---|---|
| `OhioP-subnet-public1-us-east-2a` | Pública | `10.11.10.0/24` | `us-east-2a` |
| `OhioP-subnet-public2-us-east-2b` | Pública | `10.11.11.0/24` | `us-east-2b` |
| `OhioP-subnet-private1-us-east-2a` | Privada | `10.11.20.0/24` | `us-east-2a` |
| `OhioP-subnet-private2-us-east-2b` | Privada | `10.11.21.0/24` | `us-east-2b` |

El grupo de subredes de RDS en Ohio utiliza las dos subredes privadas de la región.

## 4. Tablas de rutas

En Norte de Virginia se identifican tablas para la red pública, las dos subredes privadas y el conjunto de subredes RDS. En Ohio se identifican las tablas pública, privada de `us-east-2a` y privada de `us-east-2b`. Esta organización permite administrar las rutas de acuerdo con el tipo de subred y la función de los recursos.

## 5. NAT Gateways

| Región | Nombre | Tipo | Estado | IP privada |
|---|---|---|---|---|
| Norte de Virginia | `NorteVirginiaP-nat-public...` | Public | `Available` | `10.0.10.12` |
| Ohio | `OhioP-nat-public...` | Public | `Available` | `10.11.10.234` |

Los NAT Gateways permiten que instancias ubicadas en subredes privadas inicien conexiones hacia internet sin necesitar una dirección pública propia, siempre que las tablas de rutas estén configuradas para utilizar el gateway.

## 6. Organización regional

Cada región administra sus propios recursos de red. La VPC de Norte de Virginia contiene los servidores Windows y la base de datos principal. La VPC de Ohio contiene los servidores Ubuntu y la réplica de RDS.
