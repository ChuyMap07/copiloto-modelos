# Licencias y créditos de los modelos de esta release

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
