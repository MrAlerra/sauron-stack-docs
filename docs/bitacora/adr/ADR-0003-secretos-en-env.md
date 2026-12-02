# ADR-0003: Secretos en archivo .env fuera del repositorio

- **Estado:** Aceptado
- **Fecha:** 2026-12-02
- **Responsable:** Alejandro Ramos Pérez

## Contexto

Los compose se suben a un repositorio **público** para documentar el despliegue. El compose de osTicket tenía las contraseñas escritas directamente.

## Decisión

- Las contraseñas y secretos van en un archivo `.env` en la carpeta de cada stack, con permisos `600`.
- El compose solo contiene referencias del tipo `${DB_PASSWORD}`; Docker Compose lee el `.env` automáticamente.
- En el repositorio se sube una plantilla vacía, `.env.example`, y el `.gitignore` bloquea cualquier `.env`.
- Las contraseñas se generan con `openssl rand -hex 16`.

## Alternativas descartadas

- **Docker secrets:** más seguro, pero pensado para Swarm y no todas las imágenes lo soportan.
- **Gestor de secretos externo (Vault, Bitwarden):** demasiado complejo para el tamaño del proyecto.

## Consecuencias

- Los compose se pueden publicar y enseñar sin exponer nada.
- El `.env` no está en Git: hay que incluirlo en las copias de seguridad del servidor.
- Las variables `MARIADB_*` y `ADMIN_*` solo se usan en la primera instalación; para cambiar una contraseña después hay que hacerlo también dentro de la aplicación.
