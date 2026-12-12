# Centinela

**Panel SOC defensivo para Kali Linux**

![CI](https://github.com/Heran76/centinela-soc/actions/workflows/ci.yml/badge.svg)
![Python](https://img.shields.io/badge/python-3.12-blue)
![Docker](https://img.shields.io/badge/docker-ready-2496ED)
![License](https://img.shields.io/badge/license-MIT-green)

Centinela es una versión de laboratorio de un SOC (Security Operations Center):
un panel web que vigila la salud del sistema, los intentos de fuerza bruta SSH,
los eventos por gravedad, la retención de logs, la integridad SHA-256, la red,
las identidades, los privilegios y la trazabilidad de accesos. Está construido
con Streamlit, con arquitectura modular, tests, CI y Docker.

Lo desarrolló Antonio Heredia Morante para el módulo MF0490_3 «Gestión de
servicios en el sistema informático». Para montarlo paso a paso desde cero hay
un manual aparte de 45 páginas (Manual Mini-SOC v4). Es un proyecto docente:
no sustituye a un SOC de producción.

<!-- Captura: añade docs/captura-panel.png y descomenta la línea siguiente.
![Panel principal](docs/captura-panel.png)
-->

## Qué vigila

| Área | Qué muestra |
| --- | --- |
| Sistema | CPU, RAM disponible y tráfico de red (`psutil`) |
| SSH | Intentos fallidos por IP, con alerta a partir de 5 fallos |
| Eventos | WARNING, ERROR y CRITICAL de hoy en `journald` |
| Retención | Tamaño y antigüedad de `auth.log`, `syslog` y `kern.log` |
| Red | Latencia y pérdida hacia la puerta de enlace y hacia Internet, velocidad, DNS, HTTPS, SSH y conexiones TCP por estado |
| Integridad | Huella SHA-256 del registro del propio panel |
| Identidades | Usuarios, estado de contraseña, último acceso y cuentas inactivas |
| Privilegios | Grupos `sudo` y `adm`, y cuentas con UID 0 que no se llaman `root` |
| Permisos | `/etc/passwd`, `/etc/shadow`, `/etc/group` y `/etc/sudoers` frente a lo esperado |
| Accesos | Sesiones SSH abiertas hoy, con alerta si entra `root` directamente |

## Inicio rápido

```bash
git clone git@github.com:Heran76/centinela-soc.git
cd centinela-soc
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
PYTHONPATH=src streamlit run src/minisoc/app.py
```

Se abre en <http://localhost:8501>. Para leer `journald` sin `sudo`, añade tu
usuario al grupo `systemd-journal` (`sudo usermod -aG systemd-journal $USER`) y
vuelve a iniciar sesión.

## Con Docker

```bash
docker compose up -d   # http://localhost:8501
```

El contenedor se ejecuta con un usuario sin privilegios y guarda el registro del
panel y su huella en el volumen `centinela-data` (`/app/data`).

Un contenedor no es una máquina: no tiene `systemd`, así que `journalctl` no
devuelve los registros del host y los módulos muestran «sin datos». Para vigilar
el host real hay que montar sus registros en solo lectura (`:ro`).

## Arquitectura

```
src/minisoc/
├── config.py       # parámetros: umbrales, rutas, políticas
├── collectors/     # capa de datos: sistema, ssh, red, eventos, retención, identidades
├── core/           # lógica: integridad, registro, exportación
└── app.py          # presentación (Streamlit)
```

Cada capa tiene una sola responsabilidad. Los colectores devuelven datos y no
pintan nada; el núcleo no sabe qué es Streamlit; `app.py` no ejecuta comandos
del sistema.

## Desarrollo

```bash
pip install -e ".[dev]"
pytest -v                       # tests
ruff check --fix . && ruff format .   # lint y formato
pre-commit install              # comprobaciones en cada commit
```

Los tests simulan `journalctl`, `ping` y los ficheros del sistema, así que se
ejecutan en cualquier máquina Linux sin tocar `/etc` ni `/var/log`.

## Hoja de ruta

- [ ] Persistencia histórica en SQLite
- [ ] Alertas a Telegram o Slack
- [ ] Exportación de métricas a Prometheus y Grafana
- [ ] Panel de endurecimiento con una guía CIS básica

## Licencia

MIT. Consulta el archivo `LICENSE`.
