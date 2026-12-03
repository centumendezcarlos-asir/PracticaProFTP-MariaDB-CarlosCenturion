# Práctica ProFTPD + MariaDB en AWS

Configuración de un servidor FTP con ProFTPD y autenticación de usuarios virtuales mediante MariaDB, desplegado en dos instancias Ubuntu Server 24.04 de AWS EC2.

## Estructura

- `FTP/proftpd.conf`: configuración principal de ProFTPD.
- `FTP/modules.conf`: módulos de ProFTPD habilitados (SQL, MySQL y TLS).
- `FTP/sql.conf`: conexión de ProFTPD con MariaDB.
- `FTP/tls.conf`: configuración de FTPS.
- `MariaDB/50-server.cnf`: configuración del servicio MariaDB.
- `MariaDB/ftpdb.sql`: exportación de la estructura de la base de datos `ftpdb`.

## Direccionamiento utilizado

- FTP-SERVER: IP privada `172.31.44.235`; IP pública `100.31.250.24`.
- DB-SERVER: IP privada `172.31.44.13`.

Si las IP públicas cambian al detener/iniciar las instancias, actualiza `MasqueradeAddress` en `FTP/proftpd.conf`. La IP privada de DB debe coincidir con `SQLConnectInfo` y `bind-address`.

## Funcionalidades configuradas

- Acceso anónimo de solo lectura.
- Modo pasivo, puertos TCP `49152-65534`.
- Usuarios virtuales autenticados contra MariaDB.
- Enjaulamiento mediante `DefaultRoot ~`.
- FTPS mediante TLS.
- Registro de inicios de sesión en MariaDB.

## Seguridad

`FTP/sql.conf` contiene el parámetro de conexión a MariaDB. En esta copia, la contraseña aparece como `CAMBIA_ESTA_CLAVE`, que es un marcador y debe sustituirse por la contraseña real únicamente en el servidor.

No publiques contraseñas reales, claves privadas TLS (`*.key`), claves PEM de AWS, tokens ni credenciales. La clave privada del certificado FTPS no se incluye en este repositorio.

## Importante sobre ftpdb.sql

El volcado contiene `DROP TABLE IF EXISTS ftpusers` y `CREATE TABLE`. Importarlo sobre una base de datos existente puede eliminar la tabla y los usuarios que contiene. Úsalo solo para inicializar/restaurar la estructura cuando corresponda.

## Puertos de red

- TCP 21: control FTP/FTPS.
- TCP 49152-65534: datos en modo pasivo.
- TCP 3306: MariaDB, limitado al servidor FTP.
- TCP 22: administración SSH, restringida a la IP del administrador.
