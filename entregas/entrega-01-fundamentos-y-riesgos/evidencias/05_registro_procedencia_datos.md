# 05 — Registro de Procedencia de Datos (Entrega 01 — Paso 1)

> **Organización:** Centro Médico de Especialidades "San Antonio" S.A. 🟣  
> **Propósito:** Trazar de forma transparente la procedencia de cada dato incorporado en los documentos de la Entrega 01, diferenciando fuentes públicas verificables (🟢), elementos sintéticos del escenario académico (🟣), cruces mixtos (🟢🟣) y valoraciones técnicas del analista (⚪).

---

## a) Datos Públicos Verificados (🟢)

| Código | Elemento / Referencia | Descripción del aporte utilizado | Fuente oficial verificable |
| :---: | :--- | :--- | :--- |
| **PUB-01** | **Guía de Prácticas #01 (`UEA-L-UFPTI-015`)** | Estructura de secciones 1.1 a 1.5, exigencia de las 9 categorías de activos, criterios CID, formato UEA, citas ≤ 5 años, APA 7ma. Ed. y regla ética de entornos controlados. | Universidad Estatal Amazónica (UEA), archivo local [Guia_Practicas_01_Seguridad_Informatica.pdf](../../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf). |
| **PUB-02** | **LOPDP Ecuador (2021) y Reglamento General (2023)** | Clasificación de los datos relativos a la salud como categoría especial/sensible, exigencia de confidencialidad, medidas técnicas/organizativas de seguridad y notificación de brechas. | Ley Orgánica de Protección de Datos Personales, Registro Oficial Suplemento N.° 459 (26 de mayo de 2021) y Decreto Ejecutivo N.° 904 (2023), Gobierno del Ecuador. |
| **PUB-03** | **ISO/IEC 27001:2022** | Requisitos para establecer, implementar, mantener y mejorar continuamente un Sistema de Gestión de Seguridad de la Información (SGSI) aplicable al contexto organizacional. | ISO — *Information security, cybersecurity and privacy protection — ISMS Requirements* ([iso.org/standard/82875.html](https://www.iso.org/standard/82875.html)). |
| **PUB-04** | **ISO/IEC 27002:2022** | Catálogo de 93 controles de seguridad organizados en 4 temas (organizacionales, personas, físicos y tecnológicos) para sustentar la protección de activos. | ISO — *Information security, cybersecurity and privacy protection — Information security controls* ([iso.org/standard/75652.html](https://www.iso.org/standard/75652.html)). |
| **PUB-05** | **NIST Cybersecurity Framework (CSF) 2.0** | Estructura de 6 funciones (*Govern, Identify, Protect, Detect, Respond, Recover*) publicada oficialmente el 26 de febrero de 2024 y aplicable a organizaciones de cualquier tamaño. | National Institute of Standards and Technology ([nist.gov/cyberframework](https://www.nist.gov/cyberframework)). |
| **PUB-06** | **CIS Critical Security Controls v8 (IG1)** | Salvaguardas de ciberhigiene esencial (*Implementation Group 1*) orientadas a pequeñas empresas con recursos limitados (`1.1`, `3.3`, `3.6`, `4.1`, `4.4`, `4.5`, `5.2`, `6.3`, `6.4`, `7.1`, `8.2`, `10.1`, `11.1`–`11.4`, `12.1`). | Center for Internet Security ([cisecurity.org/controls](https://www.cisecurity.org/controls)). |

---

## b) Datos Generados para el Escenario Ficticio (🟣)

| Código | Elemento generado | Valor / Detalle adoptado en el escenario | Razón de plausibilidad y coherencia operativa |
| :---: | :--- | :--- | :--- |
| **GEN-01** | **Razón social y giro** | Centro Médico de Especialidades "San Antonio" S.A. (sector salud privada ambulatoria: consulta externa, laboratorio clínico, imagenología y farmacia). | Representa un entorno sanitario realista sugerido explícitamente por la Sección 1.1 ("clínica") sin replicar una entidad real. |
| **GEN-02** | **Volumen de usuarios** | 45 colaboradores internos y ~1.500 pacientes activos mensuales. | Escala coherente con una clínica ambulatoria mediana-pequeña de especialidades (~60–75 atenciones diarias en 6 días laborables por semana). |
| **GEN-03** | **Estructura de 8 áreas** | Dirección Médica (2), Consulta Externa (14), Laboratorio (7), Imagenología (5), Farmacia/Insumos (4), Administración/Facturación (5), Admisiones (6) y TI (2). | La suma exacta (45) refleja una proporción realista entre personal asistencial (28), apoyo/administrativo (15) y soporte tecnológico (2). |
| **GEN-04** | **Equipo de TI conservador** | 2 personas: 1 Coordinador de TI y 1 Técnico de Soporte TI. | Acorde a un presupuesto conservador (~4–5 % de la plantilla total), suficiente para soporte diario y administración básica, pero con limitaciones para monitoreo 24/7. |
| **GEN-05** | **Sistemas de información** | HCE local, Portal Web de Citas/Resultados, LIS/PACS básico, Facturación/Farmacia y Directorio local. | Cubre de forma directa los flujos clínicos y administrativos mínimos de una clínica privada y habilita las Fases 4 (Web), 5 (BD) y 6 (Redes) de la guía. |
| **GEN-06** | **Conectividad y brechas base** | Enlace único empresarial, router/firewall básico, LAN sin segmentación VLAN estricta, Wi-Fi con PSK compartida, ausencia de MFA/WAF/SIEM y respaldos en NAS local sin prueba de restauración. | Refleja la deuda técnica habitual en clínicas pequeñas antes de implementar un plan de seguridad, justificando los controles de las Fases 2 a 8. |
| **GEN-07** | **Inventario de 17 activos (`ACT-01` a `ACT-17`)** | Activos distribuidos en las 9 categorías obligatorias de la Sección 1.3 (equipos, servidores, BD, web, autenticación, información sensible, LAN/Wi-Fi, móviles y nube). | Permite mapear todas las categorías exigidas por la guía con granularidad suficiente para evaluar riesgos y controles sin sobredimensionar el inventario. |

---

## c) Uso de Etiquetas Mixtas (🟢🟣) y Juicio del Analista (⚪)

- **🟢🟣 Mixto:** Se aplica cuando un activo ficticio (🟣) hereda obligaciones legales o criterios normativos públicos verificables (🟢), por ejemplo: `ACT-06` (Base de datos clínica), `ACT-11` (Expedientes médicos e informes DICOM) y `ACT-12` (Documentación tributaria/nómina), sujetos a LOPDP Ecuador y principios de seguridad de la información.
- **⚪ Juicio del analista:** Se aplica en las puntuaciones individuales `C`, `I`, `D` (escala 1–3), la criticidad resultante (`🔴 Crítico` a `🟢 Bajo`), las justificaciones de una frase y la identificación cualitativa de brechas iniciales acorde a la capacidad del equipo de TI de 2 personas.

---

## Reglas de Generación y Seguridad Documental Aplicadas

1. **Sin credenciales ni secretos:** No se incluyen contraseñas, claves API, cadenas de conexión, tokens ni hashes reales o de prueba.
2. **Sin direccionamiento real ni infraestructura externa real:** No se registran direcciones IP públicas o privadas reales, nombres de dominio reales, subredes productivas ni diagramas internos de ninguna clínica existente.
3. **Sin datos personales reales:** No aparecen cédulas, historias clínicas, correos, teléfonos ni nombres de pacientes o colaboradores reales (únicamente se declara la autoría académica del estudiante).
4. **Coherencia presupuestaria:** Toda arquitectura base y brecha descrita es consistente con una organización privada de 45 colaboradores y un área de TI de 2 integrantes con presupuesto conservador.
5. **Alcance no intrusivo:** El trabajo en esta etapa es exclusivamente documental y no ejecuta escaneos, pruebas de vulnerabilidades ni captura de tráfico sobre sistema alguno.
