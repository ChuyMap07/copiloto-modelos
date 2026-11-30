# Licencias y créditos

# Release `modelo-v5`: modelo de lenguaje de Owen

## owen-1.7b-v5-Q4_K_M.gguf
- Modelo derivado de **Qwen3-1.7B** (equipo Qwen, Alibaba Cloud — https://huggingface.co/Qwen/Qwen3-1.7B),
  licencia **Apache-2.0**. Se publica con la misma licencia.
- Ajuste fino (LoRA) hecho por **Jesús Mora** con Unsloth (https://github.com/unslothai/unsloth, Apache-2.0) en
  Google Colab, con ejemplos sintéticos de uso de Owen en QGIS. Una parte de los ejemplos se tradujo al inglés,
  portugués y francés con M2M100 1.2B (Meta AI, MIT).
- Cuantizado a Q4_K_M con llama.cpp (ggml-org, MIT). SHA-256:
  `d0d6ef8549badaf039f4fed88421a69b637bd90f2bd8b5604443a63fefdaa116`.
- Cambios respecto al original: pesos ajustados para responder con el protocolo JSON de herramientas de Owen.

# Release `modelos-ia`: modelos de IA geoespacial

## barcos.onnx — Ship Detection
- Autor: Artur Woźniak — https://github.com/ArturWoz/ship-detection
- Arquitectura: Ultralytics YOLOv8s. Licencia declarada en los metadatos del propio modelo: **AGPL-3.0**
  (texto completo en `AGPL-3.0.txt`). Se redistribuye sin modificaciones; el original está en
  https://github.com/ArturWoz/ship-detection/releases/tag/release
- Catálogo: Deepness Model Zoo (PUT Vision) — https://qgis-plugin-deepness.readthedocs.io/

## Modelos de PUT Vision (arboles, autos, aviones, tanques, edificios, cobertura, cobertura_sentinel2, caminos)
- Autores: PUT Vision, Poznan University of Technology — Deepness Model Zoo,
  https://qgis-plugin-deepness.readthedocs.io/en/latest/main/main_model_zoo.html
- Se redistribuyen **sin modificaciones y con autorización de sus autores** (noviembre de 2026). Los originales
  siguen en su sitio; Owen los descarga de ahí si este respaldo no responde.
- Datos de entrenamiento según cada modelo: RAMP (edificios), LandCover.ai (cobertura), EuroSAT
  (cobertura_sentinel2) y los conjuntos indicados en el Model Zoo.
- La suma SHA-256 de cada archivo está en `respaldos/modelos-ia.sha256`.

# Release `dependencias`: bibliotecas de Python (ruedas de Windows, copias sin modificar de PyPI)

| Archivo(s) | Proyecto | Licencia |
|---|---|---|
| `pymupdf-1.26.7-…whl` | PyMuPDF (Artifex) — https://github.com/pymupdf/PyMuPDF | **AGPL-3.0** (texto en `AGPL-3.0.txt`; código fuente en el enlace) |
| `rapidocr_onnxruntime-…whl` | RapidOCR — https://github.com/RapidAI/RapidOCR (modelos de PaddleOCR) | Apache-2.0 |
| `onnxruntime-1.32.0-…whl` | ONNX Runtime (Microsoft) — https://github.com/microsoft/onnxruntime | MIT |
| `opencv_python-4.11.0.86-…whl` | OpenCV — https://github.com/opencv/opencv-python | Apache-2.0 (incluye bibliotecas LGPL: Qt, FFmpeg) |
| `shapely-2.2.0-…whl` | Shapely — https://github.com/shapely/shapely | BSD-3-Clause |
| `pyclipper-1.4.0-…whl` | pyclipper — https://github.com/fonttools/pyclipper | MIT |
| `pillow-13.0.0-…whl` | Pillow — https://github.com/python-pillow/Pillow | MIT-CMU (HPND) |
| `pyyaml-6.0.4-…whl` | PyYAML — https://github.com/yaml/pyyaml | MIT |
| `protobuf-7.36.2-…whl` | Protocol Buffers (Google) | BSD-3-Clause |
| `flatbuffers-…whl` | FlatBuffers (Google) | Apache-2.0 |
| `packaging-…whl` | packaging (PyPA) | Apache-2.0 / BSD-2-Clause |
| `six-…whl` | six | MIT |
| `tqdm-…whl` | tqdm | MPL-2.0 y MIT |
| `colorama-…whl` | colorama | BSD-3-Clause |
