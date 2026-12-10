---
title: "Curso exprés de Kubernetes"
weight: 6
bookCollapseSection: false
bookToc: true
---

# Curso exprés de Kubernetes (desde cero)

Ya sabes usar contenedores con Docker. **Kubernetes** (abreviado **K8s**) sirve para ejecutar muchos contenedores repartidos en varias máquinas y mantenerlos vivos solos: si uno se cae, lo levanta; si quieres más copias, las reparte; si publicas una versión nueva, la cambia sin cortar el servicio. En este curso exprés darás tus primeros pasos con `kubectl` en un clúster de verdad, sin instalar nada.

> [!TIP]
> **Desde cero.** Si Docker es cocinar un plato en tu cocina, **Kubernetes es dirigir la cocina de un restaurante** con varios fogones (los *nodos*): tú escribes el menú —lo que quieres— y el jefe de cocina se encarga de que siempre haya el número de platos pedidos, aunque se estropee un fogón. La idea central: **no das órdenes una a una, declaras el estado que quieres** y el clúster se encarga de mantenerlo.

Antes de empezar conviene haber hecho el **[Curso exprés de Docker](/curso-docker/)**: aquí damos por sabido qué es una imagen y un contenedor.

{{< figura src="ud03/estado-deseado.svg" alt="Estado deseado frente a estado real" caption="Declaras cuántas copias quieres; un controlador compara sin parar lo deseado con lo real y actúa para que coincidan." >}}

## Qué necesitas

Montar un clúster es trabajo (lo harás en la [UD03](/ud03-kubernetes/ud03-practicas/#práctica-37--clúster-de-tres-nodos-con-kubeadm)). Para estos primeros pasos usa un clúster gratuito en el navegador:

{{< recurso tipo="Interactivo" titulo="Killercoda: clúster de Kubernetes en el navegador" autor="killercoda.com" url="https://killercoda.com/playgrounds/scenario/kubernetes" desc="Pulsa «Start»: en unos segundos tienes una terminal con un clúster real y kubectl listos. No necesitas cuenta ni instalar nada." >}}

Si prefieres tu propia máquina, instala **kind** y **kubectl** siguiendo la [práctica 3.1](/ud03-kubernetes/ud03-practicas/#práctica-31--primer-clúster-con-kind).

Comprueba que `kubectl` habla con el clúster antes de seguir:

```bash
kubectl get nodes
kubectl cluster-info
```

Si `get nodes` lista al menos un nodo en estado `Ready`, ya puedes empezar. Un truco cómodo: crea el alias `k` para `kubectl`.

```bash
alias k=kubectl
```

---

## Lección 1 · El clúster y kubectl

`kubectl` es el mando a distancia del clúster: todo lo que hagas pasa por él.

{{% steps %}}

1. **Mira las máquinas (nodos) del clúster:**

    ```bash
    kubectl get nodes -o wide
    ```

2. **Mira lo que ya se está ejecutando** en todos los espacios de nombres (el propio Kubernetes corre dentro de contenedores):

    ```bash
    kubectl get pods -A
    ```

    Un **Pod** es la unidad mínima: una envoltura con uno o varios contenedores que van siempre juntos.

3. **Pide ayuda y explora.** `kubectl` es enorme; estas dos órdenes te salvarán muchas veces:

    ```bash
    kubectl --help | head -20
    kubectl explain pod.spec
    ```

{{% /steps %}}

**Comprobación:** `kubectl get nodes` te responde con uno o varios nodos `Ready` y entiendes qué es un Pod.

---

## Lección 2 · Tu primer Pod (y por qué no basta)

{{% steps %}}

1. **Crea un Pod** con un servidor web:

    ```bash
    kubectl run web --image=nginx:alpine
    kubectl get pods
    ```

    Espera a que pase de `ContainerCreating` a `Running` (repite `get pods` o usa `kubectl get pods -w`).

2. **Investígalo** igual que harías con Docker:

    ```bash
    kubectl describe pod web
    kubectl logs web
    kubectl exec -it web -- sh      # dentro: nginx -v ; exit
    ```

3. **Bórralo y observa:** un Pod suelto **no se recupera** si desaparece.

    ```bash
    kubectl delete pod web
    kubectl get pods        # ya no está: nadie lo vuelve a crear
    ```

{{% /steps %}}

> [!IMPORTANT]
> Los Pods son desechables y **no se curan solos**. Por eso casi nunca se crean a mano: se crean a través de un **Deployment**, que los vigila y los repone. Es lo que verás en la lección siguiente.

**Comprobación:** has creado, inspeccionado y borrado un Pod, y entiendes por qué un Pod solo no es suficiente.

---

## Lección 3 · Deployments y autocuración

Un **Deployment** dice «quiero *N* copias de esto siempre en marcha». El clúster se encarga de que así sea.

{{% steps %}}

1. **Crea un Deployment con 3 copias (réplicas):**

    ```bash
    kubectl create deployment web --image=nginx:alpine --replicas=3
    kubectl get deployments
    kubectl get pods -o wide
    ```

    Verás tres Pods `web-...`, posiblemente repartidos entre nodos.

2. **La autocuración en directo.** Borra un Pod y mira cómo nace otro al instante:

    ```bash
    kubectl get pods -w
    ```

    En **otra pestaña/terminal** (en Killercoda, pestaña nueva), borra uno:

    ```bash
    kubectl delete pod $(kubectl get pod -l app=web -o name | head -1)
    ```

    En la primera terminal verás desaparecer uno y aparecer otro con distinto nombre. **No diste la orden de crearlo**: el Deployment mantiene las 3 copias. Corta el `-w` con Ctrl+C.

3. **Escala a mano:**

    ```bash
    kubectl scale deployment web --replicas=5
    kubectl get pods
    kubectl scale deployment web --replicas=2
    ```

{{% /steps %}}

**Comprobación:** tienes un Deployment que mantiene solo el número de réplicas que pides, aunque borres Pods.

---

## Lección 4 · Exponer la aplicación con un Service

Los Pods cambian de IP cada vez que nacen. Un **Service** les da un **nombre y una dirección fijos** y reparte el tráfico entre los que estén listos.

{{% steps %}}

1. **Crea el Service** para tu Deployment:

    ```bash
    kubectl expose deployment web --port=80
    kubectl get service web
    ```

    `web` es ahora un nombre estable dentro del clúster, con una IP virtual (*ClusterIP*).

2. **Compruébalo desde dentro del clúster** (otro Pod que llama por el nombre):

    ```bash
    kubectl run cliente --rm -it --image=busybox:1.37 --restart=Never -- \
      sh -c 'for i in 1 2 3; do wget -qO- http://web; echo; done'
    ```

    Las peticiones las atienden los Pods de `web` sin que tú sepas sus IP.

3. **Ábrelo tú** reenviando el Service a tu terminal:

    ```bash
    kubectl port-forward service/web 8080:80
    ```

    Deja esa orden corriendo y, en **otra terminal**, `curl http://localhost:8080`. Verás la página de nginx. Corta con Ctrl+C.

{{% /steps %}}

> [!NOTE]
> Hay varios tipos de Service: **ClusterIP** (solo dentro del clúster, el de por defecto), **NodePort** y **LoadBalancer** (para abrirlo al exterior). Cómo se sacan al mundo real, con Ingress y Gateway API, está en la [UD04](/ud04-redes-almacenamiento/ud04-teoria/).

**Comprobación:** tu Deployment es accesible por el nombre `web` y has visto su página con `port-forward`.

---

## Lección 5 · La forma de verdad: YAML declarativo

Hasta ahora has dado órdenes sueltas (modo *imperativo*). En la práctica real, **todo se describe en ficheros YAML** que se guardan en Git y se aplican con `kubectl apply`. Así el clúster siempre refleja lo que dice el fichero.

{{% steps %}}

1. **Borra lo anterior** para empezar limpio:

    ```bash
    kubectl delete deployment web ; kubectl delete service web
    ```

2. **Escribe un fichero** `web.yaml` con el Deployment y el Service juntos:

    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: web
    spec:
      replicas: 3
      selector:
        matchLabels: { app: web }
      template:
        metadata:
          labels: { app: web }
        spec:
          containers:
            - name: nginx
              image: nginx:alpine
              ports:
                - containerPort: 80
    ---
    apiVersion: v1
    kind: Service
    metadata:
      name: web
    spec:
      selector: { app: web }
      ports:
        - port: 80
    ```

3. **Aplícalo.** Una sola orden crea las dos cosas:

    ```bash
    kubectl apply -f web.yaml
    kubectl get deployment,service,pods
    ```

4. **Cambia el fichero y vuelve a aplicar.** Pon `replicas: 4`, guarda y:

    ```bash
    kubectl apply -f web.yaml
    kubectl get pods        # ahora hay 4
    ```

    Kubernetes compara lo que pides con lo que hay y ajusta solo la diferencia. Este fichero es la **fuente de la verdad**: si alguien borra un Pod, se recrea; si borras el fichero y haces `kubectl delete -f web.yaml`, se va todo ordenadamente.

{{% /steps %}}

> [!TIP]
> ¿No te sabes la estructura del YAML de memoria? Nadie se la sabe. Genera una plantilla con `kubectl create deployment web --image=nginx:alpine --dry-run=client -o yaml > web.yaml` y edítala.

**Comprobación:** despliegas y modificas tu aplicación editando un fichero YAML y aplicándolo, no con órdenes sueltas.

---

## Lección 6 · Actualizar sin cortes y volver atrás

Lo que hace brillar a Kubernetes: cambiar de versión **sin que los usuarios se enteren**, y deshacerlo si sale mal.

{{% steps %}}

1. **Lanza una versión nueva** cambiando la imagen:

    ```bash
    kubectl set image deployment/web nginx=nginx:1.27-alpine
    kubectl rollout status deployment/web
    ```

    Kubernetes sustituye los Pods **poco a poco** (unos nuevos antes de retirar los viejos), así que el servicio nunca se queda a cero.

2. **Mira el historial de versiones:**

    ```bash
    kubectl rollout history deployment/web
    ```

3. **Simula una versión rota** (una etiqueta de imagen que no existe) y observa:

    ```bash
    kubectl set image deployment/web nginx=nginx:noexiste
    kubectl get pods        # uno en ImagePullBackOff, pero los viejos siguen sirviendo
    ```

4. **Vuelve atrás** con una orden:

    ```bash
    kubectl rollout undo deployment/web
    kubectl rollout status deployment/web
    ```

{{% /steps %}}

> [!NOTE]
> Este cambio progresivo solo es seguro porque Kubernetes sabe cuándo un Pod está **listo**. En aplicaciones de verdad se lo dices con *sondas* (readiness/liveness), y puedes escalar solo según la carga con el *autoescalado* (HPA). Todo eso está en la [UD03](/ud03-kubernetes/ud03-teoria/).

**Comprobación:** has actualizado tu aplicación sin pararla, has visto que una versión rota no tumba el servicio y has vuelto a la anterior.

---

## Lo esencial en una tarjeta

| Quiero… | Orden |
|---|---|
| Ver nodos / Pods / todo | `kubectl get nodes` · `get pods` · `get all` |
| Detalle y eventos de algo | `kubectl describe pod X` |
| Registros de un Pod | `kubectl logs X` |
| Entrar en un Pod | `kubectl exec -it X -- sh` |
| Crear un Deployment | `kubectl create deployment X --image=img --replicas=3` |
| Exponer con un Service | `kubectl expose deployment X --port=80` |
| Abrirlo en mi terminal | `kubectl port-forward service/X 8080:80` |
| Escalar | `kubectl scale deployment X --replicas=N` |
| Aplicar un fichero | `kubectl apply -f fichero.yaml` |
| Cambiar de versión / deshacer | `kubectl set image ...` · `kubectl rollout undo deployment/X` |
| Plantilla YAML de ejemplo | `kubectl create deployment X --image=img --dry-run=client -o yaml` |
| Borrar | `kubectl delete -f fichero.yaml` · `kubectl delete pod X` |

## ¿Y ahora qué?

Ya manejas lo básico de Kubernetes. Para seguir:

- **Arquitectura del clúster, kind y kubeadm, StatefulSets, Helm…** → [UD03](/ud03-kubernetes/)
- **Redes, Services avanzados, Ingress/Gateway y almacenamiento persistente** → [UD04](/ud04-redes-almacenamiento/)
- **Seguridad (RBAC, políticas), monitorización y alta disponibilidad** → [UD05](/ud05-seguridad-monitorizacion/)
- **Desplegar el proyecto del curso en Kubernetes, paso a paso** → [MiTienda](/guia/proyecto-mitienda/)

## Vídeos para acompañar este curso

{{< recurso tipo="Vídeo" titulo="Curso de Kubernetes desde cero, en español" autor="Pelado Nerd · YouTube" url="https://www.youtube.com/results?search_query=pelado+nerd+curso+kubernetes+desde+cero" desc="La serie más recomendada en español para empezar con K8s." >}}
{{< recurso tipo="Vídeo" titulo="Kubernetes explicado para principiantes" autor="YouTube (español)" url="https://www.youtube.com/results?search_query=kubernetes+explicado+principiantes+español" desc="Para entender la idea general antes de teclear." >}}
{{< recurso tipo="Interactivo" titulo="Kubernetes Básico (tutorial oficial guiado)" autor="kubernetes.io" url="https://kubernetes.io/es/docs/tutorials/kubernetes-basics/" desc="Un recorrido interactivo oficial, en español, con clúster incluido." >}}

> Los enlaces de vídeo abren una búsqueda en YouTube: elige el resultado más reciente y claro.

## Comprueba lo aprendido

{{< quiz >}}
- q: "¿Qué es `kubectl`?"
  options: ["Un tipo de contenedor", "La herramienta de línea de comandos para dar instrucciones al clúster de Kubernetes", "Un registro de imágenes", "El nombre de un nodo"]
  answer: 1
  explain: "Todo lo que haces en Kubernetes pasa por kubectl, que habla con el servidor de la API del clúster."
- q: "Creas un Deployment con 3 réplicas y borras uno de sus Pods. ¿Qué ocurre?"
  options: ["Quedan 2 Pods", "El clúster crea otro Pod para volver a 3", "Se borra el Deployment", "Se reinicia el nodo"]
  answer: 1
  explain: "El Deployment mantiene el estado deseado (3 réplicas). Esa autocuración es la base de Kubernetes."
- q: "¿Para qué sirve un Service?"
  options: ["Para construir imágenes", "Para dar un nombre y una IP estables a un grupo de Pods y repartir el tráfico entre ellos", "Para guardar datos", "Para actualizar el clúster"]
  answer: 1
  explain: "Los Pods cambian de IP; el Service ofrece un punto de acceso fijo y reparte entre los Pods listos."
- q: "¿Qué significa trabajar de forma «declarativa» con `kubectl apply -f`?"
  options: ["Dar órdenes una a una", "Describir en un fichero el estado que quieres y dejar que Kubernetes lo consiga y lo mantenga", "Entrar en cada Pod a configurarlo", "Borrar todo y empezar de cero cada vez"]
  answer: 1
  explain: "El YAML es la fuente de la verdad: Kubernetes compara lo que pides con lo que hay y ajusta la diferencia."
- q: "Lanzas una versión nueva con `kubectl set image` y resulta defectuosa. ¿Cómo vuelves a la anterior?"
  options: ["Reinstalas el clúster", "`kubectl rollout undo deployment/web`", "Borras todos los nodos", "No se puede volver atrás"]
  answer: 1
  explain: "Kubernetes guarda el historial de versiones del Deployment; rollout undo revierte a la revisión anterior."
{{< /quiz >}}
