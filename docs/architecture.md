# Arquitectura

Este documento describe cómo está montado el stack de sauron: qué contenedores hay, cómo se comunican, qué se publica a internet y dónde se guardan los datos.

## 1. Esquema general

Todo el tráfico de internet entra por **un único punto**: Nginx Proxy Manager (NPM), en los puertos 80 y 443 del VPS. NPM termina el TLS con certificados Let's Encrypt y reenvía cada subdominio al contenedor que corresponde, usando el **nombre del contenedor** dentro de la red Docker `proxy-net`.

```mermaid
flowchart LR
    U["Usuario<br/>(navegador)"]
    DNS["DNS Nominalia<br/>internet4all.es<br/>network4all.online"]

    subgraph SAURON["VPS sauron · OVHcloud · Debian 13 · 51.77.200.125"]
        subgraph PN["Red Docker proxy-net (externa)"]
            NPM["npm<br/>Nginx Proxy Manager<br/>host :80 :443<br/>127.0.0.1:81"]
            UK["uptime-kuma<br/>:3001"]
            PT["portainer<br/>:9443"]
            OT["osticket<br/>:8080"]
            BS["bookstack<br/>:80"]
        end
        subgraph IN["Red Docker osticket_interna"]
            DB[("osticket-db<br/>MariaDB 11.4<br/>:3306")]
        end
        subgraph IN2["Red Docker bookstack_interna"]
            BDB[("bookstack-db<br/>MariaDB 11.4<br/>:3306")]
        end
        SOCK["/var/run/docker.sock"]
    end

    U -. "1. resuelve el subdominio" .-> DNS
    U -- "2. HTTPS :443" --> NPM
    NPM -- "ukuma.network4all.online" --> UK
    NPM -- "portainer.internet4all.es" --> PT
    NPM -- "osticket.network4all.online" --> OT
    NPM -- "bookstack.internet4all.es" --> BS
    OT -- "SQL" --> DB
    BS -- "SQL" --> BDB
    PT -. "gestiona Docker" .-> SOCK
```

Puntos clave del diseño:

- **Un solo punto de entrada.** Solo el contenedor `npm` publica puertos en el host. Uptime Kuma, osTicket y Portainer no tienen sección `ports:`, así que no se puede llegar a ellos saltándose el proxy.
- **Panel de NPM solo en local.** El puerto 81 (administración de NPM) está publicado en `127.0.0.1:81`. Desde internet solo se accede por `https://npm.network4all.online`, con certificado.
- **Bases de datos aisladas.** `osticket-db` y `bookstack-db` están cada una en su red interna (`osticket_interna` y `bookstack_interna`). NPM y el resto de contenedores no las ven; solo su aplicación, que está en su red interna y en `proxy-net`.
- **Resolución por nombre.** NPM reenvía a `http://osticket:8080`, `http://uptime-kuma:3001`… gracias al DNS interno de Docker en `proxy-net`. Si cambia la IP de un contenedor, no hay que tocar NPM.

## 2. Flujo de una petición

Ejemplo: un usuario abre `https://osticket.network4all.online`.

```mermaid
sequenceDiagram
    participant N as Navegador
    participant D as DNS Nominalia
    participant P as npm (sauron:443)
    participant O as osticket:8080
    participant B as osticket-db:3306

    N->>D: ¿IP de osticket.network4all.online?
    D-->>N: 51.77.200.125
    N->>P: HTTPS (TLS con certificado Let's Encrypt)
    P->>O: HTTP por la red proxy-net
    O->>B: consulta SQL por la red interna
    B-->>O: datos
    O-->>P: página HTML
    P-->>N: respuesta cifrada
```

## 3. Contenedores, puertos y redes

| Contenedor | Imagen | Puerto interno | Publicado en el host | Redes |
|---|---|---|---|---|
| npm | jc21/nginx-proxy-manager:latest | 80, 81, 443 | 0.0.0.0:80, 0.0.0.0:443, 127.0.0.1:81 | proxy-net |
| uptime-kuma | louislam/uptime-kuma:1 | 3001 | no | proxy-net |
| osticket | hlhd/osticket:latest | 8080 | no | proxy-net, osticket_interna |
| osticket-db | mariadb:11.4 | 3306 | no | osticket_interna |
| portainer | portainer/portainer-ce:lts | 9443 | no | proxy-net |
| bookstack | lscr.io/linuxserver/bookstack:latest | 80 | no | proxy-net, bookstack_interna |
| bookstack-db | mariadb:11.4 | 3306 | no | bookstack_interna |

## 4. Publicación en NPM (proxy hosts)

| Subdominio | Destino (Forward) | SSL |
|---|---|---|
| npm.network4all.online | http://npm:81 | Let's Encrypt |
| ukuma.network4all.online | http://uptime-kuma:3001 | Let's Encrypt |
| osticket.network4all.online | http://osticket:8080 | Let's Encrypt |
| portainer.internet4all.es | https://portainer:9443 | Let's Encrypt |
| bookstack.internet4all.es | http://bookstack:80 | Let's Encrypt |

Portainer se reenvía por **https** porque su puerto 9443 solo habla HTTPS (con un certificado autofirmado interno). NPM pone delante el certificado válido de Let's Encrypt.

En NPM también hay publicados otros servicios de prácticas que no forman parte de este stack (`apache`, `lamp` y `php` en internet4all.es).

## 5. Persistencia de datos

| Servicio | Tipo | Origen en el host | Destino en el contenedor | Qué contiene |
|---|---|---|---|---|
| npm | bind mount | `~/stacks/npm/data` | `/data` | Base de datos de NPM, proxy hosts, configuración de nginx |
| npm | bind mount | `~/stacks/npm/letsencrypt` | `/etc/letsencrypt` | Certificados y claves de Let's Encrypt |
| uptime-kuma | volumen | `kuma_data` | `/app/data` | Monitores, historial y usuarios |
| osticket-db | bind mount | `~/stacks/osticket/db` | `/var/lib/mysql` | Base de datos de osTicket |
| portainer | volumen | `portainer_data` | `/data` | Configuración y usuarios de Portainer |
| portainer | bind mount | `/var/run/docker.sock` | `/var/run/docker.sock` | Socket de Docker para poder gestionar el host |
| bookstack | bind mount | `~/stacks/bookstack/config` | `/config` | Configuración, imágenes subidas y claves de BookStack |
| bookstack-db | bind mount | `~/stacks/bookstack/db` | `/var/lib/mysql` | Base de datos de la wiki |

## 6. Modelo de datos de osTicket (simplificado)

osTicket guarda todo en MariaDB con tablas con prefijo `ost_`. Estas son las principales y cómo se relacionan:

```mermaid
erDiagram
    ost_user ||--o{ ost_ticket : "abre"
    ost_staff ||--o{ ost_ticket : "tiene asignado"
    ost_department ||--o{ ost_ticket : "agrupa"
    ost_help_topic ||--o{ ost_ticket : "clasifica"
    ost_department ||--o{ ost_staff : "contiene"
    ost_ticket ||--|| ost_thread : "tiene"
    ost_thread ||--o{ ost_thread_entry : "contiene mensajes"

    ost_ticket {
        int ticket_id PK
        varchar number
        int user_id FK
        int staff_id FK
        int dept_id FK
        int topic_id FK
        int status_id
        datetime created
    }
    ost_user {
        int id PK
        varchar name
        int default_email_id
    }
    ost_staff {
        int staff_id PK
        varchar username
        int dept_id FK
    }
    ost_thread_entry {
        int id PK
        int thread_id FK
        varchar poster
        text body
    }
```

Para comprobar las tablas en el servidor:

```bash
docker exec -it osticket-db mariadb -uosticket -p osticket -e "SHOW TABLES LIKE 'ost_ticket%';"
```

## 7. Seguridad aplicada

- Contraseñas y secretos de osTicket y BookStack en un archivo `.env` con permisos `600`, fuera del repositorio (en el repo solo está `.env.example`).
- Todo el tráfico externo va cifrado con TLS; los certificados los renueva NPM automáticamente.
- Portainer arranca con `no-new-privileges:true`.
- Ver las decisiones completas en la [bitácora de ADRs](bitacora/adr/).
