# ADR-0002: NPM como punto único de entrada y panel solo en local

- **Estado:** Aceptado
- **Fecha:** 2026-12-02
- **Responsable:** Alejandro Ramos Pérez

## Contexto

En sauron corren varios servicios web en contenedores. Si cada uno publicara su propio puerto, habría más superficie de ataque, cada servicio tendría que gestionar su certificado y los usuarios tendrían que recordar puertos.

Además, el panel de administración de NPM (puerto 81) estaba publicado en `0.0.0.0:81`, es decir, accesible desde internet por HTTP sin cifrar.

## Decisión

- **Nginx Proxy Manager** es el único contenedor que publica puertos en el host: `80` y `443`.
- El resto de servicios no tienen `ports:` y solo están en la red `proxy-net`; NPM los alcanza por el nombre del contenedor.
- El puerto 81 se publica solo en `127.0.0.1:81` y el panel se usa por `https://npm.network4all.online`.

## Alternativas descartadas

- **Publicar cada servicio en su puerto:** más puertos abiertos y sin TLS centralizado.
- **Nginx a mano con certbot:** funciona (se usó en la P12), pero NPM simplifica la gestión de muchos subdominios y renueva los certificados solo.
- **Traefik:** muy potente, pero se configura con etiquetas en los compose y es menos visual para el equipo.

## Consecuencias

- Todo el tráfico externo va cifrado y pasa por un solo punto, fácil de vigilar.
- Si NPM se cae, se caen todos los servicios a la vez: por eso hay un monitor para cada URL en Uptime Kuma.
- Si NPM no arranca, al panel solo se llega con un túnel SSH (`ssh -L 8181:127.0.0.1:81 …`).
- Comprobación: `ss -tlnp | grep ':81 '` debe mostrar `127.0.0.1:81`.
