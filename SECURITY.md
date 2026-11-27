# Security policy

## Reporting a vulnerability

Please **do not** open a public issue for a security problem. Use
**[Security › Report a vulnerability](https://github.com/issacbrizuela1/PUB-P-APP-SINCRONIZADOR/security/advisories/new)**:
the report stays private between you and the maintainer.

Include the app and extension versions, your Windows version and the steps to reproduce it. Do not
include real API keys or private documents; sample values are enough.

How the local connection works: the app listens only on `127.0.0.1`, and the VS Code extension must
send a random token stored in `%APPDATA%\P-ALL-Sync\token`. Any program running as your user can read
that file, so the token protects against other machines and other users, not against software you
already run.

Sincronizador is maintained by one person, so replies are best effort. Fixes ship in the next
release, and only the latest version receives them.

---

## Reportar una vulnerabilidad

**No** abras un issue público para un problema de seguridad. Usa
**[Security › Report a vulnerability](https://github.com/issacbrizuela1/PUB-P-APP-SINCRONIZADOR/security/advisories/new)**:
el reporte queda privado entre tú y el responsable.

Incluye las versiones de la app y de la extensión, tu versión de Windows y los pasos para
reproducirlo. No incluyas claves de API reales ni documentos privados; basta con valores de ejemplo.

Cómo funciona la conexión local: la app solo escucha en `127.0.0.1` y la extensión de VS Code debe
enviar un token aleatorio guardado en `%APPDATA%\P-ALL-Sync\token`. Cualquier programa que se ejecute
con tu usuario puede leer ese archivo, así que el token protege frente a otros equipos y otros
usuarios, no frente a software que ya ejecutas.

Sincronizador lo mantiene una sola persona: las respuestas son de mejor esfuerzo. Las correcciones
salen en la siguiente versión y solo la última versión las recibe.
