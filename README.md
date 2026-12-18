# 2627-SI-CARGUA-DAVID — Guía de Prácticas #01 (Seguridad Informática)

Repositorio de trabajo para el desarrollo progresivo de la **Guía de Prácticas #01** del Componente Práctico - Experimental de la asignatura **Seguridad Informática** (`UEA-L-UFPTI-015`) de la **Universidad Estatal Amazónica (UEA)**.

> **Documento base:** [guia/Guia_Practicas_01_Seguridad_Informatica.pdf](guia/Guia_Practicas_01_Seguridad_Informatica.pdf)

---

## Estado del Proyecto

| Aspecto | Estado | Detalle |
| :--- | :--- | :--- |
| **Definición de la organización** | **Completado** | **Centro Médico de Especialidades "San Antonio" S.A.** *(ficticia; sector salud privada: consulta externa, laboratorio clínico e imagenología; 45 colaboradores internos y ~1.500 pacientes activos mensuales; portal web de citas/resultados, base de datos clínica y red LAN/Wi-Fi)*. |
| **Modalidad de trabajo** | **Completado** | Individual (**David Cargua**). |
| **Archivo de guía** | Completado | Guardado en `guia/Guia_Practicas_01_Seguridad_Informatica.pdf`. |
| **Análisis de la guía y hoja de ruta** | Completado | Documentado en este `README.md`. |
| **Estructura de entregas (`entregas/`)** | Completado | Creadas las 4 carpetas incrementales con `documento/`, `presentacion/`, `guion-video/`, `evidencias/` y su `README.md` por etapa (sin contenido técnico aún). |
| **Ejecución de actividades (Fases 1–9)** | En progreso (Entrega 01 completada) | Secciones 1, 2 y 3 ejecutadas y entregadas en `entregas/entrega-01-fundamentos-y-riesgos/`. |

### Checklist de Progreso General

- [x] **Paso previo:** Definir la empresa/organización real o ficticia y modalidad — **Centro Médico de Especialidades "San Antonio" S.A.** (ficticia) · Modalidad individual (**David Cargua**).
- [ ] **Fase 1:** Caracterización del entorno organizacional y activos de información.
- [ ] **Fase 2:** Análisis de fundamentos, modelos y estándares de seguridad informática.
- [ ] **Fase 3:** Gestión del riesgo, amenazas y vulnerabilidades.
- [ ] **Fase 4:** Seguridad para sistemas web.
- [ ] **Fase 5:** Seguridad en bases de datos.
- [ ] **Fase 6:** Seguridad en redes LAN e inalámbricas.
- [ ] **Fase 7:** Análisis de tráfico, monitoreo y evidencias técnicas.
- [ ] **Fase 8:** Propuesta integral de seguridad informática.
- [ ] **Fase 9:** Redacción del informe final (formato UEA), anexos y video de exposición (10–15 min).

---

## Análisis Detallado de la Guía

### 1. Datos Generales de la Práctica

- **Institución:** Universidad Estatal Amazónica (UEA) — Carrera de Ingeniería en Telecomunicaciones e Informática.
- **Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`).
- **Unidad de Organización Curricular / Campo de estudio:** Profesional.
- **Unidad referenciada en encabezado:** Unidad N° 4 — Seguridad en Redes LAN e Inalámbricas *(consolidando contenidos de todas las unidades de la asignatura)*.
- **Tipo de práctica:** Prácticas experimentales de escritorio.
- **Duración estimada:** 32 horas (desarrollo transversal desde la **semana 1 hasta la semana 15**).
- **Entrega final:** Al finalizar la **semana 16**, mediante el **Aula Virtual (Moodle)** de la asignatura.

### 2. Propósito y Principios Rectores

El proyecto busca diseñar, analizar y evaluar un **esquema integral de seguridad informática** que articule cuatro pilares técnicos sobre un mismo escenario organizacional:
1. Fundamentos, estándares y gestión de riesgos.
2. Seguridad en aplicaciones web.
3. Seguridad en bases de datos.
4. Seguridad en redes LAN e inalámbricas, acompañada de análisis de tráfico y monitoreo.

**Regla ética y legal obligatoria:** Todo análisis, simulación, prueba de vulnerabilidades, escaneo o captura de tráfico debe realizarse **exclusivamente en entornos propios, simulados o académicos autorizados** (laboratorios controlados). Está estrictamente prohibido ejecutar pruebas o intervenciones sobre sistemas reales sin autorización expresa.

### 3. Requisitos del Informe Final (Formato UEA)

El trabajo debe presentarse en el **Formato UEA** para el Componente de Aplicación y Experimentación (trabajo individual o grupal de máximo 3 personas), combinando información de contexto cercano/primario (cuando aplique) y escenarios de escritorio virtuales como fuente secundaria.

La estructura documental exige:

| Sección del Informe UEA | Requisitos específicos de la guía |
| :--- | :--- |
| **Introducción** | Fundamentación teórica (conceptualizaciones), antecedentes y justificación del tema. Debe incluir **citas bibliográficas con autores de no más de 5 años de publicación**. |
| **Desarrollo** | Registro detallado de las actividades ejecutadas, indicando escenarios (escritorio, espacios abiertos, instalaciones), ubicación, características y procedimientos paso a paso. |
| **Resultados** | Explicación de los resultados obtenidos en función directa de cada actividad de la guía. |
| **Conclusiones** | Hallazgos más relevantes redactados de forma precisa, concisa y clara respecto al objetivo de la práctica. |
| **Bibliografía** | Referencias bajo **Norma APA 7ma. Edición**. Antigüedad máxima de **5 años** (solo casos excepcionales pueden exceder este límite). |
| **Anexos** | Diagramas, capturas de pantalla, matrices de riesgo, tablas de controles, evidencias de simuladores, evidencias de herramientas de análisis y **enlace al video con permisos de acceso habilitados**. |

### 4. Entregables Finales (Semana 16)

1. **Informe de Prácticas #01** en el formato oficial de la UEA (subido en Moodle).
2. **Video o exposición virtual (10 a 15 minutos)** que cubra obligatoriamente:
   - Escenario organizacional seleccionado.
   - Activos de información identificados.
   - Matriz de riesgos.
   - Análisis de seguridad web.
   - Análisis de seguridad en base de datos.
   - Diseño o simulación de seguridad LAN e inalámbrica.
   - Evidencias de las herramientas utilizadas.
   - Propuesta integral de seguridad.
   - Conclusiones generales.

### 5. Ecosistema de Herramientas Recomendadas

La guía sugiere (según disponibilidad del entorno controlado) herramientas equivalentes en cinco categorías:

- **Diagramación:** Draw.io, Lucidchart, Visio, PowerPoint, Canva o similares.
- **Simulación de redes:** Cisco Packet Tracer, GNS3, EVE-NG (o diagramación equivalente).
- **Seguridad web y auditoría:** OWASP ZAP, Burp Suite Community, herramientas de desarrollador del navegador, listas de verificación manuales y entornos controlados como OWASP Juice Shop, DVWA o WebGoat.
- **Bases de datos:** MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin o equivalentes.
- **Tráfico, monitoreo y entornos de laboratorio:** Wireshark, analizadores internos del simulador, Wazuh, logs del SO/servidor web/BD y Kali Linux (en entorno autorizado).

---

## Plan de Entregas Incrementales (4 Bloques)

El proyecto se ejecutará en **4 entregas parciales e incrementales** dentro de `entregas/`, alineadas a los bloques temáticos de la guía. Cada entrega mantiene la misma estructura estándar (`documento/`, `presentacion/`, `guion-video/` y `evidencias/`) para ir construyendo progresivamente el informe UEA y los insumos de la exposición final:

| Entrega | Carpeta y guía de etapa | Secciones de la guía cubiertas | Estado |
| :--- | :--- | :--- | :--- |
| **Entrega 1** | [entrega-01-fundamentos-y-riesgos](entregas/entrega-01-fundamentos-y-riesgos/README.md) | **1.** Entorno organizacional y activos · **2.** Fundamentos, modelos y estándares · **3.** Gestión del riesgo, amenazas y vulnerabilidades | Completado |
| **Entrega 2** | [02-seguridad-web](entregas/02-seguridad-web/README.md) | **4.** Seguridad para sistemas web (arquitectura, superficie de ataque, OWASP, revisión controlada y desarrollo seguro) | Pendiente |
| **Entrega 3** | [03-seguridad-bases-de-datos](entregas/03-seguridad-bases-de-datos/README.md) | **5.** Seguridad en bases de datos (activos/riesgos, mínimo privilegio, controles en SGBD, prevención SQLi y hardening) | Pendiente |
| **Entrega 4** | [04-redes-y-propuesta-final](entregas/04-redes-y-propuesta-final/README.md) | **6.** Redes LAN/Wi-Fi · **7.** Análisis de tráfico y logs · **8.** Propuesta integral · **9.** Informe final UEA, video (10–15 min) y anexos | Pendiente |

---

## Hoja de Ruta del Proyecto

> **Escenario base definido (Paso 0 completado):** **Centro Médico de Especialidades "San Antonio" S.A.** (organización ficticia del sector salud privada: consulta externa, laboratorio clínico e imagenología; 45 colaboradores internos y ~1.500 pacientes activos mensuales; portal web de citas/resultados, base de datos clínica y red LAN/Wi-Fi). Modalidad: **Individual (David Cargua)**.

### Fase 1: Caracterización del Entorno Organizacional y Activos de Información
- **1.1.** Seleccionar el entorno organizacional (ficticio o realista).
- **1.2.** Describir el contexto general: nombre, actividad principal, número aproximado de usuarios, áreas/departamentos, servicios tecnológicos, sistemas de información principales, conectividad interna/externa y necesidades de protección.
- **1.3.** Inventariar activos de información: equipos informáticos, servidores, bases de datos, aplicaciones web, sistemas de autenticación, información sensible, redes LAN/inalámbricas, dispositivos móviles y servicios en la nube (si aplica).
- **1.4.** Clasificar los activos por criticidad según **Confidencialidad, Integridad y Disponibilidad (CIA)**.
- **1.5.** Elaborar el **diagrama general del entorno tecnológico** (usuarios, áreas, red LAN, red inalámbrica, servidores, BD, aplicación web, salida a internet y elementos de seguridad existentes o propuestos).
- **Entregable de fase:** Ficha organizacional + inventario/clasificación CIA de activos + diagrama general del entorno.

### Fase 2: Fundamentos, Modelos y Estándares de Seguridad Informática
- **2.1.** Aplicar al escenario los 8 conceptos clave: confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad de servicios.
- **2.2.** Relacionar la organización con modelos y estándares: **ISO/IEC 27001**, **ISO/IEC 27002**, **Marco de Ciberseguridad NIST (CSF)**, buenas prácticas de gestión de riesgos y políticas internas.
- **2.3.** Definir medidas físicas y lógicas aplicables: control de acceso físico, protección de equipos, copias de seguridad, antivirus/EDR, parches/actualizaciones, gestión de contraseñas, políticas de usuarios, registro de eventos, segmentación de red y cifrado.
- **2.4.** Construir la tabla relacional: **Activo — Amenaza — Vulnerabilidad — Impacto — Control recomendado**.
- **Entregable de fase:** Marco teórico aplicado + mapeo normativo + tabla de controles iniciales.

### Fase 3: Gestión del Riesgo, Amenazas y Vulnerabilidades
- **3.1.** Identificar amenazas internas y externas (malware, phishing, accesos no autorizados, pérdida de información, robo de credenciales, ingeniería social, errores humanos, fallas de configuración, ataques web, ataques a BD, interceptación inalámbrica).
- **3.2.** Caracterizar perfiles de atacantes (interno negligente, interno malintencionado, atacante externo, ciberdelincuente, bot automatizado, competidor desleal, actor oportunista).
- **3.3.** Elaborar la **matriz básica de riesgos** (activo afectado, amenaza, vulnerabilidad, probabilidad, impacto, nivel de riesgo, medida de tratamiento).
- **3.4.** Priorizar riesgos justificando atención inmediata vs. controles preventivos, correctivos o de monitoreo.
- **Entregable de fase:** Matriz de riesgos valorada y plan de priorización.

### Fase 4: Seguridad para Sistemas Web
- **4.1.** Definir el escenario de aplicación web de la organización (portal, tienda, citas, intranet, panel admin, API, etc.).
- **4.2.** Describir la arquitectura web propuesta (cliente, servidor web, servidor de aplicaciones, BD, autenticación, control de sesiones, API si aplica, HTTPS, roles).
- **4.3.** Mapear la superficie de ataque (login, registro, panel administrativo, parámetros URL, subida de archivos, API, cookies, sesiones, conexión a BD).
- **4.4.** Analizar vulnerabilidades críticas con referencia **OWASP** (inyección, fallas de autenticación, control de acceso roto, exposición de datos sensibles, configuración insegura, XSS, componentes vulnerables, fallas de registro y monitoreo).
- **4.5 – 4.6.** Ejecutar revisión básica en laboratorio controlado (p. ej. OWASP Juice Shop / DVWA / WebGoat, según disponibilidad) usando OWASP ZAP, Burp Suite Community, herramientas del navegador o listas manuales, documentando capturas y hallazgos generales.
- **4.7.** Proponer controles de desarrollo seguro (validación de entradas, consultas preparadas, autenticación, sesiones, RBAC/permisos, protección de cookies, HTTPS, manejo seguro de errores, logging/monitoreo y protección de API).
- **Entregable de fase:** Documento de arquitectura web, análisis OWASP, evidencias de revisión y controles de desarrollo seguro.

### Fase 5: Seguridad en Bases de Datos
- **5.1.** Definir la base de datos alineada al escenario (usuarios, clientes, estudiantes, inventario, transacciones, historiales, etc.).
- **5.2.** Identificar activos, amenazas y riesgos propios de la BD (información sensible, credenciales, datos personales, registros financieros/académicos, historiales, configuraciones críticas).
- **5.3.** Diseñar el esquema de control de acceso basado en roles (**administradores, operativos, consulta**) bajo el **principio de mínimo privilegio**.
- **5.4.** Implementar o describir controles básicos en SGBD (MySQL, PostgreSQL, MariaDB, SQLite o phpMyAdmin): creación de usuarios, asignación/revocación de privilegios, contraseñas seguras, copias de seguridad, restauración básica y auditoría/registro de accesos.
- **5.5.** Analizar la **inyección SQL (SQLi)** desde un enfoque preventivo (explicación conceptual + mitigaciones: validación de entradas, consultas preparadas, procedimientos almacenados seguros, control de errores, limitación de privilegios y monitoreo de consultas sospechosas).
- **5.6.** Proponer controles avanzados (cifrado de datos sensibles, integridad, auditoría, monitoreo, respaldo periódico, recuperación ante fallos, hardening del motor y separación de ambientes desarrollo/producción).
- **Entregable de fase:** Diseño de BD y esquema de privilegios + scripts/evidencias de controles + análisis preventivo SQLi.

### Fase 6: Seguridad en Redes LAN e Inalámbricas
- **6.1 – 6.2.** Diseñar o simular la topología LAN e inalámbrica (Packet Tracer, GNS3, EVE-NG, Draw.io o equivalente) incluyendo: router, switch, equipos finales, servidor, punto de acceso inalámbrico, segmentos de red, VLAN (si aplica), firewall/reglas de filtrado y conexión a internet simulada.
- **6.3.** Identificar amenazas y fallas LAN (acceso no autorizado, conexiones no controladas, puertos inseguros, falta de segmentación, tráfico no monitoreado, contraseñas débiles, falta de parches, configuraciones por defecto, propagación de malware).
- **6.4.** Proponer o aplicar controles LAN (VLAN, ACLs, contraseñas seguras, desactivación de servicios innecesarios, port security, monitoreo, logging y hardening).
- **6.5.** Diseñar/analizar red inalámbrica segura (SSID, autenticación, cifrado **WPA2/WPA3**, contraseña robusta, red de invitados separada, ubicación de APs, control de cobertura, actualización de firmware, desactivación de configuraciones inseguras).
- **6.6.** Comparar configuraciones inalámbricas **inseguras vs. seguras** (redes abiertas, cifrado débil, contraseñas compartidas, WPS habilitado, falta de segmentación).
- **Entregable de fase:** Archivo/diagrama de topología + tabla comparativa Wi-Fi + detalle de controles LAN/WLAN.

### Fase 7: Análisis de Tráfico, Monitoreo y Evidencias Técnicas
- **7.1 – 7.2.** Capturar y observar tráfico en entorno propio/simulado (Wireshark, simulador o logs) para protocolos: **ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP**, tráfico de autenticación (si aplica) y pruebas internas del simulador.
- **7.3.** Interpretar paquetes documentando: IP origen, IP destino, protocolo, tipo de paquete, puerto, posible riesgo asociado y recomendación de seguridad.
- **7.4 – 7.5.** Complementar con revisión de logs (Wazuh, SO, servidor web o BD cuando sea posible) y presentar capturas de pantalla claras con explicación técnica.
- **Entregable de fase:** Bitácora técnica de capturas/logs con interpretación y recomendaciones.

### Fase 8: Propuesta Integral de Seguridad Informática
- **8.1 – 8.2.** Integrar todo lo anterior en una propuesta consolidada que incluya:
  1. Descripción del escenario.
  2. Inventario básico de activos.
  3. Matriz de riesgos.
  4. Controles físicos.
  5. Controles lógicos.
  6. Controles para aplicación web.
  7. Controles para base de datos.
  8. Controles para red LAN.
  9. Controles para red inalámbrica.
  10. Políticas básicas de seguridad.
  11. Recomendaciones de monitoreo.
  12. Recomendaciones de respaldo y recuperación.
  13. Plan básico de respuesta ante incidentes.
- **8.3.** Elaborar el **diagrama final de la solución de seguridad propuesta** destacando los controles incorporados.
- **8.4.** Justificar cómo la solución garantiza confidencialidad, integridad, disponibilidad, trazabilidad y continuidad de los servicios tecnológicos.
- **Entregable de fase:** Documento maestro de propuesta integral + diagrama final de arquitectura segura.

### Fase 9: Presentación Final del Proyecto (Semana 16)
- **9.1.** Consolidar el Informe Final en formato UEA (con citas ≤ 5 años y bibliografía APA 7ma. Edición).
- **9.2.** Grabar el video / exposición virtual de **10 a 15 minutos** cubriendo los 9 puntos exigidos.
- **9.3.** Compilar anexos completos y verificar permisos de acceso del enlace al video antes de subir a Moodle.

---

## Estructura Actual del Repositorio

```text
2627-SI-CARGUA-DAVID/
├── entregas/
│   ├── entrega-01-fundamentos-y-riesgos/
│   │   ├── documento/
│   │   ├── evidencias/
│   │   ├── guion-video/
│   │   ├── presentacion/
│   │   └── README.md
│   ├── 02-seguridad-web/
│   │   ├── documento/
│   │   ├── evidencias/
│   │   ├── guion-video/
│   │   ├── presentacion/
│   │   └── README.md
│   ├── 03-seguridad-bases-de-datos/
│   │   ├── documento/
│   │   ├── evidencias/
│   │   ├── guion-video/
│   │   ├── presentacion/
│   │   └── README.md
│   └── 04-redes-y-propuesta-final/
│       ├── documento/
│       ├── evidencias/
│       ├── guion-video/
│       ├── presentacion/
│       └── README.md
├── guia/
│   └── Guia_Practicas_01_Seguridad_Informatica.pdf   # Guía oficial de la práctica
└── README.md                                         # Análisis de la guía, estado y hoja de ruta
```

---

## Próximo Paso

Iniciar la ejecución técnica de la **Fase 1** (caracterización detallada, inventario/clasificación CIA de activos y diagrama general del entorno tecnológico) para **Centro Médico de Especialidades "San Antonio" S.A.** dentro de `entregas/entrega-01-fundamentos-y-riesgos/`.
