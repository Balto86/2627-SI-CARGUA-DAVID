# Entrega 04 — Seguridad en Redes LAN/Wi-Fi, Monitoreo y Propuesta Final

> **Estado:** Pendiente (cierre e integración final del proyecto hacia la Semana 16).  
> **Guía base:** [Guia_Practicas_01_Seguridad_Informatica.pdf](../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf)

---

## Alcance de la Entrega (Secciones de la Guía Cubiertas)

Esta cuarta y última entrega completa el diseño de red segura, el análisis de tráfico y logs, y consolida todas las entregas previas en la propuesta integral y presentación final en formato UEA:

### Sección 6: Seguridad en redes LAN e inalámbricas
- **6.1 – 6.2.** Diseño o simulación de la red LAN e inalámbrica (Cisco Packet Tracer, GNS3, EVE-NG, Draw.io o equivalente) incluyendo: router, switch, equipos finales, servidor, punto de acceso inalámbrico, segmentos de red, VLAN (si aplica), firewall/reglas de filtrado y conexión a internet simulada.
- **6.3.** Identificación de amenazas y problemáticas en redes LAN.
- **6.4.** Controles de seguridad en la red LAN (segmentación VLAN, ACLs, contraseñas seguras, desactivación de servicios innecesarios, port security, monitoreo de tráfico, registro de eventos y hardening).
- **6.5.** Diseño o análisis de red inalámbrica segura (SSID, autenticación, cifrado **WPA2 o WPA3**, contraseña robusta, separación de red de invitados, ubicación de APs, control de cobertura, actualización de firmware y desactivación de configuraciones inseguras).
- **6.6.** Comparación de configuraciones inalámbricas inseguras vs. seguras (redes abiertas, cifrado débil, contraseñas compartidas, WPS habilitado o falta de segmentación).

### Sección 7: Análisis de tráfico, monitoreo y evidencias técnicas
- **7.1 – 7.2.** Observación y captura de tráfico en entorno propio/simulado/autorizado (Wireshark, herramientas internas del simulador o logs): **ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP**, tráfico de autenticación (si aplica) y pruebas del simulador.
- **7.3.** Interpretación básica (dirección origen/destino, protocolo, tipo de paquete, puerto, posible riesgo asociado y recomendación de seguridad).
- **7.4 – 7.5.** Complemento con monitoreo o revisión de logs (**Wazuh**, SO, servidor web o BD cuando sea posible), capturas claras y explicación técnica.

### Sección 8: Propuesta integral de seguridad informática
- **8.1 – 8.2.** Consolidación de los resultados de las Entregas 01 a 04 en una propuesta integral con sus 13 componentes (escenario, inventario, matriz de riesgos, controles físicos, lógicos, web, BD, LAN, Wi-Fi, políticas básicas, monitoreo, respaldo/recuperación y plan básico de respuesta ante incidentes).
- **8.3.** Diagrama final de la solución de seguridad propuesta destacando los principales controles incorporados.
- **8.4.** Justificación de cómo la propuesta aporta a confidencialidad, integridad, disponibilidad, trazabilidad y continuidad de servicios.

### Sección 9: Presentación final del proyecto (Semana 16 — Moodle)
- **9.1.** Redacción consolidada del Informe Final de la práctica en el **Formato oficial de la UEA** (citas ≤ 5 años y bibliografía APA 7ma. Edición).
- **9.2.** Video o exposición virtual consolidada de **10 a 15 minutos** con los 9 puntos obligatorios de la guía.
- **9.3.** Compilación completa de anexos (diagramas, capturas, matrices, tablas de controles, evidencias de simuladores/herramientas y enlace al video con permisos habilitados).

---

## Estructura de la Carpeta

| Subcarpeta | Contenido esperado en esta etapa |
| :--- | :--- |
| `documento/` | Informe Final completo en formato UEA integrando las Entregas 01–04, Propuesta Integral (Sección 8), Conclusiones y Bibliografía APA 7ma. Edición. |
| `presentacion/` | Presentación final consolidada para la exposición virtual de 10 a 15 minutos. |
| `guion-video/` | Guion cronometrado maestro (10–15 min) cubriendo los 9 puntos exigidos en la Sección 9.2. |
| `evidencias/` | Topologías de simulador (`.pkt`/diagramas), capturas de Wireshark/simulador/Wazuh, tabla comparativa Wi-Fi, diagrama final de arquitectura segura y anexos consolidados. |
