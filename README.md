# Afinador para Mac

## [⬇ Descargar Afinador.dmg](https://github.com/amusingfran/Afinador/releases/latest/download/Afinador.dmg)

**macOS 26 o posterior** · Apple Silicon e Intel · Versión 0.1.0

Afinador usa el micrófono del Mac para identificar la nota que tocas.

### Instalación

1. Abre el archivo `Afinador.dmg`.
2. Arrastra **Afinador** a **Aplicaciones**.
3. Abre **Afinador** desde Aplicaciones y permite el acceso al micrófono.

Esta versión tiene una firma local (ad hoc). macOS puede bloquear la primera apertura al no poder verificar al desarrollador.

### Verificar la descarga

Ejecuta `shasum -a 256 ~/Downloads/Afinador.dmg` en Terminal y compara el resultado con el SHA-256 de la [versión publicada](https://github.com/amusingfran/Afinador/releases/latest).

### Código fuente disponible

[AudioCore](AudioCore) contiene el motor de audio del afinador y sus pruebas bajo [licencia MIT](AudioCore/LICENSE). Esta copia procede de Stringed Hands y puede incluir cambios posteriores a la versión 0.1.0. Permite estudiar y probar la detección de notas, el filtrado de ruido y la generación de tonos de referencia.

Para ejecutar las pruebas en macOS con Swift 6, desde la raíz del repositorio ejecuta `swift test --package-path AudioCore`.

El DMG se preparó a partir de la aplicación compilada. Falta la interfaz original de la app independiente, por lo que este paquete por sí solo no permite reconstruirla. La versión distribuida usa un nuevo identificador de aplicación y puede solicitar de nuevo acceso al micrófono e iniciar con los ajustes predeterminados.
