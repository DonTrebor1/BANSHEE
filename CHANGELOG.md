# Changelog

## [1.0.0] — 2026-07-05

### Added
- Fase 1: Información del sistema (kernel, OS, usuario, env con credenciales)
- Fase 2: sudo — NOPASSWD + 30+ binarios GTFOBins + LD_PRELOAD injection
- Fase 3: SUID/SGID — 25+ binarios peligrosos con exploit directo
- Fase 4: Linux Capabilities — cap_setuid, cap_sys_admin, cap_dac_read_search...
- Fase 5: Cron jobs — detección de scripts escribibles + guía pspy
- Fase 6: Archivos sensibles — /etc/passwd+shadow, SSH keys, configs, backups
- Fase 7: Kernel exploits — Dirty Pipe, Dirty COW, PwnKit + linux-exploit-suggester
- Fase 8: Servicios internos — puertos locales (MySQL, Redis, MongoDB...)
- Fase 9: Docker/LXD/contenedores — grupos peligrosos + detección de entorno
- Fase 10: Resumen ordenado por severidad [CRÍTICO → BAJO] con exploit exacto
- Modo --plan sin ejecución
- Estado persistente entre sesiones (--resume)
