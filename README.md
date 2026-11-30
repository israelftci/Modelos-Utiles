<div align="center">

# Whisper Q4 y Q8 para Android

**Modelos de reconocimiento de voz listos para usar en teléfonos Android.**

![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
![Whisper](https://img.shields.io/badge/Whisper-ggml-6E4AFF)
![Cuantización](https://img.shields.io/badge/Cuantización-Q4%20%7C%20Q8-0A66C2)
![Licencia](https://img.shields.io/badge/Licencia-MIT-yellow)
![Modelos](https://img.shields.io/badge/Modelos-10-success)

</div>

---

## Acerca de este repositorio

Este repositorio reúne modelos de reconocimiento de voz Whisper en formato
ggml, cuantizados por nosotros en Q4 y Q8 para que funcionen en teléfonos
Android.

Todos los modelos fueron probados uno por uno y funcionan correctamente.
Son modelos seguros y verificados.

---

## Modelos sin aceleración gráfica

Estos modelos funcionan solo con el procesador del teléfono.

**Tiny Q4** — 25 MB
- Para equipos con menos de 2 GB de RAM.

**Tiny Q8** — 43 MB
- Para equipos con 2 GB de RAM.

**Base Q4** — 46 MB
- Para equipos con 3 GB de RAM.

**Base Q8** — 82 MB
- Para equipos con 4 GB de RAM.

Hasta aquí llegan los modelos que se pueden usar sin aceleración gráfica.

---

## Modelos con aceleración gráfica Vulkan

Estos modelos necesitan una GPU con soporte Vulkan.

**Small Q4** — 145 MB

**Small Q8** — 264 MB

**Medium Q4** — 444 MB

**Medium Q8** — 823 MB

**Turbo Q4** — 474 MB

**Turbo Q8** — 874 MB

### Memoria recomendada

- **Small Q4 a Medium Q8:** entre 4 y 8 GB de RAM.
- **Turbo Q4:** GPU Vulkan obligatoria y equipo de gama alta reciente.
  Ejemplos: iPhone 16 o superior, Samsung Galaxy S25 o superior, incluidos
  los modelos FE, o cualquier teléfono con procesador de gama alta de última
  generación.
- **Turbo Q8:** más de 12 GB de RAM y procesador de última generación.

---

## Rendimiento probado

- Los modelos **Tiny y Base** se han puesto en producción real en equipos de
  gama muy básica, como un Redmi 8A con procesador de 8 hilos, y han
  funcionado correctamente.
- El **Base Q8, Small, Medium y Turbo en Q5 y Q8** se han probado en
  producción real con un Galaxy S25 FE usando aceleración Vulkan en la GPU.
  Todo funciona perfectamente.
- En ese equipo, las transcripciones de **Tiny a Small son instantáneas**.
- El **Turbo tarda aproximadamente 3 segundos** en tener la transcripción
  lista.

---

## Consejo de velocidad

Usa el máximo de núcleos que tenga tu equipo, tanto en CPU como en GPU, para
que las transcripciones sean más rápidas.

---

## Descarga

Los archivos están disponibles en la sección de releases:

**[Descargar modelos](https://github.com/israelftci/Modelos-Utiles/releases)**

---

## Licencia

Los modelos Whisper son de OpenAI y se distribuyen bajo licencia MIT. Los
archivos en formato ggml son de whisper.cpp, también bajo licencia MIT.
