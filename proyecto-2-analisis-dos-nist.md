# 🚨 Proyecto académico 2 — Análisis de un escenario DoS (ICMP Flood) con NIST

**Formación:** Certificado Profesional de Ciberseguridad de Google — Coursera (en curso)  
**Tipo:** Caso académico hipotético  
**Área:** Fundamentos de seguridad y respuesta a incidentes  
**Estado:** Análisis documental; no corresponde a un incidente investigado.

## 1. Objetivo

Estudiar un escenario hipotético de posible denegación de servicio (DoS) asociado a un volumen inusual de tráfico ICMP y organizar actividades de análisis y respuesta utilizando las funciones del NIST Cybersecurity Framework (CSF).

## 2. Descripción del escenario

Una organización ficticia reporta lentitud e interrupciones intermitentes en algunos servicios de red. Como hipótesis inicial, se considera un posible ICMP Flood.

La hipótesis no confirma que exista un ataque. Una investigación real necesitaría recopilar y correlacionar evidencias, como registros de firewall, métricas de ancho de banda, utilización de recursos, capturas de paquetes y comparación con el comportamiento habitual.

## 3. Análisis organizado mediante NIST CSF

### Identificar
- Determinar qué activos y servicios podrían estar afectados.
- Establecer el alcance a partir de registros disponibles.
- Identificar dependencias de red y servicios críticos.
- Documentar la información que falta para evaluar la hipótesis.

### Proteger
- Revisar las reglas del firewall.
- Evaluar controles para el tráfico ICMP sin interrumpir funciones legítimas.
- Reducir servicios expuestos que no sean necesarios.
- Mantener dispositivos y sistemas actualizados.

### Detectar
- Establecer una línea base de tráfico normal.
- Vigilar variaciones de volumen, latencia y consumo de ancho de banda.
- Correlacionar alertas con registros de firewall, IDS/IPS o SIEM, cuando existan.

### Responder
- Validar la alerta antes de clasificarla como incidente.
- Identificar servicios afectados y posibles causas.
- Aplicar medidas de contención proporcionales y autorizadas.
- Escalar el caso según los procedimientos establecidos.
- Preservar registros y documentar las decisiones.

### Recuperar
- Restaurar servicios de forma controlada.
- Verificar disponibilidad y funcionamiento.
- Vigilar recurrencias.
- Documentar lecciones aprendidas y oportunidades de mejora.

## 4. Evidencias que se necesitarían en una investigación real

| Fuente | Qué ayudaría a revisar |
| --- | --- |
| Registros del firewall | Origen, destino, protocolo y volumen observado |
| Métricas de red | Variaciones respecto a una línea base |
| Captura de paquetes | Protocolos y patrones presentes en el tráfico |
| Métricas del servidor | Uso de CPU, memoria y capacidad de red |
| Línea de tiempo | Relación entre eventos y afectación del servicio |

Esta tabla describe fuentes que sería necesario consultar; no afirma que dichas evidencias se hayan recopilado para este escenario.

## 5. Criterios para evitar conclusiones prematuras

Un aumento de tráfico ICMP puede tener causas legítimas o deberse a errores de configuración, pruebas, congestión u otros problemas. Para clasificarlo como incidente se necesita contexto y evidencia correlacionada. No debe atribuirse intención maliciosa basándose únicamente en un volumen elevado de paquetes.

## 6. Aprendizajes

- Diferencia entre una interrupción del servicio y un ataque DoS confirmado.
- Función general del protocolo ICMP.
- Importancia de validar alertas con distintas fuentes.
- Organización de actividades de seguridad mediante NIST CSF.
- Documentación de decisiones y acciones de respuesta.

## 7. Conclusión

El caso hipotético permite practicar una estructura de análisis para una posible denegación de servicio. El primer paso responsable es validar la información disponible, determinar el impacto y evitar atribuir la causa a un ataque sin evidencia suficiente.

**Nota académica:** Escenario ficticio elaborado con fines educativos en el contexto de la formación en Coursera. No se investigó ni atendió un incidente real.

[⬅️ Volver al portafolio](./README.md)
