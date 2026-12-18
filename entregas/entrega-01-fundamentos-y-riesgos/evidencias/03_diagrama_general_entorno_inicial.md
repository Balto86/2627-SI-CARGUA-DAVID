# 03 — Diagrama General del Entorno Tecnológico Inicial (Sección 1.5)

> **Organización:** Centro Médico de Especialidades "San Antonio" S.A. 🟣  
> **Entrega:** Entrega 01 — Fundamentos, Entorno Organizacional y Gestión de Riesgos  
> **Alcance:** Arquitectura lógica inicial (estado base previo a controles propuestos), coherente con los 17 activos (`ACT-01` a `ACT-17`).  
> **Aviso:** **Modelo académico, no representa la red real.**

---

## Diagrama General del Entorno Tecnológico Inicial

> **Título del diagrama:** Topología Conceptual Inicial — Centro Médico de Especialidades "San Antonio" S.A. (**Modelo académico, no representa la red real**)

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

> **Pie del diagrama:** **Modelo académico, no representa la red real** · Archivo editable equivalente: [diagrama_entorno_inicial.drawio](diagrama_entorno_inicial.drawio)

### Leyenda de Procedencia

| Etiqueta | Significado aplicado en el diagrama |
| :---: | :--- |
| 🟣 **Generado** | Topología ficticia, áreas, volúmenes de usuarios, activos (`ACT-01` a `ACT-17`) y servicios diseñados para el Centro Médico "San Antonio" S.A. |
| ⚪ **Juicio del analista** | Clasificación de controles existentes vs. controles ausentes y evaluación de exposición en la arquitectura inicial. |

---

## Explicación Narrativa de Flujos y Puntos Críticos de Exposición

### 1. Flujos Principales del Entorno (🟣)
1. **Flujo asistencial y diagnóstico interno:** El personal de Dirección Médica, Consulta Externa (`ACT-01`, `ACT-15`), Laboratorio Clínico e Imagenología (`ACT-03`) accede a través de la red LAN cableada (`ACT-13`) o Wi-Fi corporativo (`ACT-14`) al servicio de autenticación local (`ACT-10`) y al servidor de aplicaciones (`ACT-04`) para consultar y registrar datos en la base de datos clínica central (`ACT-06`, `ACT-11`).
2. **Flujo administrativo, farmacia y facturación:** Las estaciones de Farmacia/Insumos, Administración/Facturación y Admisiones (`ACT-02`) se comunican por la misma LAN con el módulo administrativo y la base de datos financiera (`ACT-07`, `ACT-12`), utilizando el enlace de salida a Internet (`ACT-14`) para facturación electrónica y correo institucional (`ACT-16`).
3. **Flujo web de pacientes externos:** Los ~1.500 pacientes activos mensuales ingresan desde Internet al Portal Web de Citas y Resultados (`ACT-08`) a través del router/firewall perimetral básico (`ACT-14`), mientras el Área de TI y Admisiones administran agendas y publicaciones desde el Panel Administrativo Web (`ACT-09`).
4. **Flujo de respaldos y gestión de TI:** El Coordinador de TI y el Técnico de Soporte TI administran los servidores, ejecutan respaldos locales manuales hacia el NAS (`ACT-05`) y sincronizan copias selectivas hacia la nube (`ACT-16`).

### 2. Puntos Críticos de Exposición Observados (⚪ Juicio del analista)
1. **Red LAN plana sin VLANs (`ACT-13`):** Al no existir segmentación lógica ni aislamiento estricto frente a la red Wi-Fi de invitados (`ACT-14`, `ACT-17`), cualquier equipo comprometido en recepción o sala de espera puede intentar alcanzar directamente los servidores (`ACT-04`, `ACT-05`) y las bases de datos (`ACT-06`, `ACT-07`).
2. **Superficie web expuesta sin WAF ni MFA (`ACT-08`, `ACT-09`, `ACT-10`):** El portal de pacientes y su panel administrativo operan detrás de un firewall básico sin inspección de capa de aplicación (WAF) ni autenticación multifactor, elevando el riesgo ante inyecciones, fuerza bruta o secuestro de credenciales.
3. **Respaldos en NAS local expuestos a cifrado lateral (`ACT-05`):** La ausencia de copias inmutables fuera de sitio bajo un esquema 3-2-1 deja las copias locales vulnerables ante un eventual ransomware propagado dentro de la red plana.
4. **Ausencia de monitoreo centralizado (sin SIEM ni correlación de logs):** Con un equipo de TI reducido de 2 personas y sin SIEM/IDS, los intentos de intrusión o accesos anómalos a historias clínicas (`ACT-11`) pueden pasar inadvertidos.
