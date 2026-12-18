---
marp: true
theme: default
size: 16:9
paginate: true
footer: 'UEA · Seguridad Informática (UEA-L-UFPTI-015) · Entrega 01 — Centro Médico "San Antonio" S.A. (Modelo académico)'
style: |
  section {
    font-family: 'Segoe UI', Arial, sans-serif;
    font-size: 20px;
    color: #1f2937;
    background-color: #ffffff;
    padding: 42px 54px;
  }
  h1 {
    color: #1b4332;
    font-size: 34px;
    border-bottom: 3px solid #2d6a4f;
    padding-bottom: 8px;
    margin-bottom: 18px;
  }
  h2 {
    color: #2d6a4f;
    font-size: 24px;
    margin-top: 8px;
  }
  table {
    font-size: 15px;
    width: 100%;
    border-collapse: collapse;
    margin-top: 10px;
  }
  th {
    background-color: #1b4332;
    color: #ffffff;
    padding: 6px 8px;
    text-align: left;
  }
  td {
    padding: 5px 8px;
    border: 1px solid #cbd5e1;
  }
  tr:nth-child(even) td {
    background-color: #f8fafc;
  }
  blockquote {
    background: #f0fdf4;
    border-left: 5px solid #2d6a4f;
    padding: 10px 14px;
    font-size: 17px;
    color: #1b4332;
    margin: 12px 0;
  }
  section.lead {
    background: linear-gradient(135deg, #1b4332 0%, #0f291e 100%);
    color: #ffffff;
    display: flex;
    flex-direction: column;
    justify-content: center;
  }
  section.lead h1 {
    color: #ffffff;
    border-bottom: 3px solid #74c69d;
    font-size: 38px;
  }
  section.lead h2 {
    color: #b7e4c7;
    font-size: 24px;
  }
  section.lead p {
    color: #e2e8f0;
    font-size: 19px;
  }
---

<!-- _class: lead -->
<!-- _paginate: false -->

# Seguridad Informática — Entrega 01
## Fundamentos, Entorno Organizacional y Gestión de Riesgos

- **Institución:** Universidad Estatal Amazónica 
- **Asignatura:** Seguridad Informática · Práctica #01 (Secciones 1, 2 y 3)
- **Caso de estudio (ficticio):** Centro Médico de Especialidades **"San Antonio" S.A.**
- **Autor:** David Cargua (Individual) · **Fecha:** 20 Diciembre 2026

---

# 2. Contexto Organizacional y Procedencia de Datos

- **Actividad principal (🟣):** Clínica privada ambulatoria (Consulta Externa, Laboratorio Clínico, Imagenología y Farmacia/Insumos).
- **Usuarios y equipo (🟣):** **45 colaboradores internos** en **8 áreas** (incluyendo **Área de TI con 2 personas**: 1 Coordinador de TI + 1 Técnico de Soporte TI) y **~1.500 pacientes activos mensuales**.
- **Sistemas clave (🟣):** Historia Clínica Electrónica (HCE), Portal Web de Citas/Resultados, LIS/PACS básico, Facturación/Farmacia y Directorio local.

> **Aviso de procedencia de datos:**  
> 🟢 **Público verificado:** LOPDP Ecuador (2021), ISO/IEC 27001/27002:2022, NIST CSF 2.0 (2024), CIS v8 IG1, ENISA (2023) y Guía UEA.  
> 🟣 **Generado:** Organización ficticia, áreas, volúmenes, activos (`ACT-01`–`ACT-17`) y topología base.  
> ⚪ **Juicio del analista:** Valoración CID, brechas y evaluación de riesgos (`R-01`–`R-15`).

---

# 3. Hallazgos Iniciales y Brechas de Seguridad

Diagnóstico base acorde a una clínica pequeña con presupuesto conservador (🟣⚪):

| N.° | Brecha detectada | Activos expuestos | Impacto potencial |
| :---: | :--- | :--- | :--- |
| **1** | **Red LAN plana sin segmentación VLAN** | `ACT-04`, `ACT-06`, `ACT-13` | Movimiento lateral libre hacia servidores |
| **2** | **Wi-Fi con PSK compartida y débil aislamiento** | `ACT-14`, `ACT-15`, `ACT-17` | Acceso indebido desde sala de espera |
| **3** | **Ausencia de MFA** en accesos críticos | `ACT-09`, `ACT-10`, `ACT-16` | Suplantación por robo de contraseña |
| **4** | **Backups manuales en NAS local** sin 3-2-1 | `ACT-05`, `ACT-06` | Cifrado de copias ante ransomware |
| **5** | **Falta de WAF / IPS** en el perímetro | `ACT-08`, `ACT-09`, `ACT-14` | Explotación web (SQLi, XSS, fuerza bruta) |
| **6** | **Sin SIEM/monitoreo y sesiones compartidas** | `ACT-01`, `ACT-03`, `ACT-10` | Incidentes inadvertidos y fugas en turno |

---

# 4. Inventario y Clasificación CID (17 Activos · 9 Categorías)

**Resumen (⚪):** **8 🔴 Críticos (47,1 %)** · **6 🟠 Altos (35,3 %)** · **2 🟡 Medios (11,8 %)** · **1 🟢 Bajo (5,9 %)**

| ID | Categoría | Activo | C | I | D | Total | Criticidad | Origen |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **ACT-04** | Servidores | Servidor principal HCE / LIS / PACS local | 3 | 3 | 3 | **9** | 🔴 Crítico | 🟣 |
| **ACT-06** | Bases de datos | Base de datos clínica central (LOPDP) | 3 | 3 | 3 | **9** | 🔴 Crítico | 🟢🟣 |
| **ACT-10** | Autenticación | Directorio local y control de credenciales | 3 | 3 | 3 | **9** | 🔴 Crítico | 🟣 |
| **ACT-11** | Info. sensible | Expedientes médicos e informes DICOM | 3 | 3 | 3 | **9** | 🔴 Crítico | 🟢🟣 |
| **ACT-01** | Equipos inf. | Estaciones clínicas (Consulta y Enfermería) | 3 | 3 | 2 | **8** | 🔴 Crítico | 🟣 |
| **ACT-05** | Servidores | Servidor / NAS de archivos y respaldos locales | 3 | 3 | 2 | **8** | 🔴 Crítico | 🟣 |
| **ACT-09** | Aplicaciones web | Panel administrativo web del portal | 3 | 3 | 2 | **8** | 🔴 Crítico | 🟣 |
| **ACT-08** | Aplicaciones web | Portal web de citas y consulta de resultados | 3 | 2 | 2 | **7** | 🟠 Alto | 🟣 |

---

# 5. Arquitectura del Entorno Tecnológico Inicial

```mermaid
flowchart LR
    Z1["Zona 1: Usuarios y 8 Áreas (45 int. / ~1.500 pac.) 🟣"] --> Z2["Zona 2: LAN Plana sin VLAN y Wi-Fi PSK/Invitados (ACT-13, ACT-14, ACT-17) 🟣"]
    Z2 --> Z3["Zona 3: Auth (ACT-10), Servidor HCE (ACT-04), NAS (ACT-05), BDs (ACT-06/07) y Web (ACT-08/09) 🟣"]
    Z2 --> Z4["Zona 4: Router ISP Básico, Internet Único y Nube SaaS (ACT-16) 🟣"]
    Z5_OK["Existentes: Antivirus básico · Firewall ISP · Backup NAS local ⚪"] -.-> Z3
    Z5_NO["Ausentes: Sin VLAN · Sin MFA · Sin WAF/IPS · Sin SIEM · Sin 3-2-1 ⚪"] -.-> Z3
```

> **Modelo académico, no representa la red real** · *Leyenda:* 🟣 **Generado** (topología y activos `ACT-01`–`ACT-17`) · ⚪ **Juicio del analista** (controles existentes vs. ausentes y exposición).

---

# 6. Fundamentos, Estándares y Controles Aplicados

- **8 Conceptos clave (Sec. 2.1 · 🟢🟣⚪):** Confidencialidad, Integridad, Disponibilidad, Autenticación, Autorización (RBAC), Trazabilidad, No repudio y Continuidad de servicios.
- **10 Medidas físicas/lógicas (Sec. 2.3)** y **14 Controles relacionales `CTRL-01`–`CTRL-14` (Sec. 2.4)** sustentados en normas verificadas (🟢):

| Marco / Estándar (🟢) | Referencias exactas aplicadas al escenario |
| :--- | :--- |
| **ISO/IEC 27001:2022** | Cláusulas 4–10 del SGSI adaptadas a 45 colaboradores |
| **ISO/IEC 27002:2022** | `5.10`, `5.15`, `5.17`, `5.23`, `5.29`, `5.30`, `7.1`, `7.2`, `8.1`, `8.5`, `8.7`, `8.8`, `8.13`, `8.15`, `8.20`–`8.22`, `8.24` |
| **NIST CSF 2.0 (2024)** | `GV.OC-01`, `ID.AM-01`, `PR.AA-01/03`, `PR.DS-01/02/11`, `PR.IR-01`, `DE.CM-01`, `RS.MA-01`, `RC.RP-01` |
| **CIS Controls v8 (IG1)** | `1.1`, `3.3`, `3.6`, `4.1`, `4.4`, `4.5`, `5.2`, `6.3`, `6.4`, `7.1`, `8.2`, `10.1`, `11.1`–`11.4`, `12.1` |

---

# 7. Matriz de Riesgos 5×5 y Mapa de Calor (`R-01` a `R-15`)

**Distribución (⚪):** **5 🔴 Críticos (16–25)** · **6 🟠 Altos (10–15)** · **3 🟡 Moderados (5–9)** · **1 🟢 Bajo (1–4)**

| $P \setminus I$ | $I=1$ | $I=2$ | $I=3$ | $I=4$ | $I=5$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **$P=4$** | — | — | 🟠 **R-06** (12) | 🔴 **R-04, R-05** (16) | 🔴 **R-01, R-02, R-03** (20) |
| **$P=3$** | — | — | 🟡 **R-12** (9) | 🟠 **R-07, R-08, R-09, R-10** (12) | — |
| **$P=2$** | — | 🟢 **R-15** (4) | 🟡 **R-14** (6) | 🟡 **R-13** (8) | 🟠 **R-11** (10) |

| Riesgos Críticos | Activos | Amenaza principal | NR | Plazo |
| :--- | :--- | :--- | :---: | :---: |
| **R-01** | `ACT-04`, `ACT-06` | Malware / Ransomware en LAN plana | **20** 🔴 | 0–30 d |
| **R-02** | `ACT-08`, `ACT-09` | Ataques web sin WAF ni MFA | **20** 🔴 | 0–30 d |
| **R-03** | `ACT-06`, `ACT-11` | Acceso indebido / exfiltración BD Clínica | **20** 🔴 | 1–3 m |
| **R-04 / R-05** | `ACT-10`/`01`, `ACT-05` | Robo de credenciales · Cifrado de backups NAS | **16** 🔴 | 0–30 d |

---

# 8. Riesgo Prioritario (R-01) y Plan de Tratamiento

> **Riesgo de mayor nivel:** **R-01 — Malware / Ransomware sobre Servidor HCE/LIS/PACS (`ACT-04`) y BD Clínica (`ACT-06`)**

| Dimensión | Análisis técnico (⚪ Juicio del analista) |
| :--- | :--- |
| **Valoración** | **$P = 4 \times I = 5 \rightarrow \text{NR} = 20$ (🔴 Crítico)** |
| **Causa raíz** | Red **LAN plana sin VLANs (`ACT-13`)** combinada con **backups locales en la misma red (`ACT-05`)**. |
| **Justificación** | Un solo equipo infectado en recepción o Wi-Fi cifra simultáneamente historias clínicas y respaldos, paralizando las 8 áreas y vulnerando datos especiales bajo **LOPDP**. |
| **Tratamiento (0–30 d)** | **Mitigar:** 1) Aislar servidor en VLAN dedicada (`ISO 27002: 8.22` / `CIS 4.4`), 2) EDR gestionado en ~45 endpoints (`ISO 8.7` / `CIS 10.1`), 3) Respaldo inmutable 3-2-1 fuera de sitio (`ISO 8.13` / `CIS 11.2–11.4` / `NIST PR.DS-11, RC.RP-01`). |
| **Viabilidad (2 TI)** | Bajo costo: aprovecha hardware gestionable/nube acotada y consola única gestionable por 2 personas de TI. |

---

# 9. Plan de Tratamiento y Hoja de Ruta (0–6 Meses)

| Horizonte | Plazo | Riesgos | Acciones prioritarias (Coordinador TI + Soporte TI) |
| :--- | :---: | :--- | :--- |
| **1. Contención urgente** | **0 – 30 días** | `R-01`, `R-02`, `R-04`, `R-05`, `R-06` | MFA TOTP gratuito en panel web y correo SaaS · 45 cuentas nominales + bloqueo 5 min · Backup diario aislado + copia semanal cloud cifrada · EDR gestionado + charla phishing. |
| **2. Segmentación y Hardening** | **1 – 3 meses** | `R-03`, `R-07`, `R-08`, `R-09`, `R-10`, `R-12` | VLANs y ACLs en switches/firewall + Wi-Fi invitados aislado (WPA2/WPA3) · RBAC y auditoría en BD · Bloqueo USB en laboratorio/imagen · Parches mensuales y cifrado en tabletas. |
| **3. Madurez y Continuidad** | **3 – 6 meses** | `R-11`, `R-13`, `R-14`, `R-15` | Colector de logs ligero open-source (Wazuh/syslog) · Bitácora física y mantenimiento UPS · Plan de respuesta ante incidentes + prueba trimestral 3-2-1 · Revisión SLA SaaS y BYOD. |

---

# 10. Conclusiones Parciales y Próximos Pasos

1. **Criticidad concentrada en el núcleo clínico:** El **82,4 %** de los activos (`14/17`) son Críticos o Altos, destacando `ACT-04` (HCE), `ACT-06` (BD Clínica) y `ACT-10` (Autenticación).
2. **Enfoque proporcional a 2 personas de TI:** CIS v8 (IG1), ISO/IEC 27002:2022 y NIST CSF 2.0 permiten cerrar las 6 brechas críticas con controles realistas de bajo costo.
3. **Contención inmediata justificada:** Los **5 riesgos Críticos (`R-01`–`R-05`)** cuentan con acciones concretas desde los primeros **0–30 días**, priorizando `R-01` contra ransomware.
4. **Trazabilidad documental garantizada:** Separación estricta entre fuentes verificadas (🟢), escenario sintético (🟣) y criterio técnico (⚪), sin datos reales sensibles.

> **Próximo paso — Entrega 02 (Seguridad en Sistemas Web):** Modelar la arquitectura segura, superficie de ataque y controles OWASP para el Portal Web de Citas/Resultados (`ACT-08`, `ACT-09`).
