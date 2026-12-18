# INFORME DE PRÁCTICAS — ENTREGA 01 (AVANCE)

> **Modelo académico controlado.** Toda la información organizacional ficticia, topología conceptual y matrices se presentan con fines estrictamente educativos, sin contraseñas, direcciones IP reales, datos personales ni pruebas activas sobre sistemas reales.

---

## 1. Datos Informativos

| Campo | Detalle |
| :--- | :--- |
| **Institución** | Universidad Estatal Amazónica (UEA) |
| **Unidad de Organización Curricular** | Profesional |
| **Carrera** | Ingeniería en Telecomunicaciones e Informática |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Práctica** | Guía de Prácticas #01 — **Entrega 01:** Fundamentos, entorno organizacional y gestión de riesgos (Secciones 1, 2 y 3) |
| **Tipo de práctica** | Prácticas experimentales de escritorio |
| **Autor / Modalidad** | David Cargua (Modalidad individual) |
| **Fecha** | Diciembre 2026 |
| **Organización analizada (ficticia)** | Centro Médico de Especialidades "San Antonio" S.A. |

---

## 2. Introducción

La protección de los activos de información en el sector sanitario constituye un desafío prioritario debido a la convergencia entre la digitalización de los procesos clínicos, el valor económico y sensible de las historias médicas y las limitaciones presupuestarias habituales de las clínicas ambulatorias. De acuerdo con la European Union Agency for Cybersecurity (ENISA, 2023), el análisis de 215 incidentes relevantes en el sector salud entre 2021 y 2023 evidenció que el ransomware concentró el 54 % de los ataques reportados, combinando el cifrado de sistemas asistenciales con tácticas de doble extorsión sobre datos médicos de pacientes. Asimismo, dicho reporte advierte que la presencia de equipos clínicos heredados, estaciones compartidas entre turnos y la falta de programas continuos de concientización incrementan significativamente la exposición operativa de las instituciones médicas (ENISA, 2023).

En el contexto ecuatoriano, el resguardo de la información clínica trasciende el plano técnico y se convierte en una obligación jurídica expresa. Conforme a la Ley Orgánica de Protección de Datos Personales (LOPDP), los datos relativos a la salud pertenecen a una categoría especial que demanda medidas de seguridad técnicas y organizativas reforzadas, deber estricto de confidencialidad y notificación de brechas ante la autoridad competente (Asamblea Nacional del Ecuador, 2021; Presidencia de la República del Ecuador, 2023). Para operacionalizar estas exigencias sin sobredimensionar la capacidad de un equipo tecnológico reducido, la literatura normativa internacional aporta marcos complementarios: la norma ISO/IEC 27001:2022 establece los requisitos estructurales del Sistema de Gestión de Seguridad de la Información (International Organization for Standardization [ISO], 2022a), mientras que ISO/IEC 27002:2022 provee un catálogo de 93 controles organizacionales, de personas, físicos y tecnológicos para mitigar riesgos identificados (ISO, 2022b).

De manera complementaria, el Marco de Ciberseguridad del National Institute of Standards and Technology en su versión 2.0 amplió su alcance a organizaciones de cualquier tamaño e incorporó la función *Govern* junto a *Identify, Protect, Detect, Respond* y *Recover* para alinear las decisiones técnicas con la misión institucional (National Institute of Standards and Technology [NIST], 2024). En entornos de pequeña y mediana escala, el enfoque de ciberhigiene esencial del Grupo de Implementación 1 (IG1) de los CIS Critical Security Controls permite priorizar salvaguardas concretas de alto impacto y bajo costo operativo (Center for Internet Security [CIS], 2021, 2024).

En este marco, el presente informe de avance desarrolla la primera etapa integral de la Guía de Prácticas #01 (`UEA-L-UFPTI-015`) para el **Centro Médico de Especialidades "San Antonio" S.A.** (organización ficticia), articulando el levantamiento del contexto y activos bajo criterios de Confidencialidad, Integridad y Disponibilidad (CID), el mapeo normativo con controles físicos y lógicos viables para un área de TI de dos personas, y la evaluación formal de amenazas y riesgos mediante una matriz 5×5 que orienta las futuras fases de seguridad web, bases de datos y redes LAN/Wi-Fi.

---

## 3. Objetivos

### Objetivo General
Diseñar y documentar la línea base de caracterización organizacional, análisis de fundamentos normativos y evaluación de riesgos de seguridad informática para el **Centro Médico de Especialidades "San Antonio" S.A.**, aplicando estándares internacionales y criterios de ciberhigiene adaptados a un entorno organizacional controlado y con recursos conservadores.

### Objetivos Específicos
1. **Caracterizar el entorno organizacional y los activos de información (Sección 1):** Definir el contexto operativo de la clínica, inventariar sus principales activos tecnológicos en las 9 categorías de la guía, clasificarlos según criterios CID y representar su arquitectura inicial mediante un diagrama general conceptual.
2. **Analizar fundamentos, modelos, estándares y controles aplicables (Sección 2):** Aplicar los 8 conceptos esenciales de seguridad informática, relacionar el escenario con ISO/IEC 27001:2022, ISO/IEC 27002:2022, NIST CSF 2.0 y CIS Controls v8 (IG1), definir 10 medidas físicas y lógicas viables y construir la tabla relacional de controles iniciales.
3. **Evaluar amenazas, vulnerabilidades y riesgos organizacionales (Sección 3):** Identificar las amenazas internas y externas y los perfiles de atacantes aplicables a la clínica, valorar los riesgos mediante una matriz 5×5 con mapa de calor y formular una hoja de ruta priorizada en tres horizontes temporales.

---

## 4. Desarrollo

### 4.1 Descripción del Escenario de Escritorio y Caracterización Base

Las actividades de esta primera entrega se desarrollaron íntegramente en un **escenario experimental de escritorio (documental y controlado)**, sin ejecutar escaneos, pruebas activas de intrusión ni levantamiento sobre infraestructura real alguna, cumpliendo los principios éticos, académicos y legales establecidos en la Guía de Prácticas #01 (Universidad Estatal Amazónica [UEA], s. f.).

Se modeló la organización ficticia **Centro Médico de Especialidades "San Antonio" S.A.**, perteneciente al sector salud privada ambulatoria. Su operación comprende consulta externa de especialidades, laboratorio clínico, diagnóstico por imagenología y dispensación interna de farmacia e insumos. La población atendida asciende a aproximadamente **1.500 pacientes activos mensuales**, soportada por **45 colaboradores internos** distribuidos en **8 áreas**: Dirección Médica (2), Consulta Externa (14), Laboratorio Clínico (7), Imagenología (5), Farmacia/Insumos (4), Administración/Facturación (5), Atención al Cliente/Admisiones (6) y el **Área de TI (2)**, integrada de manera realista por **1 Coordinador de TI** y **1 Técnico de Soporte TI**.

La plataforma tecnológica de base se apoya en cinco sistemas principales: Sistema de Historia Clínica Electrónica (HCE), Portal Web de Citas y Resultados, Sistema de Laboratorio e Imagenología (LIS/PACS básico), Sistema Administrativo/Facturación/Farmacia y un servicio de Directorio local. El análisis inicial identificó seis brechas estructurales propias de una clínica pequeña con presupuesto conservador: red LAN plana sin segmentación VLAN, Wi-Fi corporativo con clave compartida y aislamiento insuficiente frente a invitados, perímetro básico sin WAF ni IDS/IPS/SIEM, ausencia de autenticación multifactor (MFA), copias de respaldo en NAS local vulnerables a cifrado lateral y gestión manual de parches junto con sesiones compartidas entre turnos.

### 4.2 Procedimiento Metodológico y Convención de Etiquetado de Datos

El desarrollo siguió un flujo metodológico incremental en tres fases alineadas a las Secciones 1, 2 y 3 de la Guía de Prácticas #01:

1. **Fase de Caracterización e Inventario (Sección 1):** Se consolidó la ficha organizacional (45 colaboradores y ~1.500 pacientes/mes) y se inventariaron **17 activos (`ACT-01` a `ACT-17`)** cubriendo obligatoriamente las 9 categorías de la guía. Cada activo fue valorado en escala 1–3 por Confidencialidad (C), Integridad (I) y Disponibilidad (D), obteniendo su puntaje total (`3–9`) y nivel de criticidad (`Crítico`, `Alto`, `Medio`, `Bajo`). Con base en ese inventario se elaboró el diagrama conceptual del entorno inicial tanto en Mermaid como en formato editable Draw.io (`.drawio`).
2. **Fase de Fundamentos, Estándares y Controles (Sección 2):** Se aplicaron los 8 principios de seguridad al flujo asistencial y administrativo de la clínica, se mapearon las cláusulas 4–10 de ISO/IEC 27001:2022, controles verificados de ISO/IEC 27002:2022, subcategorías de NIST CSF 2.0 y salvaguardas de ciberhigiene esencial CIS Controls v8 (IG1), derivando 10 medidas físicas/lógicas y **14 controles relacionales (`CTRL-01` a `CTRL-14`)** justificados frente a alternativas costosas.
3. **Fase de Gestión del Riesgo (Sección 3):** Se analizaron 10 categorías de amenazas y 7 perfiles de atacantes, construyendo una matriz 5×5 con **15 riesgos (`R-01` a `R-15`)** bajo la fórmula $\text{NR} = P \times I$, validada mediante mapa de calor y transformada en una hoja de ruta ejecutable por 2 personas de TI en horizontes de **0–30 días**, **1–3 meses** y **3–6 meses**.

Para garantizar rigor académico y trazabilidad entre fuentes reales y elementos simulados, toda la documentación aplica la siguiente **convención de etiquetas de procedencia**:

| Etiqueta | Significado | Aplicación en la Entrega 01 |
| :---: | :--- | :--- |
| 🟢 **Público verificado** | Datos provenientes de normas, leyes, marcos o guías oficiales verificables. | LOPDP Ecuador, ISO/IEC 27001/27002:2022, NIST CSF 2.0, CIS v8 IG1, ENISA y Guía UEA. |
| 🟣 **Generado** | Datos sintéticos diseñados para representar de forma coherente el escenario ficticio. | Estructura de 8 áreas, 45 colaboradores, 2 TI, ~1.500 pacientes/mes, activos `ACT-01`–`ACT-17` y topología base. |
| 🟢🟣 **Mixto** | Combinación de obligaciones o taxonomías reales aplicadas sobre activos ficticios. | Clasificación regulatoria de datos de salud/tributarios y mapeo de amenazas/controles estándar sobre activos de la clínica. |
| ⚪ **Juicio del analista** | Estimaciones cualitativas, puntuaciones y decisiones técnicas sustentadas del autor. | Valoración CID, diagnóstico de brechas, puntajes $P$ e $I$, nivel de riesgo, justificación de controles y plazos de remediación. |

---

## 5. Resultados

### 5.1 Resultados de la Sección 1: Contexto, Activos CID y Diagrama Inicial

#### Resumen del Contexto Organizacional y Áreas (🟣)

| N.° | Área / Departamento | Rol operativo principal | Colaboradores |
| :---: | :--- | :--- | :---: |
| 1 | Dirección Médica | Supervisión clínica y auditoría de historias clínicas | 2 |
| 2 | Consulta Externa | Atención ambulatoria por especialidades y prescripción | 14 |
| 3 | Laboratorio Clínico | Toma, procesamiento y validación de muestras | 7 |
| 4 | Imagenología | Estudios radiológicos/ecográficos e informes DICOM | 5 |
| 5 | Farmacia / Insumos | Control de inventario y despacho interno | 4 |
| 6 | Administración / Facturación | Contabilidad, compras y facturación electrónica | 5 |
| 7 | Atención al Cliente / Admisiones | Recepción, citas presenciales y entrega de resultados | 6 |
| 8 | Área de TI | 1 Coordinador de TI + 1 Técnico de Soporte TI | 2 |
| — | **Total colaboradores internos** | **Atención a ~1.500 pacientes activos mensuales** | **45** |

#### Inventario y Clasificación CID (`ACT-01` a `ACT-17`)

Criterios de escala por dimensión: **1 (Bajo)**, **2 (Medio)**, **3 (Alto)**. Criticidad total ($\text{C}+\text{I}+\text{D}$): **🔴 Crítico (8–9)** · **🟠 Alto (6–7)** · **🟡 Medio (4–5)** · **🟢 Bajo (3)**. La valoración CID responde a **⚪ juicio del analista**.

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

Del total de **17 activos**, el **47,1 % (8 activos)** corresponde al nivel **Crítico**, el **35,3 % (6)** a **Alto**, el **11,8 % (2)** a **Medio** y el **5,9 % (1)** a **Bajo**, concentrándose la máxima criticidad en el servidor clínico (`ACT-04`), la base de datos clínica (`ACT-06`), el sistema de autenticación (`ACT-10`) y los expedientes médicos (`ACT-11`).

#### Diagrama General del Entorno Tecnológico Inicial (**Modelo académico, no representa la red real**)

```mermaid
flowchart TB
    subgraph Z1["Zona 1: Usuarios y Áreas (45 colaboradores internos / ~1.500 pacientes/mes) 🟣"]
        direction LR
        U_MED["Dirección Médica (2) y Consulta Externa (14) - ACT-01, ACT-15"]
        U_LAB["Laboratorio Clínico (7) e Imagenología (5) - ACT-03"]
        U_ADM["Farmacia (4), Adm./Facturación (5) y Admisiones (6) - ACT-02"]
        U_TI["Área de TI (2): Coordinador TI y Soporte TI"]
        U_EXT["Pacientes Externos (~1.500/mes) y Visitantes BYOD - ACT-17"]
    end

    subgraph Z2["Zona 2: Conectividad Interna (LAN Plana y Wi-Fi) 🟣"]
        direction LR
        LAN["Red LAN Cableada Plana sin VLANs (Switches) - ACT-13"]
        WIFI_CORP["Red Wi-Fi Corporativa (PSK Compartida) - ACT-14, ACT-15"]
        WIFI_INV["Red Wi-Fi Invitados/Pacientes (Aislamiento limitado) - ACT-14, ACT-17"]
    end

    subgraph Z3["Zona 3: Núcleo de Servidores, BD, Autenticación y Web 🟣"]
        direction TB
        SRV_APP["Servidor Aplicaciones Clínicas (HCE, LIS, PACS) - ACT-04"]
        SRV_NAS["Servidor / NAS Archivos y Respaldos Locales - ACT-05"]
        AUTH["Directorio Local y Autenticación (Sin MFA) - ACT-10"]
        BD_CLI["BD Clínica Central (Historias, Lab, DICOM) - ACT-06, ACT-11"]
        BD_ADM["BD Administrativa, Farmacia y Facturación - ACT-07, ACT-12"]
        WEB_PUB["Portal Web Citas y Resultados - ACT-08"]
        WEB_ADM["Panel Administrativo Web - ACT-09"]
    end

    subgraph Z4["Zona 4: Perímetro, Salida a Internet y Nube 🟣"]
        direction LR
        RTR["Router ISP / Firewall Perimetral Básico - ACT-14"]
        INET["Internet (Enlace Único Empresarial)"]
        NUBE["Servicios en la Nube (Correo SaaS y Respaldo Externo) - ACT-16"]
    end

    subgraph Z5["Zona 5: Estado Actual de Controles de Seguridad ⚪"]
        direction LR
        C_EX["Controles EXISTENTES: Antivirus básico en estaciones · Firewall perimetral básico en router ISP · Respaldos locales manuales en NAS"]
        C_NO["Controles QUE NO EXISTEN ACTUALMENTE: Sin segmentación VLAN · Sin MFA · Sin WAF ni IPS/IDS · Sin SIEM o monitoreo centralizado · Sin respaldo inmutable 3-2-1 fuera de sitio"]
    end

    U_MED --> LAN
    U_MED --> WIFI_CORP
    U_LAB --> LAN
    U_ADM --> LAN
    U_TI --> LAN
    U_EXT --> WIFI_INV
    U_EXT --> INET

    WIFI_CORP --> LAN
    WIFI_INV --> LAN

    LAN --> AUTH
    LAN --> SRV_APP
    LAN --> SRV_NAS
    LAN --> WEB_ADM
    LAN --> RTR

    AUTH --> SRV_APP
    AUTH --> WEB_ADM
    SRV_APP --> BD_CLI
    SRV_APP --> BD_ADM
    SRV_APP --> SRV_NAS
    WEB_PUB --> BD_CLI
    WEB_ADM --> WEB_PUB

    RTR --> WEB_PUB
    RTR --> INET
    INET --> NUBE
    SRV_NAS -.-> NUBE

    style C_EX fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style C_NO fill:#ffebee,stroke:#c62828,stroke-width:2px,stroke-dasharray: 5 5,color:#b71c1c
```

*Leyenda: 🟣 Generado (topología ficticia y activos `ACT-01`–`ACT-17`) · ⚪ Juicio del analista (controles existentes vs. ausentes). Modelo académico, no representa la red real.*

El diagrama evidencia cuatro puntos críticos de exposición: (1) una LAN plana sin VLANs que facilita el movimiento lateral desde estaciones de recepción o Wi-Fi de invitados hacia `ACT-04` y `ACT-06`; (2) el portal web y su panel administrativo expuestos sin WAF ni MFA; (3) copias locales en el NAS (`ACT-05`) vulnerables a cifrado lateral por ransomware; y (4) ausencia de recolección centralizada de eventos (SIEM) que dificulta la detección oportuna para un equipo de TI de dos personas.

---

### 5.2 Resultados de la Sección 2: Fundamentos, Estándares y Controles

#### Aplicación de los 8 Conceptos Clave de Seguridad Informática (🟢🟣⚪)

| N.° | Concepto | Aplicación concreta en el Centro Médico "San Antonio" S.A. |
| :---: | :--- | :--- |
| 1 | **Confidencialidad** | Restringir la visualización de historias clínicas (`ACT-06`, `ACT-11`) únicamente al personal médico autorizado, bloqueando acceso desde recepción o red de invitados (`ACT-17`). |
| 2 | **Integridad** | Impedir alteraciones no autorizadas en resultados de laboratorio (`ACT-03`), imágenes DICOM y registros de facturación (`ACT-07`) mediante permisos estrictos y auditoría. |
| 3 | **Disponibilidad** | Garantizar la continuidad operativa del servidor HCE/LIS/PACS (`ACT-04`) y la red LAN (`ACT-13`) durante toda la jornada ambulatoria de lunes a sábado. |
| 4 | **Autenticación** | Sustituir cuentas genéricas compartidas en consultorios por usuarios nominales únicos en `ACT-10` y habilitar MFA en panel web (`ACT-09`) y correo SaaS (`ACT-16`). |
| 5 | **Autorización** | Aplicar control de acceso basado en roles (RBAC) separando perfiles clínicos, laboratorio, farmacia, admisiones y administración TI. |
| 6 | **Trazabilidad** | Registrar cronológicamente accesos, consultas de expedientes, descargas en el portal (`ACT-08`) y cambios administrativos en `ACT-06` y `ACT-10`. |
| 7 | **No repudio** | Vincular cada validación de examen clínico y publicación de resultado web al identificador único del profesional responsable con marca temporal protegida. |
| 8 | **Continuidad de servicios** | Asegurar restauración oportuna de `ACT-04` y `ACT-06` mediante respaldos automatizados 3-2-1 (`ACT-05`, `ACT-16`) y procedimientos de contingencia manual. |

#### Mapeo con Modelos y Estándares Internacionales (🟢🟣)
- **ISO/IEC 27001:2022 (Cláusulas 4–10):** Define el alcance del SGSI sobre procesos clínicos y web bajo LOPDP (Cláusula 4), respaldo de Dirección Médica (Cláusula 5), planificación de riesgos anual (Cláusula 6), capacitación breve para 45 colaboradores (Cláusula 7), operación rutinaria de respaldos y parches (Cláusula 8), evaluación mensual de logs y pruebas de restauración (Cláusula 9) y mejora continua (Cláusula 10).
- **ISO/IEC 27002:2022:** Se adoptaron controles de los temas Organizacional (`5.10`, `5.15`, `5.17`, `5.23`, `5.29`, `5.30`), Físico (`7.1`, `7.2`) y Tecnológico (`8.1`, `8.5`, `8.7`, `8.8`, `8.13`, `8.15`, `8.16`, `8.20`, `8.21`, `8.22`, `8.24`).
- **NIST CSF 2.0 (2024):** Cobertura transversal de las seis funciones mediante subcategorías verificadas: `GV.OC-01`, `ID.AM-01`, `PR.AA-01`, `PR.AA-03`, `PR.DS-01`, `PR.DS-02`, `PR.DS-11`, `PR.IR-01`, `DE.CM-01`, `RS.MA-01` y `RC.RP-01`.
- **CIS Controls v8 (IG1):** Adopción de ciberhigiene esencial realista (`1.1`, `3.3`, `3.6`, `4.1`, `4.4`, `4.5`, `5.2`, `6.3`, `6.4`, `7.1`, `8.2`, `10.1`, `11.1`–`11.4`, `12.1`), complementada con políticas internas de contraseñas/MFA, uso aceptable de red/Wi-Fi, respaldos 3-2-1 y manejo de historias clínicas.

#### Las 10 Medidas de Seguridad Física y Lógica (🟣⚪)
1. **Control de acceso físico (Física):** Cerradura segura y bitácora en cuarto de servidores/rack (`ACT-04`, `ACT-05`, `ACT-13`) + filtros de privacidad en monitores de Admisiones.
2. **Protección de equipos (Física):** UPS dedicada para servidor/switches, anclaje físico y bloqueo lógico de puertos USB en equipos de laboratorio e imagen (`ACT-03`).
3. **Copias de seguridad (Lógica):** Esquema 3-2-1 con respaldo diario en NAS (`ACT-05`) con cuenta separada, copia semanal cifrada en nube (`ACT-16`) y prueba trimestral de restauración.
4. **Antivirus o EDR (Lógica):** Solución antimalware/EDR ligera gestionada desde consola única para estaciones (`ACT-01`–`ACT-03`) y servidores (`ACT-04`, `ACT-05`).
5. **Actualización de sistemas y parches (Lógica):** Ventana mensual fuera de horario asistencial para SO, navegadores, SGBD (`ACT-06`, `ACT-07`), portal web y firmware (`ACT-14`).
6. **Gestión de contraseñas (Lógica):** Cuentas nominales en `ACT-10`, gestor de contraseñas para cuentas TI y MFA TOTP gratuito en panel web (`ACT-09`) y correo SaaS (`ACT-16`).
7. **Políticas de usuarios (Lógica):** Bloqueo automático de sesión a 5 minutos, baja inmediata de personal saliente y charlas breves semestrales contra phishing.
8. **Registro de eventos (Lógica):** Auditoría en `ACT-06`, `ACT-08`, `ACT-10` y `ACT-14` centralizada en colector ligero open-source (ej. Wazuh/syslog) revisado semanalmente.
9. **Segmentación de red (Lógica):** VLANs separadas (Clínica/Equipos médicos, Administración, Servidores/DMZ, Invitados Wi-Fi) con ACLs en firewall PyME.
10. **Cifrado de información (Lógica):** TLS/HTTPS en portal web (`ACT-08`, `ACT-09`), WPA2/WPA3 en Wi-Fi (`ACT-14`), cifrado nativo de disco en tabletas (`ACT-15`) y cifrado de copias de respaldo.

#### Tabla Relacional de Controles Iniciales (`CTRL-01` a `CTRL-14`)

| ID | Activo | Amenaza | Vulnerabilidad | Impacto | Control (ISO/IEC 27002:2022 / CIS v8 IG1) | NIST CSF 2.0 | Origen |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| **CTRL-01** | **ACT-01** Estaciones clínicas | Acceso indebido por terceros en consultorio | Sesiones abiertas compartidas entre turnos sin bloqueo | Divulgación no autorizada de historias clínicas durante consulta | **ISO 27002:** 8.1, 5.17 / **CIS IG1:** 5.2, 4.1 | **PR.AA-01**, **PR.AA-03** | 🟢🟣⚪ |
| **CTRL-02** | **ACT-02** Estaciones administrativas y admisiones | Phishing o infección por malware vía correo/web | Antivirus básico sin filtrado estricto ni conciencia de usuario | Fraude en facturación y punto de entrada hacia la LAN plana | **ISO 27002:** 8.7, 5.10 / **CIS IG1:** 10.1, 4.5 | **PR.DS-01**, **DE.CM-01** | 🟢🟣⚪ |
| **CTRL-03** | **ACT-03** Equipos de Laboratorio e Imagenología | Propagación de malware por USB o red plana | Equipos heredados con parches diferidos y puertos USB abiertos | Alteración o retraso en resultados clínicos e imágenes DICOM | **ISO 27002:** 8.7, 8.8 / **CIS IG1:** 7.1, 10.1 | **PR.IR-01**, **ID.AM-01** | 🟢🟣⚪ |
| **CTRL-04** | **ACT-04** Servidor principal HCE/LIS/PACS | Ransomware o caída crítica del servidor | Falta de segmentación VLAN y acceso físico/lógico amplio | Paralización simultánea de consulta, laboratorio e imagenología | **ISO 27002:** 7.1, 8.22 / **CIS IG1:** 4.4, 1.1 | **PR.IR-01**, **RC.RP-01** | 🟢🟣⚪ |
| **CTRL-05** | **ACT-05** Servidor / NAS de archivos y respaldos | Cifrado o borrado de copias de seguridad por ransomware | Respaldos locales en la misma LAN sin copia aislada ni pruebas | Pérdida irrecuperable de historias clínicas y archivos operativos | **ISO 27002:** 8.13, 5.29 / **CIS IG1:** 11.2, 11.3, 11.4 | **PR.DS-11**, **RC.RP-01** | 🟢🟣⚪ |
| **CTRL-06** | **ACT-06** Base de datos clínica central | Exfiltración o alteración maliciosa de historias clínicas | Privilegios excesivos de acceso y ausencia de auditoría de consultas | Violación grave de LOPDP, daño clínico y sanciones legales | **ISO 27002:** 5.15, 8.15, 8.24 / **CIS IG1:** 3.3, 8.2 | **PR.DS-01**, **DE.CM-01** | 🟢🟣⚪ |
| **CTRL-07** | **ACT-07** Base de datos administrativa y farmacia | Manipulación de inventarios o registros tributarios | Falta de segregación de roles y registro limitado de cambios | Pérdida financiera, desabastecimiento o inconsistencia fiscal | **ISO 27002:** 5.15, 8.15 / **CIS IG1:** 3.3, 8.2 | **PR.AA-01**, **PR.DS-01** | 🟢🟣⚪ |
| **CTRL-08** | **ACT-08** Portal web de citas y resultados | Ataques web (SQLi, XSS, fuerza bruta) | Exposición directa sin WAF, parches irregulares o HTTP débil | Filtración masiva de resultados PDF de ~1.500 pacientes/mes | **ISO 27002:** 8.8, 8.24 / **CIS IG1:** 7.1, 4.4 | **PR.DS-02**, **PR.IR-01** | 🟢🟣⚪ |
| **CTRL-09** | **ACT-09** Panel administrativo web | Toma de control administrativo por robo de credenciales | Acceso protegido solo con contraseña (sin MFA ni restricción IP) | Publicación falsa, alteración de agendas y acceso a datos clínicos | **ISO 27002:** 8.5, 5.15 / **CIS IG1:** 6.3, 6.4 | **PR.AA-03**, **RS.MA-01** | 🟢🟣⚪ |
| **CTRL-10** | **ACT-10** Servicio de directorio y autenticación | Suplantación de identidad y escalamiento de privilegios | Contraseñas débiles/compartidas y sin monitoreo de fallos | Acceso transversal a todos los sistemas por parte de un atacante | **ISO 27002:** 5.17, 8.5, 8.16 / **CIS IG1:** 5.2, 8.2 | **PR.AA-01**, **DE.CM-01** | 🟢🟣⚪ |
| **CTRL-11** | **ACT-11** Expedientes médicos e informes DICOM | Fuga de información sensible por envío o copia indebida | Ausencia de clasificación, cifrado y control de exportación | Daño reputacional irreversible e incumplimiento de LOPDP Ecuador | **ISO 27002:** 5.10, 8.24 / **CIS IG1:** 3.3, 3.6 | **GV.OC-01**, **PR.DS-01** | 🟢🟣⚪ |
| **CTRL-12** | **ACT-13** Infraestructura LAN cableada | Movimiento lateral e interceptación interna | Red LAN plana sin VLANs ni listas de control de acceso | Propagación rápida desde recepción hacia servidores críticos | **ISO 27002:** 8.20, 8.22 / **CIS IG1:** 12.1, 4.4 | **PR.IR-01**, **DE.CM-01** | 🟢🟣⚪ |
| **CTRL-13** | **ACT-14 / ACT-17** Router/Wi-Fi y BYOD visitantes | Acceso no autorizado desde sala de espera a red interna | PSK compartida en Wi-Fi y aislamiento insuficiente de invitados | Intrusión inalámbrica hacia sistemas clínicos desde visitantes | **ISO 27002:** 8.21, 8.22 / **CIS IG1:** 12.1, 4.1 | **PR.IR-01**, **PR.DS-02** | 🟢🟣⚪ |
| **CTRL-14** | **ACT-15 / ACT-16** Tabletas móviles y nube SaaS | Extravío de tableta o compromiso de correo institucional | Dispositivos sin cifrado de disco y correo SaaS sin MFA | Exposición de datos en tránsito/reposo y phishing interno | **ISO 27002:** 8.1, 5.23, 8.5 / **CIS IG1:** 3.6, 6.3 | **PR.DS-01**, **PR.AA-03** | 🟢🟣⚪ |

La justificación de controles prioritarios (detallada en el Anexo `04`) demuestra que soluciones como RBAC nativo, backups 3-2-1 automatizados, MFA TOTP sin costo de licencia, VLANs en equipamiento PyME y recolección de logs open-source cierran las 6 brechas críticas con un esfuerzo sostenible para los 2 especialistas de TI, descartando inversiones desproporcionadas como DLP corporativo, clúster activo-activo, llaves FIDO2 o NAC 802.1X completo en esta etapa.

---

### 5.3 Resultados de la Sección 3: Amenazas, Atacantes, Matriz de Riesgos 5×5 y Hoja de Ruta

#### Amenazas y Perfiles de Atacantes Evaluados (🟢🟣⚪)
Se evaluaron las **10 categorías de amenazas** de la guía (malware/ransomware, phishing, accesos no autorizados, pérdida de información, robo de credenciales, ingeniería social, errores humanos, malas configuraciones, ataques web/BD e interceptación Wi-Fi) frente a los **7 perfiles de atacantes** (usuario interno negligente, usuario interno malintencionado, atacante externo general, ciberdelincuente organizado, bot automatizado, competidor desleal y actor oportunista). Los escenarios de mayor severidad corresponden a ciberdelincuentes organizados (ransomware con doble extorsión), bots automatizados sondeando el portal web (`ACT-08`, `ACT-09`) y usuarios internos negligentes operando sesiones compartidas sin bloqueo (`ACT-01`, `ACT-02`).

#### Matriz de Riesgos 5×5 (`R-01` a `R-15`)

Fórmula: $\text{NR} = P \times I$ (Probabilidad 1–5 × Impacto 1–5). Escala: **🔴 Crítico (16–25)** · **🟠 Alto (10–15)** · **🟡 Moderado (5–9)** · **🟢 Bajo (1–4)**. Valoración basada en **⚪ juicio del analista**.

| ID | Activo | Amenaza | Vulnerabilidad | P | I | NR | Nivel | Tratamiento | Plazo | Origen |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- | :---: | :---: |
| **R-01** | **ACT-04, ACT-06** Servidor HCE/LIS/PACS y BD Clínica | Malware / Ransomware | LAN plana sin VLANs (`ACT-13`) y respaldos locales en la misma red (`ACT-05`) | 4 | 5 | **20** | 🔴 Crítico | Mitigar: aislar servidor en VLAN dedicada, desplegar EDR gestionado y respaldo inmutable 3-2-1 fuera de sitio | 0–30 d | 🟢🟣⚪ |
| **R-02** | **ACT-08, ACT-09** Portal Web y Panel Administrativo | Ataques web (SQLi, XSS, fuerza bruta) | Exposición a Internet sin WAF, panel admin sin MFA y parches irregulares | 4 | 5 | **20** | 🔴 Crítico | Mitigar: activar MFA en panel admin, TLS estricto, reglas de filtrado/WAF ligero y validación de entradas | 0–30 d | 🟢🟣⚪ |
| **R-03** | **ACT-06, ACT-11** BD Clínica e Historias Clínicas | Accesos no autorizados / exfiltración de datos de salud | Privilegios excesivos sin mínimo privilegio y ausencia de auditoría de consultas | 4 | 5 | **20** | 🔴 Crítico | Mitigar: implementar RBAC por rol asistencial, mínimo privilegio y registro de auditoría en BD | 1–3 m | 🟢🟣⚪ |
| **R-04** | **ACT-10, ACT-01** Directorio Local y Estaciones Clínicas | Robo de credenciales / suplantación de identidad | Cuentas compartidas entre turnos, claves débiles y ausencia de bloqueo automático | 4 | 4 | **16** | 🔴 Crítico | Mitigar: asignar cuentas nominales únicas, bloqueo de sesión a 5 min y política de contraseñas | 0–30 d | 🟢🟣⚪ |
| **R-05** | **ACT-05** Servidor / NAS de Respaldos Locales | Pérdida de información (cifrado o corrupción de backups) | Copias manuales en NAS local sin prueba de restauración ni copia offline/nube | 4 | 4 | **16** | 🔴 Crítico | Mitigar: automatizar backups diarios con cuenta aislada, copia semanal cifrada en nube y prueba trimestral | 0–30 d | 🟢🟣⚪ |
| **R-06** | **ACT-02, ACT-16** Estaciones Administrativas y Correo SaaS | Phishing / Ingeniería social | Correo institucional sin MFA y ausencia de concientización periódica | 4 | 3 | **12** | 🟠 Alto | Mitigar: exigir MFA en correo SaaS, activar filtrado antiphishing y realizar charlas semestrales | 0–30 d | 🟢🟣⚪ |
| **R-07** | **ACT-13, ACT-14** Red LAN Plana y Router/Wi-Fi | Interceptación Wi-Fi y movimiento lateral interno | PSK compartida en Wi-Fi corporativo y aislamiento deficiente de red de invitados (`ACT-17`) | 3 | 4 | **12** | 🟠 Alto | Mitigar: segmentar LAN mediante VLANs, aislar Wi-Fi de invitados y migrar a WPA2/WPA3 robusto | 1–3 m | 🟢🟣⚪ |
| **R-08** | **ACT-03** Equipos de Laboratorio e Imagenología | Malas configuraciones / propagación por USB | Equipos heredados con parches diferidos y puertos USB activos | 3 | 4 | **12** | 🟠 Alto | Mitigar: deshabilitar puertos USB por política, ubicar equipos en VLAN clínica y calendario de parches | 1–3 m | 🟢🟣⚪ |
| **R-09** | **ACT-07, ACT-12** BD Administrativa, Farmacia y Facturación | Errores humanos / alteración de registros contables | Segregación insuficiente entre perfiles operativos/consulta y trazabilidad limitada | 3 | 4 | **12** | 🟠 Alto | Mitigar: separar privilegios de consulta, operación y administración en BD con logs de modificación | 1–3 m | 🟢🟣⚪ |
| **R-10** | **ACT-14** Router ISP / Firewall Perimetral | Malas configuraciones / explotación perimetral | Reglas permisivas por defecto, firmware desactualizado y sin recolección de logs | 3 | 4 | **12** | 🟠 Alto | Mitigar: aplicar hardening perimetral (denegación por defecto), actualizar firmware mensual y registrar eventos | 1–3 m | 🟢🟣⚪ |
| **R-11** | **ACT-04, ACT-10** Servidor Principal y Directorio | Indisponibilidad prolongada sin detección temprana | Ausencia de monitoreo centralizado (SIEM) y falta de procedimiento formal de recuperación | 2 | 5 | **10** | 🟠 Alto | Mitigar: implementar colector ligero de logs (ej. Wazuh) y documentar plan básico de respuesta ante incidentes | 3–6 m | 🟢🟣⚪ |
| **R-12** | **ACT-15** Tabletas Clínicas y Teléfonos Corporativos | Pérdida o robo físico con exposición de datos | Dispositivos sin cifrado de disco ni bloqueo/borrado remoto | 3 | 3 | **9** | 🟡 Moderado | Evitar / Mitigar: evitar almacenamiento local de historias completas y activar cifrado + PIN robusto | 1–3 m | 🟢🟣⚪ |
| **R-13** | **ACT-04, ACT-05, ACT-13** Cuarto de Servidores / Rack | Acceso físico no autorizado o falla eléctrica | Control de acceso físico básico sin bitácora rigurosa ni revisión preventiva de UPS | 2 | 4 | **8** | 🟡 Moderado | Mitigar: reforzar cerradura, llevar bitácora física de acceso y revisar mantenimiento semestral de UPS | 3–6 m | 🟢🟣⚪ |
| **R-14** | **ACT-16** Servicios en la Nube (SaaS Correo y Respaldo) | Interrupción temporal del servicio del proveedor | Dependencia de proveedor único SaaS sin verificación formal de SLA ni contingencia | 2 | 3 | **6** | 🟡 Moderado | Transferir: formalizar SLA de disponibilidad con proveedor SaaS manteniendo copia local de contingencia | 3–6 m | 🟢🟣⚪ |
| **R-15** | **ACT-17** Dispositivos BYOD en Wi-Fi de Invitados | Uso indebido de ancho de banda o escaneo superficial | Equipos personales no gestionados conectados en sala de espera | 2 | 2 | **4** | 🟢 Bajo | Aceptar / Mitigar: aislar VLAN de invitados con límite de ancho de banda y aceptar riesgo residual BYOD | 3–6 m | 🟢🟣⚪ |

**Justificación resumida de $P$ e $I$:** Los riesgos `R-01`, `R-02` y `R-03` alcanzan la puntuación máxima del escenario ($\text{NR}=20$) porque combinan brechas abiertas de alta probabilidad (LAN plana, portal sin WAF/MFA y ausencia de auditoría RBAC) con impacto crítico sobre datos de salud regulados por LOPDP y la continuidad de toda la clínica. `R-04` y `R-05` ($\text{NR}=16$) completan el bloque Crítico por el uso de sesiones compartidas y respaldos vulnerables en el mismo segmento LAN. Los riesgos `R-06` a `R-11` ($\text{NR}=10\text{–}12$) conforman el bloque Alto por requerir vectores adicionales como phishing, proximidad Wi-Fi o fallas no monitoreadas, mientras `R-12`–`R-15` presentan impacto acotado o menor probabilidad.

#### Mapa de Calor 5×5

| Probabilidad ($P$) \ Impacto ($I$) | $I = 1$ | $I = 2$ | $I = 3$ | $I = 4$ | $I = 5$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **$P = 5$** | — *(5)* | — *(10)* | — *(15)* | — *(20)* | — *(25)* |
| **$P = 4$** | — *(4)* | — *(8)* | 🟠 **R-06** *(12)* | 🔴 **R-04, R-05** *(16)* | 🔴 **R-01, R-02, R-03** *(20)* |
| **$P = 3$** | — *(3)* | — *(6)* | 🟡 **R-12** *(9)* | 🟠 **R-07, R-08, R-09, R-10** *(12)* | — *(15)* |
| **$P = 2$** | — *(2)* | 🟢 **R-15** *(4)* | 🟡 **R-14** *(6)* | 🟡 **R-13** *(8)* | 🟠 **R-11** *(10)* |
| **$P = 1$** | — *(1)* | — *(2)* | — *(3)* | — *(4)* | — *(5)* |

#### Hoja de Ruta Priorizada en 3 Horizontes

- **Horizonte 1 (0–30 días — Contención urgente):** Activar MFA en panel web (`ACT-09`) y correo (`ACT-16`), crear 45 cuentas nominales con bloqueo de sesión a 5 minutos (`ACT-10`, `ACT-01`), automatizar respaldo diario en NAS con copia cifrada semanal en nube (`ACT-05`, `ACT-16`), desplegar antimalware/EDR gestionado e impartir capacitación breve contra phishing (`R-01`, `R-02`, `R-04`, `R-05`, `R-06`).
- **Horizonte 2 (1–3 meses — Segmentación y Hardening):** Implementar VLANs y ACLs en switches/firewall (`ACT-13`, `ACT-14`) separando red Wi-Fi de invitados con WPA2/WPA3, aplicar RBAC y auditoría en bases de datos (`ACT-06`, `ACT-07`), bloquear puertos USB en laboratorio/imagen (`ACT-03`), ejecutar parches mensuales y cifrar tabletas clínicas (`ACT-15`) (`R-03`, `R-07`, `R-08`, `R-09`, `R-10`, `R-12`).
- **Horizonte 3 (3–6 meses — Madurez y Continuidad):** Desplegar colector ligero de logs (Wazuh/syslog), reforzar control físico y UPS en el cuarto de servidores, formalizar el plan de respuesta ante incidentes con pruebas trimestrales de restauración 3-2-1 y revisar SLA SaaS y aislamiento BYOD (`R-11`, `R-13`, `R-14`, `R-15`).

---

## 6. Conclusiones Parciales

1. **Concentración de criticidad en el núcleo clínico:** De los **17 activos** inventariados en las 9 categorías exigidas para el Centro Médico "San Antonio" S.A., **8 activos (47,1 %)** son Críticos y **6 (35,3 %)** Altos, destacando la dependencia transversal sobre el servidor clínico (`ACT-04`), la base de datos de historias clínicas (`ACT-06`), el directorio de autenticación (`ACT-10`) y los expedientes médicos (`ACT-11`).
2. **Alineación realista de estándares con recursos limitados:** La integración de ISO/IEC 27001:2022, ISO/IEC 27002:2022, NIST CSF 2.0 y CIS Controls v8 (IG1) demuestra que es técnicamente viable cerrar las brechas iniciales de la clínica mediante **10 medidas físicas/lógicas** y **14 controles relacionales** sostenibles para un equipo de TI de **2 personas** y presupuesto conservador.
3. **Priorización clara del riesgo hacia las siguientes entregas:** El análisis 5×5 identificó **5 riesgos Críticos (`R-01`–`R-05`)** y **6 Altos (`R-06`–`R-11`)** sobre **15 riesgos totales**, estableciendo una hoja de ruta inmediata (0–30 días) que prepara las bases técnicas para profundizar en la **Entrega 02 (Seguridad Web)**, **Entrega 03 (Bases de Datos)** y **Entrega 04 (Redes LAN/Wi-Fi y Monitoreo)**.

---

## 7. Bibliografía

Asamblea Nacional del Ecuador. (2021). *Ley Orgánica de Protección de Datos Personales* (Registro Oficial Suplemento N.° 459, 26 de mayo de 2021).

Center for Internet Security. (2021). *CIS Critical Security Controls Version 8*. https://www.cisecurity.org/controls/

Center for Internet Security. (2024). *CIS Critical Security Controls Version 8.1*. https://www.cisecurity.org/controls/

European Union Agency for Cybersecurity. (2023). *ENISA threat landscape: Health sector*. https://www.enisa.europa.eu/publications/health-threat-landscape

International Organization for Standardization. (2022a). *Information security, cybersecurity and privacy protection — Information security management systems — Requirements* (ISO/IEC Standard No. 27001:2022). https://www.iso.org/standard/82875.html

International Organization for Standardization. (2022b). *Information security, cybersecurity and privacy protection — Information security controls* (ISO/IEC Standard No. 27002:2022). https://www.iso.org/standard/75652.html

National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0*. https://www.nist.gov/cyberframework

Presidencia de la República del Ecuador. (2023). *Reglamento General a la Ley Orgánica de Protección de Datos Personales* (Decreto Ejecutivo N.° 904).

Universidad Estatal Amazónica. (s. f.). *Guía de Prácticas #01: Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado* [Material de cátedra, código UEA-L-UFPTI-015].

---

## 8. Anexos

| Anexo | Descripción | Archivo vinculado |
| :---: | :--- | :--- |
| **Anexo 1** | Caracterización detallada del contexto organizacional (Secciones 1.1 y 1.2) | [01_contexto_organizacional.md](../evidencias/01_contexto_organizacional.md) |
| **Anexo 2** | Inventario completo y matriz de clasificación CID de 17 activos (Secciones 1.3 y 1.4) | [02_inventario_y_clasificacion_activos_cid.md](../evidencias/02_inventario_y_clasificacion_activos_cid.md) |
| **Anexo 3** | Diagrama general del entorno inicial en Mermaid y explicación narrativa (Sección 1.5) | [03_diagrama_general_entorno_inicial.md](../evidencias/03_diagrama_general_entorno_inicial.md) |
| **Anexo 4** | Diagrama editable del entorno inicial en formato Draw.io XML (Sección 1.5) | [diagrama_entorno_inicial.drawio](../evidencias/diagrama_entorno_inicial.drawio) |
| **Anexo 5** | Fundamentos, mapeo normativo, controles (`CTRL-01`–`CTRL-14`), matriz 5×5 (`R-01`–`R-15`) y hoja de ruta (Secciones 2 y 3) | [04_tablas_controles_y_matriz_riesgos.md](../evidencias/04_tablas_controles_y_matriz_riesgos.md) |
| **Anexo 6** | Registro formal de procedencia de datos (🟢, 🟣, 🟢🟣, ⚪) y reglas documentales | [05_registro_procedencia_datos.md](../evidencias/05_registro_procedencia_datos.md) |
| **Anexo 7** | Enlace al video de exposición virtual (Entrega 01 / consolidado final) | *Pendiente — se integrará tras grabar el video con permisos de acceso habilitados.* |
