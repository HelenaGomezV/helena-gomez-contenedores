# Entrega final — ETL con Airflow y PostgreSQL

## Alumno y repositorio

- **Nombre:** Helena Gómez
- **URL del repositorio:** https://github.com/HelenaGomezV/helena-gomez-contenedores
- **Ubicación del proyecto:** el contenido de `proyecto-airflow/` del enunciado está en la carpeta
  **`proyecto-2-airflow/`** de este repositorio (junto a `proyecto-1-docker/`, de una práctica anterior).
  **Todos los comandos de este README se ejecutan desde `proyecto-2-airflow/`.**

Otros documentos de la entrega:

- [`COMANDOS.md`](./COMANDOS.md): todos los comandos ejecutados, su objetivo y el resultado.
- [`FALLOS.md`](./FALLOS.md): el fallo de configuración inicial (síntoma, diagnóstico, causa, solución y verificación).
- [`evidencias/`](./evidencias/): capturas y salidas de terminal.

## Requisitos

| Herramienta | Versión usada |
|---|---|
| Sistema operativo | macOS 15.7.7 (Apple Silicon, arm64) |
| Docker (Docker Desktop) | 28.3.0 |
| Docker Compose | v2.38.1 |
| Minikube | v1.39.0 (driver `docker`, Kubernetes v1.37.0) |
| kubectl | v1.37.3 |

## Arquitectura

```text
data/productos.csv ──► [airflow: DAG etl_productos] ──► [postgres: base "datos", tabla productos]
                               │
                               └── metadatos de Airflow ──► [postgres: base "airflow"]
```

`docker-compose.yml` define dos servicios:

- **`postgres`** (`postgres:18-alpine`): base de datos. Contiene dos bases:
  - `airflow`: metadatos internos de Airflow (DAGs, ejecuciones, estado de tareas). Se crea con `POSTGRES_DB`.
  - `datos`: resultados de la ETL. La crea `postgres-init/01-crear-base-datos.sql` la primera vez que se inicializa el volumen.
  - Guarda los datos en el **volumen con nombre** `postgres_data` y tiene un **healthcheck** con `pg_isready`.
  - Su puerto 5432 no se publica en el ordenador: solo es accesible desde la red interna de Compose.
- **`airflow`** (`apache/airflow:3.3.1-python3.14`): ejecuta Airflow en modo `standalone` (interfaz web, scheduler,
  triggerer y dag processor en un solo contenedor). Monta `./dags` y `./data` y publica la web en
  `127.0.0.1:8082`. Espera a que `postgres` esté *healthy* (`depends_on: condition: service_healthy`).

Airflow se conecta a PostgreSQL **dos veces**, por motivos distintos:

| Conexión | Variable | Host | Base |
|---|---|---|---|
| Metadatos de Airflow | `AIRFLOW__DATABASE__SQL_ALCHEMY_CONN` | `postgres` | `airflow` |
| Resultados del DAG | `ETL_DB_HOST`, `ETL_DB_NAME`... | `postgres` (corregido, ver abajo) | `datos` |

En la red que crea Compose, cada contenedor encuentra a los demás **por su nombre de servicio**.

## Arrancar el proyecto

```bash
cd proyecto-2-airflow
cp .env.example .env            # y cambiar POSTGRES_PASSWORD por una contraseña local de prueba
docker compose config -q        # valida la sintaxis; sin salida = correcto
docker compose up -d            # crea red, volumen y contenedores
docker compose ps               # postgres: Up (healthy); airflow: Up
docker compose logs --tail=100 airflow
```

1. Abrir Airflow en [http://localhost:8082](http://localhost:8082). No pide credenciales porque
   `AIRFLOW__CORE__SIMPLE_AUTH_MANAGER_ALL_ADMINS` está a `true` (solo aceptable en local).
2. Entrar en **Dags → `etl_productos`** y pulsar **Trigger**.
3. Comprobar que `extraer`, `transformar` y `cargar` terminan en *Success*.

`.env` está excluido de Git (`.gitignore`) y de la imagen de Docker (`.dockerignore`). No se sube.

### El fallo de configuración inicial y cómo lo resolví

En la primera ejecución, `extraer` y `transformar` terminaron bien pero **`cargar` falló** con
`Connection refused` al conectarse a `localhost:5432`. La conexión de metadatos (host `postgres`) sí funcionaba.

Desde dentro del contenedor `airflow` comprobé que `localhost:5432` rechaza la conexión y `postgres:5432` conecta.
La causa es que `ETL_DB_HOST` valía `localhost`: **dentro de un contenedor, `localhost` es el propio
contenedor**, y PostgreSQL está en otro contenedor, al que se llega por su nombre de servicio.

**Solución:** cambiar `ETL_DB_HOST` a `postgres` en `.env`, `.env.example` y en el valor por defecto de
`docker-compose.yml` (`${ETL_DB_HOST:-postgres}`), y recrear el contenedor con `docker compose up -d`.
Tras el cambio, el DAG termina con las tres tareas en verde.

Detalle completo en [`FALLOS.md`](./FALLOS.md). Evidencias: `evidencias/02-dag-fallido.png` y
`evidencias/03-dag-correcto.png`.

## Comprobar la ETL

```bash
docker compose exec postgres psql -U airflow -d datos \
  -c "SELECT id, nombre, precio_con_iva FROM productos ORDER BY id;"
```

El DAG `etl_productos` tiene tres tareas encadenadas (`extraer → transformar → cargar`):

1. **`extraer`**: lee las filas de `/opt/airflow/data/productos.csv`.
2. **`transformar`**: normaliza el nombre (`strip()` quita los espacios y `upper()` lo pasa a mayúsculas)
   y calcula `precio_con_iva = precio × 1,21`, redondeado a 2 decimales.
3. **`cargar`**: se conecta a la base `datos`, crea la tabla `productos` si no existe e **inserta** las filas.

| CSV | PostgreSQL |
|---|---|
| `" teclado "`, 20.00 | `TECLADO`, 24.20 |
| `" raton "`, 10.00 | `RATON`, 12.10 |
| `" pantalla "`, 100.00 | `PANTALLA`, 121.00 |

**Al ejecutar el DAG otra vez, las filas se duplican:** cada ejecución añade 3 filas nuevas, porque `cargar`
hace `INSERT` sin borrar ni comprobar las existentes (el DAG no es idempotente). Tras 3 ejecuciones correctas
la tabla tiene 9 filas.

Evidencia: `evidencias/03-dag-correcto.png` y `evidencias/04-consulta-datos.txt`.

## Persistencia y limpieza

Con 9 filas en la tabla, ejecuté `docker compose down` y después `docker compose up -d`:

- `down` eliminó los contenedores y la red, pero **no** el volumen `proyecto-2-airflow_postgres_data`
  (sigue apareciendo en `docker volume ls`).
- `up -d` creó contenedores nuevos y **reutilizó** el volumen (no aparece `Volume ... Created`).
- La consulta devolvió las **mismas 9 filas**: los datos persisten porque están en el volumen, no en el contenedor.

Evidencia: `evidencias/05-persistencia.txt`.

| Comando | Efecto |
|---|---|
| `docker compose down` | Para y elimina contenedores y red. **Conserva los datos.** |
| `docker compose down -v` | Además **elimina el volumen**: se pierden las bases `airflow` y `datos`. Usar solo al terminar, cuando ya no se necesite la evidencia. |

## Imagen de Docker y Deployment local

### Imagen `airflow-etl:1.0`

El [`Dockerfile`](./Dockerfile) parte de la imagen oficial y copia el DAG y el CSV dentro:

```dockerfile
FROM apache/airflow:3.3.1-python3.14
COPY dags/etl_productos.py /opt/airflow/dags/etl_productos.py
COPY data/productos.csv /opt/airflow/data/productos.csv
```

```bash
docker build -t airflow-etl:1.0 .
docker run --rm --entrypoint ls airflow-etl:1.0 /opt/airflow/dags/etl_productos.py /opt/airflow/data/productos.csv
```

El segundo comando no monta ninguna carpeta y `ls` encuentra los dos archivos: están **dentro de la imagen**.
Gracias a `.dockerignore` (ignora todo salvo el DAG y el CSV), el contexto de construcción fue solo 2,64 kB
y `.env` nunca entra en la imagen. Evidencia: `evidencias/06-imagen.txt`.

### Deployment en Minikube

```bash
minikube start --driver=docker
minikube image load airflow-etl:1.0
kubectl --context=minikube apply -f k8s/airflow-deployment.yaml
kubectl --context=minikube rollout status deployment/airflow-etl --timeout=180s
kubectl --context=minikube get deployment airflow-etl     # READY 1/1
kubectl --context=minikube port-forward deployment/airflow-etl 8083:8080
```

- Minikube tiene su **propio almacén de imágenes** (containerd), separado del Docker del ordenador. Por eso hay que
  cargar la imagen con `minikube image load`; además, el manifiesto usa `imagePullPolicy: Never`.
- El manifiesto [`k8s/airflow-deployment.yaml`](./k8s/airflow-deployment.yaml) crea un Deployment `airflow-etl`
  con **1 réplica** de la imagen `airflow-etl:1.0` y una `readinessProbe` sobre `/api/v2/monitor/health`.
  Usa SQLite interno para los metadatos.
- `port-forward` abre un túnel desde `localhost:8083` (8083 para no chocar con el 8082 de Compose) hasta el
  puerto 8080 del pod. En [http://localhost:8083](http://localhost:8083) aparece `etl_productos`, pausado y sin
  ejecuciones.
- **El DAG no se ejecuta en Kubernetes**: allí no hay PostgreSQL. La ETL solo se ejecuta en Compose.

Evidencias: `evidencias/07-deployment.txt` y `evidencias/08-dag-minikube.png`.

Para retirarlo al terminar: cerrar `port-forward` con `Ctrl+C` y ejecutar

```bash
kubectl --context=minikube delete -f k8s/airflow-deployment.yaml
```

## Conclusiones

- Lo más importante que aprendí es que **cada contenedor tiene su propio `localhost`**. Entre servicios de Compose
  hay que usar el nombre del servicio. `docker compose config -q` no detecta este tipo de fallo, porque la
  sintaxis es correcta: hubo que ejecutar el DAG, leer el log de la tarea y probar la conexión desde dentro del
  contenedor.
- Los datos viven en el **volumen**, no en el contenedor. Por eso sobreviven a `docker compose down`, y por eso
  `down -v` hay que usarlo con cuidado.
- Montar carpetas (Compose) es cómodo para desarrollar. Copiar los archivos en la imagen (`COPY`) la hace
  autocontenida, que es lo que permite usarla en Kubernetes.

**Qué mejoraría:**

- Hacer `cargar` **idempotente** (por ejemplo, vaciar la tabla antes de insertar o usar una clave única con
  `ON CONFLICT`), para que repetir el DAG no duplique filas.
- No dejar `SIMPLE_AUTH_MANAGER_ALL_ADMINS` activado fuera de un entorno local.
- Usar un usuario de base de datos distinto para la ETL, con permisos solo sobre la base `datos`.
