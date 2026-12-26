# Entorno de desarrollo

> **⛔ Participación del dueño: SUSPENDIDA desde el 25/12/2026, hasta que Leyni avise.** Reglas completas en `AGENTS.md`.

> Referencia para Leyni y los agentes. **Nada de este proyecto depende de PowerShell** (RNF-22): los comandos van en Git Bash, aunque en esta PC PowerShell funcione.

## Qué hace falta

| Herramienta | Para qué | ¿Imprescindible? |
|---|---|---|
| Claude Desktop, pestaña Code | Trabajar con los agentes en `C:\dev\tablet_app` | Sí |
| Git para Windows | Git Bash, la terminal de los agentes | Sí |
| JDK 21 en `JAVA_HOME` | Arrancar Gradle. El demonio usa Azul Zulu 21 (`gradle/gradle-daemon-jvm.properties`), que Gradle descarga solo si falta | Sí |
| SDK de Android: plataforma 37.0, build-tools 36.0.0 y platform-tools | Compilar e instalar | Sí |
| Emulador e imagen de sistema API 36 | Probar sin la tablet | Sí |
| GitHub CLI (`gh`) con sesión iniciada | Issues, PR y tablero | Sí |
| Android Studio Panda 3 Parche 1 (2025.3.3) o posterior, con el plugin Kotlin Multiplatform | Vistas previas de las pantallas y depurar | Para el S1, no. **Para la etapa 7, sí:** sus criterios piden vistas previas |

`local.properties` lleva `sdk.dir` con la ruta del SDK. Es de cada PC y no se versiona.

## Comandos (Git Bash)

| Acción | Comando |
|---|---|
| Compilar todo y ejecutar las pruebas | `./gradlew build` |
| Solo las pruebas de la PC | `./gradlew allTests` |
| Ejecutar en Windows | `./gradlew :desktopApp:run` |
| Instalar en el emulador o la tablet (antes, `.claude/agentes/CODIFICADOR.md` §7) | `./gradlew :androidApp:installDebug` |
| Pruebas instrumentadas, con el emulador como único dispositivo | `./gradlew :core:data:connectedAndroidDeviceTest :shared:connectedAndroidDeviceTest` |

**Referencia (25/12/2026, commit `c5102a2`):** build completo en 88 s, 477 ejecuciones de prueba sin fallos (293 en la PC y 184 repetidas en Android). App comprobada en Windows y en los dos emuladores.

## Emuladores

| Nombre | Tamaño | Uso |
|---|---|---|
| `Tablet_API_36` | 2560 × 1600, 320 ppp (1280 × 800 dp) | Entorno E2 del plan de pruebas |
| `Medium_Phone_API_36.0` | 1080 × 2400, 420 ppp | Solo como alternativa: la app se diseña para tablet |

Arrancar el de tablet:

```bash
"$LOCALAPPDATA/Android/Sdk/emulator/emulator.exe" -avd Tablet_API_36
```

Son de cada PC y no se versionan. No reproducen el lápiz, la palma ni la latencia. El tamaño es genérico: las medidas reales de la Lenovo se anotan en `docs/etapa-7-diseno.md` §4.1.

## Tablet real

1. **Primero, el respaldo:** en la app, **Mis cuadernos → Respaldo → Crear respaldo**, y copiar el archivo fuera de la tablet.
2. *Ajustes → Acerca de la tablet*: tocar 7 veces «Número de compilación».
3. *Ajustes → Sistema → Opciones de desarrollador*: activar **Depuración por USB**.
4. Conectarla por USB y aceptar en la tablet el aviso con la huella de esta PC.
5. El agente comprueba que `adb devices` diga `device`. Para instalar o actualizar, `.claude/agentes/CODIFICADOR.md` §7.

**Firma de esta PC** (SHA-256 del certificado de depuración): `b9026ec82921ae299e64dcc6182ddb2f8eb024d1e8bc28b4e42dcd98d69acece`. Si la app instalada en la tablet tiene otra, Android rechazará la actualización.

## Diseño con Figma (etapa 7)

- Leyni entrega el diseño, sin importar quién lo haya hecho. El proceso, las medidas de los marcos y la convención de entrega (`.fig`, enlace y PNG por pantalla, en `docs/diseno/`) están en `docs/etapa-7-diseno.md` §4.
- **Servidor MCP de Figma:** se conecta con la cuenta de Leyni para que el agente lea el diseño. El plan gratuito permite unas **20 llamadas al mes**: se reservan para pantallas ya aprobadas. Se verifica al llegar a la etapa 7.

## Configuración de los agentes

- `.claude/settings.json` desactiva la herramienta de PowerShell y bloquea los comandos peligrosos de Git.
- Si un agente no encuentra Git Bash, crea `.claude/settings.local.json` (no se sube) con:

  ```json
  { "env": { "CLAUDE_CODE_GIT_BASH_PATH": "C:\\Program Files\\Git\\bin\\bash.exe" } }
  ```

## CI

`.github/workflows/build.yml` ejecuta `./gradlew build` en GitHub en cada PR y en cada cambio de `main`. El resultado se ve al final del PR, en el control «gradlew build», que es **obligatorio en `main`**: sin él en verde, GitHub no deja fusionar.

- **El nombre del control es el `name` del trabajo en `build.yml`.** Si se cambia, hay que cambiarlo también en la protección de `main`, o ningún PR se podrá fusionar.
- **Pruebas del Tester:** en los PR, antes de compilar, falla si un commit cambió un `*ReglasTest.kt` sin la línea `Rol: tester`, y muestra cuáles (`TESTER.md` §6). También cuenta el commit de una mezcla con `main` que resolvió un conflicto en esos archivos.
- **Entorno:** `ubuntu-latest`, JDK Azul Zulu 21 y límite de 20 minutos. El SDK (`android-37.0` y build-tools 36.0.0) ya viene en la imagen de GitHub, en `ANDROID_HOME`: no usa `local.properties`.
- **Caché de Gradle:** la de `actions/setup-java`. No se usa la de `gradle/actions`, porque por defecto emplea un componente propietario con sus propios términos.
- **Si falla:** los informes de pruebas y lint quedan 7 días en la ejecución, en el archivo `informes`.
- **Al subir `compileSdk` o las build-tools,** comprobar que la [imagen de GitHub](https://github.com/actions/runner-images) ya las trae.
- **No incluye** las pruebas instrumentadas: se ejecutan en el emulador de la PC.
- **`gradlew` debe seguir en Git con permiso de ejecución** (`100755`). En Windows se comprueba con `git ls-files -s gradlew` y se corrige con `git add --chmod=+x gradlew` y un commit **sin rutas al final**: con `-- gradlew`, Git descarta el cambio de permiso.
