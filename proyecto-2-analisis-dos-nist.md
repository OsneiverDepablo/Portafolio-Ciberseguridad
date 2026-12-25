# 🚨 Proyecto académico 2: Análisis de un escenario DoS (ICMP Flood) con NIST

**Formación:** Certificado Profesional de Ciberseguridad de Google — Coursera  
**Tipo de actividad:** Caso académico simulado  
**Área:** Fundamentos de seguridad y respuesta a incidentes

## 1. Objetivo

Analizar un escenario ficticio de posible denegación de servicio (DoS) relacionado con un volumen inusual de tráfico ICMP y organizar medidas de prevención, detección, respuesta y recuperación utilizando el NIST Cybersecurity Framework.

## 2. Descripción del escenario

Una organización imaginaria informa lentitud e interrupciones intermitentes en algunos servicios de red. En el caso académico se plantea como hipótesis un posible ICMP Flood.

La hipótesis no equivale a confirmar un ataque. Para determinar la causa en una investigación real serían necesarias evidencias como registros de firewall, métricas de ancho de banda, utilización de recursos, capturas de paquetes y comparación con el tráfico habitual.

## 3. Análisis mediante las funciones del NIST CSF

### Identificar
- Determinar qué servicios y activos podrían estar afectados.
- Establecer el alcance del problema a partir de registros.
- Identificar dependencias de red y servicios críticos.
- Documentar qué información falta para confirmar la hipótesis.

### Proteger
- Revisar las reglas del firewall.
- Limitar tráfico ICMP cuando sea apropiado para la operación.
- Reducir servicios expuestos innecesariamente.
- Mantener dispositivos y sistemas actualizados.

### Detectar
- Establecer una línea base de tráfico normal.
- Vigilar picos de paquetes, latencia y consumo de ancho de banda.
- Correlacionar alertas con registros de firewall, IDS/IPS o SIEM, si están disponibles.

### Responder
- Validar la alerta antes de clasificarla como incidente.
- Determinar los servicios afectados.
- Aplicar medidas de contención proporcionales.
- Escalar el caso conforme al procedimiento establecido.
- Conservar registros y documentar decisiones.

### Recuperar
- Restaurar servicios de forma controlada.
- Verificar disponibilidad y funcionamiento.
- Vigilar posibles recurrencias.
- Registrar lecciones aprendidas y oportunidades de mejora.

## 4. Evidencias que sería necesario revisar

| Evidencia | Propósito |
| --- | --- |
| Registros del firewall | Revisar origen, destino y volumen del tráfico |
| Métricas de red | Comparar el tráfico con una línea base |
| Captura de paquetes | Identificar patrones y protocolos observados |
| Métricas del servidor | Comprobar si hubo agotamiento de recursos |
| Línea de tiempo | Correlacionar eventos y afectación del servicio |

## 5. Aprendizajes

- Diferencia entre DoS y una interrupción causada por otros factores.
- Función del protocolo ICMP.
- Importancia de validar alertas con evidencias.
- Organización de actividades de seguridad mediante NIST CSF.
- Documentación de acciones de respuesta y recuperación.

## 6. Conclusión

El caso permite practicar cómo estructurar el análisis de una posible denegación de servicio. Una respuesta adecuada comienza por validar la información disponible y evitar atribuir una interrupción a un ataque sin evidencia suficiente.

**Nota académica:** El incidente descrito es ficticio y se utiliza exclusivamente como ejercicio de aprendizaje relacionado con Coursera. No se investigó ni atendió un incidente real.

[⬅️ Volver al portafolio](./README.md)
