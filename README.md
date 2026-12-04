# Sincronizador de Documentación

[![License: PolyForm Shield 1.0.0](https://img.shields.io/badge/license-PolyForm%20Shield%201.0.0-blue)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-lightgrey)](https://github.com/issacbrizuela1/PUB-P-APP-SINCRONIZADOR/releases)

**Your repo docs and your Obsidian vault, always in sync.**

A small desktop app keeps every project's `docs/` folder in **two-way sync** with a central
Obsidian vault (`<vault>/<project>/`). Edit on either side and the other one catches up. When both
sides changed the same file, a monkey on your desktop shows what each side did and asks what to keep.
A VS Code extension tells the app which project you are working on.

*[Versión en español abajo](#espanol).*

Website: https://issacbrizuela1.github.io/PUB-P-APP-SINCRONIZADOR/

## Features

- **Two-way sync on save**: no commits, no manual copies. A lightweight watcher copies each change to the other side.
- **Clear conflicts**: with the project open in VS Code and Obsidian closed, the repo wins on its own. Otherwise the pet shows a summary of both changes and asks: keep VS Code, keep Obsidian, merge, or view the diff. The losing version always goes to the app's trash.
- **Lossless merge**: the merge keeps the changes of both sides; local AI (LM Studio or llama.cpp) only combines the lines that clash. Claude is optional.
- **Extra destinations**: sync a project with your vault, with a folder of your own (Google Drive for desktop, a network drive) or both.
- **Hard to lose data**: a missing destination is skipped, never read as "files deleted"; a pass that would delete too much pauses and asks; anything replaced goes to the app's trash for 30 days.
- **Desktop pet**: six states (idle, typing, question, happy, sleeping, error). It sleeps when nothing happens, with animations fully stopped.

## Download

Download the [latest release](https://github.com/issacbrizuela1/PUB-P-APP-SINCRONIZADOR/releases/latest). Each release in [Releases](https://github.com/issacbrizuela1/PUB-P-APP-SINCRONIZADOR/releases) ships both pieces:

| Piece | File |
|---|---|
| Desktop app, Windows 10/11 (x64) | `.zip`: unzip and double-click `Instalar.cmd` (installs it and adds it to the Start menu, ready to pin to the taskbar) |
| VS Code extension | `sincronizador-documentacion-<version>.vsix` (also on the VS Code Marketplace, coming soon) |
| Checksums | `SHA256SUMS.txt` |

Requirements: Windows 10/11, Obsidian and VS Code Insiders (stable VS Code is being tested).
Optional: LM Studio or llama.cpp for AI summaries and merges.

Builds are not code-signed yet, so Windows SmartScreen will ask for confirmation
("More info › Run anyway").

This repository only hosts the releases and the website ([web/](web)); the source code is private.

## Help

Questions and bug reports go through [issues](https://github.com/issacbrizuela1/PUB-P-APP-SINCRONIZADOR/issues/new/choose),
using one of the two templates. Read [SUPPORT.md](SUPPORT.md) first: issues are **public**, so never
paste API keys, private notes or file contents you do not want to share. Security problems go through
[SECURITY.md](SECURITY.md), not an issue.

## Privacy and terms

No accounts, no telemetry, no analytics: everything stays on your machine unless you choose Claude
as AI provider. See the [privacy notice](PRIVACY.md) and the [terms and conditions](TERMS.md).

## Support the project

Sincronizador is free and made by one developer. If it saves you time, you can
[buy me a coffee on Ko-fi](https://ko-fi.com/issacb).

## License

Licensed under [PolyForm Shield 1.0.0](LICENSE). Copyright 2026 José Issac Brizuela Girón.

Free to use, modify and use at work. You may not offer it as a product that competes with
Sincronizador.

---

<a id="espanol"></a>

# Sincronizador de Documentación (español)

**La documentación de tus repos y tu bóveda de Obsidian, siempre sincronizadas.**

Una pequeña app de escritorio mantiene la carpeta `docs/` de cada proyecto **sincronizada en ambos
sentidos** con una bóveda central de Obsidian (`<bóveda>/<proyecto>/`). Editas en cualquiera de los
dos lados y el otro se pone al día. Si los dos cambiaron el mismo archivo, un mono en tu escritorio te
muestra qué hizo cada lado y te pregunta con qué quedarte. Una extensión de VS Code le indica a la app
en qué proyecto estás trabajando.

Web: https://issacbrizuela1.github.io/PUB-P-APP-SINCRONIZADOR/es/

## Funciones

- **Sincronización al guardar, en ambos sentidos**: sin commits ni copias a mano. Un vigilante ligero copia cada cambio al otro lado.
- **Conflictos claros**: con el proyecto abierto en VS Code y Obsidian cerrado, gana el repo solo. Si no, la mascota muestra un resumen de los dos cambios y pregunta: quedarte con VS Code, con Obsidian, fusionar o ver el diff. La versión perdedora siempre va a la papelera de la app.
- **Fusión sin pérdidas**: la fusión conserva los cambios de los dos lados; la IA local (LM Studio o llama.cpp) solo combina las líneas que chocan. Claude es opcional.
- **Destinos extra**: sincroniza un proyecto con tu bóveda, con una carpeta propia (Google Drive para escritorio, un disco de red) o con ambas.
- **Difícil perder datos**: un destino ausente se omite, nunca se interpreta como «archivos borrados»; una pasada que borraría demasiado se frena y pregunta; lo reemplazado va a la papelera de la app durante 30 días.
- **Mascota de escritorio**: seis estados (idle, escribiendo, pregunta, feliz, durmiendo, error). Duerme cuando no pasa nada, con las animaciones detenidas del todo.

## Descarga

Descarga el [último release](https://github.com/issacbrizuela1/PUB-P-APP-SINCRONIZADOR/releases/latest). Cada release en [Releases](https://github.com/issacbrizuela1/PUB-P-APP-SINCRONIZADOR/releases) trae las dos partes:

| Parte | Archivo |
|---|---|
| App de escritorio, Windows 10/11 (x64) | `.zip`: descomprime y haz doble clic en `Instalar.cmd` (la instala y la añade al menú Inicio, lista para anclar a la barra de tareas) |
| Extensión de VS Code | `sincronizador-documentacion-<versión>.vsix` (también en el Marketplace de VS Code, próximamente) |
| Hashes | `SHA256SUMS.txt` |

Requisitos: Windows 10/11, Obsidian y VS Code Insiders (VS Code estable en pruebas).
Opcional: LM Studio o llama.cpp para los resúmenes y fusiones con IA.

Las builds aún no están firmadas, así que Windows SmartScreen pedirá confirmación
(«Más información › Ejecutar de todas formas»).

Este repositorio solo aloja los releases y la web ([web/](web)); el código fuente es privado.

## Ayuda

Las dudas y los fallos van por los [issues](https://github.com/issacbrizuela1/PUB-P-APP-SINCRONIZADOR/issues/new/choose),
con una de las dos plantillas. Lee antes [SUPPORT.md](SUPPORT.md): los issues son **públicos**, así que
nunca pegues claves de API, notas privadas ni contenido de archivos que no quieras compartir. Los
problemas de seguridad van por [SECURITY.md](SECURITY.md), no por un issue.

## Privacidad y términos

Sin cuentas, sin telemetría, sin analítica: todo se queda en tu equipo salvo que elijas Claude como
proveedor de IA. Ver el [aviso de privacidad](PRIVACY.md) y los [términos y condiciones](TERMS.md).

## Apoya el proyecto

Sincronizador es gratis y lo hace una sola persona. Si te ahorra tiempo, puedes
[invitarme un café en Ko-fi](https://ko-fi.com/issacb).

## Licencia

Licenciado bajo [PolyForm Shield 1.0.0](LICENSE). Copyright 2026 José Issac Brizuela Girón.

Uso gratis, también en el trabajo, y puedes modificarlo. No puedes ofrecerlo como un producto que
compita con Sincronizador.
