# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según la política uniforme `<año-release.minor>` (`AAAA-L.M`).

## [2027-A.0] - 2026-12-02

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **config**: parametrizar usuarios ignorados de github y remitente de correo (QoL 1 y 2) (`0df3334`)
- **concurrency**: incorporar LockUtils para control de ejecuciones concurrentes (`61b8b90`)
- **services**: integrar servicios de GitHub, Supabase, sincronizacion de entregas y correo (`9773f30`)
- **core**: inicializar estructura base y configuracion de Google Apps Script (`3be9316`)

### Documentación

- **qol**: enlaces relativos en lugar de rutas file:// de la máquina del docente (N-ECO-17) (`e68d286`)
- **qol**: actualizar catalogo de mejoras en gestion (`d3a62fd`)
- registrar catalogo de 40 propuestas de mejora de calidad de vida (`d2c5ad9`)

### Mantenimiento

- agrega workflow de tests unitarios (N-GESTION-01) (`d64cb4d`)
- **git**: untrack __pycache__ artifacts and update .gitignore (`9113550`)
- incorporar arnes de pruebas unitarias locales y soporte claspignore (`d78a921`)
