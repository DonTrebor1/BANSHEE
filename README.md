# BANSHEE
```
██████╗  █████╗ ███╗   ██╗███████╗██╗  ██╗███████╗███████╗
██╔══██╗██╔══██╗████╗  ██║██╔════╝██║  ██║██╔════╝██╔════╝
██████╔╝███████║██╔██╗ ██║███████╗███████║█████╗  █████╗
██╔══██╗██╔══██║██║╚██╗██║╚════██║██╔══██║██╔══╝  ██╔══╝
██████╔╝██║  ██║██║ ╚████║███████║██║  ██║███████╗███████╗
╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═══╝╚══════╝╚═╝  ╚═╝╚══════╝╚══════╝
```

**Linux Privilege Escalation Automation · DonTrebor1 (Hacksparr0w)**

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Platform](https://img.shields.io/badge/Platform-Linux-orange)
![Use](https://img.shields.io/badge/Use-Authorized%20labs%20only-yellow)

> Solo para entornos controlados y autorizados: HackTheBox, TryHackMe, VulnHub y labs propios.

---

## ¿Qué es BANSHEE?

BANSHEE automatiza la búsqueda de vectores de escalada de privilegios en sistemas Linux. Se ejecuta directamente en la máquina objetivo una vez obtenido acceso inicial, analiza los vectores más comunes, y al final muestra un resumen ordenado por severidad con el exploit exacto para cada hallazgo.

Diseñado para usarse en combinación con **REAPER** (reconocimiento inicial) y **LAZARUS** (cadena AD Windows).

---

## Uso

```bash
# Subir a la máquina objetivo y ejecutar
python3 banshee.py --auto

# Ver plan sin ejecutar nada
python3 banshee.py --plan

# Reanudar sesión anterior
python3 banshee.py --resume banshee_output/banshee_state.json
```

---

## Fases

| # | Fase | Qué detecta |
|---|---|---|
| 1 | Sistema | Usuario, kernel, OS, env con credenciales, usuarios con shell |
| 2 | sudo | NOPASSWD + 30+ binarios GTFOBins + LD_PRELOAD |
| 3 | SUID/SGID | 25+ binarios SUID peligrosos conocidos |
| 4 | Capabilities | cap_setuid, cap_sys_admin, cap_dac_read_search, etc. |
| 5 | Cron | Scripts de cron escribibles + detección con pspy |
| 6 | Archivos | /etc/passwd+shadow, SSH keys, configs con passwords, backups |
| 7 | Kernel | Dirty Pipe, Dirty COW, PwnKit, overlayfs + linux-exploit-suggester |
| 8 | Servicios | Puertos locales (MySQL, Redis, MongoDB, Elasticsearch...) |
| 9 | Contenedores | Grupos docker/lxd/disk + detección de entorno contenedor |
| 10 | Resumen | Todos los vectores ordenados por severidad [CRÍTICO→BAJO] |

---

## Output

```
banshee_output/
├── banshee_state.json    # Estado completo
├── sysinfo.txt           # Información del sistema
├── sudo.txt              # Permisos sudo
├── suid.txt              # Binarios SUID/SGID
├── capabilities.txt      # Linux capabilities
├── cron.txt              # Cron jobs
├── files.txt             # Archivos sensibles
├── kernel.txt            # Análisis de kernel
├── services.txt          # Servicios y procesos
└── containers.txt        # Docker/LXD/grupos
```

---

## Flujo recomendado con el toolkit completo

```
REAPER   →  reconocimiento externo (puertos, subdominios, tecnologías)
    ↓
  Acceso inicial obtenido
    ↓
BANSHEE  →  privesc Linux (sudo, SUID, cron, kernel, contenedores...)
    ↓
  Si el sistema es Windows AD:
    ↓
LAZARUS  →  cadena completa de ataque AD
```

---

## Aviso legal

Este software es exclusivamente para uso en entornos de práctica controlados y autorizados. El uso contra sistemas sin autorización explícita es ilegal.

---

## Autor

**DonTrebor1 (Hacksparr0w)** · Offensive Security · ISO/IEC 27001:2022 LA · ISO/IEC 42001:2023 LA

[![HackTheBox](https://img.shields.io/badge/HackTheBox-Hacksparr0w-9fef00?logo=hackthebox)](https://app.hackthebox.com/profile/Hacksparr0w)
[![GitHub](https://img.shields.io/badge/GitHub-DonTrebor1-181717?logo=github)](https://github.com/DonTrebor1)
