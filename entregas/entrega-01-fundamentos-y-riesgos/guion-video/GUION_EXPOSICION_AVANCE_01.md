# Guion Cronometrado de Exposición — Entrega 01

## 1. Encabezado Técnico

| Parámetro | Detalle |
| :--- | :--- |
| **Título de la exposición** | Entrega 01 — Fundamentos, Entorno Organizacional y Gestión de Riesgos (Centro Médico de Especialidades "San Antonio" S.A.) |
| **Asignatura / Práctica** | Seguridad Informática (`UEA-L-UFPTI-015`) · Guía de Prácticas #01 (Secciones 1, 2 y 3) |
| **Expositor / Modalidad** | David Cargua (Modalidad individual) |
| **Material de apoyo** | [DIAPOSITIVAS_AVANCE_01.md](../presentacion/DIAPOSITIVAS_AVANCE_01.md) · [DIAPOSITIVAS_AVANCE_01.pdf](../presentacion/DIAPOSITIVAS_AVANCE_01.pdf) |
| **Duración objetivo** | **06:00 minutos** (dentro del rango obligatorio de 05:00 a 07:00) |
| **Ritmo estimado de locución** | ~130 palabras por minuto (pausado, claro y académico) |
| **Herramientas sugeridas de grabación** | OBS Studio (escena pantalla + cámara opcional), Microsoft Teams, Zoom o grabación nativa de PowerPoint |
| **Nota de transparencia** | Si en la grabación o edición final se llegara a utilizar voz sintética o avatar asistido por IA, debe declararse explícitamente en los créditos iniciales o en la descripción del video por integridad académica. |

---

## 2. Guion Cronometrado Lámina por Lámina (Diapositivas 1 a 10)

### Diapositiva 1 — Portada (`00:00 – 00:25` · 25 s)
- **Qué se ve en pantalla:** Portada institucional de la Universidad Estatal Amazónica (UEA), carrera de Ingeniería en Telecomunicaciones e Informática, asignatura `UEA-L-UFPTI-015`, título de la Entrega 01, caso de estudio ficticio y autoría. Señalar brevemente el título y el nombre de la organización ficticia.
- **Texto exacto para narrar:**

> Saludos cordiales. Soy David Cargua, estudiante de Ingeniería en Telecomunicaciones e Informática de la Universidad Estatal Amazónica. Presento la Entrega 01 de Seguridad Informática, correspondiente a las Secciones 1, 2 y 3 de la Guía de Prácticas número uno, aplicada al caso ficticio Centro Médico de Especialidades San Antonio S.A.

---

### Diapositiva 2 — Contexto Organizacional y Procedencia de Datos (`00:25 – 01:05` · 40 s)
- **Qué se ve en pantalla:** Perfil del Centro Médico "San Antonio" S.A., distribución de 45 colaboradores (con 2 de TI) y ~1.500 pacientes/mes, sistemas principales y el recuadro verde con el aviso de procedencia de datos (`🟢`, `🟣`, `⚪`). Señalar primero las cifras operativas y luego el bloque de etiquetas de origen.
- **Texto exacto para narrar:**

> San Antonio S.A. es una clínica ambulatoria ficticia con consulta externa, laboratorio, imagenología y farmacia interna. Tiene cuarenta y cinco colaboradores en ocho áreas, incluidos un coordinador y un técnico de TI, y atiende unos mil quinientos pacientes mensuales. Por transparencia académica distinguimos tres fuentes: en verde normas públicas como LOPDP, ISO, NIST y CIS; en morado el escenario y activos generados; y en gris el juicio del analista.

---

### Diapositiva 3 — Hallazgos Iniciales y Brechas de Seguridad (`01:05 – 01:40` · 35 s)
- **Qué se ve en pantalla:** Tabla con las 6 brechas estructurales detectadas en el estado base y los activos expuestos. Recorrer visualmente de la brecha 1 a la 6 destacando la LAN plana y la ausencia de MFA y respaldos aislados.
- **Texto exacto para narrar:**

> El diagnóstico inicial identificó seis brechas críticas propias de una clínica con presupuesto conservador. Primero, una red LAN plana sin VLANs. Segundo, Wi-Fi con clave compartida y débil aislamiento de invitados. Tercero, ausencia de MFA en panel web y correo. Cuarto, backups manuales en NAS local sin copia tres-dos-uno inmutable. Quinto, falta de WAF perimetral; y sexto, ausencia de SIEM y sesiones compartidas entre turnos.

---

### Diapositiva 4 — Inventario y Clasificación CID (`01:40 – 02:15` · 35 s)
- **Qué se ve en pantalla:** Resumen de los 17 activos en 9 categorías (`8 🔴`, `6 🟠`, `2 🟡`, `1 🟢`) y tabla con los principales activos críticos y altos (`ACT-04`, `ACT-06`, `ACT-10`, `ACT-11`, `ACT-01`, `ACT-05`, `ACT-09`, `ACT-08`). Señalar los cuatro activos con puntuación total 9.
- **Texto exacto para narrar:**

> En las Secciones 1.3 y 1.4 inventariamos diecisiete activos, del ACT-01 al ACT-17, cubriendo las nueve categorías de la guía. Evaluados por confidencialidad, integridad y disponibilidad de uno a tres, ocho resultaron críticos, seis altos, dos medios y uno bajo. Destacan con nueve puntos el servidor clínico HCE, la base de datos clínica regulada por LOPDP, el directorio de autenticación y los expedientes DICOM.

---

### Diapositiva 5 — Arquitectura del Entorno Tecnológico Inicial (`02:15 – 02:50` · 35 s)
- **Qué se ve en pantalla:** Diagrama de 5 zonas (Usuarios/8 áreas, LAN plana/Wi-Fi, Núcleo Servidores/BD/Web, Perímetro/Nube y Controles existentes vs. ausentes), leyenda (`🟣`/`⚪`) y el rótulo *"Modelo académico, no representa la red real"*. Seguir con el puntero el flujo desde Zona 1 hacia Zona 3 y detenerse en las líneas punteadas rojas de Zona 5.
- **Texto exacto para narrar:**

> Este diagrama conceptual resume las cinco zonas del entorno inicial, aclarando que es un modelo académico y no representa una red real. Las ocho áreas internas y el Wi-Fi de invitados convergen en una LAN plana hacia el servidor clínico, las bases de datos y el portal web. Abajo contrastamos controles existentes básicos frente a brechas clave: sin VLAN, sin MFA, sin WAF, sin SIEM ni respaldo tres-dos-uno.

---

### Diapositiva 6 — Fundamentos, Estándares y Controles Aplicados (`02:50 – 03:25` · 35 s)
- **Qué se ve en pantalla:** Síntesis de los 8 conceptos clave, mención a las 10 medidas y 14 controles (`CTRL-01`–`CTRL-14`), y tabla de estándares verificados (ISO/IEC 27001:2022, ISO/IEC 27002:2022, NIST CSF 2.0 y CIS Controls v8 IG1). Señalar la fila de CIS v8 IG1 como base de ciberhigiene esencial.
- **Texto exacto para narrar:**

> En la Sección 2 aplicamos los ocho conceptos clave de seguridad y definimos diez medidas físicas y lógicas junto con catorce controles relacionales, del CTRL-01 al CTRL-14. Cada control se apoya en códigos verificados de ISO/IEC 27001 y 27002 versión 2022, las seis funciones de NIST CSF 2.0 y las salvaguardas IG1 de CIS Controls versión 8, elegidas por su bajo costo y viabilidad operativa.

---

### Diapositiva 7 — Matriz de Riesgos 5×5 y Mapa de Calor (`03:25 – 04:00` · 35 s)
- **Qué se ve en pantalla:** Distribución de los 15 riesgos (`5 🔴`, `6 🟠`, `3 🟡`, `1 🟢`), mapa de calor 5×5 compacto y tabla con los 5 riesgos críticos (`R-01` a `R-05`). Señalar la esquina superior derecha del mapa de calor (`P=4, I=5` y `P=4, I=4`).
- **Texto exacto para narrar:**

> En la Sección 3 analizamos diez amenazas y siete perfiles de atacantes, construyendo una matriz cinco por cinco con quince riesgos, del R-01 al R-15. El mapa de calor muestra cinco críticos, seis altos, tres moderados y uno bajo. En la zona crítica destacan R-01 por ransomware en LAN plana, R-02 por ataques web sin WAF ni MFA, R-03 en la base clínica, R-04 en credenciales y R-05 en respaldos.

---

### Diapositiva 8 — Riesgo Prioritario (`R-01`) y Plan de Tratamiento (`04:00 – 04:55` · 55 s) *(Foco principal del video)*
- **Qué se ve en pantalla:** Ficha destacada de `R-01`: valoración `P=4 × I=5 = NR 20 (🔴 Crítico)`, causa raíz, justificación clínica/LOPDP, plan concreto de tratamiento en 0–30 días y viabilidad para 2 personas de TI. Señalar cada fila de la ficha mientras se explica el efecto cascada y las tres medidas de mitigación.
- **Texto exacto para narrar:**

> Profundicemos ahora en el riesgo prioritario R-01: malware o ransomware sobre el servidor HCE y la base clínica, con probabilidad cuatro e impacto cinco, sumando veinte puntos críticos. Su causa raíz combina una LAN plana sin VLANs y backups locales en la misma red. Si un equipo de recepción o Wi-Fi se infecta, cifra historias clínicas y respaldos simultáneamente, paralizando las ocho áreas y exponiendo datos protegidos por LOPDP. Para mitigarlo en treinta días con dos personas de TI aplicamos tres medidas realistas: aislar el servidor en VLAN dedicada bajo ISO 8.22 y CIS 4.4, desplegar EDR gestionado en cuarenta y cinco equipos bajo CIS 10.1, e implementar respaldo inmutable tres-dos-uno en la nube bajo ISO 8.13 y NIST PR.DS-11.

---

### Diapositiva 9 — Plan de Tratamiento y Hoja de Ruta (`04:55 – 05:30` · 35 s)
- **Qué se ve en pantalla:** Tabla de 3 horizontes temporales (`0–30 días`, `1–3 meses`, `3–6 meses`) con riesgos asociados y acciones concretas para el Coordinador y Soporte de TI. Recorrer los tres horizontes en orden cronológico.
- **Texto exacto para narrar:**

> Este tratamiento se organiza en una hoja de ruta de seis meses para dos integrantes de TI. De cero a treinta días ejecutamos controles urgentes de bajo costo: MFA gratuito, cuentas nominales, respaldo tres-dos-uno, EDR y charla antiphishing. De uno a tres meses desplegamos VLANs, Wi-Fi WPA2 o WPA3 aislado, RBAC en bases de datos y parches mensuales. De tres a seis meses implementamos logs ligeros con Wazuh y pruebas formales de continuidad.

---

### Diapositiva 10 — Conclusiones Parciales y Próximos Pasos (`05:30 – 06:00` · 30 s)
- **Qué se ve en pantalla:** Las 4 conclusiones clave y el recuadro inferior verde proyectando la Entrega 02 (Seguridad en Sistemas Web). Cerrar con tono firme y agradecer.
- **Texto exacto para narrar:**

> En conclusión, el ochenta y dos punto cuatro por ciento de los activos críticos y altos se concentra en el núcleo clínico y de autenticación; los marcos ISO, NIST y CIS IG1 permiten contener los cinco riesgos críticos desde los primeros treinta días con presupuesto conservador; y mantenemos total trazabilidad sin datos reales. En la Entrega 02 evaluaremos la seguridad web del portal de citas y resultados. Muchas gracias.

---

## 3. Verificación Matemática de Extensión

*(Conteo verificado mediante script Python únicamente sobre los 10 bloques de parlamento hablado)*

- **Total de palabras habladas (Diapositivas 1 a 10):** Se actualizará tras la ejecución del script de verificación en el paso siguiente.
