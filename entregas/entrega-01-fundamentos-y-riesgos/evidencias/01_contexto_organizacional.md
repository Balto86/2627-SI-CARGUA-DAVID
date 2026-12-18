# 01 — Contexto Organizacional (Secciones 1.1 y 1.2)

> **Proyecto:** Guía de Prácticas #01 — Seguridad Informática (`UEA-L-UFPTI-015`) 🟢  
> **Entrega:** Entrega 01 — Fundamentos, Entorno Organizacional y Gestión de Riesgos  
> **Modalidad:** Individual — David Cargua  
> **Naturaleza de la entrega:** Estrictamente documental (sin escaneos, pruebas activas ni datos reales sensibles).

### Convención de Etiquetas de Origen

| Etiqueta | Significado |
| :--- | :--- |
| 🟢 **público verificado** | Información proveniente de fuentes normativas, estándares o documentos académicos públicos verificables. |
| 🟣 **generado** | Información sintética o ficticia diseñada para modelar el escenario académico de la organización. |
| 🟢🟣 **mixto** | Aplicación conjunta de referencias públicas verificables sobre elementos ficticios del escenario. |
| ⚪ **juicio del analista** | Valoración técnica cualitativa, estimación de criticidad o diagnóstico de brechas realizado por el autor. |

---

## 1.1 Selección del Entorno Organizacional

- **Tipo de entorno:** Organización ficticia del sector salud privada (clínica ambulatoria de especialidades). 🟣
- **Justificación académica:** El sector salud maneja datos personales de categoría especial (historias clínicas, resultados de laboratorio e imágenes diagnósticas), lo que permite aplicar de forma integral los principios de confidencialidad, integridad, disponibilidad, trazabilidad y continuidad exigidos por la Guía de Prácticas #01. 🟢🟣

---

## 1.2 Contexto General de la Organización

### Identificación y Actividad Principal
- **Nombre ficticio de la organización:** Centro Médico de Especialidades **"San Antonio" S.A.** 🟣
- **Actividad principal:** Prestación de servicios médicos ambulatorios privados en consulta externa de especialidades, laboratorio clínico, diagnóstico por imagenología y dispensación interna de farmacia e insumos médicos. 🟣
- **Ubicación conceptual:** Entorno urbano de atención ambulatoria en jornada continua de lunes a sábado (escenario de escritorio controlado; sin correspondencia con una entidad real). 🟣

### Población de Usuarios
- **Colaboradores internos:** **45 personas** (incluyendo personal médico, enfermería, tecnólogos, administrativos y equipo de TI). 🟣
- **Pacientes activos mensuales:** **~1.500 pacientes** atendidos de manera presencial y con acceso externo al portal web para agendamiento de citas y descarga de resultados. 🟣

### Áreas y Departamentos

| N.° | Área / Departamento | Función principal | Colaboradores | Origen |
| :---: | :--- | :--- | :---: | :---: |
| 1 | **Dirección Médica** | Supervisión clínica, auditoría de historias clínicas y protocolos asistenciales. | 2 | 🟣 |
| 2 | **Consulta Externa** | Atención médica por especialidades, registro de evolución clínica y prescripciones. | 14 | 🟣 |
| 3 | **Laboratorio Clínico** | Toma y procesamiento de muestras biológicas y validación de resultados. | 7 | 🟣 |
| 4 | **Imagenología** | Toma e interpretación de estudios radiológicos y ecográficos (formato DICOM/informes). | 5 | 🟣 |
| 5 | **Farmacia / Insumos** | Control de inventario de medicamentos, despacho interno y caducidad de insumos. | 4 | 🟣 |
| 6 | **Administración / Facturación** | Gestión contable, compras, talento humano, cartera y facturación electrónica. | 5 | 🟣 |
| 7 | **Atención al Cliente / Admisiones** | Recepción de pacientes, agendamiento presencial, cobros y entrega de resultados. | 6 | 🟣 |
| 8 | **Área de TI** | **1 Coordinador de TI** (infraestructura, servidores, BD, seguridad y respaldos) y **1 Técnico de Soporte TI** (mesa de ayuda, estaciones clínicas, periféricos y soporte de red local). | 2 | 🟣 |
| — | **Total de colaboradores internos** | — | **45** | 🟣 |

### Servicios Tecnológicos Utilizados
- Agendamiento de citas médicas y publicación digital de resultados de laboratorio e imagen. 🟣
- Registro y consulta de Historia Clínica Electrónica (HCE) en puestos asistenciales. 🟣
- Correo electrónico institucional en modalidad SaaS para coordinación administrativa y notificaciones. 🟣
- Impresión clínica, generación de etiquetas de muestras de laboratorio y comprobantes de facturación. 🟣
- Almacenamiento compartido interno y copias de respaldo programadas de bases de datos y archivos. 🟣
- Conectividad LAN cableada para áreas operativas y acceso Wi-Fi para personal autorizado y sala de espera. 🟣
- Soporte técnico interno y telefonía IP básica para la central de admisiones. 🟣

### Sistemas de Información Principales
1. **Sistema de Historia Clínica Electrónica (HCE):** Aplicación cliente/web interna para registro de atenciones, diagnósticos, antecedentes y recetas médicas. 🟣
2. **Portal Web de Citas y Resultados:** Plataforma orientada a pacientes externos para reservar turnos y descargar reportes clínicos en PDF. 🟣
3. **Sistema de Información de Laboratorio (LIS) e Imagenología (PACS/DICOM básico):** Gestión de órdenes de examen, carga de resultados e historial de imágenes diagnósticas. 🟣
4. **Sistema Administrativo, Farmacia y Facturación Electrónica:** Control de inventarios de medicamentos, caja, cuentas por cobrar y emisión de comprobantes electrónicos. 🟣
5. **Servicio de Directorio y Autenticación Interna:** Gestión centralizada básica de cuentas y perfiles de acceso para los 45 colaboradores. 🟣

### Conectividad Interna, Externa y Brechas Actuales de Seguridad

#### Esquema de Conectividad (Conceptual)
- **Conectividad interna:** Red LAN cableada Ethernet en consultorios, laboratorio, imagenología, farmacia, admisiones y oficina de TI, conectada a un servidor local de aplicaciones/base de datos y a una unidad NAS de respaldos; complementada con puntos de acceso Wi-Fi en consultorios y sala de espera. 🟣
- **Conectividad externa:** Un enlace único de Internet empresarial administrado mediante un router/firewall perimetral básico, empleado para publicar el portal web de pacientes, consumir el servicio de correo en la nube, realizar respaldos secundarios y transmitir facturación electrónica. 🟣

#### Brechas de Seguridad Detectadas (Escenario Base Conservador)
Acorde a una clínica privada de 45 colaboradores con presupuesto conservador y un equipo de TI reducido (2 personas), se identifican las siguientes brechas iniciales: ⚪
1. **Falta de segmentación estricta de red (LAN plana o parcial):** Las estaciones administrativas, clínicas, equipos de laboratorio/imagen y servidores comparten segmentos con filtrado insuficiente entre áreas. 🟣⚪
2. **Control débil en red inalámbrica:** Uso de contraseña compartida (PSK) en la red Wi-Fi interna y aislamiento limitado respecto a la red de pacientes/invitados. 🟣⚪
3. **Protección perimetral y web básica:** Ausencia de un Firewall de Aplicaciones Web (WAF) dedicado, sistema de detección/prevención de intrusos (IDS/IPS) o plataforma centralizada de correlación de eventos (SIEM). 🟣⚪
4. **Ausencia de autenticación multifactor (MFA):** Los accesos al panel administrativo del portal, correo institucional y sesiones de soporte remoto dependen únicamente de usuario y contraseña. 🟣⚪
5. **Respaldos vulnerables ante ransomware o fallas físicas:** Las copias de seguridad descansan principalmente en un NAS conectado a la misma red local, sin inmutabilidad ni pruebas periódicas documentadas de restauración. 🟣⚪
6. **Gestión manual de parches y sesiones compartidas:** En consultorios y admisiones con rotación de turnos se presentan sesiones abiertas por descuido y actualizaciones diferidas en equipos heredados de laboratorio/imagen. 🟣⚪

### Necesidades de Protección de la Información
1. **Confidencialidad y cumplimiento normativo:** Resguardar las historias clínicas, diagnósticos y resultados frente a accesos no autorizados o filtraciones, en alineación referencial con la **Ley Orgánica de Protección de Datos Personales (LOPDP)** del Ecuador (Registro Oficial Suplemento N.° 459 del 26 de mayo de 2021), que clasifica los **datos relativos a la salud como categoría especial** y exige medidas técnicas y organizativas reforzadas. 🟢🟣
2. **Integridad clínica y financiera:** Evitar alteraciones accidentales o maliciosas en prescripciones médicas, resultados de laboratorio, imágenes DICOM y registros de facturación. 🟢🟣⚪
3. **Disponibilidad operativa:** Asegurar la continuidad de los sistemas HCE, LIS/PACS y red LAN durante el horario de atención ambulatoria para no retrasar citas ni diagnósticos. 🟢🟣⚪
4. **Trazabilidad y control de acceso:** Registrar quién consulta o modifica registros clínicos y aplicar el principio de mínimo privilegio por rol funcional (médico, laboratorio, farmacia, admisiones, TI) conforme a buenas prácticas de **ISO/IEC 27001:2022**, **ISO/IEC 27002:2022** y **NIST CSF 2.0**. 🟢🟣
