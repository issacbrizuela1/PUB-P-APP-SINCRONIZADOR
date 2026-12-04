# Privacy notice

*[Versión en español abajo](#espanol).*

Effective November 26, 2026. If translations differ, the Spanish version prevails.

## 1. Who is responsible

José Issac Brizuela Girón, the author of Sincronizador de Documentación ("Sincronizador"), is responsible for this notice. The only contact channel is the issues of the public repository `github.com/issacbrizuela1/PUB-P-APP-SINCRONIZADOR` (see Support).

## 2. Data we collect

None. Sincronizador has no accounts, no telemetry, no analytics and sends no crash reports. The author does not receive or keep any of your personal data.

## 3. What is stored on your computer

- In `%APPDATA%\P-ALL-Sync`: the settings (`config.json`), the sync state (`estado.sqlite`), the local connection token for the VS Code extension (`token`), the app's trash (`papelera`, emptied after 30 days by default) and a log of the app's own activity and errors (`logs`). The log can contain file names of your docs.
- If you choose Claude as AI provider: your Anthropic API key, in the Windows credential manager, never in a file.
- If you enable "start with Windows": an entry in your user's startup programs.
- Your documents stay where they are: in each project's `docs/` folder, in your vault and in the folders you add.

All of it is under your control, and nobody else can reach it through Sincronizador.

## 4. Connections the app makes

- The VS Code extension talks to the app only on `127.0.0.1` (your own computer), with a random token.
- The AI server you configure. By default it is local (LM Studio on `localhost`, or llama.cpp), and no document leaves your computer.
- If you choose **Claude**: summaries send the changed lines of a document, and merges send **both full versions** of the document in conflict, to Anthropic's API (`api.anthropic.com`), under Anthropic's own terms and privacy policy.
- If you set a remote OpenAI-compatible server, that server receives the same content.

Sincronizador makes no other connections. It does not check for updates on its own.

## 5. Third parties: GitHub

When you download a release or open an issue, GitHub sees your IP address and the technical details of the connection, as described in its own privacy statement. Whatever you write in an issue is **public**: do not include personal data, API keys or private notes.

## 6. Your rights

Since the author holds none of your data, there is nothing to access, correct, delete or object to. To remove everything Sincronizador stored:

- quit the app, turn off "start with Windows" and delete the `%APPDATA%\P-ALL-Sync` folder;
- delete the `P-ALL-Sync` entry from the Windows credential manager, if you used Claude;
- uninstall the VS Code extension.

Your documents are not affected.

## 7. Changes

If this notice changes, the new version ships with the next release with its new effective date.

---

<a id="espanol"></a>

# Aviso de privacidad

Vigente desde el 26 de noviembre de 2026. En caso de discrepancia entre traducciones, prevalece esta versión en español.

## 1. Responsable

José Issac Brizuela Girón, autor de Sincronizador de Documentación («Sincronizador»), es responsable de este aviso. El único medio de contacto son los issues del repositorio público `github.com/issacbrizuela1/PUB-P-APP-SINCRONIZADOR` (ver Soporte).

## 2. Datos que recabamos

Ninguno. Sincronizador no tiene cuentas, ni telemetría, ni analítica, ni envía informes de errores. El responsable no recibe ni guarda datos personales tuyos.

## 3. Lo que se guarda en tu equipo

- En `%APPDATA%\P-ALL-Sync`: la configuración (`config.json`), el estado de la sincronización (`estado.sqlite`), el token de conexión local con la extensión de VS Code (`token`), la papelera de la app (`papelera`, que se vacía a los 30 días por defecto) y un registro de la actividad y los errores de la propia app (`logs`). El registro puede contener nombres de archivos de tu documentación.
- Si eliges Claude como proveedor de IA: tu clave de API de Anthropic, en el administrador de credenciales de Windows, nunca en un archivo.
- Si activas «arrancar con Windows»: una entrada en los programas de inicio de tu usuario.
- Tus documentos siguen donde están: en la carpeta `docs/` de cada proyecto, en tu bóveda y en las carpetas que añadas.

Todo esto está bajo tu control y nadie más tiene acceso a ello a través de Sincronizador.

## 4. Conexiones que hace la app

- La extensión de VS Code habla con la app solo en `127.0.0.1` (tu propio equipo), con un token aleatorio.
- El servidor de IA que configures. Por defecto es local (LM Studio en `localhost`, o llama.cpp) y ningún documento sale de tu equipo.
- Si eliges **Claude**: los resúmenes envían las líneas que cambiaron de un documento, y las fusiones envían **las dos versiones completas** del documento en conflicto, a la API de Anthropic (`api.anthropic.com`), según los términos y la política de privacidad de Anthropic.
- Si configuras un servidor remoto compatible con OpenAI, ese servidor recibe el mismo contenido.

Sincronizador no hace ninguna otra conexión. No busca actualizaciones por su cuenta.

## 5. Terceros: GitHub

Al descargar un release o abrir un issue, GitHub ve tu dirección IP y los datos técnicos de la conexión, según su propia declaración de privacidad. Lo que escribas en un issue es **público**: no incluyas datos personales, claves de API ni notas privadas.

## 6. Derechos ARCO

Como el responsable no tiene datos tuyos, no hay datos que acceder, rectificar, cancelar u oponerse a su tratamiento. Para borrar todo lo que Sincronizador guardó:

- cierra la app, desactiva «arrancar con Windows» y borra la carpeta `%APPDATA%\P-ALL-Sync`;
- borra la entrada `P-ALL-Sync` del administrador de credenciales de Windows, si usaste Claude;
- desinstala la extensión de VS Code.

Tus documentos no se tocan.

## 7. Cambios

Si este aviso cambia, la nueva versión vendrá con el siguiente release, con su nueva fecha de vigencia.
