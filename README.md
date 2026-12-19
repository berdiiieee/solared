# SolarED: simulador interactivo del Sistema Solar

Simulador educativo del Sistema Solar hecho en **Unity 6**. Su objetivo es acercar la astronomía a quien la estudia: el usuario recorre el sistema, controla el paso del tiempo y se acerca a cada planeta para ver sus datos reales.

> Este repositorio guarda la **documentación** del proyecto: el reporte final y la planificación. El proyecto de Unity no está incluido.

## Qué resuelve

- **Escala.** A tamaño real, los planetas rocosos serían invisibles junto al Sol y el motor perdería precisión lejos del origen. SolarED conserva distancias navegables y agranda los planetas lo suficiente para estudiarlos sin perder la sensación de inmensidad.
- **Tiempo.** Un controlador global pausa, acelera o regresa la simulación sin congelar la aplicación, de forma independiente de los cuadros por segundo.
- **Cámara.** Al elegir un planeta, la cámara viaja hasta él con una transición cinemática y entra en modo de inspección. Las transiciones están pensadas para no marear.
- **Datos reales.** Diámetro, temperatura y periodo orbital de cada planeta, tomados de NASA/JPL. Texturas 8K de NASA y fondo estelar del ESO.

## Cómo está hecho

| Pieza | Script |
|---|---|
| Datos de cada planeta, orientados a datos (ScriptableObject) | `PlanetData.cs` |
| Control global del tiempo (Singleton) | `TimeController.cs` |
| Movimiento orbital y trazado de órbitas (LineRenderer) | `OrbitMovement.cs` |
| Viaje e inspección de la cámara (corrutinas) | `CameraFocus.cs` |
| Panel de información del planeta | `PlanetInfoUI.cs` |

Presentación: URP con Global Volume (bloom y anti-aliasing temporal), materiales emisivos, mapas de normales y texturas comprimidas con MIP mapping para que las 8K no saturen la memoria de video.

## Documentos

- [`docs/reporte-final.pdf`](docs/reporte-final.pdf): arquitectura, requerimientos y decisiones técnicas
- [`docs/planificacion.pdf`](docs/planificacion.pdf): plan de trabajo y roles del equipo

## Equipo

Emilio Márquez Sánchez y Carlos Alberto Soto Hernández.
