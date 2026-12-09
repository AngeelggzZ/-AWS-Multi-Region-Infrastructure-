# Almacenamiento y respaldos

## 1. Almacenamiento de Amazon RDS

Las instancias RDS de Norte de Virginia y Ohio utilizan almacenamiento SSD de uso general `gp2` con una capacidad inicial de 20 GiB. En ambas se encuentra habilitado el cifrado mediante la clave administrada `aws/rds` y el escalado automático de almacenamiento, con un umbral máximo de 1000 GiB.

## 2. Volúmenes EBS de EC2

Los servidores EC2 utilizan volúmenes EBS de tipo `gp3`. En las listas de la consola se observan los siguientes tamaños:

### Norte de Virginia

| Tamaños visibles | Tipo | IOPS | Rendimiento |
|---|---|---:|---:|
| 5 GiB, 10 GiB y 20 GiB | `gp3` | 3000 | 125 MiB/s |

Los volúmenes están distribuidos entre `us-east-1a` y `us-east-1b`.

### Ohio

| Tamaños visibles | Tipo | IOPS | Rendimiento |
|---|---|---:|---:|
| 12 GiB, 17 GiB y 27 GiB | `gp3` | 3000 | 125 MiB/s |

Los volúmenes están distribuidos entre `us-east-2a` y `us-east-2b`.

## 3. Respaldos

La configuración de la instancia principal muestra copias de seguridad automatizadas habilitadas, con un periodo de retención de un día, además de instantáneas disponibles. Las copias de seguridad permiten recuperar información ante errores operativos o cambios no deseados.

## 4. Diferencia entre EBS y RDS

EBS proporciona volúmenes de almacenamiento en bloque que se asocian a instancias EC2. RDS administra su propio almacenamiento para las bases de datos. Por ello, los volúmenes EBS que aparecen en la consola EC2 corresponden a los servidores y no representan el almacenamiento de las instancias RDS.
