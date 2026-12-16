# Laboratorio de bases de datos

**Práctica de infraestructura · Docker Compose**

Cinco servicios con volúmenes independientes. Puedes levantar solo el motor que necesites. Los puertos se publican únicamente en la interfaz local.

[Servicios, red y volúmenes](docker-compose.yml) · [Variables de entorno](.env.example)

Esta edición reúne trabajo de varios colaboradores. El historial original se conserva por separado.

## Uso local

Copia .env.example como .env y define contraseñas locales distintas para los seis campos. Usa valores que cumplan las reglas de cada motor. Con Docker Compose instalado, valida la configuración y arranca los servicios que quieras.

| Servicio | Puerto local |
| --- | --- |
| MySQL | 3306 |
| MongoDB | 27017 |
| Oracle XE | 1521 |
| SQL Server | 1433 |
| SQLite Web | 8080 |

```sh
docker compose config --quiet
docker compose up -d mysql mongodb sqlite
docker compose ps
docker compose down
```

Los volúmenes conservan los datos al detener los contenedores. Para Oracle XE y SQL Server, revisa los términos de las imágenes antes de iniciarlas. Este entorno está pensado para desarrollo local.
