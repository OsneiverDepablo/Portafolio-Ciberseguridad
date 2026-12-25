# 🔎 Proyecto académico 3: Análisis de tráfico TCP y posible SYN Flood con Wireshark

**Formación:** Certificado Profesional de Ciberseguridad de Google — Coursera  
**Tipo de actividad:** Ejercicio académico de análisis de tráfico  
**Herramienta estudiada:** Wireshark

## 1. Objetivo

Comprender el establecimiento de conexiones TCP e identificar patrones que podrían justificar una investigación sobre un posible SYN Flood.

## 2. Escenario ficticio

El caso plantea que una página web de una organización imaginaria presenta tiempos de espera. Se propone revisar una captura de tráfico de laboratorio para estudiar si existen solicitudes TCP SYN que no completan el proceso de conexión.

Las direcciones de ejemplo pueden utilizar rangos reservados para documentación, como \`192.0.2.0/24\` y \`203.0.113.0/24\`; no deben interpretarse como indicadores de sistemas maliciosos reales.

## 3. Recordatorio: saludo de tres vías TCP

1. **SYN:** el cliente solicita iniciar una conexión.
2. **SYN-ACK:** el servidor responde a la solicitud.
3. **ACK:** el cliente confirma y la conexión queda establecida.

Una cantidad inusual de solicitudes SYN sin completar puede ser un indicador que merece revisión. Sin embargo, no demuestra por sí sola que exista un ataque.

## 4. Elementos que se revisarían en Wireshark

- Paquetes con la bandera SYN.
- Respuestas SYN-ACK.
- ACK finales y conexiones completadas.
- Retransmisiones y conexiones incompletas.
- Direcciones de origen y destino, puertos y marcas de tiempo.
- Correlación con errores reportados por la aplicación y métricas del servidor.

## 5. Interpretación prudente

| Observación | Interpretación |
| --- | --- |
| Muchas solicitudes SYN | Puede ser actividad normal o anómala; requiere contexto |
| Conexiones que no completan el saludo | Puede justificar una revisión adicional |
| Retransmisiones | Pueden deberse a pérdida, congestión u otros problemas |
| Errores de tiempo de espera | No prueban por sí solos un SYN Flood |

Para confirmar una causa sería necesario correlacionar la captura con métricas del servidor, estado de la cola de conexiones, registros de red y una línea de tiempo. Una captura aislada no siempre permite atribuir el problema a un ataque.

## 6. Recomendaciones generales

- Comparar el tráfico con una línea base.
- Revisar flujos TCP completos y retransmisiones.
- Correlacionar la captura con registros del firewall y del servidor.
- Evaluar controles como SYN cookies y límites de tasa según la plataforma.
- Conservar la evidencia y documentar el método de análisis.

## 7. Aprendizajes

- Funcionamiento del saludo de tres vías TCP.
- Lectura de indicadores TCP en Wireshark.
- Identificación de conexiones incompletas.
- Diferencia entre observación, hipótesis y conclusión confirmada.
- Importancia de combinar distintas fuentes de evidencia.

## 8. Conclusión

Este ejercicio académico ayuda a reconocer patrones TCP que pueden requerir investigación. La identificación de un posible SYN Flood debe apoyarse en evidencias adicionales y no únicamente en un número elevado de paquetes SYN.

**Nota académica:** El escenario es ficticio y se utiliza con fines educativos dentro del proceso de formación en Coursera. No representa un ataque real investigado ni una respuesta en producción.

[⬅️ Volver al portafolio](./README.md)
