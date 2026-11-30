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
git clone <URL-del-repositorio> wg-easy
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
- El override es un archivo local versionado en este proyecto; `.gitignore` no lo excluye. La red externa `proxy` debe ser creada y administrada por separado.
- No hay `.env` ni variables de aplicación en esta configuración.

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

## Acceso de clientes VPN a la LAN mediante NAT

La configuración persistente actual incluye masquerade IPv4 para la subred VPN `10.8.0.0/24` hacia `eth0` y reglas de forwarding. Para llegar a dispositivos LAN, añade la subred real de la LAN a **Allowed IPs** del cliente y reconéctalo. La subred LAN no debe solaparse con la red local del cliente ni con la red Docker. En Ubuntu, verifica que `net.ipv4.ip_forward=1` esté activo y que el firewall permita el forwarding necesario. Docker también aplica NAT para el tráfico saliente de la red bridge. No hace falta una ruta estática de retorno en el router para este modo NAT.

El archivo Compose establece forwarding dentro del contenedor; no configura por sí solo el firewall del host ni garantiza conectividad VPN-LAN. Verifica el acceso desde un cliente WireGuard hacia una dirección LAN.
