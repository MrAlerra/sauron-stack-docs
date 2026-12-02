# Despliegue

Guía para desplegar el stack completo **desde cero** en un VPS nuevo. Siguiéndola en orden, cualquier persona del equipo debe poder dejar los cinco servicios funcionando con HTTPS.

## 1. Requisitos previos

| Requisito | Detalle |
|---|---|
| Servidor | VPS con Debian 13 (trixie), IP pública fija. En producción: sauron, 51.77.200.125 |
| Acceso | Usuario no root con `sudo` y acceso SSH por llave (en sauron: `alejandro`) |
| Dominios | Acceso al panel DNS de Nominalia de `internet4all.es` y `network4all.online` |
| Puertos abiertos | 80/tcp y 443/tcp hacia el VPS (el 80 es obligatorio para validar Let's Encrypt) |
| Software | Docker Engine y el plugin Docker Compose (se instalan en el paso 3) |
| Repositorio | Este repo, con los compose en `stacks/` |

## 2. Registros DNS

En el panel de Nominalia, crear un registro **A** por subdominio apuntando a la IP del VPS:

| Registro | Tipo | Valor |
|---|---|---|
| npm.network4all.online | A | 51.77.200.125 |
| ukuma.network4all.online | A | 51.77.200.125 |
| osticket.network4all.online | A | 51.77.200.125 |
| portainer.internet4all.es | A | 51.77.200.125 |
| bookstack.internet4all.es | A | 51.77.200.125 |

Comprobar desde cualquier equipo que resuelven bien antes de seguir:

```bash
dig +short osticket.network4all.online
```

Debe devolver `51.77.200.125`.

## 3. Instalar Docker y Docker Compose

Desde el repositorio oficial de Docker para Debian:

```bash
sudo apt update
sudo apt install -y ca-certificates curl git
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Permitir que el usuario use Docker sin `sudo` (hay que cerrar sesión y volver a entrar):

```bash
sudo usermod -aG docker $USER
```

Comprobar:

```bash
docker --version
docker compose version
```

## 4. Descargar los stacks

```bash
cd ~
git clone https://github.com/MrAlerra/sauron-stack-docs.git
cp -r sauron-stack-docs/stacks ~/stacks
ls ~/stacks
```

Debe mostrar `bookstack  npm  osticket  portainer  uptime-kuma`.

## 5. Crear la red compartida

Todos los servicios que publica NPM comparten la red externa `proxy-net`. Se crea **una sola vez** y antes que ningún stack:

```bash
docker network create proxy-net
docker network ls --filter name=proxy-net
```

## 6. Levantar Nginx Proxy Manager

```bash
cd ~/stacks/npm
docker compose up -d
docker ps --filter name=npm --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
ss -tlnp | grep -E ':(80|81|443) '
```

Debe verse el 80 y el 443 en `0.0.0.0` y el 81 en `127.0.0.1`.

Como el panel solo escucha en local, el primer acceso se hace con un túnel SSH desde el PC:

```bash
ssh -L 8181:127.0.0.1:81 alejandro@51.77.200.125
```

Y en el navegador del PC: `http://localhost:8181`. Crear el usuario administrador (según la versión de NPM aparece un asistente o hay que entrar con `admin@example.com` / `changeme` y cambiarlo).

Después, en **Hosts → Proxy Hosts → Add Proxy Host**, crear el primero para el propio panel:

| Campo | Valor |
|---|---|
| Domain Names | npm.network4all.online |
| Scheme / Forward Hostname / Port | http / npm / 81 |
| Block Common Exploits | activado |
| Pestaña SSL | Request a new SSL Certificate, Force SSL, HTTP/2 |

A partir de aquí el panel se usa en `https://npm.network4all.online` y el túnel ya no hace falta.

## 7. Levantar Uptime Kuma

```bash
cd ~/stacks/uptime-kuma
docker compose up -d
```

En NPM, nuevo proxy host: `ukuma.network4all.online` → `http` / `uptime-kuma` / `3001`, con **Websockets Support activado** (Uptime Kuma lo necesita para actualizar el panel en tiempo real) y SSL como en el paso anterior.

Abrir `https://ukuma.network4all.online` y crear el usuario administrador.

## 8. Levantar osTicket

osTicket necesita contraseñas, que van en un archivo `.env` que **nunca** se sube al repositorio. Se parte de la plantilla:

```bash
cd ~/stacks/osticket
cp .env.example .env
openssl rand -hex 16
nano .env
chmod 600 .env
```

Usar `openssl rand -hex 16` para generar cada contraseña y el `INSTALL_SECRET`. Validar el compose y levantar:

```bash
docker compose config --quiet && echo "compose OK"
docker compose up -d
docker ps --filter name=osticket --format "table {{.Names}}\t{{.Status}}"
```

Los dos contenedores deben estar **Up** (`osticket` tarda unos segundos en ponerse *healthy* mientras instala la base de datos la primera vez).

En NPM: `osticket.network4all.online` → `http` / `osticket` / `8080`, con SSL.

Panel de agentes: `https://osticket.network4all.online/scp`, usuario `ostadmin` y la contraseña `ADMIN_PASS` del `.env`.

## 9. Levantar Portainer

```bash
cd ~/stacks/portainer
docker compose up -d
```

En NPM: `portainer.internet4all.es` → **`https`** / `portainer` / `9443`, con SSL.

**Importante:** Portainer obliga a crear el usuario administrador en los **5 minutos** siguientes al arranque. Si se pasa el tiempo, se reinicia el stack:

```bash
docker compose down
docker compose up -d
```

## 10. Levantar BookStack

BookStack necesita una clave de aplicación (`APP_KEY`) y el UID/GID del usuario para que los archivos de `config` sean suyos. Todo va en el `.env`:

```bash
cd ~/stacks/bookstack
cp .env.example .env
id -u
id -g
docker run -it --rm --entrypoint /bin/bash lscr.io/linuxserver/bookstack:latest appkey
openssl rand -hex 16
nano .env
chmod 600 .env
```

- `PUID` y `PGID`: los números de `id -u` e `id -g` (en sauron, `1003`).
- `APP_KEY`: la última línea del comando `appkey`, entera, empezando por `base64:`.
- Contraseñas: una distinta de `openssl rand -hex 16` para cada variable.

Validar y levantar:

```bash
docker compose config --quiet && echo "compose OK"
docker compose up -d
docker logs --tail 3 bookstack
```

Hay que esperar a que el log muestre `[ls.io-init] done.` (la primera vez crea las tablas y tarda alrededor de un minuto).

En NPM: `bookstack.internet4all.es` → `http` / `bookstack` / `80`, con SSL.

Primer acceso en `https://bookstack.internet4all.es` con `admin@admin.com` / `password`. **Cambiar inmediatamente** el correo y la contraseña en *Mi cuenta*, y poner el idioma en Español.

`APP_URL` en el compose debe ser exactamente la URL pública con `https`; si no coincide, los enlaces y redirecciones de BookStack fallan.

## 11. Comprobación final

```bash
docker ps --format "table {{.Names}}\t{{.Status}}"
ss -tlnp | grep docker-proxy
```

Solo deben aparecer puertos de `npm` en el `ss`. Después, abrir las cinco URL en el navegador y comprobar que todas cargan con el candado de HTTPS.

## 12. Operaciones habituales

| Tarea | Comando (dentro de la carpeta del stack) |
|---|---|
| Parar un stack | `docker compose down` |
| Arrancar un stack | `docker compose up -d` |
| Actualizar imágenes | `docker compose pull` y después `docker compose up -d` |
| Ver los últimos logs | `docker compose logs --tail 20` |
| Ver la configuración final | `docker compose config` |

### Copia de seguridad de un stack

Ejemplo con osTicket (el directorio `db` pertenece al usuario del contenedor, por eso se usa `sudo`):

```bash
cd ~/stacks
docker compose -f osticket/docker-compose.yml down
sudo tar czf ~/backup-osticket-$(date +%F).tar.gz osticket
docker compose -f osticket/docker-compose.yml up -d
ls -lh ~/backup-osticket-*.tar.gz
```
