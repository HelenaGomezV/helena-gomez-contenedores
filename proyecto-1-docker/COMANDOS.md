# Comandos del Proyecto 1

## Fase 1: Primeros pasos con Docker

### Paso 1: Comprobar que Docker funciona

```
$ docker version
Client:
 Version:           28.3.0
 API version:       1.51
 Go version:        go1.24.4
 Git commit:        38b7060
 Built:             Tue Jun 24 15:41:51 2025
 OS/Arch:           darwin/arm64
 Context:           desktop-linux

Server: Docker Desktop 4.43.1 (198352)
 Engine:
  Version:          28.3.0
  API version:      1.51 (minimum version 1.24)
  Go version:       go1.24.4
  Git commit:       265f709
  Built:            Tue Jun 24 15:44:06 2025
  OS/Arch:          linux/arm64
  Experimental:     false
 containerd:
  Version:          1.7.27
  GitCommit:        05044ec0a9a75232cad458027ca83437aae3f4da
 runc:
  Version:          1.2.5
  GitCommit:        v1.2.5-0-g59923ef
 docker-init:
  Version:          0.19.0
  GitCommit:        de40ad0

$ docker run --rm hello-world

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (arm64v8)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/

```

**Explicación:** 
He comprobado con `docker version` qué versión tengo y que Docker está instalado y en marcha, porque aparecen Client y Server. Después he ejecutado `hello-world`: Docker ha creado un contenedor a partir de esa imagen, ha mostrado el mensaje y lo ha borrado al terminar por la opción `--rm`.

### Paso 2: Arrancar PostgreSQL y comprobar que funciona

```
$ docker run -d --name pg-prueba --env-file proyecto-1-docker/.env -p 5433:5432 postgres:16
0297f3d595b063cb61499fdc0d4be278fe65184ec4a829c2df9735d94bf134dd

$ docker ps
CONTAINER ID   IMAGE         STATUS              PORTS                    NAMES
0297f3d595b0   postgres:16   Up About a minute   0.0.0.0:5433->5432/tcp   pg-prueba

$ docker logs --tail 5 pg-prueba
(últimas líneas)
LOG:  database system is ready to accept connections
```

**Explicación:** He arrancado PostgreSQL en segundo plano. La contraseña se lee de `.env` para no escribirla en el comando. `docker ps` muestra que está en marcha y los logs, que acepta conexiones.

### Paso 3: Crear datos y borrar el contenedor, sin volumen con nombre

```
$ docker exec -it pg-prueba psql -U alumno -d pruebas
pruebas=# CREATE TABLE ventas (id INT, producto TEXT);
pruebas=# INSERT INTO ventas VALUES (1, 'teclado');
pruebas=# SELECT * FROM ventas;
 id | producto
----+----------
  1 | teclado

$ docker rm -f pg-prueba
$ docker run -d --name pg-prueba --env-file proyecto-1-docker/.env -p 5433:5432 postgres:16
$ docker exec -it pg-prueba psql -U alumno -d pruebas -c "SELECT * FROM ventas;"
ERROR:  relation "ventas" does not exist
```

**Explicación:** La tabla se perdió porque no existía un volumen con nombre que guardara sus datos. Estaban ligados al primer contenedor y el nuevo empezó vacío.

### Paso 4: Repetir la prueba con un volumen

```
$ docker rm -f pg-prueba
$ docker run -d --name pg-prueba --env-file proyecto-1-docker/.env -p 5433:5432 -v pgdata-prueba:/var/lib/postgresql/data postgres:16
(se crean de nuevo la tabla y el dato)

$ docker rm -f pg-prueba
$ docker run -d --name pg-prueba --env-file proyecto-1-docker/.env -p 5433:5432 -v pgdata-prueba:/var/lib/postgresql/data postgres:16
$ docker exec -it pg-prueba psql -U alumno -d pruebas -c "SELECT * FROM ventas;"
 id | producto
----+----------
  1 | teclado
```

**Explicación:** Esta vez los datos se conservaron porque estaban en el volumen `pgdata-prueba`, que existe aparte del contenedor. Al borrar el contenedor, el volumen permanece y el nuevo se conecta a él.
