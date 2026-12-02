# INC-0002: Secretos en claro y panel de NPM expuesto

- **Fecha:** 2026-12-02
- **Gravedad:** Alta
- **Estado:** Resuelta

## Síntoma

Al revisar los compose para documentarlos se detectó:

- El compose de osTicket tenía las contraseñas de MariaDB y del administrador escritas directamente, y con valores de ejemplo.
- `docker ps` mostraba `0.0.0.0:80-81->80-81/tcp` en `npm`: el panel de administración de NPM estaba accesible desde internet por HTTP.

## Causa

Los compose se crearon para pruebas y se quedaron así al pasar a producción.

## Solución

1. Cambio de la contraseña del administrador de osTicket desde su panel (*Profile → Change Password*).
2. Cambio de las contraseñas de MariaDB dentro del contenedor con `ALTER USER`, porque las variables `MARIADB_*` solo se aplican en la primera instalación.
3. Secretos movidos a `~/stacks/osticket/.env` con `chmod 600` y el compose reescrito con `${VARIABLES}` ([ADR-0003](../adr/ADR-0003-secretos-en-env.md)).
4. Puerto 81 de NPM cambiado a `127.0.0.1:81:81` ([ADR-0002](../adr/ADR-0002-npm-punto-unico-entrada.md)).
5. Comprobación:
   ```bash
   docker compose config --quiet && echo "compose OK"
   ss -tlnp | grep ':81 '
   ```

## Cómo evitarlo

- No escribir nunca contraseñas en un compose: usar siempre `.env` desde el principio.
- Antes de dar un stack por terminado, revisar con `ss -tlnp` qué puertos quedan abiertos al exterior.
