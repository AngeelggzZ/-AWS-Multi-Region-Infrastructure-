# Amazon RDS y replicación regional

## 1. Base de datos principal

La instancia `databasenortevirginiaprivate` se encuentra en Norte de Virginia (`us-east-1a`) y tiene el rol **Principal**. Utiliza MySQL Community 8.4.11 y clase `db.t4g.micro`.

| Propiedad | Valor |
|---|---|
| Clase | `db.t4g.micro` |
| CPU / RAM | 2 vCPU / 1 GiB |
| Almacenamiento | 20 GiB SSD `gp2` |
| Cifrado | Habilitado |
| Clave KMS | `aws/rds` |
| Escalado automático | Habilitado |
| Almacenamiento máximo | 1000 GiB |
| Multi-AZ | No |
| Database Insights | Estándar |

## 2. Réplica regional en Ohio

En Ohio (`us-east-2a`) se encuentra la instancia con rol **Réplica**, identificada en la consola como `ohio-rds-subnet-group`. Utiliza MySQL Community 8.4.11 y clase `db.t4g.micro`. Su almacenamiento es de 20 GiB SSD `gp2`, con cifrado habilitado y escalado automático hasta 1000 GiB.

El grupo de subredes `ohio-rds-subnet-group` incluye las siguientes subredes privadas:

| Subred | Zona | CIDR |
|---|---|---|
| `OhioP-subnet-private1-us-east-2a` | `us-east-2a` | `10.11.20.0/24` |
| `OhioP-subnet-private2-us-east-2b` | `us-east-2b` | `10.11.21.0/24` |

## 3. Cómo trabaja la replicación

La instancia principal de Virginia recibe las operaciones de escritura. RDS mantiene la réplica de Ohio actualizada mediante replicación asíncrona. Esto significa que los cambios se transmiten a la región secundaria después de confirmarse en el origen y puede existir un pequeño retraso antes de que aparezcan en la réplica.

La réplica está destinada a mantener una copia de la información y puede utilizarse como punto de recuperación regional.

## 4. Promoción de la réplica

Cuando se requiere continuar el servicio desde Ohio, el procedimiento de cambio consiste en: 

1. Revisar que la réplica esté disponible.
2. Ingresar a la instancia de réplica desde la consola de Amazon RDS.
3. Ejecutar la acción **Promover réplica de lectura**.
4. Esperar a que RDS complete la promoción y la instancia quede disponible como base independiente.
5. Actualizar el endpoint de conexión en la aplicación o servidor web para utilizar la instancia de Ohio.
6. Realizar una consulta y una operación de escritura para comprobar la conexión.

Después de la promoción, la instancia de Ohio pasa a aceptar operaciones de lectura y escritura como base independiente. La replicación desde la antigua instancia principal deja de funcionar como antes; para regresar a una arquitectura con réplica se debe configurar nuevamente la relación de replicación.

## 5. Conexión de seguridad

La regla de entrada de RDS utiliza el puerto TCP `3306` para MySQL/Aurora y hace referencia al grupo de seguridad `ec2-rds-1`. De esta manera, el acceso a la base de datos se vincula a los recursos autorizados mediante grupos de seguridad.
