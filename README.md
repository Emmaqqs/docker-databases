# Contenedores Docker - MySQL, MongoDB, Oracle, SQL Server y SQLite

Este proyecto contiene la configuración de cinco contenedores Docker:
- **MySQL 8.0**
- **MongoDB (última versión)**
- **Oracle XE 21c**
- **SQL Server 2022**
- **SQLite (con SQLite Web)**

## Requisitos

- Docker instalado
- Docker Compose instalado

## Instrucciones de uso

### 1. Iniciar los contenedores

```bash
docker-compose up -d
```

El parámetro `-d` ejecuta los contenedores en segundo plano.

### 2. Verificar que los contenedores están corriendo

```bash
docker-compose ps
```

### 3. Acceder a los servicios

**MySQL:**
- Host: `localhost`
- Puerto: `3306`
- Usuario: `dbuser`
- Usa las variables de entorno locales para la autenticación.
- Base de datos: `mydb`

Conexión de ejemplo:
```bash
docker exec -it mysql_server mysql -u dbuser -p mydb
```

**MongoDB:**
- Host: `localhost`
- Puerto: `27017`
- Usuario: `admin`
- Usa las variables de entorno locales para la autenticación.
- Base de datos: `mydb`

Conexión de ejemplo:
```bash
docker exec -it mongo_server mongosh
```

**Oracle:**
- Host: `localhost`
- Puerto: `1521`
- Usuario: `system`
- Usa las variables de entorno locales para la autenticación.
- Servicio: `XEPDB1`

Conexión de ejemplo:
```bash
- Usa las variables de entorno locales para la autenticación.
```

**SQLite:**
- Host: `localhost`
- Puerto: `8080` (Interfaz Web)
- Base de datos: `mydb.db` (autocreada en el volumen)

Acceso:
Abre `http://localhost:8080` en tu navegador.

### 4. Ver logs de los contenedores

```bash
docker-compose logs -f
```

### 5. Detener los contenedores

```bash
docker-compose stop
```

### 6. Eliminar los contenedores (conserva los datos)

```bash
docker-compose down
```

### 7. Eliminar todo (contenedores + volúmenes de datos)

```bash
docker-compose down -v
```

## Volúmenes persistentes

Los datos se guardan en volúmenes persistentes:
- `mysql_data`: Datos de MySQL
- `mongo_data`: Datos de MongoDB
- `oracle_data`: Datos de Oracle XE
- `sqlserver_data`: Datos de SQL Server
- `sqlite_data`: Datos de SQLite (archivo .db)

Esto asegura que los datos persistan incluso si detienes los contenedores.

## Variables de entorno

- Usa las variables de entorno locales para la autenticación.

## Red interna

Los contenedores están conectados a una red llamada `databases` que les permite comunicarse entre sí usando sus nombres de servicio.
