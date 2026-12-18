# Entrega 01 - Fundamentos, Entorno Organizacional y Gestion de Riesgos

- **Asignatura:** Seguridad Informatica - Universidad Estatal Amazonica (UEA)
- **Estudiante:** David Cargua (individual)
- **Caso de estudio:** Centro Medico de Especialidades San Antonio S.A. *(Organizacion ficticia - Modelo academico)*
- **Alcance:** Secciones 1, 2 y 3 de la Guia de Practica #01

---

## Video de Exposicion (5 a 7 minutos)

- **Enlace al video:** https://drive.google.com/file/d/1JaRZ7MZbG7Y86qsRz9vRLUZQRkDkKN22/view?usp=sharing **Duracion:** ~05:45 min (10 diapositivas, caso organizacional, analisis profundo del riesgo prioritario `R-01` y plan de tratamiento).

---

## Indice de Materiales de la Entrega 01

| Carpeta / Archivo | Descripcion |
| :--- | :--- |
| [`documento/INFORME_AVANCE_01.docx`](documento/INFORME_AVANCE_01.docx) | Informe formal en la plantilla oficial de la UEA (Introduccion APA 7 <= 5 anos, Desarrollo, Resultados Secciones 1-3, Conclusiones, Bibliografia y Anexos). |
| [`documento/INFORME_AVANCE_01.pdf`](documento/INFORME_AVANCE_01.pdf) | Version final en PDF exportada desde la plantilla oficial de la UEA. |
| [`documento/INFORME_AVANCE_01.md`](documento/INFORME_AVANCE_01.md) | Respaldo tecnico completo en Markdown con todas las tablas extendidas. |
| [`presentacion/DIAPOSITIVAS_AVANCE_01.md`](presentacion/DIAPOSITIVAS_AVANCE_01.md) | Presentacion de 10 laminas en formato Marp (`16:9`) que sintetiza el avance de las Secciones 1, 2 y 3. |
| [`presentacion/DIAPOSITIVAS_AVANCE_01.pdf`](presentacion/DIAPOSITIVAS_AVANCE_01.pdf) | Presentacion ejecutiva exportada a PDF (`16:9`, 10 diapositivas). |
| [`guion-video/GUION_EXPOSICION_AVANCE_01.md`](guion-video/GUION_EXPOSICION_AVANCE_01.md) | Guion cronometrado (`00:00` - `06:00`) lamina por lamina (~130 ppm) enfocado en el caso, el riesgo prioritario `R-01` y su mitigacion. |
| [`evidencias/01_contexto_organizacional.md`](evidencias/01_contexto_organizacional.md) | Caracterizacion del Centro Medico San Antonio S.A. (8 areas, 45 colaboradores, 2 de TI, ~1.500 pacientes/mes y 6 brechas base). |
| [`evidencias/02_inventario_y_clasificacion_activos_cid.md`](evidencias/02_inventario_y_clasificacion_activos_cid.md) | Inventario de 17 activos (`ACT-01` a `ACT-17`) en las 9 categorias obligatorias con valoracion CID (8 Criticos, 6 Altos, 2 Medios, 1 Bajo). |
| [`evidencias/03_diagrama_general_entorno_inicial.md`](evidencias/03_diagrama_general_entorno_inicial.md) | Arquitectura inicial en Mermaid (5 zonas, controles existentes vs. ausentes, leyenda de procedencia y rotulo academico). |
| [`evidencias/diagrama_entorno_inicial.drawio`](evidencias/diagrama_entorno_inicial.drawio) | Diagrama editable en formato XML valido para Draw.io / diagrams.net. |
| [`evidencias/04_tablas_controles_y_matriz_riesgos.md`](evidencias/04_tablas_controles_y_matriz_riesgos.md) | Aplicacion de los 8 conceptos, mapeo ISO/IEC 27001/27002:2022, NIST CSF 2.0 y CIS v8 IG1, 14 controles (`CTRL-01`-`CTRL-14`), matriz de 15 riesgos (`R-01`-`R-15`), mapa de calor 5x5 y hoja de ruta. |
| [`evidencias/05_registro_procedencia_datos.md`](evidencias/05_registro_procedencia_datos.md) | Trazabilidad entre fuentes publicas verificadas y datos sinteticos generados con reglas de privacidad documental. |

---

## Tabla de Cumplimiento de la Rubrica (10 Puntos)

| Criterio de Evaluacion | Pts | Ubicacion de la Evidencia en el Repositorio | Estado |
| :--- | :---: | :--- | :---: |
| **Organizacion, activos y diagrama inicial** | **2.0** | `evidencias/01_contexto_organizacional.md`, `evidencias/02_inventario_y_clasificacion_activos_cid.md` (17 activos CID), `evidencias/03_diagrama_general_entorno_inicial.md`, `evidencias/diagrama_entorno_inicial.drawio` y `documento/INFORME_AVANCE_01.pdf` | OK |
| **Fundamentos, estandares y controles** | **1.0** | `evidencias/04_tablas_controles_y_matriz_riesgos.md` (Seccion 1 y 1.1: 8 conceptos, ISO 27001/27002, NIST CSF 2.0, CIS v8 IG1, 14 controles) y `documento/INFORME_AVANCE_01.pdf` | OK |
| **Matriz y priorizacion de riesgos** | **3.0** | `evidencias/04_tablas_controles_y_matriz_riesgos.md` (Seccion 3: 10 amenazas, 7 perfiles, matriz 5x5 `R-01`-`R-15`, justificacion PxI, mapa de calor y hoja de ruta) y `documento/INFORME_AVANCE_01.pdf` | OK |
| **Informe y evidencias** | **1.0** | `documento/INFORME_AVANCE_01.docx`, `documento/INFORME_AVANCE_01.pdf` (plantilla oficial UEA, citas APA 7 <= 5 anos, anexos) y carpeta `evidencias/` | OK |
| **Diapositivas y guion** | **1.0** | `presentacion/DIAPOSITIVAS_AVANCE_01.pdf` (10 laminas 16:9) y `guion-video/GUION_EXPOSICION_AVANCE_01.md` (guion cronometrado) | OK |
| **Video grabado** | **1.0** | Enlace publico en este `README.md` y en el Anexo 7 del informe (exposicion de 5-7 min sobre caso, riesgo `R-01` y tratamiento) | OK |
| **Repositorio y organizacion** | **1.0** | Repositorio publico en GitHub con estructura oficial `entregas/entrega-01-fundamentos-y-riesgos/` y este `README.md` indice | OK |
