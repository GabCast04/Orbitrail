# Privacy / Privacidad

Orbitrail Beta 13 is designed to enumerate local desktop items and display their names and icons. The app reads your user and public desktop folders and uses Windows Shell APIs to open selected items. A shortcut or Shell icon may refer to a remote resource; Windows may access it when resolving or opening it.

Settings are saved under `%LOCALAPPDATA%\NocturneOrbitNative\settings.ini`. Automatic startup, if enabled, adds a per-user startup entry named `NocturneOrbit`. Clearing settings removes the preferences and the app's startup entry. Only the app's own settings are cleared.

No app-operated telemetry, account system or network client was identified in the reviewed source. This does not cover Windows itself, GitHub, external destinations or future features. Bug reports are voluntary; redact personal file names, user names, paths and credentials.

---

Orbitrail enumera elementos del escritorio local y muestra nombres e iconos. Consulta el escritorio del usuario y el público, y utiliza el Shell de Windows. Los accesos o iconos pueden referirse a recursos remotos que Windows resuelve.

Los ajustes se guardan localmente en `%LOCALAPPDATA%\NocturneOrbitNative\settings.ini`. El inicio automático opcional añade la entrada `NocturneOrbit` por usuario. Borrar ajustes elimina las preferencias y dicha entrada.

No se identificó telemetría propia, cuentas ni cliente de red en el código revisado. Esto no cubre Windows, GitHub, destinos externos ni funciones futuras. Los informes son voluntarios: elimina nombres, rutas, credenciales y datos personales antes de enviarlos.
