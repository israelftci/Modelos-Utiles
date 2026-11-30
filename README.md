<div align="center">

# Modelos Útiles

**Modelos de inteligencia artificial listos para usar en teléfonos Android.**

![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
![Whisper](https://img.shields.io/badge/Whisper-ggml-6E4AFF)
![Gemma](https://img.shields.io/badge/Gemma-4-4285F4)
![LFM](https://img.shields.io/badge/LFM3--VL-2B-00A67E)
![Licencia](https://img.shields.io/badge/Licencia-MIT-yellow)

</div>

---

## Contenido

- Whisper: reconocimiento de voz.
- Gemma 4: modelos multimodales de Google.
- LFM3-VL: modelo multimodal con pensamiento.

---

## Whisper Q4 y Q8

Modelos de reconocimiento de voz cuantizados por nosotros en Q4 y Q8.

### Sin aceleración gráfica

- **Tiny Q4:** 25 MB. Para equipos con menos de 2 GB de RAM.
- **Tiny Q8:** 43 MB. Para equipos con 2 GB de RAM.
- **Base Q4:** 46 MB. Para equipos con 3 GB de RAM.
- **Base Q8:** 82 MB. Para equipos con 4 GB de RAM.

### Con aceleración gráfica Vulkan

- **Small Q4:** 145 MB.
- **Small Q8:** 264 MB.
- **Medium Q4:** 444 MB.
- **Medium Q8:** 823 MB.
- **Turbo Q4:** 474 MB.
- **Turbo Q8:** 874 MB.

### Memoria recomendada

- **Small Q4 a Medium Q8:** entre 4 y 8 GB de RAM.
- **Turbo Q4:** GPU Vulkan obligatoria y equipo de gama alta reciente.
- **Turbo Q8:** más de 12 GB de RAM y procesador de última generación.

### Rendimiento probado

- Tiny y Base funcionan en equipos de gama muy básica, como un Redmi 8A con procesador de 8 hilos.
- Base Q8, Small, Medium y Turbo en Q5 y Q8 funcionan con Vulkan en un Galaxy S25 FE.
- Las transcripciones de Tiny a Small son instantáneas.
- El Turbo tarda aproximadamente 3 segundos.

---

## Gemma 4 E2B y E4B

Modelos multimodales de Google que entienden texto, imágenes y audio.

### Archivos

**Gemma 4 E2B**
- `gemma-4-E2B-it-Q4_K_M.gguf` — 3.11 GB. Modelo de lenguaje.
- `mmproj-gemma-4-E2B-it-Q8_0.gguf` — 0.56 GB. Proyector de visión y audio.
- Total: 3.67 GB.

**Gemma 4 E4B**
- `gemma-4-E4B-it-Q4_K_M.gguf` — 4.98 GB. Modelo de lenguaje.
- `mmproj-gemma-4-E4B-it-Q8_0.gguf` — 0.56 GB. Proyector de visión y audio.
- Total: 5.54 GB.

### Contexto máximo

- Gemma 4 E2B: 128,000 tokens.
- Gemma 4 E4B: 128,000 tokens.

### Qué hace cada archivo

- El archivo `Q4_K_M.gguf` es el modelo de lenguaje. Sin él no hay respuestas.
- El archivo `mmproj-Q8_0.gguf` es el proyector multimodal. Sin él el modelo no puede ver imágenes ni oír audio.
- Los dos archivos deben ser del mismo modelo y se cargan juntos.
- El proyector se indica aparte con la opción `--mmproj`.

### Recomendaciones

- En Android se recomienda usar Vulkan para que el modelo y el proyector corran en la GPU.
- Usa el máximo de núcleos disponibles.
- Ajusta el contexto según la memoria del teléfono.
- Para imágenes y audio, carga siempre el proyector.

---

## LFM3-VL-2B

Modelo multimodal de Liquid AI que ve imágenes y piensa antes de responder.

### Archivos

- `LFM3-VL-2B-Q4_K_M.gguf` — 1.10 GB. Modelo de lenguaje.
- `mmproj-LFM3-VL-2B-Q8_0.gguf` — 0.19 GB. Proyector de visión.
- Total: 1.29 GB.

### Contexto máximo

- 128,000 tokens.

### Qué hace cada archivo

- El archivo `Q4_K_M.gguf` es el modelo de lenguaje.
- El archivo `mmproj-Q8_0.gguf` es el proyector de visión.
- Los dos deben usarse juntos para analizar imágenes.

### Recomendaciones

- Usa Vulkan en Android para acelerar.
- Usa el máximo de núcleos.
- El modo de pensamiento viene activado. Se puede desactivar para respuestas directas.

---

## Notas de los desarrolladores

- llama.cpp recomienda cargar el modelo con `-m` y el proyector con `--mmproj`.
- El proyector se envía a la GPU por defecto. Si no hay GPU, se puede desactivar con `--no-mmproj-offload`.
- Los modelos Gemma 4 fueron publicados por Google el 2 de marzo de 2026 y actualizados el 3 de noviembre de 2026.
- Google no publica Q4_K_M oficial. La versión Q4_K_M es una conversión de Unsloth basada en los pesos oficiales.
- Los proyectores Q8_0 son los más ligeros disponibles para estos modelos.

---

## Descarga

Los archivos están disponibles en la sección de releases:

**[Descargar modelos](https://github.com/israelftci/Modelos-Utiles/releases)**

---

## Licencia

Cada modelo conserva la licencia original de su autor. Este repositorio solo
reúne y organiza los archivos. La documentación y la organización se comparten
bajo licencia MIT.
