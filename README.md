# module_otaclient

Опциональный OTA-клиент для [EspModular-Core](https://github.com/Arcanum753/EspModular-Core): опрос HTTP-манифеста, сравнение версий прошивки/ФС, загрузка и обновление с повторами и прогрессом.
/ Optional automated OTA client for EspModular-Core: polls an HTTP manifest, compares firmware/filesystem versions, downloads and flashes with retries and progress.

## Features

- Periodic manifest polling at `serverAddress:serverPort/manifestPath` with `timeOut`.
- Compares FW/FS versions from `/manifest.json`, downloads and flashes entries (up to 20 manifest entries, 3 retries).
- Triggered by Wi-Fi connect and/or power-on (`powerOn`); test connectivity via `/otaclient/test` and `/otaclient/teststatus`.
- Inherits from `CLASS_CORE_OTA` and keeps common OTA routes (`/update*`) and resources.
- Target build selection via `targetEnv` (`""` = current build); supports firmware and filesystem updates.
- Integrates with global `busy` (owner `otaclient`, 90 s lease) and core modes `ota`/`fs_update`.
- Platforms: ESP8266 and ESP32.
- Environment examples: `esp32-otaclient`, `esp8266-otaclient`.

## Resources (`core_state`)

Does not define its own resources. Inherits common OTA resources from `core_ota`:

| Resource | Type | Description |
|---|---|---|
| `ota.state` | ENUM | Common OTA state: `idle` / `upload` / `verify` / `done` / `error` |
| `ota.server_reachable` | BOOL | OTA server reachability |

## Configuration

`/config_otaclient.json`:

| Field | Description |
|---|---|
| `timeOut` | HTTP timeout, seconds (default `5`) |
| `powerOn` | Run an update check on power-on |
| `serverAddress` | OTA server address (neutral default `192.168.1.100`) |
| `serverPort` | OTA server port (default `8080`) |
| `manifestPath` | Manifest path (default `/manifest.json`) |
| `targetEnv` | Target build environment; empty string = current build |

Saving is performed by the web Save handler.

## Web & Terminal

Web page: `otaclient.html` (`web/_menu.html`).

HTTP endpoints:

- `POST /otaclient.html` — save/apply config;
- `GET /otaclient/info` — CVT: config and status;
- `GET /otaclient/test` — start test connection/check;
- `GET /otaclient/teststatus` — test result status;
- `POST /otaclient/target` — select target build (`targetEnv`);
- `GET /otaclient/update` — start update;
- `GET /otaclient/ver` — module version.

Terminal: no dedicated commands.

## Installation

1. Clone this repository into `src/module_otaclient` (or run `python python/fetch_modules.py --env esp32-otaclient`).
2. Add `+<module_otaclient/>` to the target env `src_filter`.
3. Add `src/module_otaclient/module_otaclient.ini` to `extra_configs` in `platformio.ini`.
4. Build the env; the module is registered via `[registry]`.

```bash
pio run -e esp32-otaclient
pio run -e esp8266-otaclient
```

See [`AGENTS.md`](AGENTS.md) for architecture, busy/mode rules and details.

## License / Лицензия

[MIT License](LICENSE) — распространяется в виде **«как есть» (as-is)** без гарантий и ответственности автора. При использовании в производных проектах приветствуется ссылка на репозиторий и автора: **Фарсиев Ш. А. (псевдоним — Самуил Германович Арканум, [Arcanum753](https://github.com/Arcanum753))**.
