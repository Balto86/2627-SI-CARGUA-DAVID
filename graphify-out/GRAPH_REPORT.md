# Graph Report - 2627-SI-CARGUA-DAVID  (2026-12-10)

## Corpus Check
- Corpus is ~4,268 words - fits in a single context window. You may not need a graph.

## Summary
- 27 nodes · 42 edges · 4 communities
- Extraction: 90% EXTRACTED · 10% INFERRED · 0% AMBIGUOUS · INFERRED: 4 edges (avg confidence: 0.92)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Fundamentos, Riesgos y Guía
- Seguridad Web y Bases de Datos
- Redes LAN/Wi-Fi y Entrega Final
- Estado del Proyecto y Herramientas

## God Nodes (most connected - your core abstractions)
1. `Guía de Prácticas #01 (UEA-L-UFPTI-015)` - 12 edges
2. `Entrega 01: Fundamentos y Riesgos` - 8 edges
3. `Entrega 04: Redes LAN/Wi-Fi y Propuesta Final` - 8 edges
4. `Plan de Entregas Incrementales (4 Bloques)` - 5 edges
5. `Proyecto 2627-SI-CARGUA-DAVID` - 4 edges
6. `Entrega 02: Seguridad para Sistemas Web` - 4 edges
7. `Sección 8: Propuesta Integral de Seguridad` - 3 edges
8. `Análisis OWASP y Revisión Web Controlada` - 3 edges
9. `Entrega 03: Seguridad en Bases de Datos` - 3 edges
10. `Formato Oficial UEA (Moodle Semana 16)` - 2 edges

## Surprising Connections (you probably didn't know these)
- `Proyecto 2627-SI-CARGUA-DAVID` --references--> `Guía de Prácticas #01 (UEA-L-UFPTI-015)`  [EXTRACTED]
  README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Análisis OWASP y Revisión Web Controlada` --conceptually_related_to--> `Principios Éticos y Entornos Controlados`  [INFERRED]
  entregas/02-seguridad-web/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 01: Fundamentos y Riesgos` --implements--> `Sección 1: Entorno Organizacional y Activos`  [EXTRACTED]
  entregas/01-fundamentos-y-riesgos/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 01: Fundamentos y Riesgos` --implements--> `Sección 2: Fundamentos, Modelos y Estándares`  [EXTRACTED]
  entregas/01-fundamentos-y-riesgos/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 01: Fundamentos y Riesgos` --implements--> `Sección 3: Gestión del Riesgo y Vulnerabilidades`  [EXTRACTED]
  entregas/01-fundamentos-y-riesgos/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf

## Hyperedges (group relationships)
- **Flujo Incremental de 4 Entregas del Proyecto** — entregas_01_fundamentos_y_riesgos_readme_entrega_01, entregas_02_seguridad_web_readme_entrega_02, entregas_03_seguridad_bases_de_datos_readme_entrega_03, entregas_04_redes_y_propuesta_final_readme_entrega_04 [EXTRACTED 1.00]
- **Cuatro Pilares Técnicos de la Propuesta Integral** — entregas_01_fundamentos_y_riesgos_readme_matriz_riesgos_cia, entregas_02_seguridad_web_readme_owasp_auditoria_web, entregas_03_seguridad_bases_de_datos_readme_minimo_privilegio_sqli, entregas_04_redes_y_propuesta_final_readme_seguridad_lan_wlan [EXTRACTED 1.00]

## Communities (4 total, 0 thin omitted)

### Community 0 - "Fundamentos, Riesgos y Guía"
Cohesion: 0.36
Nodes (8): Entrega 01: Fundamentos y Riesgos, Estándares ISO/IEC 27001, 27002 y NIST CSF, Clasificación CIA y Matriz de Riesgos, Guía de Prácticas #01 (UEA-L-UFPTI-015), Sección 1: Entorno Organizacional y Activos, Sección 2: Fundamentos, Modelos y Estándares, Sección 3: Gestión del Riesgo y Vulnerabilidades, Sección 8: Propuesta Integral de Seguridad

### Community 1 - "Seguridad Web y Bases de Datos"
Cohesion: 0.29
Nodes (7): Entrega 02: Seguridad para Sistemas Web, Análisis OWASP y Revisión Web Controlada, Entrega 03: Seguridad en Bases de Datos, Mínimo Privilegio, SQLi Preventivo y Hardening BD, Sección 4: Seguridad para Sistemas Web, Sección 5: Seguridad en Bases de Datos, Plan de Entregas Incrementales (4 Bloques)

### Community 2 - "Redes LAN/Wi-Fi y Entrega Final"
Cohesion: 0.29
Nodes (7): Entrega 04: Redes LAN/Wi-Fi y Propuesta Final, Topología LAN, VLAN, ACL y Wi-Fi WPA2/WPA3, Video Exposición Virtual (10-15 min) e Informe UEA, Formato Oficial UEA (Moodle Semana 16), Sección 6: Seguridad en Redes LAN e Inalámbricas, Sección 7: Análisis de Tráfico y Monitoreo, Sección 9: Presentación Final del Proyecto

### Community 3 - "Estado del Proyecto y Herramientas"
Cohesion: 0.50
Nodes (4): Análisis de Tráfico Wireshark y Logs Wazuh, Ecosistema de Herramientas Recomendadas, Definición de Organización (Pendiente), Proyecto 2627-SI-CARGUA-DAVID

## Knowledge Gaps
- **2 isolated node(s):** `Estándares ISO/IEC 27001, 27002 y NIST CSF`, `Topología LAN, VLAN, ACL y Wi-Fi WPA2/WPA3`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 2 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Guía de Prácticas #01 (UEA-L-UFPTI-015)` connect `Fundamentos, Riesgos y Guía` to `Seguridad Web y Bases de Datos`, `Redes LAN/Wi-Fi y Entrega Final`, `Estado del Proyecto y Herramientas`?**
  _High betweenness centrality (0.425) - this node is a cross-community bridge._
- **What connects `Estándares ISO/IEC 27001, 27002 y NIST CSF`, `Topología LAN, VLAN, ACL y Wi-Fi WPA2/WPA3` to the rest of the system?**
  _2 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `Entrega 04: Redes LAN/Wi-Fi y Propuesta Final` connect `Redes LAN/Wi-Fi y Entrega Final` to `Fundamentos, Riesgos y Guía`, `Seguridad Web y Bases de Datos`, `Estado del Proyecto y Herramientas`?**
  _High betweenness centrality (0.235) - this node is a cross-community bridge._
- **Why does `Entrega 01: Fundamentos y Riesgos` connect `Fundamentos, Riesgos y Guía` to `Seguridad Web y Bases de Datos`, `Estado del Proyecto y Herramientas`?**
  _High betweenness centrality (0.181) - this node is a cross-community bridge._