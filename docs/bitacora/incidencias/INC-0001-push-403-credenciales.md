# INC-0001: Error 403 al hacer push desde Obsidian

- **Fecha:** 2026-12-02
- **Gravedad:** Baja
- **Estado:** Resuelta

## Síntoma

Al ejecutar *Git: Commit-and-sync* en Obsidian, el commit se hacía en local pero el push fallaba:

```text
remote: Permission to MrAlerra/sauron-stack-docs.git denied to aramper2304.
fatal: unable to access 'https://github.com/MrAlerra/sauron-stack-docs.git/': The requested URL returned error: 403
```

## Causa

El Administrador de credenciales de Windows tenía guardado el inicio de sesión de otra cuenta de GitHub (`aramper2304`), sin permisos sobre el repositorio de `MrAlerra`. Git usaba esa credencial automáticamente.

## Solución

1. Borrar la credencial guardada de GitHub:
   ```powershell
   cmdkey /list | findstr github
   cmdkey /delete:LegacyGeneric:target=git:https://github.com
   ```
2. Hacer un push desde PowerShell para volver a iniciar sesión, esta vez con la cuenta correcta:
   ```powershell
   cd $HOME\Documents\sauron-stack-docs
   git push
   ```
3. Volver a lanzar *Git: Commit-and-sync* en Obsidian: ya no da error.

## Cómo evitarlo

Antes de clonar un repo en un equipo nuevo, comprobar con `cmdkey /list | findstr github` qué cuenta hay guardada y que el navegador tiene abierta la sesión de la cuenta propietaria del repositorio.
