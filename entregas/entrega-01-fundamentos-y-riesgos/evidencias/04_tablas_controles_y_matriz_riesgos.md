# 04 — Fundamentos, Estándares, Controles Iniciales y Matriz de Riesgos (Secciones 2 y 3)

> **Organización:** Centro Médico de Especialidades "San Antonio" S.A. 🟣  
> **Entrega:** Entrega 01 — Fundamentos, Entorno Organizacional y Gestión de Riesgos  
> **Equipo de TI base:** 1 Coordinador de TI + 1 Técnico de Soporte TI (45 colaboradores internos / ~1.500 pacientes activos mensuales) 🟣  
> **Naturaleza de la entrega:** Estrictamente documental (sin escaneos, pruebas activas ni datos reales).  
> **Convención de origen:** 🟢 Público verificado · 🟣 Generado · 🟢🟣 Mixto · ⚪ Juicio del analista

---

## 1. Fundamentos, Modelos, Estándares y Controles Iniciales (Sección 2 de la Guía)

### 1.1 Aplicación de los 8 Conceptos Clave de Seguridad Informática (Sección 2.1)

| N.° | Concepto clave (🟢) | Definición operativa en la clínica (🟢🟣) | Ejemplo concreto en "San Antonio" S.A. (🟣⚪) | Origen |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **Confidencialidad** | Garantizar que los datos de salud y administrativos solo sean accesibles por personas autorizadas. | Un médico de Consulta Externa (`ACT-01`) visualiza únicamente historias clínicas de pacientes asignados, impidiendo que personal de recepción o terceros en Wi-Fi de invitados (`ACT-17`) accedan a diagnósticos (`ACT-11`). | 🟢🟣⚪ |
| 2 | **Integridad** | Asegurar que la información clínica, financiera y de configuración no sea alterada sin autorización. | Un resultado de Laboratorio Clínico (`ACT-03`, `ACT-06`) no puede ser modificado tras su validación final sin dejar marca de corrección controlada por el bioquímico responsable. | 🟢🟣⚪ |
| 3 | **Disponibilidad** | Mantener operativos los sistemas y datos cuando los usuarios autorizados los requieren durante la jornada. | El servidor de aplicaciones HCE/LIS/PACS (`ACT-04`) y la red LAN (`ACT-13`) permanecen activos de lunes a sábado para no detener consultas, laboratorio ni facturación (`ACT-07`). | 🟢🟣⚪ |
| 4 | **Autenticación** | Verificar de forma inequívoca la identidad de colaboradores y pacientes antes de conceder acceso. | Cada médico, recepcionista y administrador inicia sesión con usuario nominal único en el directorio (`ACT-10`), evitando cuentas genéricas compartidas en consultorios, y usando MFA en accesos críticos (`ACT-09`, `ACT-16`). | 🟢🟣⚪ |
| 5 | **Autorización** | Definir qué recursos y acciones puede ejecutar cada identidad autenticada según su rol funcional. | El personal de Admisiones (`ACT-02`) agenda citas y cobra facturas, pero carece de permisos para abrir historias clínicas completas (`ACT-06`) o modificar configuraciones del panel web (`ACT-09`). | 🟢🟣⚪ |
| 6 | **Trazabilidad** | Registrar cronológicamente los eventos de acceso, consulta, modificación y administración sobre los activos. | Los logs del servidor (`ACT-04`), base de datos clínica (`ACT-06`) y portal (`ACT-08`) registran qué usuario consultó o exportó un expediente (`ACT-11`) y en qué fecha/hora. | 🟢🟣⚪ |
| 7 | **No repudio** | Asegurar evidencia verificable que impida negar la autoría de una acción clínica o administrativa crítica. | La emisión de informes de laboratorio/imagenología y la publicación de resultados en el portal (`ACT-08`) quedan vinculadas al identificador único del profesional responsable y marca de tiempo protegida. | 🟢🟣⚪ |
| 8 | **Continuidad de servicios** | Capacidad de sostener o restaurar oportunamente las operaciones críticas ante fallas o incidentes graves. | Ante una falla de disco o infección en el servidor local (`ACT-04`), el Coordinador de TI restaura las bases de datos (`ACT-06`, `ACT-07`) desde respaldos aislados 3-2-1 (`ACT-05`, `ACT-16`) dentro de un tiempo de recuperación acotado. | 🟢🟣⚪ |

---

### 1.2 Relación del Caso con Modelos, Marcos y Estándares Internacionales (Sección 2.2)

#### a) ISO/IEC 27001:2022 — Cláusulas del Sistema de Gestión de Seguridad de la Información (SGSI) (🟢🟣)

| Cláusula ISO/IEC 27001:2022 (🟢) | Aplicación práctica a una clínica de 45 colaboradores (🟣⚪) |
| :--- | :--- |
| **4. Contexto de la organización** | Definir el alcance del SGSI sobre los procesos asistenciales (HCE, laboratorio, imagen), el portal web y la red interna, considerando la LOPDP Ecuador para datos de salud (`ACT-06`, `ACT-11`). |
| **5. Liderazgo** | Compromiso formal de la Gerencia y Dirección Médica aprobando la política de seguridad y asignando autoridad al Coordinador de TI para hacer cumplir controles. |
| **6. Planificación** | Ejecución anual de la matriz de riesgos (Sección 3) y plan de tratamiento gradual priorizando brechas críticas sin desbordar el presupuesto conservador. |
| **7. Soporte** | Asignación realista de recursos para el equipo de TI (2 personas) y capacitación breve semestral en phishing, bloqueo de sesión y manejo seguro de historias clínicas para los 45 colaboradores. |
| **8. Operación** | Ejecución rutinaria de copias de respaldo, aplicación de parches mensuales, altas/bajas de usuarios en directorio (`ACT-10`) y control de cambios en el portal web (`ACT-08`). |
| **9. Evaluación del desempeño** | Revisión mensual por el Coordinador de TI de registros de eventos, estado de antivirus/EDR, éxito de respaldos y pruebas trimestrales de restauración. |
| **10. Mejora** | Corrección de no conformidades tras incidentes menores (ej. contraseñas débiles o equipos desactualizados) y ajuste anual de controles. |

#### b) ISO/IEC 27002:2022 — Controles de Referencia Seleccionados (🟢)

| Código oficial (🟢) | Nombre oficial en ISO/IEC 27002:2022 (🟢) | Aplicación al Centro Médico "San Antonio" S.A. (🟣⚪) |
| :---: | :--- | :--- |
| **5.10** | *Acceptable use of information and other associated assets* (Uso aceptable de la información y activos asociados) | Normar el uso exclusivo clínico/administrativo de estaciones (`ACT-01`–`ACT-03`) y tabletas (`ACT-15`), restringiendo dispositivos USB personales y navegación riesgosa. |
| **5.15** | *Access control* (Control de acceso) | Aplicar control de acceso basado en roles (RBAC) en HCE, BD clínica (`ACT-06`), BD administrativa (`ACT-07`) y panel web (`ACT-09`). |
| **5.17** | *Authentication information* (Información de autenticación) | Eliminar contraseñas compartidas entre turnos y exigir claves únicas por colaborador en `ACT-10`. |
| **5.23** | *Information security for use of cloud services* (Seguridad de la información para uso de servicios en la nube) | Definir controles mínimos para correo institucional SaaS y respaldo externo (`ACT-16`), incluyendo MFA administrativo y cifrado. |
| **5.29 / 5.30** | *Information security during disruption* / *ICT readiness for business continuity* | Establecer procedimientos de registro manual de contingencia en consulta/admisiones y restauración ordenada de `ACT-04` y `ACT-06`. |
| **7.1 / 7.2** | *Physical security perimeters* / *Physical entry* | Restringir el acceso físico al cuarto de servidores/rack (`ACT-04`, `ACT-05`, `ACT-13`) con cerradura y bitácora de ingreso. |
| **8.1** | *User endpoint devices* (Dispositivos de usuario final) | Endurecer estaciones clínicas/administrativas (`ACT-01`–`ACT-03`) y tabletas (`ACT-15`) con bloqueo automático por inactividad y cifrado de disco. |
| **8.5** | *Secure authentication* (Autenticación segura) | Habilitar MFA en panel administrativo web (`ACT-09`), correo en la nube (`ACT-16`) y accesos de administración TI. |
| **8.7** | *Protection against malware* (Protección contra malware) | Mantener solución antimalware/EDR gestionada en todas las estaciones y servidores (`ACT-01` a `ACT-05`). |
| **8.8** | *Management of technical vulnerabilities* (Gestión de vulnerabilidades técnicas) | Ciclo mensual de parches de SO, navegadores, motor de BD y firmware de red (`ACT-14`). |
| **8.13** | *Information backup* (Respaldo de la información) | Implementar estrategia 3-2-1 con copia aislada/inmutable en la nube (`ACT-16`) y pruebas trimestrales de restauración. |
| **8.15 / 8.16** | *Logging* / *Monitoring activities* | Centralizar logs críticos de autenticación (`ACT-10`), BD clínica (`ACT-06`) y portal web (`ACT-08`) con alertas básicas al Coordinador de TI. |
| **8.20 / 8.21** | *Networks security* / *Security of network services* | Endurecer firewall perimetral (`ACT-14`), cerrar puertos innecesarios y proteger servicios internos de red. |
| **8.22** | *Segregation of networks* (Segregación en las redes) | Reemplazar la LAN plana (`ACT-13`) por VLANs separadas (Clínica/Equipos médicos, Administración, Servidores/DMZ e Invitados Wi-Fi). |
| **8.24** | *Use of cryptography* (Uso de la criptografía) | Exigir TLS/HTTPS en el portal web (`ACT-08`, `ACT-09`), cifrado en reposo de respaldos (`ACT-05`, `ACT-16`) y WPA2/WPA3 en Wi-Fi (`ACT-14`). |

#### c) NIST CSF 2.0 (2024) — Funciones y Subcategorías Verificadas (🟢)

| Función NIST CSF 2.0 (🟢) | Subcategoría verificada (🟢) | Resultado aplicado en la clínica (🟣⚪) |
| :--- | :--- | :--- |
| **Gobernar (GV)** | **GV.OC-01:** La misión organizacional se comprende e informa la gestión de riesgos de ciberseguridad. | Priorizar la continuidad asistencial y protección de historias clínicas bajo LOPDP dentro del presupuesto real de la clínica. |
| **Identificar (ID)** | **ID.AM-01:** Inventario de dispositivos físicos y sistemas gestionado. | Mantener actualizado el inventario `ACT-01` a `ACT-17` y los equipos biomédicos conectados a la red. |
| **Proteger (PR)** | **PR.AA-01 / PR.AA-03:** Gestión de identidades y autenticación de usuarios, servicios y hardware. | Cuentas nominales únicas en `ACT-10`, revisión de bajas de personal y MFA en servicios expuestos. |
| **Proteger (PR)** | **PR.DS-01 / PR.DS-02:** Protección de datos en reposo y en tránsito. | Cifrado de respaldos y discos sensibles (`ACT-05`, `ACT-15`) y tráfico HTTPS/TLS obligatorio en `ACT-08`/`ACT-09`. |
| **Proteger (PR)** | **PR.DS-11:** Copias de respaldo creadas, protegidas, mantenidas y probadas. | Respaldo automatizado de `ACT-06` y `ACT-07` con copia aislada y verificación periódica de integridad. |
| **Proteger (PR)** | **PR.IR-01:** Redes y entornos protegidos frente a acceso y uso lógico no autorizado. | Segmentación VLAN, ACLs entre áreas y aislamiento estricto de la red Wi-Fi de invitados (`ACT-17`). |
| **Detectar (DE)** | **DE.CM-01:** Redes y servicios monitoreados para detectar eventos adversos. | Revisión semanal de alertas del firewall, intentos fallidos de acceso en `ACT-09`/`ACT-10` y logs básicos centralizados. |
| **Responder (RS)** | **RS.MA-01:** Gestión y ejecución ordenada de respuesta ante incidentes. | Guía rápida de contención para el equipo de TI (aislar equipo afectado, revocar credenciales, escalar a Dirección Médica). |
| **Recuperar (RC)** | **RC.RP-01:** Ejecución de la porción de recuperación del plan de respuesta. | Protocolo documentado para restaurar `ACT-04` y `ACT-06` desde respaldos limpios tras una falla o ransomware. |

#### d) CIS Controls v8 — Salvaguardas IG1 Aplicables a Pequeñas Empresas (🟢)

Se selecciona el **Grupo de Implementación 1 (IG1 — ciberhigiene esencial)** por ser el estándar realista para una clínica de 45 colaboradores y 2 personas en TI:

| Salvaguarda CIS v8 IG1 (🟢) | Título oficial verificado (🟢) | Aplicación en "San Antonio" S.A. (🟣⚪) |
| :---: | :--- | :--- |
| **1.1** | *Establish and Maintain Detailed Enterprise Asset Inventory* | Control semestral del inventario `ACT-01`–`ACT-17` y nuevos equipos médicos/móviles. |
| **3.3** | *Configure Data Access Control Lists* | Listas de control de acceso por rol en carpetas compartidas (`ACT-05`) y BD (`ACT-06`, `ACT-07`). |
| **3.6** | *Encrypt Data on End-User Devices* | Cifrado nativo de disco (BitLocker/FileVault) en laptops, estaciones portátiles y tabletas (`ACT-15`). |
| **4.1** | *Establish and Maintain a Secure Configuration Process* | Lista base de configuración segura (cambio de claves por defecto, deshabilitar servicios innecesarios) en servidores y red. |
| **4.4 / 4.5** | *Implement and Manage a Firewall on Servers* / *on End-User Devices* | Activar firewall de host en `ACT-04`, `ACT-05` y estaciones `ACT-01`–`ACT-03` con denegación por defecto de puertos innecesarios. |
| **5.2** | *Use Unique Passwords* | Prohibir contraseñas repetidas o compartidas entre sistemas internos, correo y panel web. |
| **6.3 / 6.4** | *Require MFA for Externally-Exposed Applications* / *for Remote Network Access* | MFA obligatorio en panel admin (`ACT-09`), correo SaaS (`ACT-16`) y acceso remoto de soporte TI. |
| **7.1** | *Establish and Maintain a Vulnerability Management Process* | Ventana mensual de parches críticos de SO, CMS/framework web y firmware de red. |
| **8.2** | *Collect Audit Logs* | Recolección básica de logs de inicio de sesión, errores web y cambios en BD. |
| **10.1** | *Deploy and Maintain Anti-Malware Software* | Antimalware gestionado centralmente y actualizado en todas las estaciones y servidores. |
| **11.1 / 11.2 / 11.3 / 11.4** | *Establish Data Recovery Process* / *Perform Automated Backups* / *Protect Recovery Data* / *Isolated Instance* | Política de recuperación, respaldos automáticos diarios, cifrado de copias y copia aislada/inmutable fuera del dominio LAN. |
| **12.1** | *Ensure Network Infrastructure is Up-to-Date* | Revisión mensual de firmware estable y con soporte del router/firewall, switches y APs (`ACT-13`, `ACT-14`). |

*(Nota de verificación: Salvaguardas como `3.10` cifrado en tránsito, `3.11` cifrado en reposo en servidores/BD y `12.2` arquitectura de red segura pertenecen oficialmente a **IG2/IG3** en CIS v8; en la clínica se adoptan de forma progresiva como complemento de las salvaguardas IG1 anteriores y en correspondencia con ISO 27002 `8.22` y `8.24`.)* 🟢⚪

#### e) Políticas Internas Iniciales Recomendadas (🟣⚪)
1. **Política de Contraseñas, Cuentas Nominales y MFA:** Longitud mínima robusta, prohibición de compartir cuentas en consultorios/admisiones, bloqueo automático de pantalla a los 5 minutos y MFA en servicios expuestos (`ACT-09`, `ACT-16`).
2. **Política de Uso Aceptable de Red, Wi-Fi y Dispositivos:** Separación obligatoria entre Wi-Fi corporativo e invitados (`ACT-17`), restricción de memorias USB no autorizadas en estaciones clínicas (`ACT-01`, `ACT-03`).
3. **Política de Copias de Seguridad y Recuperación:** Respaldo diario automatizado de `ACT-06`/`ACT-07`, copia semanal fuera de sitio (`ACT-16`) y prueba trimestral documentada de restauración.
4. **Política de Protección de Historias Clínicas y Datos Sensibles:** Acceso por mínimo privilegio, prohibición de exportar listados de pacientes a dispositivos personales y protocolo interno de notificación ante incidentes conforme a LOPDP.

---

### 1.3 Definición de 10 Medidas de Seguridad Física y Lógica (Sección 2.3)

| N.° | Medida de seguridad | Tipo | Alcance y diseño adaptado a la clínica (🟣⚪) | Viabilidad económica (2 personas TI / presupuesto conservador) (⚪) | Origen |
| :---: | :--- | :---: | :--- | :--- | :---: |
| 1 | **Control de acceso físico** | Física | Cerradura segura y registro de ingreso al cuarto de servidores/rack (`ACT-04`, `ACT-05`, `ACT-13`); ubicación de estaciones de recepción (`ACT-02`) evitando visibilidad de pantallas desde sala de espera. | **Alta:** Inversión mínima en cerradura, bitácora física y filtros de privacidad en monitores de admisiones. | 🟣⚪ |
| 2 | **Protección de equipos** | Física | UPS dedicada para servidor/switches (`ACT-04`, `ACT-13`), anclaje físico de estaciones/tabletas (`ACT-15`) y prohibición de conectar dispositivos USB personales en laboratorio/imagen (`ACT-03`). | **Alta:** Uso de UPS existente/básico y bloqueo de puertos USB por políticas locales del SO sin costo de licencia adicional. | 🟣⚪ |
| 3 | **Copias de seguridad** | Lógica | Esquema 3-2-1: respaldo diario automatizado en NAS (`ACT-05`) con credenciales separadas + copia semanal cifrada e inmutable en nube (`ACT-16`) + prueba trimestral de restauración. | **Alta:** Automatización con scripts/herramientas nativas y almacenamiento cloud por volumen acotado de BD clínica/administrativa. | 🟣⚪ |
| 4 | **Antivirus o EDR** | Lógica | Agente antimalware/EDR ligero administrado desde consola única para estaciones (`ACT-01`–`ACT-03`) y servidores (`ACT-04`, `ACT-05`). | **Media-Alta:** Licenciamiento corporativo básico (~45 endpoints) gestionado por el Técnico de Soporte TI con alertas por correo. | 🟣⚪ |
| 5 | **Actualización de sistemas y parches** | Lógica | Ventana mensual programada fuera de horario de consulta para parches de SO, navegadores, SGBD (`ACT-06`, `ACT-07`), portal web (`ACT-08`) y firmware (`ACT-14`). | **Alta:** Sin costo de licencias; requiere 4–6 horas mensuales planificadas por el Coordinador y Técnico de TI. | 🟣⚪ |
| 6 | **Gestión de contraseñas** | Lógica | Cuentas nominales individuales en directorio (`ACT-10`), gestor de contraseñas para credenciales administrativas TI y MFA en panel web (`ACT-09`) y correo SaaS (`ACT-16`). | **Alta:** Aplicaciones TOTP gratuitas para MFA y gestor de contraseñas de bajo costo o open-source auditado para las 2 cuentas TI. | 🟣⚪ |
| 7 | **Políticas de usuarios** | Lógica | Bloqueo automático de sesión por inactividad en consultorios/admisiones, capacitación semestral contra phishing y baja inmediata de cuentas al desvincular personal. | **Alta:** Implementación por GPO/configuración local del SO y charlas breves internas de 30 minutos. | 🟣⚪ |
| 8 | **Registro de eventos** | Lógica | Activación de auditoría de inicios de sesión (`ACT-10`), consultas administrativas en BD (`ACT-06`), eventos del portal (`ACT-08`) y firewall (`ACT-14`), centralizados en colector ligero (ej. Wazuh/syslog). | **Alta:** Herramientas open-source en máquina virtual/servidor ligero revisadas semanalmente por el Coordinador de TI. | 🟣⚪ |
| 9 | **Segmentación de red** | Lógica | Creación de VLANs en switches gestionables (`ACT-13`) y reglas en firewall (`ACT-14`): VLAN Clínica/Equipos médicos, VLAN Administración, VLAN Servidores/DMZ y VLAN Invitados aislada. | **Media-Alta:** Reconfiguración lógica sobre switches/router con soporte VLAN o actualización puntual de equipamiento perimetral de gama PyME. | 🟣⚪ |
| 10 | **Cifrado de información** | Lógica | HTTPS/TLS obligatorio en portal web (`ACT-08`, `ACT-09`), WPA2/WPA3 en Wi-Fi (`ACT-14`), cifrado de disco en tabletas (`ACT-15`) y cifrado de copias de respaldo (`ACT-05`, `ACT-16`). | **Alta:** Certificados TLS gratuitos/estándar (ej. Let's Encrypt), cifrado nativo del SO y capacidades nativas del software de respaldo. | 🟣⚪ |

---

### 1.4 Tabla Relacional de Controles Iniciales (Sección 2.4)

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

---

## 1.1 Justificación de Controles Prioritarios (⚪ Juicio del Analista)

Considerando que el Centro Médico "San Antonio" S.A. opera con **45 colaboradores**, presupuesto conservador y un equipo de TI de **2 personas** (1 Coordinador + 1 Técnico de Soporte), la selección de controles prioriza soluciones de **alto impacto en reducción de riesgo, bajo costo de licenciamiento y operación sostenible**:

| Dominio / Activo Crítico | Control seleccionado | Alternativa costosa/compleja descartada en esta fase | (a) Costo / Presupuesto | (b) Esfuerzo operativo (2 personas TI) | (c) Brecha concreta que cierra |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Historia clínica y datos sensibles (`ACT-06`, `ACT-11`)** | Control de acceso por rol (RBAC), cuentas nominales, cifrado de respaldos/discos portátiles (`3.6`) y políticas de uso (`5.10`, `5.15`). | Plataforma DLP (*Data Loss Prevention*) corporativa con clasificación automática y agentes avanzados. | Muy bajo: aprovecha funciones nativas del SGBD, directorio y sistema operativo frente al alto licenciamiento anual de un DLP. | Moderado en la configuración inicial por el Coordinador de TI; mantenimiento mínimo al gestionar solo altas/bajas de 45 usuarios. | Cierra sesiones compartidas, permisos excesivos y exposición accidental o indebida de datos especiales bajo LOPDP. |
| **Bases de datos clínica y administrativa (`ACT-06`, `ACT-07`, `ACT-05`)** | Respaldo automatizado 3-2-1 con copia aislada/inmutable en la nube (`8.13`, CIS `11.2`–`11.4`), privilegio mínimo y auditoría nativa de consultas (`8.15`). | Clúster de alta disponibilidad activo-activo en dos sitios o soluciones de cifrado hardware (HSM). | Bajo-medio: solo requiere almacenamiento cloud acotado para copias cifradas y uso de capacidades nativas del motor BD. | Bajo una vez automatizado: el Coordinador revisa reportes diarios de backup en 10 min y ejecuta prueba trimestral. | Cierra la vulnerabilidad crítica de respaldos locales en el mismo NAS de la LAN expuestos a ransomware. |
| **Portal web y panel administrativo (`ACT-08`, `ACT-09`)** | TLS/HTTPS estricto, MFA en panel admin (`6.3`), ciclo mensual de parches (`7.1`), restricción de acceso administrativo y firewall/reglas básicas (o WAF ligero/CDN gratuito). | Appliance WAF hardware dedicado o contratación de pruebas de penetración continuas mensuales. | Muy bajo: certificados TLS estándar sin costo, MFA TOTP gratuito y reglas en firewall/reverse proxy existente. | Bajo: verificación mensual de actualizaciones y revisión puntual de intentos de acceso al panel admin. | Cierra la exposición directa del panel administrativo sin MFA y reduce el riesgo de explotación de vulnerabilidades web conocidas. |
| **Autenticación y endpoints (`ACT-10`, `ACT-01`–`ACT-03`, `ACT-15`)** | Cuentas nominales únicas (`5.17`), MFA en accesos externos/remotos (`6.3`, `6.4`), bloqueo automático de pantalla y antimalware/EDR gestionado (`10.1`). | Infraestructura de llaves físicas FIDO2 para los 45 usuarios o federación IAM empresarial compleja. | Bajo-medio: apps autenticadoras gratuitas en móviles y licenciamiento EDR básico por ~45 equipos. | Manejable para el Técnico de Soporte TI mediante consola única y soporte presencial en los 8 departamentos. | Cierra el uso de credenciales compartidas en consultorios/admisiones y falta de segundo factor en accesos externos. |
| **Red LAN y Wi-Fi (`ACT-13`, `ACT-14`, `ACT-17`)** | Segmentación mediante VLANs (Clínica, Administración, Servidores/DMZ, Invitados) y ACLs en firewall PyME + Wi-Fi WPA2/WPA3 separado para invitados (`8.22`). | Arquitectura Zero Trust / NAC 802.1X completo con microsegmentación dinámica por dispositivo y SIEM comercial 24/7. | Medio-bajo: reconfiguración lógica en switches gestionables/firewall PyME y colector de logs open-source (ej. Wazuh) sin licencias costosas. | Moderado en la ventana de migración inicial de red; luego requiere bajo mantenimiento semanal para revisión de logs críticos. | Cierra la brecha principal de **red LAN plana** y el riesgo de movimiento lateral desde recepción o Wi-Fi de invitados hacia `ACT-04`/`ACT-06`. |

---

## 2. Gestión del Riesgo, Amenazas y Vulnerabilidades (Secciones 3.1 y 3.2 de la Guía)

### 2.1 Identificación de Amenazas Internas y Externas (Sección 3.1)

| N.° | Categoría de amenaza (🟢) | Alcance / Tipo | Manifestación concreta en el Centro Médico "San Antonio" S.A. (🟣⚪) | Activos potencialmente afectados | Origen |
| :---: | :--- | :---: | :--- | :--- | :---: |
| 1 | **Malware / Ransomware** | Externa / Interna | Infección por adjunto malicioso o USB conectado en laboratorio/recepción que se propaga por la LAN plana y cifra servidores y NAS local. | `ACT-01`, `ACT-03`, `ACT-04`, `ACT-05`, `ACT-06` | 🟢🟣⚪ |
| 2 | **Phishing** | Externa | Correos fraudulentos suplantando proveedores médicos, bancos o soporte SaaS para robar credenciales del personal administrativo o de TI. | `ACT-02`, `ACT-10`, `ACT-16` | 🟢🟣⚪ |
| 3 | **Accesos no autorizados** | Interna / Externa | Consulta de expedientes por personal sin relación asistencial, ingreso físico al rack o acceso desde red de invitados hacia servidores. | `ACT-04`, `ACT-06`, `ACT-11`, `ACT-13` | 🟢🟣⚪ |
| 4 | **Pérdida de información** | Interna / Externa | Borrado accidental, corrupción de base de datos, extravío de tableta clínica o pérdida de respaldos locales sin copia inmutable externa. | `ACT-05`, `ACT-06`, `ACT-11`, `ACT-15` | 🟢🟣⚪ |
| 5 | **Robo de credenciales** | Interna / Externa | Reutilización o anotación física de claves compartidas entre turnos, o captura de contraseña única sin MFA del panel administrativo. | `ACT-01`, `ACT-09`, `ACT-10`, `ACT-16` | 🟢🟣⚪ |
| 6 | **Ingeniería social** | Externa / Interna | Engaño telefónico o presencial en Admisiones para obtener datos de pacientes, restablecer accesos o validar citas sin verificación. | `ACT-02`, `ACT-08`, `ACT-11` | 🟢🟣⚪ |
| 7 | **Errores humanos** | Interna | Registro clínico en paciente equivocado, envío de resultados PDF a correo erróneo, cierre de caja alterado o dejar sesión abierta en consultorio. | `ACT-01`, `ACT-02`, `ACT-07`, `ACT-11` | 🟢🟣⚪ |
| 8 | **Malas configuraciones** | Interna | Reglas permisivas por defecto en el router ISP, contraseñas de fábrica, parches diferidos en equipos heredados o permisos excesivos en BD. | `ACT-03`, `ACT-06`, `ACT-07`, `ACT-14` | 🟢🟣⚪ |
| 9 | **Ataques web y a bases de datos (SQLi / XSS / exposición API)** | Externa | Explotación de formularios de login, parámetros de descarga de resultados PDF o endpoints API del portal web para extraer registros clínicos. | `ACT-06`, `ACT-08`, `ACT-09` | 🟢🟣⚪ |
| 10 | **Interceptación en redes inalámbricas (Wi-Fi)** | Externa / Proximidad | Captura o intrusión desde sala de espera/exterior aprovechando clave Wi-Fi compartida (PSK) o falta de aislamiento frente a la LAN interna. | `ACT-13`, `ACT-14`, `ACT-15`, `ACT-17` | 🟢🟣⚪ |

### 2.2 Caracterización de Perfiles de Atacantes (Sección 3.2)

| N.° | Perfil de atacante (🟢) | Motivación principal | Capacidad técnica | Vector habitual en la clínica (🟣⚪) | Impacto potencial | Origen |
| :---: | :--- | :--- | :---: | :--- | :--- | :---: |
| 1 | **Usuario interno negligente** | Comodidad o prisa operativa (sin intención maliciosa). | Baja | Compartir claves en consultorio/admisiones, abrir adjuntos sospechosos, conectar USB personal o enviar PDF a destinatario erróneo. | Fuga accidental de datos de salud (`ACT-11`), infección inicial de malware o errores contables (`ACT-07`). | 🟢🟣⚪ |
| 2 | **Usuario interno malintencionado** | Lucro, represalia laboral o curiosidad indebida. | Baja – Media | Abuso de privilegios excesivos en HCE/BD para copiar listados de pacientes o alterar registros administrativos antes de desvincularse. | Filtración deliberada de historias clínicas (LOPDP), sabotaje de archivos o fraude en facturación. | 🟢🟣⚪ |
| 3 | **Atacante externo general** | Exploración, vandalismo digital o robo oportunista de datos. | Media | Escaneo del portal web (`ACT-08`), fuerza bruta al panel administrativo (`ACT-09`) o intentos de salto desde Wi-Fi de invitados. | Desfiguración del portal web, indisponibilidad temporal de citas o acceso no autorizado perimetral. | 🟢🟣⚪ |
| 4 | **Ciberdelincuente organizado** | Extorsión financiera (ransomware) y venta de datos médicos en mercados ilícitos. | Alta | Campañas de phishing dirigido con carga ransomware o explotación de credenciales/servicios expuestos sin MFA ni parches. | Cifrado total de `ACT-04`, `ACT-05`, `ACT-06`, paralización completa de la clínica y doble extorsión con datos sensibles. | 🟢🟣⚪ |
| 5 | **Bot automatizado** | Explotación masiva indiscriminada, spam o minería/DDoS. | Media (automatizada) | Sondeo continuo 24/7 contra el portal web (`ACT-08`/`ACT-09`) y router perimetral (`ACT-14`) buscando CVEs conocidos o claves débiles. | Degradación de disponibilidad, saturación de logs y compromiso rápido si existe software desactualizado. | 🟢🟣⚪ |
| 6 | **Competidor desleal** | Ventaja comercial ilícita o daño reputacional en el mercado local. | Baja – Media | Captación de base de datos de pacientes mediante ex-colaboradores o campañas de desprestigio si ocurre una filtración pública. | Pérdida de cartera de pacientes (~1.500 activos/mes) y afectación directa a la confianza institucional. | 🟢🟣⚪ |
| 7 | **Actor oportunista** | Beneficio rápido o curiosidad sin objetivo previo fijo. | Baja – Media | Conexión desde sala de espera al Wi-Fi de invitados (`ACT-17`), observación de pantallas en recepción o aprovechamiento de tableta extraviada (`ACT-15`). | Acceso indebido puntual a red local plana, lectura visual de datos o uso ilícito de credenciales capturadas. | 🟢🟣⚪ |

---

## 3. Matriz de Riesgos 5×5, Mapa de Calor y Priorización (Secciones 3.3 y 3.4 de la Guía)

### 3.1 Escalas de Probabilidad, Impacto y Nivel de Riesgo (5×5)

La valoración se calcula como **$\text{NR} = P \times I$** (rango 1 a 25) bajo **⚪ juicio del analista**, coherente con la criticidad CID de los activos (`ACT-01` a `ACT-17`) y las brechas iniciales del entorno.

| Valor | Probabilidad ($P$) | Impacto ($I$) |
| :---: | :--- | :--- |
| **1 — Muy Bajo** | Evento altamente improbable (< 5 % anual); requiere condiciones excepcionales. | Afectación mínima o trivial sin impacto clínico, legal ni operativo relevante. |
| **2 — Bajo** | Poco frecuente; podría ocurrir de forma aislada ante descuidos puntuales. | Degradación leve y localizada; recuperación rápida sin interrumpir atención médica. |
| **3 — Medio** | Posible en el horizonte de 12 meses dadas las brechas actuales sin controles. | Afectación operativa o administrativa moderada en un área o proveedor externo. |
| **4 — Alto** | Muy probable sin remediación inmediata; existen brechas directas expuestas. | Impacto severo en múltiples áreas clínicas, pérdida parcial de datos o sanción LOPDP. |
| **5 — Muy Alto** | Casi seguro a corto plazo ante exposición continua (ej. bots/phishing activo). | Paralización total de la clínica, fuga masiva de historias clínicas o daño legal grave. |

| Rango ($\text{NR} = P \times I$) | Nivel de Riesgo | Criterio de respuesta |
| :---: | :---: | :--- |
| **16 – 25** | 🔴 **Crítico** | Atención inmediata (0–30 días o contención prioritaria); riesgo inaceptable. |
| **10 – 15** | 🟠 **Alto** | Remediación planificada a corto/mediano plazo (0–3 meses); requiere controles técnicos activos. |
| **5 – 9** | 🟡 **Moderado** | Gestión mediante controles preventivos/monitoreo o transferencia/evitación (1–6 meses). |
| **1 – 4** | 🟢 **Bajo** | Aceptación controlada tras aplicar higiene básica y revisión periódica (3–6 meses). |

---

### 3.2 Matriz Básica de Riesgos (`R-01` a `R-15`) (Sección 3.3)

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

#### Justificación Técnica de $P$ e $I$ por Riesgo (`R-01` a `R-15`) (⚪ Juicio del analista)

- **R-01 ($P=4, I=5, \text{NR}=20$):** Probabilidad alta porque la red LAN plana (`ACT-13`) permite propagación directa desde cualquier estación; impacto máximo porque cifra simultáneamente `ACT-04` y `ACT-06` paralizando toda la clínica.
- **R-02 ($P=4, I=5, \text{NR}=20$):** Probabilidad alta por exposición pública 24/7 sin WAF ni MFA en `ACT-09`; impacto máximo al comprometer resultados médicos de ~1.500 pacientes/mes bajo LOPDP.
- **R-03 ($P=4, I=5, \text{NR}=20$):** Probabilidad alta ante ausencia actual de RBAC estricto y auditoría de consultas en `ACT-06`; impacto máximo por filtración o alteración de historias clínicas (`ACT-11`).
- **R-04 ($P=4, I=4, \text{NR}=16$):** Probabilidad alta debido al hábito observado de sesiones abiertas compartidas entre turnos en consultorios (`ACT-01`); impacto alto por suplantación transversal en `ACT-10`.
- **R-05 ($P=4, I=4, \text{NR}=16$):** Probabilidad alta porque los respaldos manuales residen en un NAS conectado a la misma LAN vulnerable (`ACT-05`); impacto alto al impedir la recuperación ante incidentes.
- **R-06 ($P=4, I=3, \text{NR}=12$):** Probabilidad alta por frecuencia constante de phishing hacia recepción/administración y correo sin MFA (`ACT-16`); impacto medio-alto acotado inicialmente al ámbito administrativo/credenciales.
- **R-07 ($P=3, I=4, \text{NR}=12$):** Probabilidad media al requerir proximidad física de sala de espera/entorno para explotar PSK compartida (`ACT-14`); impacto alto por puente directo hacia la LAN interna.
- **R-08 ($P=3, I=4, \text{NR}=12$):** Probabilidad media por uso operativo frecuente de medios extraíbles y parches diferidos en `ACT-03`; impacto alto por afectar resultados diagnósticos de laboratorio e imagenología.
- **R-09 ($P=3, I=4, \text{NR}=12$):** Probabilidad media en operación diaria de facturación/farmacia (`ACT-07`) sin segregación fina de roles; impacto alto por inconsistencias tributarias o de stock de medicamentos.
- **R-10 ($P=3, I=4, \text{NR}=12$):** Probabilidad media por reglas permisivas y falta de actualización continua en el router ISP (`ACT-14`); impacto alto al debilitar el único perímetro externo.
- **R-11 ($P=2, I=5, \text{NR}=10$):** Probabilidad baja-media de falla mayor o incidente prolongado sin detección; impacto máximo si ocurre sin logs ni plan de recuperación por detener toda operación asistencial.
- **R-12 ($P=3, I=3, \text{NR}=9$):** Probabilidad media de extravío o hurto ocasional de tabletas móviles (`ACT-15`) en circulación interna; impacto medio al contener información parcial de ronda.
- **R-13 ($P=2, I=4, \text{NR}=8$):** Probabilidad baja por acceso restringido al edificio en horario laboral; impacto alto si alguien accede físicamente al servidor principal (`ACT-04`) o switches (`ACT-13`).
- **R-14 ($P=2, I=3, \text{NR}=6$):** Probabilidad baja en proveedores SaaS consolidados (`ACT-16`); impacto medio al afectar temporalmente correo o sincronización externa sin detener HCE local.
- **R-15 ($P=2, I=2, \text{NR}=4$):** Probabilidad baja-media de abuso de red por visitantes (`ACT-17`); impacto bajo una vez que se restringe su alcance fuera de los sistemas internos.

---

### 3.3 Mapa de Calor 5×5 (Sección 3.3 Complementaria)

| Probabilidad ($P$) \ Impacto ($I$) | $I = 1$ (Muy Bajo) | $I = 2$ (Bajo) | $I = 3$ (Medio) | $I = 4$ (Alto) | $I = 5$ (Muy Alto) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **$P = 5$ (Muy Alto)** | — *(5)* | — *(10)* | — *(15)* | — *(20)* | — *(25)* |
| **$P = 4$ (Alto)** | — *(4)* | — *(8)* | 🟠 **R-06** *(12)* | 🔴 **R-04, R-05** *(16)* | 🔴 **R-01, R-02, R-03** *(20)* |
| **$P = 3$ (Medio)** | — *(3)* | — *(6)* | 🟡 **R-12** *(9)* | 🟠 **R-07, R-08, R-09, R-10** *(12)* | — *(15)* |
| **$P = 2$ (Bajo)** | — *(2)* | 🟢 **R-15** *(4)* | 🟡 **R-14** *(6)* | 🟡 **R-13** *(8)* | 🟠 **R-11** *(10)* |
| **$P = 1$ (Muy Bajo)** | — *(1)* | — *(2)* | — *(3)* | — *(4)* | — *(5)* |

**Distribución verificada:** 🔴 **5 Críticos (33,3 %)** · 🟠 **6 Altos (40,0 %)** · 🟡 **3 Moderados (20,0 %)** · 🟢 **1 Bajo (6,7 %)** · **Total: 15 riesgos.**

---

### 3.4 Priorización Justificada y Hoja de Ruta (Sección 3.4)

#### Criterios de Priorización (⚪ Juicio del analista)
1. **Nivel de Riesgo ($\text{NR} = P \times I$):** Se atienden primero los riesgos **Críticos (16–25)** y luego los **Altos (10–15)** antes de destinar esfuerzo a riesgos Moderados o Bajos.
2. **Impacto clínico y continuidad asistencial:** Todo evento que paralice consulta externa, laboratorio o imagenología (`ACT-04`, `ACT-06`) compromete directamente la atención oportuna de los pacientes.
3. **Cumplimiento normativo (LOPDP Ecuador):** La exposición de datos especiales de salud (`ACT-06`, `ACT-11`) conlleva responsabilidad legal y notificación obligatoria de brechas.
4. **Relación costo / esfuerzo para 2 personas de TI:** Se priorizan acciones de alto impacto y bajo costo (*quick wins*) ejecutables por el Coordinador y Técnico de Soporte TI sin paralizar la jornada clínica.

#### Justificación de Atención Inmediata a Riesgos Críticos
Los cinco riesgos **Críticos (`R-01` a `R-05`)** combinan alta probabilidad de ocurrencia (brechas activas visibles como LAN plana, ausencia de MFA, cuentas compartidas y NAS en la misma red) con impacto severo o máximo sobre la clínica. A diferencia de los riesgos **Altos** (que dependen de condiciones adicionales como proximidad Wi-Fi o errores operativos puntuales) o **Moderados**, un único incidente en `R-01`–`R-05` puede paralizar simultáneamente las 8 áreas operativas o provocar una fuga masiva de historias clínicas. Por ello exigen contención inmediata, con especial énfasis en `R-01`, `R-02`, `R-04` y `R-05` dentro de los primeros 30 días (y diseño RBAC/auditoría de `R-03` completado entre 1 y 3 meses).

#### Hoja de Ruta Estructurada en 3 Horizontes Temporales

| Horizonte | Plazo | Riesgos atendidos | Acciones concretas y responsables (Equipo TI de 2 personas) |
| :--- | :---: | :--- | :--- |
| **Horizonte 1: Contención urgente (*Quick Wins*)** | **0 – 30 días** | `R-01`, `R-02`, `R-04`, `R-05`, `R-06` | • Activar **MFA** gratuito (TOTP) en panel administrativo web (`ACT-09`) y correo SaaS (`ACT-16`).<br>• Eliminar cuentas compartidas creando **45 usuarios nominales** con bloqueo automático a 5 min (`ACT-10`, `ACT-01`).<br>• Automatizar **respaldo diario en NAS** con credenciales aisladas y copia semanal cifrada en nube (`ACT-05`, `ACT-16`).<br>• Desplegar **antimalware/EDR gestionado** básico en estaciones/servidores (`ACT-01`–`ACT-05`) y charla de 30 min contra phishing. |
| **Horizonte 2: Hardening y Segmentación** | **1 – 3 meses** | `R-03`, `R-07`, `R-08`, `R-09`, `R-10`, `R-12` | • Configurar **VLANs y ACLs** en switches y firewall (`ACT-13`, `ACT-14`): Clínica, Administración, Servidores/DMZ e Invitados Wi-Fi (`WPA2/WPA3`).<br>• Implementar **RBAC y mínimo privilegio** + auditoría de consultas en BD clínica y administrativa (`ACT-06`, `ACT-07`).<br>• Bloquear puertos USB en equipos de laboratorio/imagen (`ACT-03`), aplicar calendario mensual de parches y hardening web/TLS (`ACT-08`).<br>• Activar cifrado y PIN robusto en tabletas clínicas (`ACT-15`) evitando almacenamiento local de expedientes. |
| **Horizonte 3: Madurez y Continuidad Formal** | **3 – 6 meses** | `R-11`, `R-13`, `R-14`, `R-15` | • Desplegar colector de logs ligero (**Wazuh/syslog**) para alertas tempranas en servidor, BD y firewall (`ACT-04`, `ACT-06`, `ACT-14`).<br>• Reforzar control físico y bitácora del cuarto de servidores + revisión preventiva de UPS (`R-13`).<br>• Documentar y probar el **Plan Básico de Respuesta ante Incidentes** y pruebas trimestrales de restauración 3-2-1.<br>• Revisar SLA de proveedor SaaS (`ACT-16`) y auditar aislamiento residual de invitados (`ACT-17`). |
