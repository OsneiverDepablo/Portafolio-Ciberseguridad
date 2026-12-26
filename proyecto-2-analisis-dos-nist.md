# 🚨 Laboratorio 2: Análisis de un escenario DoS (ICMP Flood) con el marco NIST

🎓 **Tipo:** Proyecto académico simulado  
📚 **Formación:** Certificado Profesional de Ciberseguridad de Google – Coursera  
🔐 **Área:** Análisis de seguridad y respuesta a incidentes

## 🎯 1. Objetivo

Analizar un escenario académico de posible denegación de servicio (DoS) relacionado con tráfico ICMP y organizar las actividades de análisis y respuesta utilizando el NIST Cybersecurity Framework (CSF).

## 📝 2. Descripción del escenario

El ejercicio plantea que una organización ficticia experimenta lentitud e interrupciones en algunos servicios de red. Como parte del análisis se estudia la posibilidad de que exista un volumen inusual de tráfico ICMP.

El escenario permite revisar qué información sería útil para comprender el problema: registros de firewall, métricas de red, utilización de recursos, capturas de paquetes y comportamiento habitual de los servicios.

## 🔎 3. Análisis según NIST CSF

### 1. Identificar
- Reconocer los activos y servicios que podrían estar afectados.
- Determinar el alcance del problema.
- Revisar las dependencias de red y los servicios críticos.

### 2. Proteger
- Revisar las reglas del firewall.
- Limitar tráfico innecesario cuando sea apropiado.
- Mantener los sistemas y dispositivos actualizados.
- Reducir servicios expuestos que no sean necesarios.

### 3. Detectar
- Comparar el tráfico con su comportamiento habitual.
- Revisar variaciones de ancho de banda y latencia.
- Correlacionar registros de firewall, IDS/IPS o SIEM cuando estén disponibles.

### 4. Responder
- Validar las alertas y determinar los servicios afectados.
- Documentar las observaciones y las posibles causas.
- Considerar medidas de contención proporcionales.
- Escalar el caso según los procedimientos establecidos.

### 5. Recuperar
- Comprobar la disponibilidad de los servicios.
- Supervisar posibles recurrencias.
- Documentar las lecciones aprendidas.

## 🛡️ 4. Fuentes de información útiles

| Fuente | Información que puede aportar |
| --- | --- |
| Firewall | Origen, destino, protocolo y volumen de tráfico |
| Métricas de red | Variaciones de ancho de banda y latencia |
| Captura de paquetes | Protocolos y patrones de comunicación |
| Servidor | Uso de CPU, memoria y recursos de red |
| Línea de tiempo | Relación entre eventos y afectación del servicio |

## 🧠 5. Conocimientos adquiridos

- Conceptos de disponibilidad y denegación de servicio.
- Funcionamiento general del protocolo ICMP.
- Revisión de posibles eventos de seguridad.
- Importancia de los registros y métricas de red.
- Aplicación de las funciones del NIST CSF.
- Organización de actividades de respuesta a incidentes.

## 📌 6. Conclusión

Este ejercicio permitió estudiar cómo analizar un posible escenario de denegación de servicio y organizar las acciones de seguridad mediante las funciones de NIST: Identificar, Proteger, Detectar, Responder y Recuperar.

La revisión de distintas fuentes de información es importante para comprender el comportamiento de la red y determinar qué medidas podrían ser necesarias.

**Nota:** Escenario académico simulado utilizado con fines de aprendizaje en el contexto de la formación en Coursera.

---

[⬅️ Volver al portafolio principal](./README.md)
