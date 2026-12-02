# ADR-0001: Documentación en Git + Obsidian y wiki en BookStack

- **Estado:** Aceptado
- **Fecha:** 2026-12-02
- **Responsable:** Alejandro Ramos Pérez

## Contexto

El stack de sauron necesita documentación que cualquier miembro del equipo pueda seguir para desplegarlo y mantenerlo, y un sitio donde registrar decisiones, incidencias y reuniones. El uso de Obsidian es obligatorio en la práctica.

## Decisión

- La documentación técnica vive en **Markdown dentro de este repositorio** (Docs as Code), junto a los `docker-compose.yml`.
- El repositorio se edita como **vault de Obsidian** y se sincroniza con GitHub con el plugin **Obsidian Git** (commit y sincronización automáticos cada 10 minutos).
- Los diagramas se escriben en **Mermaid**, que se ve igual en Obsidian y en GitHub.
- Como wiki de equipo se despliega **BookStack** en sauron, organizada en estantes, libros y páginas. BookStack **enlaza** al repositorio en vez de copiar su contenido.

## Alternativas descartadas

- **Obsidian Sync (de pago) o Self-hosted LiveSync:** sincronizan notas, pero sin historial de cambios auditable como el de Git.
- **Wiki.js:** muy buena con Git, pero BookStack tiene una jerarquía más clara para usuarios no técnicos.
- **Confluence:** propietario y de pago; no tiene sentido para un proyecto autohospedado pequeño.
- **Documentos Word:** no versionables ni revisables por cambios.

## Consecuencias

- La documentación tiene historial completo (quién cambió qué y cuándo) gracias a Git.
- Hay que tener Git instalado y la sesión de GitHub correcta en cada equipo que edite el vault (ver [INC-0001](../incidencias/INC-0001-push-403-credenciales.md)).
- Se evita duplicar: lo técnico está en el repo, y BookStack queda para procedimientos y guías de usuario.
