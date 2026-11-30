# wg-easy

Despliegue de [wg-easy](https://github.com/wg-easy/wg-easy), una interfaz web para administrar un servidor WireGuard y sus clientes VPN. Se usa la imagen del proyecto `ghcr.io/wg-easy/wg-easy:15` y el Compose recomendado por el mantenedor, sin variables de entorno personalizadas.

## Referencias oficiales

- Proyecto y código: <https://github.com/wg-easy/wg-easy>
- Documentación: <https://wg-easy.github.io/wg-easy/latest/>
- Instalación básica con Compose: <https://wg-easy.github.io/wg-easy/latest/examples/tutorials/basic-installation/>
- Configuración de red enrutada sin NAT: <https://wg-easy.github.io/wg-easy/latest/examples/tutorials/routed/>
- Imagen publicada: <https://github.com/wg-easy/wg-easy/pkgs/container/wg-easy>

## Requisitos y puertos

- Docker Engine y Docker Compose en una arquitectura compatible, por ejemplo x86_64 o arm64.
- Un host administrable y una IP pública o nombre DNS para que los clientes lleguen al servidor.
- UDP `51820` para WireGuard. Permite este puerto en el firewall del host y reenvíalo desde el router perimetral si el servidor está detrás de NAT.
- TCP `51821` para la interfaz web. El Compose original lo publica en todas las interfaces; restringe el acceso mediante el firewall o un proxy TLS confiable.
- El contenedor requiere `NET_ADMIN`, `SYS_MODULE`, `/lib/modules` en solo lectura y los sysctls de reenvío incluidos en `compose.yaml`.
- Docker debe poder crear una red bridge con IPv6; el archivo declara las subredes `10.42.42.0/24` y `fdcc:ad94:bacf:61a3::/64`.

## Despliegue clonando el repositorio

Cuando el repositorio se publique en un remoto que tú hayas configurado:

```sh
git clone <URL-del-repositorio> wg-easy
cd wg-easy
docker compose config --quiet
docker compose up -d --pull always
```

Este proyecto no tiene remoto configurado. No publiques el repositorio ni añadas un remoto sin decidirlo explícitamente.

## Despliegue manual sin Git

Copia `compose.yaml` al directorio de destino y ejecuta:

```sh
mkdir -p ~/Developer/projects/docker/wg-easy
cd ~/Developer/projects/docker/wg-easy
docker compose config --quiet
docker compose up -d --pull always
```

Compose crea el volumen nombrado `etc_wireguard` para almacenar la base de datos y la configuración de WireGuard en `/etc/wireguard` dentro del contenedor. No hace falta crear `.env`.

## Persistencia y decisiones

- El volumen Docker `etc_wireguard` persiste la configuración, la base de datos y los datos de clientes. No ejecutes `docker compose down -v` si quieres conservarlos.
- Se conserva la red bridge IPv4/IPv6, la dirección estática, las capacidades, los puertos y los sysctls del Compose que proporciona el mantenedor.
- No se define `environment:` porque se solicitó usar el Compose original sin variables de entorno.
- `.gitignore` excluye `.env`, `.env.example`, datos locales y `.DS_Store`; el volumen nombrado no se almacena como archivos del repositorio.
- `docker.override.yaml` y `docker.override.example.yaml` son plantillas opcionales para conectar un proxy existente. No se aplican automáticamente; revisa las instrucciones y TLS antes de activarlas.

## Operación

Desde el directorio del proyecto:

```sh
# Estado
docker compose ps

# Registros
docker compose logs -f wg-easy

# Validar Compose
docker compose config --quiet

# Actualizar la etiqueta principal 15
docker compose up -d --pull always

# Detener y retirar el contenedor y la red, conservando el volumen
docker compose down
```

Haz copias de seguridad del volumen `etc_wireguard` antes de actualizar o cambiar configuración. El mantenedor recomienda `docker compose down` y `docker compose up -d` para reiniciar el servicio, en lugar de `stop`/`start`.

## Acceso y seguridad

- Panel: <http://localhost:51821> o `http://<IP-del-host>:51821` si el firewall permite ese acceso.
- VPN: los clientes usan la IP pública o nombre DNS del servidor mediante UDP `51820`.
- El panel del Compose original no está limitado a localhost ni configura TLS. No lo expongas directamente a Internet en HTTP; limita TCP `51821` a una red administrativa o publícalo detrás de un proxy con HTTPS y controles de acceso.
- El primer acceso permite configurar la cuenta administradora desde el asistente de wg-easy.
- El acceso de los clientes a la LAN depende de rutas, reenvío, firewall y NAT o rutas de retorno en la infraestructura; publicar el puerto WireGuard por sí solo no habilita el acceso a toda la red.

## Permitir desde la VPN el acceso a equipos de la LAN

No basta con cambiar Compose ni con activar el reenvío IP del contenedor. En Ubuntu, el host debe reenviar paquetes entre las interfaces, el firewall debe permitir el tráfico de `FORWARD`, y la LAN debe saber devolver las respuestas hacia la subred de clientes WireGuard. La configuración concreta depende de la subred de la LAN, la subred VPN, la interfaz del host, el firewall y si se elige NAT o enrutamiento.

Hay dos opciones habituales:

1. **NAT/masquerade:** aplicar masquerade al tráfico que sale hacia la LAN desde la subred de clientes VPN y permitir el forwarding entre `wg0` y la interfaz LAN. La LAN ve el tráfico con la IP del servidor VPN; no se requieren rutas estáticas por cliente.
2. **Enrutamiento sin NAT:** escoger una subred VPN que no se solape con la LAN, habilitar forwarding, permitir el tráfico entre redes en firewall y añadir en el router LAN una ruta estática para la subred VPN a través de la IP LAN del servidor. También hay que configurar la CIDR e interfaz en wg-easy como indica su guía. Esta alternativa conserva la IP individual de cada cliente.

En ambos casos, configura `AllowedIPs` para incluir las redes LAN que quieras alcanzar. Para acceder a Internet completo por el túnel, también hay que enrutar el tráfico por defecto del cliente y configurar forwarding/NAT y reglas de firewall de salida. Limita el acceso a los segmentos y puertos necesarios; no habilites forwarding abierto sin reglas.

La guía oficial de configuración enrutada usa `network_mode: host`, rutas estáticas y hooks específicos. No está activada en este Compose original: aplicarla requiere cambiar el modo de red y configurar Ubuntu y el router para tu topología. No se han aplicado cambios de red al host ni al router.
