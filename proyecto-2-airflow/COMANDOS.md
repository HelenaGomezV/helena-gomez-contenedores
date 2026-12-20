# Comandos y resultados

Todos los comandos se ejecutan desde la carpeta `proyecto-2-airflow/`.

| Fase | Comando o acción | Qué quería comprobar | Resultado observado |
|---|---|---|---|
| 1. Preparar | `cp -R .../proyecto-airflow/. proyecto-2-airflow/` | Copiar el proyecto del enunciado a mi repositorio, en su propia carpeta. | Carpeta `proyecto-2-airflow/` creada con todos los archivos, incluidos los ocultos (`.env.example`, `.gitignore`, `.dockerignore`). |
| 1. Preparar | `cp .env.example .env` y editar `POSTGRES_PASSWORD` | Crear la configuración local con una contraseña de prueba propia. | `.env` creado. La contraseña no se documenta aquí. |
| 1. Preparar | `git check-ignore -v .env` | Que `.env` no se suba a GitHub. | `proyecto-2-airflow/.gitignore:1:.env  .env` → Git lo ignora por la línea 1 del `.gitignore`. |
| 2. Revisar Compose | `docker compose config -q` | Que la sintaxis de `docker-compose.yml` y `.env` es válida. | Sin salida → sintaxis correcta. (No detecta errores de configuración lógica.) |
| 2. Revisar Compose | Lectura de `docker-compose.yml` | Identificar servicios y conexiones. | 2 servicios: `postgres` (bases `airflow` de metadatos y `datos` de resultados; volumen `postgres_data`; healthcheck `pg_isready`) y `airflow` (`standalone`, puerto `8082`). Metadatos con host `postgres`; DAG con `ETL_DB_HOST` = `localhost`. |
| 3. Arrancar | `docker compose up -d` | Crear y arrancar los servicios en segundo plano. | Se crean la red `proyecto-2-airflow_default` y el volumen `proyecto-2-airflow_postgres_data`. `postgres` → `Healthy`, después `airflow` → `Started`. |
| 3. Arrancar | `docker compose ps` | Estado y puertos de los contenedores. | `airflow`: `Up`, `127.0.0.1:8082->8080/tcp`. `postgres`: `Up (healthy)`, `5432/tcp` (no publicado en el Mac). |
| 3. Arrancar | `docker compose logs --tail=100 airflow` | Errores de arranque y conexión a metadatos. | Sin errores; solo avisos (`warning`) internos. `Airflow database tables created` → la conexión a la base de metadatos funciona. |
| 3. Arrancar | Abrir `http://localhost:8082` | Acceso a la interfaz de Airflow. | Interfaz accesible sin login. `Active Dags: 1`. Health: MetaDatabase, Scheduler, Triggerer y Dag Processor en verde. Evidencia: `evidencias/01-airflow-inicio.png`. |
| 3. Ejecutar DAG | Trigger manual de `etl_productos` | Que las tres tareas terminan bien. | **Falla.** `extraer` y `transformar`: Success. `cargar`: Failed. Evidencia: `evidencias/02-dag-fallido.png`. Ver `FALLOS.md`. |
| 3. Diagnóstico | Logs de la tarea `cargar` en la interfaz | Motivo del fallo. | `OperationalError: connection to server at "localhost" (127.0.0.1), port 5432 failed: Connection refused`. |
| 3. Diagnóstico | `docker compose exec airflow python -c "import socket; socket.create_connection(('localhost', 5432), timeout=3); print('localhost: CONECTA')"` | Si desde dentro del contenedor `airflow` hay un PostgreSQL en `localhost`. | `ConnectionRefusedError: [Errno 111] Connection refused`. |
| 3. Diagnóstico | `docker compose exec airflow python -c "import socket; socket.create_connection(('postgres', 5432), timeout=3); print('postgres: CONECTA')"` | Si desde dentro de `airflow` se llega a PostgreSQL por su nombre de servicio. | `postgres: CONECTA`. |
| 2. Corrección | Cambiar `localhost` por `postgres` en `ETL_DB_HOST` de `.env`, `.env.example` y en el valor por defecto `${ETL_DB_HOST:-postgres}` de `docker-compose.yml` | Que el DAG se conecte a PostgreSQL por su nombre de servicio. | Tres líneas cambiadas. `git diff --stat`: 1 línea en `.env.example` y 1 en `docker-compose.yml`; `.env` no aparece porque está ignorado. |
| 2. Corrección | `docker compose config -q` | Que la configuración sigue siendo válida tras el cambio. | Sin salida → correcta. |
| 2. Corrección | `docker compose up -d` | Recrear `airflow` con la variable nueva (las variables de entorno se leen al crear el contenedor). | `postgres`: `Healthy` (no se toca, ni su volumen). `airflow`: `Started` (recreado). |
| 2. Corrección | `docker compose exec airflow printenv ETL_DB_HOST` | Que el contenedor en marcha usa el valor corregido. | `postgres`. |
| 3. Ejecutar DAG | Trigger manual de `etl_productos` (tras la corrección) | Que las tres tareas terminan bien. | DAG en **Success**: `extraer`, `transformar` y `cargar` en Success, 1 intento cada una, duración total 3,8 s. En la cuadrícula se ven las dos ejecuciones: la primera con `cargar` en rojo y la segunda toda en verde. Evidencia: `evidencias/03-dag-correcto.png`. |
| 3. Ejecutar DAG | Log de la tarea `cargar` (ejecución de las 18:09 UTC) en la interfaz | Confirmar cuántas filas cargó. | `INFO - ETL completada: 3 filas insertadas.` y `Done. Returned value was: None`. |
| 4. Verificar datos | `docker compose exec postgres psql -U airflow -d datos -c "SELECT id, nombre, precio_con_iva FROM productos ORDER BY id;"` | Que los nombres están normalizados y los precios llevan el 21 % de IVA. | 3 filas: `1 TECLADO 24.20`, `2 RATON 12.10`, `3 PANTALLA 121.00`. Nombres sin espacios y en mayúsculas (CSV: `" teclado "`, `" raton "`, `" pantalla "`). Precios correctos: 20,00 × 1,21 = 24,20; 10,00 × 1,21 = 12,10; 100,00 × 1,21 = 121,00. |
| 4. Repetir DAG | `docker compose exec airflow airflow dags trigger etl_productos` (desde la terminal) y un Trigger desde la interfaz | Qué pasa con el número de filas al ejecutar el DAG otra vez. | Dos ejecuciones nuevas (18:13:22 y 18:13:30 UTC), ambas `success`. Log de `cargar` de la de las 18:13:30: `INFO - ETL completada: 3 filas insertadas.` |
| 4. Repetir DAG | `docker compose exec airflow airflow dags list-runs etl_productos` | Cuántas ejecuciones hay registradas. | 4 ejecuciones: 1 `failed` (antes de la corrección) y 3 `success`. |
| 4. Repetir DAG | `docker compose exec postgres psql -U airflow -d datos -c "SELECT id, nombre, precio_con_iva FROM productos ORDER BY id;"` | Número de filas tras repetir. | **9 filas**: los mismos 3 productos repetidos 3 veces (ids 1-3, 4-6, 7-9). Cada ejecución correcta **añade** 3 filas porque `cargar` hace `INSERT` sin borrar ni comprobar las que ya existen: el DAG no es idempotente y genera duplicados. |
| 5. Persistencia | Número de filas antes de reiniciar | Punto de partida para comparar. | **9 filas** en `productos`. |
| 5. Persistencia | `docker compose down` (sin `-v`) | Eliminar contenedores y red, conservando el volumen. | `Container ...-airflow-1 Removed`, `Container ...-postgres-1 Removed`, `Network proyecto-2-airflow_default Removed`. El volumen **no** aparece en la lista: no se ha borrado. |
| 5. Persistencia | `docker volume ls` | Que el volumen sigue existiendo sin contenedores. | Aparece `local     proyecto-2-airflow_postgres_data`. |
| 5. Persistencia | `docker compose up -d` | Crear contenedores nuevos reutilizando el volumen. | `Network ... Created`, `postgres-1 Healthy`, `airflow-1 Started`. **No** aparece `Volume ... Created`: se reutiliza el volumen existente. |
| 5. Persistencia | `docker compose exec postgres psql -U airflow -d datos -c "SELECT id, nombre, precio_con_iva FROM productos ORDER BY id;"` | Que los datos siguen tras `down` + `up -d`. | **9 filas**, las mismas que antes de reiniciar (ids 1-9). Los datos persisten porque están en el volumen con nombre `postgres_data`, no dentro del contenedor. |

Registra los comandos principales en orden. Incluye la ejecución del DAG, la
consulta a PostgreSQL, la prueba de persistencia, la construcción de la imagen
y la comprobación del Deployment. No pegues contraseñas ni tokens.
