---
title: "Curso exprés de Docker"
weight: 5
bookCollapseSection: false
bookToc: true
---

# Curso exprés de Docker (desde cero)

Un recorrido corto y práctico para **empezar con Docker sin saber nada**. En poco más de una hora pasarás de no haber tocado un contenedor a levantar una pequeña aplicación de varios servicios. Cada lección tiene una explicación breve, órdenes que puedes copiar y una comprobación para saber que vas bien.

> [!TIP]
> **Desde cero.** Un **contenedor** es tu aplicación metida en una caja con todo lo que necesita para funcionar, de modo que arranca igual en tu portátil que en un servidor. Una **imagen** es la caja cerrada (la plantilla) y el **contenedor** es esa caja abierta y funcionando. Aquí aprenderás a usarlas; el *porqué* en profundidad está en la [UD01](/ud01-virtualizacion-ligera/ud01-teoria/).

Cuando termines este curso exprés, el resto de los apuntes (de la [UD02](/ud02-motores-contenedores/) en adelante) te resultará mucho más fácil.

{{< figura src="ud02/imagen-contenedor.svg" alt="De la imagen al contenedor" caption="Una imagen son capas de solo lectura; al ejecutarla nace un contenedor con una capa escribible que se pierde al borrarlo." >}}

## Qué necesitas

No hace falta que instales nada para empezar: puedes hacer todo el curso en el navegador.

{{< recurso tipo="Interactivo" titulo="Play with Docker: una terminal con Docker en el navegador" autor="Docker · labs.play-with-docker.com" url="https://labs.play-with-docker.com/" desc="Entra con una cuenta de Docker (gratis), pulsa «Start» y «Add New Instance». Tendrás una terminal con Docker lista en segundos." >}}

Si prefieres instalarlo en tu equipo (Debian/Ubuntu), sigue la [práctica 2.1](/ud02-motores-contenedores/ud02-practicas/#práctica-21--instalar-docker-engine-en-debian-13). En Windows o Mac se instala **Docker Desktop**.

Comprueba que Docker responde antes de seguir:

```bash
docker version
docker run --rm hello-world
```

Si `hello-world` imprime un mensaje de bienvenida, ya tienes Docker funcionando. En los bloques de código, las órdenes van **sin `$` delante** para que puedas copiarlas tal cual.

---

## Lección 1 · Tu primer contenedor

Vamos a ejecutar un servidor web real (**nginx**) en un contenedor y a mirarlo por dentro.

{{% steps %}}

1. **Arranca el contenedor** en segundo plano (`-d`) y ponle un nombre:

    ```bash
    docker run -d --name web nginx:alpine
    ```

    La primera vez, Docker **descarga la imagen** `nginx:alpine` de internet. Las siguientes veces ya la tiene.

2. **Mira qué está corriendo:**

    ```bash
    docker ps
    ```

    Verás tu contenedor `web` con estado `Up`. Para ver también los parados: `docker ps -a`.

3. **Asómate a sus registros y entra dentro:**

    ```bash
    docker logs web
    docker exec -it web sh
    ```

    Ahora estás **dentro** del contenedor. Prueba `ls /usr/share/nginx/html` y `cat /etc/os-release` (verás que es Alpine Linux). Sal con `exit`.

4. **Párchalo y bórralo:**

    ```bash
    docker stop web
    docker rm web
    docker ps -a
    ```

{{% /steps %}}

> [!NOTE]
> Un contenedor vive mientras vive su programa principal. `nginx` se queda en marcha esperando peticiones; por eso el contenedor sigue «Up». Si el programa termina, el contenedor pasa a `Exited`.

**Comprobación:** sabes arrancar un contenedor con nombre, listarlo, ver sus registros, entrar en él y borrarlo.

---

## Lección 2 · Imágenes y Docker Hub

Las imágenes se descargan de un **registro**. El público por defecto es **Docker Hub**.

{{% steps %}}

1. **Descarga un par de imágenes** y mira las que tienes:

    ```bash
    docker pull alpine:3.22
    docker pull python:3.13-slim
    docker images
    ```

2. **La etiqueta importa.** `alpine` (sin más) significa `alpine:latest`, que puede cambiar con el tiempo. Para que algo sea reproducible, **fija la versión**: `alpine:3.22`.

3. **Ejecuta una orden puntual** en un contenedor que se borra solo al terminar (`--rm`):

    ```bash
    docker run --rm alpine:3.22 echo "hola desde un contenedor"
    docker run --rm python:3.13-slim python -c "print(2 + 2)"
    ```

4. **Limpia lo que no usas** (te dirá cuánto espacio recupera antes de borrar):

    ```bash
    docker system df
    ```

{{% /steps %}}

> [!TIP]
> Busca imágenes oficiales en [hub.docker.com](https://hub.docker.com). Las marcadas como *Official* o *Verified* son las de confianza. Más adelante aprenderás a **analizarlas** en busca de vulnerabilidades ([UD05](/ud05-seguridad-monitorizacion/ud05-practicas/#práctica-52--análisis-de-vulnerabilidades-y-sbom-con-trivy)).

**Comprobación:** entiendes qué es una imagen, qué significa la etiqueta y sabes descargar y ejecutar imágenes del registro.

---

## Lección 3 · Publicar un puerto y ver la web

Un contenedor está aislado: para llegar a su servicio desde tu navegador hay que **publicar un puerto**.

{{% steps %}}

1. **Arranca nginx publicando** su puerto 80 en el 8080 de la máquina:

    ```bash
    docker run -d --name web -p 8080:80 nginx:alpine
    ```

    `-p 8080:80` significa «lo que llegue al **8080** de la máquina, mándalo al **80** del contenedor».

2. **Pruébalo:**

    ```bash
    curl http://localhost:8080
    ```

    En Play with Docker, pulsa el enlace **«8080»** que aparece arriba; en tu equipo, abre `http://localhost:8080` en el navegador. Verás la página de bienvenida de nginx.

3. **Cambia la página** desde fuera, copiando un fichero al contenedor:

    ```bash
    echo "<h1>¡Mi primera web en un contenedor!</h1>" > index.html
    docker cp index.html web:/usr/share/nginx/html/index.html
    curl http://localhost:8080
    ```

4. Cuando acabes: `docker rm -f web` (el `-f` para y borra de un golpe).

{{% /steps %}}

**Comprobación:** has servido una página web desde un contenedor y la has visto en el navegador.

---

## Lección 4 · Que los datos no se pierdan (volúmenes)

Si borras un contenedor, **se pierde lo que haya escrito dentro**. Para conservar datos se usan **volúmenes**.

{{% steps %}}

1. **Sin volumen, el dato desaparece.** Arranca una base de datos, crea algo y bórrala:

    ```bash
    docker run -d --name bd -e POSTGRES_PASSWORD=secreto postgres:17-alpine
    sleep 5
    docker exec bd psql -U postgres -c "CREATE TABLE t(x int); INSERT INTO t VALUES (42);"
    docker rm -f bd
    ```

2. **Con volumen, el dato persiste.** Ahora guarda los datos en un volumen llamado `datos`:

    ```bash
    docker volume create datos
    docker run -d --name bd -e POSTGRES_PASSWORD=secreto -v datos:/var/lib/postgresql/data postgres:17-alpine
    sleep 5
    docker exec bd psql -U postgres -c "CREATE TABLE t(x int); INSERT INTO t VALUES (42);"
    ```

3. **Borra el contenedor y créalo de nuevo** con el mismo volumen:

    ```bash
    docker rm -f bd
    docker run -d --name bd -e POSTGRES_PASSWORD=secreto -v datos:/var/lib/postgresql/data postgres:17-alpine
    sleep 5
    docker exec bd psql -U postgres -c "SELECT * FROM t;"
    ```

    Esta vez **el 42 sigue ahí**: estaba en el volumen, no en el contenedor.

4. Limpia: `docker rm -f bd` y, si quieres, `docker volume rm datos`.

{{% /steps %}}

> [!IMPORTANT]
> Regla de oro: **el contenedor es desechable; los datos van en un volumen.** Esta idea es la base de todo lo que viene después (en Kubernetes se llama *volumen persistente*, [UD04](/ud04-redes-almacenamiento/ud04-teoria/)).

**Comprobación:** has comprobado con tus propios ojos la diferencia entre guardar datos dentro del contenedor y en un volumen.

---

## Lección 5 · Tu primera imagen con un Dockerfile

Hasta ahora usabas imágenes de otros. Ahora vas a **construir la tuya** con un `Dockerfile`, que es la receta.

{{% steps %}}

1. **Crea una carpeta con dos ficheros.** Primero la página:

    ```bash
    mkdir miweb && cd miweb
    echo "<h1>Hola, soy mi propia imagen</h1>" > index.html
    ```

2. **Escribe el `Dockerfile`** (sin extensión), la receta de la imagen:

    ```dockerfile
    FROM nginx:alpine
    COPY index.html /usr/share/nginx/html/index.html
    EXPOSE 80
    ```

    Línea a línea: parte de la imagen oficial de nginx (`FROM`), copia tu página dentro (`COPY`) y documenta que usa el puerto 80 (`EXPOSE`).

3. **Construye la imagen** y ponle nombre y versión:

    ```bash
    docker build -t miweb:1.0 .
    docker images miweb
    ```

    El punto final (`.`) es «usa esta carpeta como contexto». No lo olvides.

4. **Ejecuta tu imagen:**

    ```bash
    docker run -d --name miweb -p 8080:80 miweb:1.0
    curl http://localhost:8080
    docker rm -f miweb
    ```

{{% /steps %}}

> [!TIP]
> Cambia el `index.html`, reconstruye con `docker build -t miweb:1.1 .` y verás que Docker **reutiliza** los pasos que no han cambiado (la caché de capas). El orden de las líneas del Dockerfile importa para aprovecharla: lo aprendes en la [UD02](/ud02-motores-contenedores/ud02-teoria/#5-construir-imágenes-dockerfile).

**Comprobación:** has escrito un Dockerfile, construido una imagen propia y ejecutado un contenedor a partir de ella.

---

## Lección 6 · Varios contenedores a la vez con Docker Compose

Las aplicaciones reales tienen varias piezas (web + base de datos + caché…). **Docker Compose** las describe todas en un único fichero y las levanta juntas.

{{% steps %}}

1. **Crea una carpeta nueva** y dentro un fichero `compose.yaml`:

    ```bash
    mkdir miapp && cd miapp
    ```

    ```yaml
    name: miapp
    services:
      web:
        image: nginx:alpine
        ports:
          - "8080:80"
      cache:
        image: redis:7-alpine
    ```

    Son dos servicios: un servidor web y un Redis. Compose les crea una red propia donde **se ven por su nombre** (`web`, `cache`).

2. **Levanta todo con una sola orden:**

    ```bash
    docker compose up -d
    docker compose ps
    ```

3. **Compruébalo:**

    ```bash
    curl http://localhost:8080
    docker compose exec web ping -c 2 cache
    ```

    El `ping` a `cache` funciona porque Compose resuelve los nombres de los servicios: así se comunican entre sí sin saber las IP.

4. **Mira los registros y apágalo todo:**

    ```bash
    docker compose logs
    docker compose down
    ```

{{% /steps %}}

> [!WARNING]
> Usa `docker compose` (con espacio), que es la versión actual. `docker-compose` (con guion) es la versión antigua y está descontinuada.

**Comprobación:** has levantado y parado una aplicación de dos servicios con un solo fichero. Esto es exactamente lo que harás, en grande, con el proyecto [MiTienda](/guia/proyecto-mitienda/).

---

## Lo esencial en una tarjeta

| Quiero… | Orden |
|---|---|
| Ejecutar un contenedor en segundo plano | `docker run -d --name X imagen` |
| Publicar un puerto | `docker run -d -p 8080:80 imagen` |
| Ver qué corre / todo | `docker ps` / `docker ps -a` |
| Ver registros | `docker logs X` |
| Entrar en un contenedor | `docker exec -it X sh` |
| Parar y borrar | `docker rm -f X` |
| Descargar una imagen | `docker pull imagen:tag` |
| Construir una imagen | `docker build -t nombre:tag .` |
| Guardar datos | `-v nombre_volumen:/ruta/dentro` |
| Levantar varios servicios | `docker compose up -d` / `down` |
| Limpiar lo que no uso | `docker system prune` |

## ¿Y ahora qué?

Ya sabes lo básico. A partir de aquí, los apuntes profundizan en cada parte:

- **Cómo funciona un contenedor por dentro** → [UD01](/ud01-virtualizacion-ligera/)
- **Imágenes optimizadas, registros privados y Compose a fondo** → [UD02](/ud02-motores-contenedores/)
- **Dar tus primeros pasos con Kubernetes, sin instalar nada** → [Curso exprés de Kubernetes](/curso-kubernetes/)
- **Orquestar muchos contenedores en varias máquinas con Kubernetes, a fondo** → [UD03](/ud03-kubernetes/)
- **El proyecto del curso, paso a paso** → [MiTienda](/guia/proyecto-mitienda/)

## Vídeos para acompañar este curso

{{< recurso tipo="Vídeo" titulo="Docker desde cero, curso completo en español" autor="Pelado Nerd · YouTube" url="https://www.youtube.com/results?search_query=pelado+nerd+curso+docker+desde+cero" desc="El acompañamiento en vídeo ideal para estas lecciones." >}}
{{< recurso tipo="Vídeo" titulo="Docker en 100 segundos / explicado fácil" autor="YouTube (español)" url="https://www.youtube.com/results?search_query=docker+explicado+facil+español" desc="Para quedarte con la idea general en pocos minutos." >}}
{{< recurso tipo="Docs" titulo="Guía oficial «Get started»" autor="Docker Docs" url="https://docs.docker.com/get-started/" desc="Los primeros pasos explicados por la propia documentación de Docker." >}}

> Los enlaces de vídeo abren una búsqueda en YouTube: elige el resultado más reciente y claro.

## Comprueba lo aprendido

{{< quiz >}}
- q: "¿Qué diferencia hay entre una imagen y un contenedor?"
  options: ["Son lo mismo", "La imagen es la plantilla (de solo lectura) y el contenedor es una instancia en ejecución de esa imagen", "El contenedor es más grande que la imagen", "La imagen solo existe en Docker Hub"]
  answer: 1
  explain: "La imagen es la caja cerrada; el contenedor es esa caja funcionando. De una imagen puedes arrancar muchos contenedores."
- q: "`docker run -d -p 8080:80 nginx:alpine`. ¿A qué puerto del contenedor llega lo que pidas a http://localhost:8080?"
  options: ["Al 8080", "Al 80", "A ninguno", "Al 443"]
  answer: 1
  explain: "El formato es -p PUERTO_MÁQUINA:PUERTO_CONTENEDOR. El 8080 de fuera se redirige al 80 de dentro."
- q: "Borras un contenedor de base de datos que NO tenía volumen. ¿Qué pasa con los datos que había creado?"
  options: ["Se guardan en la imagen", "Se pierden", "Se mueven a Docker Hub", "Se quedan en el puerto"]
  answer: 1
  explain: "Lo que escribe un contenedor vive en su capa escribible, que se borra con él. Por eso los datos van en un volumen."
- q: "¿Qué hace la línea `COPY index.html /usr/share/nginx/html/index.html` de un Dockerfile?"
  options: ["Descarga el fichero de internet", "Copia tu fichero del proyecto dentro de la imagen al construirla", "Borra la página por defecto", "Publica un puerto"]
  answer: 1
  explain: "COPY mete ficheros de tu carpeta (el contexto de construcción) dentro de la imagen."
- q: "¿Cuál es la forma correcta y actual de levantar una aplicación de varios servicios definida en compose.yaml?"
  options: ["`docker-compose start`", "`docker compose up -d`", "`docker run compose.yaml`", "`docker build .`"]
  answer: 1
  explain: "`docker compose up -d` (con espacio) levanta todos los servicios en segundo plano. `docker-compose` con guion es la versión antigua."
{{< /quiz >}}
