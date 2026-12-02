# Manual de usuario y troubleshooting

## 1. Accesos

| Servicio | URL | Quién lo usa |
|---|---|---|
| Nginx Proxy Manager | https://npm.network4all.online | Administrador del sistema |
| Uptime Kuma | https://ukuma.network4all.online | Administrador y equipo técnico |
| osTicket (clientes) | https://osticket.network4all.online | Usuarios que piden soporte |
| osTicket (agentes) | https://osticket.network4all.online/scp | Equipo de soporte |
| Portainer | https://portainer.internet4all.es | Administrador del sistema |
| BookStack | https://bookstack.internet4all.es | Todo el equipo |

Las credenciales no están en este repositorio. Los secretos de osTicket y BookStack están en el `.env` de cada stack en el servidor; el resto se crearon en el primer acceso a cada aplicación.

## 2. Uso básico de cada servicio

### Nginx Proxy Manager

- **Publicar un servicio nuevo:** *Hosts → Proxy Hosts → Add Proxy Host*. En *Forward Hostname* se pone el **nombre del contenedor** (no una IP) y el contenedor tiene que estar en la red `proxy-net`.
- **Certificado:** en la pestaña *SSL*, *Request a new SSL Certificate* y marcar *Force SSL*. NPM lo renueva solo antes de que caduque.
- **Ver certificados:** *SSL Certificates*, donde se ve la fecha de caducidad de cada uno.

<!-- Captura sugerida: docs/img/npm-proxy-hosts.png -->

### Uptime Kuma

- **Añadir un monitor:** *Add New Monitor*, tipo *HTTP(s)*, poner la URL pública del servicio e intervalo de 60 segundos.
- **Ver el estado:** el panel principal muestra cada monitor en verde (arriba) o rojo (caído), con el porcentaje de disponibilidad.
- Se recomienda tener un monitor por cada URL de la tabla de accesos.

<!-- Captura sugerida: docs/img/uptime-kuma-panel.png -->

### osTicket

- **Cliente:** en la portada, *Open a New Ticket*, rellenar el formulario y guardar el número de ticket para consultarlo después en *Check Ticket Status*.
- **Agente:** entrar en `/scp`, pestaña *Tickets*, abrir un ticket, responder en *Post Reply* y cambiar el estado (*Open*, *Resolved*, *Closed*).
- **Administración:** botón *Admin Panel* para departamentos, temas de ayuda (*Help Topics*) y agentes.

<!-- Captura sugerida: docs/img/osticket-tickets.png -->

### Portainer

- **Ver contenedores:** *Home → local → Containers*. Muestra el estado, los puertos y las redes de cada contenedor.
- **Logs y consola:** dentro de un contenedor, *Logs* o *Console*.
- Los stacks se gestionan desde la terminal con `docker compose` (ver [despliegue](deployment.md)), así que en Portainer aparecen como *Limited* y se usa sobre todo para consultar.

<!-- Captura sugerida: docs/img/portainer-containers.png -->

### BookStack

- **Organización:** *Estantes → Libros → Capítulos → Páginas*. Hay un estante por área del proyecto (visión general, arquitectura, operaciones e incidencias).
- **Crear una página:** entrar en el libro → *Nueva página*. El editor puede ser visual o Markdown (menú del editor → *Cambiar a editor Markdown*).
- **Responsable de cada página:** se indica con la etiqueta `responsable` (en la barra lateral del editor, *Etiquetas*).
- **Historial:** en cada página, menú → *Revisiones* muestra quién cambió qué y cuándo, y permite restaurar versiones.
- **Regla:** la wiki no copia lo que ya está en este repositorio; **enlaza** a él.

<!-- Captura sugerida: docs/img/bookstack-estantes.png -->

## 3. Comandos de diagnóstico

Siempre en sauron, con el usuario `alejandro`:

| Para qué | Comando |
|---|---|
| Estado de todos los contenedores | `docker ps --format "table {{.Names}}\t{{.Status}}"` |
| Últimos logs de un contenedor | `docker logs --tail 20 osticket` |
| Puertos que escuchan en el host | `ss -tlnp` |
| Qué contenedores están en proxy-net | `docker network inspect proxy-net --format '{{range .Containers}}{{.Name}} {{end}}'` |
| Validar un compose | `docker compose config --quiet && echo "compose OK"` |

## 4. Troubleshooting

### 502 Bad Gateway al abrir un subdominio

**Causa:** NPM no llega al contenedor de destino.

1. Comprobar que el contenedor está levantado: `docker ps --format "table {{.Names}}\t{{.Status}}"`.
2. Comprobar que está en `proxy-net`: `docker network inspect proxy-net --format '{{range .Containers}}{{.Name}} {{end}}'`.
3. Revisar en NPM que el *Forward Hostname*, el puerto y el esquema (http/https) son los de la [tabla de arquitectura](architecture.md#4-publicación-en-npm-proxy-hosts). Portainer, por ejemplo, va por **https**.
4. Si estaba caído: `docker compose up -d` en la carpeta del stack.

### No se puede emitir o renovar un certificado

**Causa habitual:** Let's Encrypt no puede validar el dominio por el puerto 80.

1. `dig +short subdominio` debe devolver `51.77.200.125`.
2. `ss -tlnp | grep ':80 '` debe mostrar el 80 en `0.0.0.0`.
3. Revisar que el firewall de OVH no bloquea el 80.
4. Ver el error concreto: `docker logs --tail 20 npm`.

### osTicket: error de conexión con la base de datos

**Causa:** la contraseña de `DB_PASSWORD` del `.env` no coincide con la del usuario `osticket` en MariaDB, o `osticket-db` no está levantado.

1. `docker ps --filter name=osticket --format "table {{.Names}}\t{{.Status}}"`.
2. `docker logs --tail 20 osticket-db`.
3. Si se cambió la contraseña en el `.env` después de la instalación, hay que cambiarla también dentro de MariaDB (`ALTER USER`), porque las variables `MARIADB_*` solo se aplican la primera vez. Ver [INC-0002](bitacora/incidencias/INC-0002-secretos-en-claro.md).

### Portainer muestra "timeout" al crear el administrador

**Causa:** han pasado más de 5 minutos desde el arranque.

```bash
cd ~/stacks/portainer
docker compose down
docker compose up -d
```

### No se puede entrar al panel de NPM por `IP:81`

**No es un error:** el puerto 81 solo escucha en `127.0.0.1` por diseño ([ADR-0002](bitacora/adr/ADR-0002-npm-punto-unico-entrada.md)). Se entra por `https://npm.network4all.online`. Si NPM no funcionara, se usa un túnel SSH: `ssh -L 8181:127.0.0.1:81 alejandro@51.77.200.125` y `http://localhost:8181`.

### BookStack: el log se queda en "Waiting for DB to be available"

**Causa:** `bookstack-db` no ha arrancado o la contraseña `DB_PASSWORD` no coincide.

1. `docker ps --filter name=bookstack --format "table {{.Names}}\t{{.Status}}"`.
2. `docker logs --tail 20 bookstack-db`.
3. Igual que en osTicket, si se cambió la contraseña en el `.env` después de la instalación, hay que cambiarla también dentro de MariaDB.

### BookStack: enlaces rotos, estilos que no cargan o redirección a otra URL

**Causa:** `APP_URL` en el compose no coincide con la URL con la que se accede. Debe ser exactamente `https://bookstack.internet4all.es`. Tras corregirlo: `docker compose down` y `docker compose up -d`.

### Uptime Kuma no actualiza el panel en tiempo real

**Causa:** falta activar *Websockets Support* en el proxy host de `ukuma.network4all.online` en NPM.
