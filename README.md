# wg-easy

Despliegue local de [wg-easy](https://github.com/wg-easy/wg-easy), una interfaz web para administrar un servidor WireGuard y sus clientes VPN. La configuración usa la imagen mantenida por el proyecto, `ghcr.io/wg-easy/wg-easy:15`.

## Referencias oficiales

- Proyecto y código: <https://github.com/wg-easy/wg-easy>
- Documentación: <https://wg-easy.github.io/wg-easy/latest/>
- Instalación con Compose: <https://wg-easy.github.io/wg-easy/latest/examples/tutorials/basic-installation/>
- Configuración opcional: <https://wg-easy.github.io/wg-easy/latest/advanced/config/optional-config/>
- Configuración inicial no interactiva: <https://wg-easy.github.io/wg-easy/latest/advanced/config/unattended-setup/>
- Imagen publicada: <https://github.com/wg-easy/wg-easy/pkgs/container/wg-easy>

## Requisitos y puertos

- Docker Engine con Docker Compose y arquitectura compatible (x86_64 o arm64).
- Un host que puedas administrar y una IP pública o dominio para los clientes VPN.
- UDP `51820` para WireGuard. Debe permitirse también en el firewall/router y reenviarse al host.
- TCP `51821` para el panel, enlazado por defecto solo a `127.0.0.1`.
- El contenedor necesita `NET_ADMIN`, `SYS_MODULE`, acceso de solo lectura a `/lib/modules` y reenvío IPv4/IPv6.
- Docker debe admitir la red bridge IPv6 configurada. Si el motor no ofrece IPv6, adapta la red y los sysctls según la infraestructura antes de desplegar.

## Despliegue clonando el repositorio

Cuando este repositorio tenga un URL remoto configurado por ti, clónalo en el host y entra al directorio:

```sh
git clone <URL-del-repositorio> wg-easy
cd wg-easy
cp .env.example .env
docker compose config --quiet
docker compose up -d --pull always
```

Edita `.env` antes del despliegue si los puertos o el modo HTTP local deben cambiar.

## Despliegue manual sin Git

Copia `compose.yaml`, `.env.example`, `docker.override.yaml` y, si deseas, `docker.override.example.yaml` al directorio de la aplicación. Después:

```sh
cp .env.example .env
mkdir -p data
docker compose config --quiet
docker compose up -d --pull always
```

En Windows, crea la carpeta `data` con `New-Item -ItemType Directory -Force data` en PowerShell si `mkdir -p` no está disponible. Conserva juntos `compose.yaml`, `.env` y `data/`.

## Configuración

Compose lee `.env` para interpolar los valores y entrega las variables del servicio mediante `environment:`:

| Variable | Predeterminado | Función |
| --- | --- | --- |
| `WG_VPN_PORT` | `51820` | Puerto UDP del host publicado para WireGuard; el puerto interno permanece en `51820`. |
| `WG_UI_PORT` | `51821` | Puerto TCP de la interfaz web en el contenedor y el host. |
| `WG_INSECURE` | `true` | Permite HTTP para el panel local. Usa `false` al proteger el acceso con TLS. |

El primer acceso permite completar el asistente de configuración y crear las credenciales del administrador. No se configuran credenciales iniciales en `.env` para evitar guardar contraseñas en el repositorio o exponerlas innecesariamente al contenedor.

## Persistencia y decisiones de configuración

- `./data` se monta en `/etc/wireguard`; contiene la configuración y los datos persistentes y queda excluida de Git.
- Se fija la etiqueta de imagen `:15`, recomendada por el mantenedor para recibir actualizaciones compatibles dentro de la versión principal.
- La configuración conserva la red bridge IPv4/IPv6, la IP estática, las capacidades y sysctls del ejemplo del mantenedor.
- El panel se publica solo en loopback (`127.0.0.1`) para que HTTP no quede accesible directamente desde la red. `INSECURE=true` es para uso local; no expongas ese panel a Internet.
- La plantilla de proxy no se carga automáticamente. Para usarla, configura una red externa `proxy`, ajusta la exposición del panel y despliega explícitamente con ambos archivos Compose. Configura TLS y limita el proxy de confianza de acuerdo con la documentación del mantenedor.
- `.env`, `data/` y `.DS_Store` están excluidos del repositorio. No incluyas secretos en la imagen ni los publiques en Git.

## Operación

Desde el directorio del proyecto:

```sh
# Ver estado
docker compose ps

# Ver registros
docker compose logs -f wg-easy

# Validar la configuración
docker compose config --quiet

# Actualizar dentro de la etiqueta 15
docker compose up -d --pull always

# Detener y eliminar el contenedor/red, conservando ./data
docker compose down
```

No uses `docker compose down -v` si quieres conservar los datos. Haz una copia de seguridad de `data/` antes de actualizar o modificar la configuración. Para detener, el mantenedor recomienda recrear el estado con `docker compose down` y luego `docker compose up -d`, no limitarse a `stop`/`start`.

## Acceso

- Panel local: <http://localhost:51821>
- Clientes WireGuard: conecta a la IP pública o dominio del host mediante UDP `51820`.

El acceso VPN desde fuera de la red requiere que UDP `51820` esté permitido y correctamente reenviado desde el router/firewall. En un despliegue detrás de proxy, habilita HTTPS y adapta el override antes de publicar el panel.
