# Entrega 02 — Seguridad para Sistemas Web

> **Estado:** Pendiente (depende de la definición de la organización y de la Entrega 01).  
> **Guía base:** [Guia_Practicas_01_Seguridad_Informatica.pdf](../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf)

---

## Alcance de la Entrega (Secciones de la Guía Cubiertas)

Esta segunda entrega incremental aborda el diseño seguro, análisis de superficie de ataque, evaluación de vulnerabilidades OWASP y controles de desarrollo para la aplicación web de la organización:

### Sección 4: Seguridad para sistemas web
- **4.1.** Definición del escenario de aplicación web vinculado a la organización (portal institucional, sistema de matrículas, tienda en línea, sistema de citas, intranet, panel administrativo, API de servicios o sistema de consulta).
- **4.2.** Descripción de la arquitectura web propuesta (cliente, servidor web, servidor de aplicaciones, base de datos, autenticación, control de sesiones, API si aplica, conexión segura HTTPS y roles de usuarios).
- **4.3.** Identificación de la superficie de ataque (formularios de login/registro, panel administrativo, parámetros de URL, subida de archivos, API, cookies, sesiones y conexión con base de datos).
- **4.4.** Análisis de vulnerabilidades críticas tomando como referencia **OWASP** (inyección, fallas de autenticación, control de acceso roto, exposición de datos sensibles, configuración insegura, Cross-Site Scripting, componentes vulnerables y fallas de registro/monitoreo).
- **4.5.** Uso de entorno de práctica controlado (p. ej., **OWASP Juice Shop**, **DVWA**, **WebGoat** u otro laboratorio académico autorizado), exclusivamente con fines educativos.
- **4.6.** Revisión básica de seguridad utilizando **OWASP ZAP**, **Burp Suite Community**, herramientas del navegador o listas de verificación manuales, documentando capturas y hallazgos generales sin intervenir sistemas reales no autorizados.
- **4.7.** Propuesta de controles de desarrollo seguro (validación de entradas, consultas preparadas, control de autenticación, gestión segura de sesiones, control de roles y permisos, protección de cookies, uso de HTTPS, manejo seguro de errores, registro/monitoreo de eventos y protección de API).

---

## Estructura de la Carpeta

| Subcarpeta | Contenido esperado en esta etapa |
| :--- | :--- |
| `documento/` | Avance incremental del informe en formato UEA (integrando la Sección 4: arquitectura web, análisis OWASP, resultados de revisión controlada y controles propuestos). |
| `presentacion/` | Diapositivas de apoyo para exponer arquitectura web, superficie de ataque, hallazgos OWASP y medidas de mitigación. |
| `guion-video/` | Guion cronometrado para exponer el bloque de seguridad web. |
| `evidencias/` | Diagramas de arquitectura web, listas de verificación, capturas de laboratorio controlado (Juice Shop/DVWA/WebGoat) y reportes/capturas de OWASP ZAP, Burp Suite o navegador. |
