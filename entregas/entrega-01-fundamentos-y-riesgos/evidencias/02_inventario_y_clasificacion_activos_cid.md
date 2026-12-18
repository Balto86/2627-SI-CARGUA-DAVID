# 02 — Inventario y Clasificación CID de Activos de Información (Secciones 1.3 y 1.4)

> **Organización:** Centro Médico de Especialidades "San Antonio" S.A. 🟣  
> **Entrega:** Entrega 01 — Fundamentos, Entorno Organizacional y Gestión de Riesgos  
> **Naturaleza de la entrega:** Documental en entorno controlado (sin IPs reales, credenciales ni nombres de personas reales).

---

## Criterios Metodológicos de Valoración CID (Sección 1.4)

La valoración individual de **Confidencialidad (C)**, **Integridad (I)** y **Disponibilidad (D)** de cada activo ficticio responde a **⚪ juicio del analista**, sustentado en el impacto operativo, clínico, legal y financiero sobre el Centro Médico "San Antonio" S.A. y en criterios de la Guía de Prácticas #01 🟢.

### Escala por Dimensión (1 a 3)

| Puntuación | Confidencialidad (C) | Integridad (I) | Disponibilidad (D) |
| :---: | :--- | :--- | :--- |
| **1 — Bajo** | Información pública o interna de bajo impacto si se divulga. | Alteración fácilmente detectable y sin efecto clínico ni financiero relevante. | Interrupción tolerable (> 24 horas) sin detener la atención médica. |
| **2 — Medio** | Información operativa o administrativa de acceso restringido interno. | Alteración con impacto operativo o administrativo moderado, corregible con verificación. | Interrupción tolerable por horas dentro de la jornada sin paralizar toda la clínica. |
| **3 — Alto** | Datos especiales de salud, credenciales maestras o secretos cuya fuga genera grave daño legal/reputacional. | Alteración con riesgo directo sobre diagnósticos, tratamientos, registros legales o continuidad crítica. | Servicio indispensable durante la atención ambulatoria; su caída paraliza áreas asistenciales clave. |

### Escala de Criticidad Total (`Total = C + I + D`)

| Rango (`C + I + D`) | Nivel de Criticidad | Criterio de atención |
| :---: | :---: | :--- |
| **8 – 9** | 🔴 **Crítico** | Activos esenciales clínicos/tecnológicos; requieren controles estrictos y prioritarios. |
| **6 – 7** | 🟠 **Alto** | Activos relevantes para la operación y seguridad; requieren controles robustos y monitoreo. |
| **4 – 5** | 🟡 **Medio** | Activos de soporte con impacto acotado; requieren controles estándar y políticas básicas. |
| **3** | 🟢 **Bajo** | Activos periféricos o sin acceso a información organizacional sensible; controles mínimos de aislamiento. |

---

## Inventario y Matriz de Clasificación CID (17 Activos — 9 Categorías de la Guía)

| ID | Categoría | Activo | Propietario | C | I | D | Total | Criticidad | Justificación | Origen |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| **ACT-01** | 1. Equipos informáticos | Estaciones de trabajo clínicas (Consulta Externa y Enfermería) | Dirección Médica / Coordinador de TI | 3 | 3 | 2 | **8** | 🔴 Crítico | Consultan y registran diagnósticos y prescripciones médicas en tiempo real durante la atención ambulatoria. | 🟣 |
| **ACT-02** | 1. Equipos informáticos | Estaciones administrativas, de admisiones y facturación | Administración / Facturación | 2 | 3 | 2 | **7** | 🟠 Alto | Procesan datos de identificación de pacientes, cobros y facturación electrónica diaria en recepción. | 🟣 |
| **ACT-03** | 1. Equipos informáticos | Estaciones de análisis y equipos dedicados de Laboratorio e Imagenología | Laboratorio Clínico / Imagenología | 3 | 3 | 2 | **8** | 🔴 Crítico | Recopilan resultados de exámenes e imágenes diagnósticas cuya alteración afectaría directamente decisiones médicas. | 🟣 |
| **ACT-04** | 2. Servidores | Servidor principal de aplicaciones clínicas (HCE, LIS y PACS local) | Área de TI (Coordinador de TI) | 3 | 3 | 3 | **9** | 🔴 Crítico | Centraliza los sistemas asistenciales críticos y una caída paraliza simultáneamente consulta, laboratorio e imagen. | 🟣 |
| **ACT-05** | 2. Servidores | Servidor / NAS de archivos compartidos y respaldos locales | Área de TI (Coordinador de TI) | 3 | 3 | 2 | **8** | 🔴 Crítico | Resguarda copias de seguridad y documentos clínico-administrativos necesarios para recuperación ante incidentes. | 🟣 |
| **ACT-06** | 3. Bases de datos | Base de datos clínica central (Historias Clínicas, diagnósticos y resultados) | Dirección Médica / Coordinador de TI | 3 | 3 | 3 | **9** | 🔴 Crítico | Almacena datos especiales de salud de ~1.500 pacientes mensuales protegidos por secreto profesional y LOPDP. | 🟢🟣 |
| **ACT-07** | 3. Bases de datos | Base de datos administrativa, inventario de farmacia y facturación | Administración / Facturación | 2 | 3 | 2 | **7** | 🟠 Alto | Contiene registros contables, control de stock farmacéutico y comprobantes tributarios de operación diaria. | 🟣 |
| **ACT-08** | 4. Aplicaciones web | Portal web de agendamiento de citas y consulta de resultados | Atención al Cliente / Coordinador de TI | 3 | 2 | 2 | **7** | 🟠 Alto | Expone acceso externo vía Internet para consultar informes clínicos y gestionar turnos de pacientes. | 🟣 |
| **ACT-09** | 4. Aplicaciones web | Panel administrativo web del portal de citas y módulos internos | Área de TI (Coordinador de TI) | 3 | 3 | 2 | **8** | 🔴 Crítico | Permite administrar usuarios, parametrizar agendas y publicar resultados médicos hacia el portal externo. | 🟣 |
| **ACT-10** | 5. Sistemas de autenticación | Servicio de directorio local y control de credenciales de usuarios | Área de TI (Coordinador de TI) | 3 | 3 | 3 | **9** | 🔴 Crítico | Valida identidades y privilegios de acceso de los 45 colaboradores hacia los sistemas clínicos y administrativos. | 🟣 |
| **ACT-11** | 6. Información sensible | Expedientes médicos digitales, resultados de laboratorio e informes DICOM | Dirección Médica | 3 | 3 | 3 | **9** | 🔴 Crítico | Constituye información de salud altamente sensible cuya divulgación o pérdida genera impacto legal y clínico severo. | 🟢🟣 |
| **ACT-12** | 6. Información sensible | Documentación administrativa, nómina y registros de facturación de clientes | Administración / Facturación | 2 | 2 | 1 | **5** | 🟡 Medio | Incluye datos personales y tributarios internos cuya indisponibilidad temporal es tolerable fuera de cierres. | 🟢🟣 |
| **ACT-13** | 7. Redes LAN e inalámbricas | Infraestructura de red LAN cableada (switches y cableado estructurado) | Área de TI (Técnico de Soporte TI) | 2 | 2 | 3 | **7** | 🟠 Alto | Interconecta estaciones, equipos médicos y servidores internos; su falla interrumpe la operación asistencial. | 🟣 |
| **ACT-14** | 7. Redes LAN e inalámbricas | Router/firewall perimetral y puntos de acceso Wi-Fi (interno e invitados) | Área de TI (Coordinador de TI) | 2 | 2 | 2 | **6** | 🟠 Alto | Controla la salida a Internet y el acceso inalámbrico donde una mala configuración facilita accesos no autorizados. | 🟣 |
| **ACT-15** | 8. Dispositivos móviles | Tabletas clínicas de ronda/enfermería y teléfonos corporativos de coordinación | Dirección Médica / Técnico de Soporte TI | 2 | 2 | 1 | **5** | 🟡 Medio | Facilitan registro de signos y comunicación interna en planta, con riesgo moderado por extravío o robo físico. | 🟣 |
| **ACT-16** | 9. Servicios en la nube | Correo electrónico institucional y respaldo externo en la nube (SaaS) | Área de TI / Administración | 2 | 2 | 2 | **6** | 🟠 Alto | Soporta comunicaciones externas, envío de notificaciones y resguardo secundario fuera de las instalaciones. | 🟣 |
| **ACT-17** | 8. Dispositivos móviles | Teléfonos personales (BYOD) conectados únicamente a Wi-Fi de invitados | Colaboradores / Visitantes (gestión TI) | 1 | 1 | 1 | **3** | 🟢 Bajo | Equipos sin acceso autorizado a sistemas clínicos ni red interna, usados solo para navegación básica en sala de espera. | 🟣 |

> **Nota sobre la columna Origen:** Los activos y su contexto pertenecen al escenario ficticio (🟣), mientras que los marcados con 🟢🟣 incorporan obligaciones normativas reales sobre datos de salud y tributarios (LOPDP Ecuador / normativa aplicable). Toda puntuación `C`, `I`, `D`, su suma y la criticidad resultante corresponden a **⚪ juicio del analista**.

---

## Resumen Estadístico de Criticidad (⚪ juicio del analista)

| Nivel de Criticidad | Rango | Cantidad de Activos | Porcentaje | IDs de Activos |
| :--- | :---: | :---: | :---: | :--- |
| 🔴 **Crítico** | 8 – 9 | 8 | 47,1 % | ACT-01, ACT-03, ACT-04, ACT-05, ACT-06, ACT-09, ACT-10, ACT-11 |
| 🟠 **Alto** | 6 – 7 | 6 | 35,3 % | ACT-02, ACT-07, ACT-08, ACT-13, ACT-14, ACT-16 |
| 🟡 **Medio** | 4 – 5 | 2 | 11,8 % | ACT-12, ACT-15 |
| 🟢 **Bajo** | 3 | 1 | 5,9 % | ACT-17 |
| **Total** | **3 – 9** | **17** | **100 %** | **9 de 9 categorías de la guía cubiertas** |
