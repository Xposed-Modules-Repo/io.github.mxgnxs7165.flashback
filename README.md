# Flashback 0.9.1 Beta · Quality and FPS

[English](#english) · [Español](#español)

## English

Flashback adds controls to the built-in **retroactive recording** feature in Game Assistant. The settings are available under **Game Assistant → Tools → Game Capture**.

**Public beta 0.9.1** (`10-0.9.1`) · `io.github.mxgnxs7165.flashback`. [Download the signed APK](https://github.com/Xposed-Modules-Repo/io.github.mxgnxs7165.flashback/releases/tag/10-0.9.1).

Flashback 0.9.1 source code is available under the Apache License 2.0. [View source code](https://github.com/Mxgnxs7165/flashback).

**Personal project.** I made this module for my own use and am sharing it because it might be useful to others. I have no plans to maintain it. I used AI to assist with development.

**Heat.** More demanding recording settings use more system resources and increase the risk of the phone overheating. An external phone cooler is recommended.

| Setting | Options |
| --- | --- |
| Recording quality | 720p or 1080p in the original selector. Game Assistant remembers the choice for each game. |
| Frame rate | Target of 15 to 60 FPS. Defaults to 30 FPS. |
| Video bitrate | Automatic or 1 to 40 Mb/s. In automatic mode, Game Assistant requests 12 Mb/s at 720p or 20 Mb/s at 1080p. |
| Retroactive recording duration | 15, 30, or 60 seconds. The 60-second option is saved per game. When selected, the floating button still shows 30 seconds. This indicator is purely visual. |

### Tested compatibility

Beta 0.9.1 removes the device model and firmware build restriction. It requires **Game Assistant 11.0.9** (`com.oplus.games`, version code `110000009`), Android 13 or later, and LSPosed with API 102. The device must provide retroactive recording and the internal components the module uses.

I tested beta 0.9.1 on my OnePlus Nord 5 (CPH2709). The table records the original beta 0.9 test setup.

| Component | Version |
| --- | --- |
| Phone | OnePlus Nord 5, model CPH2709 |
| System | ColorOS 17.0.1, Android 17, build `CPH2709_17.0.1.200(EX01)` |
| Game Assistant | `com.oplus.games` 11.0.9, version code `110000009` |
| LSPosed | 2.2.3 (7982), with modern API 102 |

Other device and firmware combinations remain untested.

### Installation and use

1. Install the APK from the module repository’s **Releases** section.
2. In **LSPosed → Modules**, enable **Flashback · Calidad y FPS** and set its scope to **Game Assistant** (`com.oplus.games`). If you installed the test version, disable it before enabling this release.
3. Close the game. In **Settings → Apps**, force stop Game Assistant and reopen it so LSPosed loads the module. Open a game that supports retroactive recording and go to **Game Capture**.
4. Set the quality, frame rate, and bitrate. To apply a new frame rate or bitrate, turn retroactive recording off and back on. These settings apply when motion captures and death replays are off.
5. To save the full minute, select **60 seconds** under **Duration** and let the buffer fill for at least a minute before saving.

To restore the original controls, disable Flashback in LSPosed and restart the Game Assistant process.

### Test results

In beta 0.9, with a target of 60 FPS and automatic bitrate, the game tested produced about **58.6 frames with visible changes per second at 720p** and **52.1 at 1080p**. Performance depends on the game and how much load the phone is under. A duration test at 1080p saved a **60.1-second** clip.

## Español

Flashback añade controles a la **Grabación en retrospectiva** integrada del Asistente de juegos. Los ajustes aparecen en **Asistente de juegos → Herramientas → Captura de juegos**.

**Beta pública 0.9.1** (`10-0.9.1`) · `io.github.mxgnxs7165.flashback`. [Descargar la APK firmada](https://github.com/Xposed-Modules-Repo/io.github.mxgnxs7165.flashback/releases/tag/10-0.9.1).

El código de Flashback 0.9.1 se publica bajo la licencia Apache 2.0. [Ver código fuente](https://github.com/Mxgnxs7165/flashback).

**Proyecto personal.** Hice este módulo para mi propio uso y lo comparto porque puede ser útil para más gente. No tengo previsto darle mantenimiento. Usé IA como apoyo durante el desarrollo.

**Temperatura.** Los ajustes de grabación más exigentes consumen más recursos del sistema y aumentan el riesgo de sobrecalentamiento. Se recomienda usar un cooler externo para el teléfono.

| Ajuste | Opciones |
| --- | --- |
| Calidad de grabación | 720p o 1080p en el selector original. El Asistente recuerda la selección por juego. |
| FPS | Objetivo de 15 a 60 FPS. Valor inicial de 30 FPS. |
| Bitrate de vídeo | Automático o de 1 a 40 Mb/s. En automático, el Asistente solicita 12 Mb/s a 720p o 20 Mb/s a 1080p. |
| Duración de retrospectiva | 15, 30 o 60 segundos. La opción de 60 segundos se guarda por juego. Al elegirla, el botón flotante sigue mostrando 30 segundos. Ese indicador es solo visual. |

### Compatibilidad probada

La beta 0.9.1 elimina la restricción por modelo y compilación. Requiere el **Asistente de juegos 11.0.9** (`com.oplus.games`, código `110000009`), Android 13 o posterior y LSPosed con API 102. El dispositivo debe ofrecer la grabación en retrospectiva y los componentes internos que usa el módulo.

Probé la beta 0.9.1 en mi OnePlus Nord 5 (CPH2709). La tabla recoge el entorno del ensayo original de la beta 0.9.

| Componente | Versión |
| --- | --- |
| Teléfono | OnePlus Nord 5, modelo CPH2709 |
| Sistema | ColorOS 17.0.1, Android 17, compilación `CPH2709_17.0.1.200(EX01)` |
| Asistente de juegos | `com.oplus.games` 11.0.9, código de versión `110000009` |
| LSPosed | 2.2.3 (7982), con la API moderna 102 |

Otras combinaciones de modelo y compilación quedan por probar.

### Instalación y uso

1. Instala la APK de la sección **Releases** del repositorio del módulo.
2. En **LSPosed → Módulos**, habilita **Flashback · Calidad y FPS** con el alcance **Asistente de juegos** (`com.oplus.games`). Si tenías la versión de pruebas, desactívala antes de activar esta edición.
3. Cierra el juego. En **Ajustes → Apps**, fuerza la detención del Asistente de juegos y vuelve a abrirlo para que LSPosed cargue el módulo. Abre un juego que admita la retrospectiva y entra en **Captura de juegos**.
4. Ajusta la calidad, los FPS y el bitrate. Para aplicar unos FPS o un bitrate nuevos, desactiva y activa otra vez la retrospectiva. Estos ajustes se aplican cuando las capturas en movimiento y la repetición de muerte están desactivadas.
5. Para guardar el minuto completo, elige **60 segundos** en **Duración** y deja que el búfer acumule al menos un minuto antes de guardar.

Para volver a los controles originales, desactiva Flashback en LSPosed y reinicia el proceso del Asistente.

### Resultados del ensayo

En la beta 0.9, con un objetivo de 60 FPS y bitrate automático, el juego probado produjo unos **58,6 fotogramas con cambios visibles por segundo a 720p** y **52,1 a 1080p**. El rendimiento depende del juego y de la carga del teléfono. Un ensayo de duración a 1080p guardó un clip de **60,1 segundos**.
