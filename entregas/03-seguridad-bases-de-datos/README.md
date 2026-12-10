# Entrega 03 — Seguridad en Bases de Datos

> **Estado:** Pendiente (depende de la definición de la organización y de las entregas previas).  
> **Guía base:** [Guia_Practicas_01_Seguridad_Informatica.pdf](../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf)

---

## Alcance de la Entrega (Secciones de la Guía Cubiertas)

Esta tercera entrega incremental cubre el modelado de seguridad de los datos, control de acceso por roles, mitigación preventiva de inyección SQL y endurecimiento del motor de base de datos:

### Sección 5: Seguridad en bases de datos
- **5.1.** Definición de la base de datos relacionada con el escenario organizacional (usuarios, clientes, estudiantes, productos, transacciones, historiales, inventario o registros administrativos).
- **5.2.** Identificación de activos, amenazas y riesgos asociados a la base de datos (información sensible, credenciales, datos personales, registros financieros, información académica, historiales/transacciones y configuraciones críticas).
- **5.3.** Diseño del esquema básico de control de acceso (usuarios administradores, operativos y de consulta; roles y privilegios; principio de **mínimo privilegio** y restricción de permisos innecesarios).
- **5.4.** Implementación o descripción de controles básicos en **MySQL**, **PostgreSQL**, **MariaDB**, **SQLite**, **phpMyAdmin** o equivalente (creación de usuarios, asignación y revocación de privilegios, contraseñas seguras, copias de seguridad, restauración básica y registro de accesos/auditoría).
- **5.5.** Análisis del riesgo de **inyección SQL (SQLi)** desde un enfoque preventivo: explicación conceptual y medidas de mitigación (validación de entradas, consultas preparadas, procedimientos almacenados seguros, control de errores, limitación de privilegios y monitoreo de consultas sospechosas).
- **5.6.** Propuesta de controles avanzados de protección (cifrado de datos sensibles, integridad de registros, auditoría, monitoreo, respaldo periódico, recuperación ante fallos, hardening del motor y separación de ambientes de desarrollo y producción).

---

## Estructura de la Carpeta

| Subcarpeta | Contenido esperado en esta etapa |
| :--- | :--- |
| `documento/` | Avance incremental del informe en formato UEA (integrando la Sección 5: modelo de BD, matriz de roles/privilegios, análisis SQLi y controles de respaldo/hardening). |
| `presentacion/` | Diapositivas de apoyo para exponer riesgos en BD, mínimo privilegio, prevención de SQLi y controles avanzados. |
| `guion-video/` | Guion cronometrado para exponer el bloque de seguridad en bases de datos. |
| `evidencias/` | Diagramas/esquemas de BD, matrices de privilegios, scripts SQL de usuarios/roles/respaldos y capturas de pruebas en entorno local controlado. |
