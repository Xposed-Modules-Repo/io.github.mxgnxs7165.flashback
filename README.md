# Flashback · Calidad y FPS

Flashback añade controles a la **Grabación en retrospectiva** integrada del Asistente de juegos del OnePlus Nord 5. Los ajustes aparecen en **Asistente de juegos → Herramientas → Captura de juegos**.

**Beta pública 0.9** · `io.github.mxgnxs7165.flashback`. Probada en el OnePlus Nord 5 CPH2709 con la compilación `CPH2709_17.0.1.200(EX01)`.

| Ajuste | Opciones |
| --- | --- |
| Calidad de grabación | 720p o 1080p en el selector original. El Asistente recuerda la selección por juego. |
| FPS | Objetivo de 15 a 60 FPS. Valor inicial de 30 FPS. |
| Bitrate de vídeo | Automático o de 1 a 40 Mb/s. En automático, el Asistente solicita 12 Mb/s a 720p o 20 Mb/s a 1080p. |
| Duración de retrospectiva | 15, 30 o 60 segundos. La opción de 60 segundos se guarda por juego y el botón flotante muestra la duración. |

## Compatibilidad probada

| Componente | Versión |
| --- | --- |
| Teléfono | OnePlus Nord 5, modelo CPH2709 |
| Sistema | ColorOS 17.0.1, Android 17, compilación `CPH2709_17.0.1.200(EX01)` |
| Asistente de juegos | `com.oplus.games` 11.0.9, código de versión `110000009` |
| LSPosed | 2.2.3 (7982), con la API moderna 102 |

El módulo verifica el modelo, la compilación y la versión del Asistente antes de activar sus ajustes. La compatibilidad con otras compilaciones y modelos queda pendiente.

## Instalación y uso

1. Instala la APK de la sección **Releases** del repositorio del módulo.
2. En **LSPosed → Módulos**, habilita **Flashback · Calidad y FPS** con el alcance **Asistente de juegos** (`com.oplus.games`). Si tenías la versión de pruebas, desactívala antes de activar esta edición.
3. Cierra el juego. En **Ajustes → Apps**, fuerza la detención del Asistente de juegos y vuelve a abrirlo para que LSPosed cargue el módulo. Abre un juego que admita la retrospectiva y entra en **Captura de juegos**.
4. Ajusta la calidad, los FPS y el bitrate. Para aplicar unos FPS o un bitrate nuevos, desactiva y activa otra vez la retrospectiva. Estos ajustes se aplican cuando las capturas en movimiento y la repetición de muerte están desactivadas.
5. Para guardar el minuto completo, elige **60 segundos** en **Duración** y deja que el búfer acumule al menos un minuto antes de guardar.

Para volver a los controles originales, desactiva Flashback en LSPosed y reinicia el proceso del Asistente.

## Resultados del ensayo

Con un objetivo de 60 FPS y bitrate automático, el juego probado produjo unos **58,6 fotogramas con cambios visibles por segundo a 720p** y **52,1 a 1080p**. El rendimiento depende del juego y de la carga del teléfono. Un ensayo de duración a 1080p guardó un clip de **60,1 segundos**.

## Cómo informar de un fallo

Incluye el modelo, la compilación del sistema, las versiones de LSPosed y del Asistente y los pasos para reproducir el fallo. Si añades registros, basta con las líneas de `Flashback60Trial`.
