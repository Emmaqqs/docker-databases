# Laboratorio de bases de datos con Docker Compose

Para practicar una consulta en MySQL, comparar el mismo conjunto de datos en MongoDB o inspeccionar un archivo SQLite desde el navegador. Un solo [archivo de Compose](docker-compose.yml) reúne los servicios y permite iniciar únicamente los que vas a usar.

## Primera sesión

Copia [.env.example](.env.example) a `.env` y completa las seis contraseñas con valores locales distintos. Compose valida todas las variables obligatorias al leer el archivo, incluso si solo vas a iniciar algunos servicios.

```sh
docker compose config --quiet
docker compose up -d mysql mongodb sqlite
docker compose ps
```

Espera a que MySQL y MongoDB pasen sus comprobaciones de salud. Abre [SQLite Web](http://127.0.0.1:8080/) o conecta tu cliente de bases de datos a `127.0.0.1` con el puerto correspondiente.

| Servicio de Compose | Imagen o motor | Puerto local | Punto de partida |
| --- | --- | --- | --- |
| `mysql` | MySQL 8.0.36 | 3306 | Base `mydb`, usuario `dbuser` |
| `mongodb` | MongoDB 7 | 27017 | Usuario `admin`, autenticación en `admin` |
| `oracle` | Oracle XE 21 | 1521 | Servicio `XEPDB1`, usuario `appuser` |
| `sqlserver` | SQL Server 2022 | 1433 | Usuario `sa` |
| `sqlite` | SQLite Web | 8080 | Archivo `mydb.db` |

Revisa las condiciones de las imágenes antes de iniciar Oracle XE o SQL Server. El archivo configura la aceptación de la licencia de SQL Server. Los puertos se vinculan a la interfaz local y los contenedores comparten la red `databases`.

## Comprobar la persistencia

Crea una tabla de prueba en SQLite Web y añade una fila. Detén el entorno y vuelve a iniciar solo SQLite.

```sh
docker compose down
docker compose up -d sqlite
```

Al abrir la tabla de nuevo, la fila debería seguir ahí. Cada servicio tiene su propio volumen. El comando `down` utilizado arriba conserva esos volúmenes. Para cerrar la sesión ejecuta otra vez `docker compose down`.

<details>
<summary>English overview</summary>

Run MySQL, MongoDB, Oracle XE, SQL Server or SQLite Web locally with Docker Compose. Each service has its own volume and binds to localhost. Fill in all six required variables before starting a subset of services. The example above checks whether a SQLite row survives container recreation.

</details>
