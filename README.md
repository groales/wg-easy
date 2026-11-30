# wg-easy

Despliegue de [wg-easy](https://github.com/wg-easy/wg-easy), una interfaz web para administrar un servidor WireGuard y sus clientes VPN. Usa la imagen mantenida por el proyecto `ghcr.io/wg-easy/wg-easy:15` y el volumen persistente global `wireguard`.

## Referencias oficiales

- Proyecto y código: <https://github.com/wg-easy/wg-easy>
- Documentación: <https://wg-easy.github.io/wg-easy/latest/>
- Instalación básica con Compose: <https://wg-easy.github.io/wg-easy/latest/examples/tutorials/basic-installation/>
- Configuración de red enrutada sin NAT: <https://wg-easy.github.io/wg-easy/latest/examples/tutorials/routed/>
- Imagen publicada: <https://github.com/wg-easy/wg-easy/pkgs/container/wg-easy>
- Redes y merge de archivos Compose: <https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/>

## Requisitos y puertos

- Docker Engine y Docker Compose en una arquitectura compatible, como x86_64 o arm64.
- Una IP pública o un nombre DNS para que los clientes puedan alcanzar el servidor.
- UDP `51820` para WireGuard. Abre este puerto en el firewall y configúralo en el router perimetral si el host está detrás de NAT.
- TCP `51821` para la interfaz web. El Compose base lo publica en todas las interfaces.
- Para el override, debe existir una red Docker externa llamada `proxy`, y el proxy inverso debe estar conectado a esa misma red.
- El contenedor necesita las capacidades `NET_ADMIN` y `SYS_MODULE`, acceso de solo lectura a `/lib/modules` y los sysctls declarados en Compose.

## Despliegue clonando el repositorio

Cuando el repositorio esté disponible en un remoto configurado por ti:

```sh
git clone https://github.com/groales/wg-easy wg-easy
cd wg-easy
docker compose config --quiet
docker compose up -d --pull always
```

`compose.override.yaml` se carga automáticamente junto con `compose.yaml`. Si la red `proxy` no existe, crea esa red externa primero o despliega solo con el archivo base mediante `docker compose -f compose.yaml up -d --pull always`.

## Despliegue manual sin Git

Copia `compose.yaml` y `compose.override.yaml` al directorio de destino:

```sh
mkdir -p ~/Developer/projects/docker/wg-easy
cd ~/Developer/projects/docker/wg-easy
docker network create proxy
docker compose config --quiet
docker compose up -d --pull always
```

Si la red `proxy` ya existe, no vuelvas a crearla. Compose crea o conecta el volumen global Docker `wireguard` y guarda allí `/etc/wireguard` (base de datos y configuración). Como el volumen tiene nombre explícito, lo comparten los despliegues que usen ese mismo nombre en el mismo Docker Engine; no elimines el volumen al detener el servicio.

## Persistencia y decisiones

- El volumen Docker `wireguard` conserva la base de datos y configuración de wg-easy. `docker compose down` no lo elimina; `docker compose down -v` sí puede eliminar volúmenes gestionados por Compose, así que evita `-v` para conservar datos.
- El Compose base usa la red predeterminada de Compose con direcciones dinámicas. El override añade además la red externa `proxy`.
- `compose.override.yaml` conecta wg-easy a `proxy`; el proxy puede acceder al panel en `http://wg-easy:51821`.
- El override no retira el mapeo base `51821:51821/tcp`: el GUI continúa publicado también en todas las interfaces del host. Restringe ese puerto con el firewall si quieres que el acceso público pase solo por el proxy.

## Operación

Desde el directorio del proyecto:

```sh
# Estado
docker compose ps

# Registros
docker compose logs -f wg-easy

# Validar la configuración combinada
docker compose config --quiet

# Actualizar la imagen
docker compose up -d --pull always

# Parar y retirar contenedor y redes del proyecto; conserva el volumen global
docker compose down
```

Haz una copia de seguridad del volumen `wireguard` antes de actualizaciones o cambios importantes. El mantenedor recomienda `docker compose down` y `docker compose up -d` para recrear el servicio, en lugar de limitarse a `stop` y `start`.

## Acceso y seguridad

- Panel mediante el proxy: configura un host/ruta hacia `http://wg-easy:51821` y habilita TLS y controles de acceso en el proxy.
- Panel directo, si el firewall lo permite: <http://localhost:51821> o `http://<IP-del-host>:51821`.
- VPN: los clientes se conectan a la IP pública o nombre DNS del servidor por UDP `51820`.
- La configuración base no restringe el GUI a localhost ni activa TLS. No expongas directamente el panel HTTP a Internet; limita TCP `51821` al proxy o a una red administrativa.
- El primer acceso permite crear las credenciales administrativas desde el asistente de wg-easy.

## Archivos Compose

Los desplegables siguientes muestran el contenido vigente de los archivos del repositorio.

<details>
<summary>compose.yaml</summary>

```yaml
services:
  wg-easy:
    image: ghcr.io/wg-easy/wg-easy:15
    container_name: wg-easy
    volumes:
      - wireguard:/etc/wireguard
      - /lib/modules:/lib/modules:ro
    ports:
      - "51820:51820/udp"
      - "51821:51821/tcp"
    restart: unless-stopped
    cap_add:
      - NET_ADMIN
      - SYS_MODULE

    sysctls:
      - net.ipv4.ip_forward=1
      - net.ipv4.conf.all.src_valid_mark=1
      - net.ipv6.conf.all.disable_ipv6=0
      - net.ipv6.conf.all.forwarding=1
      - net.ipv6.conf.default.forwarding=1

volumes:
  wireguard:
    name: wireguard
```

</details>

<details>
<summary>compose.override.example.yaml</summary>

```yaml
# Plantilla de override opcional para una red externa de proxy inverso.
# La red `proxy` debe existir; configura TLS, autenticación y confianza del proxy.
services:
  wg-easy:
    networks:
      - proxy

networks:
  proxy:
    external: true
    name: proxy
```

</details>
