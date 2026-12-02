# sauron-stack-docs

Documentación técnica (Docs as Code) del stack de servicios autohospedados en el VPS **sauron** (OVHcloud, Debian 13). Todo el stack corre en contenedores Docker y se publica a internet a través de **Nginx Proxy Manager** con certificados **Let's Encrypt**.

Este repositorio es también un **vault de Obsidian**: se puede abrir la carpeta con Obsidian y se sincroniza con GitHub mediante el plugin *Obsidian Git*.

## Visión general

| Servicio | URL pública | Para qué sirve |
|---|---|---|
| Nginx Proxy Manager | https://npm.network4all.online | Proxy inverso, certificados SSL y punto único de entrada |
| Uptime Kuma | https://ukuma.network4all.online | Monitorización de disponibilidad de los servicios |
| osTicket | https://osticket.network4all.online | Sistema de tickets de soporte |
| Portainer CE | https://portainer.internet4all.es | Gestión gráfica de los contenedores Docker de sauron |
| BookStack | https://bookstack.internet4all.es | Wiki del equipo (procedimientos, guías y enlaces a esta documentación) |

Solo NPM publica puertos en el host (80 y 443, y el 81 únicamente en `127.0.0.1`). El resto de servicios no exponen puertos: solo son accesibles a través de NPM por la red Docker `proxy-net`.

## Tecnologías

| Tecnología | Versión / imagen |
|---|---|
| Sistema operativo | Debian 13 (trixie) en VPS de OVHcloud |
| Contenedores | Docker Engine + Docker Compose plugin |
| Proxy inverso | `jc21/nginx-proxy-manager:latest` |
| Monitorización | `louislam/uptime-kuma:1` |
| Tickets | `hlhd/osticket:latest` + `mariadb:11.4` |
| Gestión Docker | `portainer/portainer-ce:lts` |
| Wiki | `lscr.io/linuxserver/bookstack:latest` + `mariadb:11.4` |
| DNS | Nominalia (`internet4all.es`, `network4all.online`) |
| Certificados | Let's Encrypt (emitidos y renovados por NPM) |
| Documentación | Markdown + Mermaid, Obsidian, BookStack |

## Documentación completa

- [Arquitectura](docs/architecture.md): diagramas de red y contenedores, flujo de una petición y modelo de datos.
- [Despliegue](docs/deployment.md): guía paso a paso para levantar el stack desde cero.
- [Manual de usuario y troubleshooting](docs/user_manual.md): uso de cada servicio y resolución de problemas.
- [Bitácora del proyecto](docs/bitacora/): decisiones técnicas (ADR), incidencias y actas.

## Estructura del repositorio

```text
sauron-stack-docs/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── deployment.md
│   ├── user_manual.md
│   ├── img/                  capturas usadas en la documentación
│   └── bitacora/
│       ├── adr/              Architecture Decision Records
│       ├── incidencias/      registro de errores y su solución
│       └── actas/            actas de reuniones y reparto de tareas
└── stacks/                   docker-compose.yml de cada servicio
    ├── npm/
    ├── uptime-kuma/
    ├── osticket/             incluye .env.example (el .env real nunca se sube)
    ├── portainer/
    └── bookstack/            incluye .env.example
```

## Autor

Alejandro Ramos Pérez · 2.º ASIR · IES Politécnico Jesús Marín · GitHub: [MrAlerra](https://github.com/MrAlerra)
