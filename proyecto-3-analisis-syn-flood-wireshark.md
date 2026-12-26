# 🔎 Proyecto académico 3 — Fundamentos de análisis TCP y posible SYN Flood

**Formación:** Certificado Profesional de Ciberseguridad de Google — Coursera (en curso)  
**Tipo:** Ejercicio académico de análisis conceptual  
**Herramienta estudiada:** Wireshark  
**Estado:** Guía de análisis; no se adjunta una captura de tráfico ejecutada.

## 1. Objetivo

Comprender el establecimiento de conexiones TCP y estudiar qué patrones podrían justificar una investigación sobre un posible SYN Flood.

## 2. Escenario hipotético

El caso plantea que el sitio web de una organización imaginaria presenta tiempos de espera. Se propone examinar una captura de tráfico de laboratorio para comprender cómo identificar solicitudes TCP SYN y determinar si las conexiones completan el proceso de establecimiento.

Las direcciones de documentación, como `192.0.2.0/24` y `203.0.113.0/24`, están reservadas para ejemplos y no deben interpretarse como indicadores de sistemas maliciosos reales.

## 3. Recordatorio: establecimiento de conexión TCP

El saludo de tres vías (*three-way handshake*) comprende:

1. **SYN:** el cliente solicita iniciar una conexión.
2. **SYN-ACK:** el servidor responde a la solicitud.
3. **ACK:** el cliente confirma la respuesta y se completa el establecimiento.

Un número inusual de solicitudes SYN que no completan el proceso puede justificar una revisión. Por sí solo, ese patrón no demuestra que exista un ataque.

## 4. Elementos que se estudiarían en Wireshark

- Paquetes con la bandera SYN.
- Respuestas SYN-ACK.
- ACK finales y conexiones completadas.
- Retransmisiones y conexiones incompletas.
- Direcciones de origen y destino, puertos y marcas de tiempo.
- Correlación con errores de aplicación y métricas del servidor.

## 5. Interpretación prudente

| Observación posible | Interpretación |
| --- | --- |
| Muchas solicitudes SYN | Puede ser actividad normal o anómala; requiere contexto |
| Conexiones que no completan el saludo | Puede justificar una revisión adicional |
| Retransmisiones | Pueden relacionarse con pérdida, congestión u otros problemas |
| Errores de tiempo de espera | No prueban por sí solos un SYN Flood |

Para evaluar la causa se necesitaría correlacionar la captura con métricas del servidor, estado de las conexiones, registros de red y una línea de tiempo. Una captura aislada puede ser insuficiente para atribuir el problema a un ataque.

## 6. Recomendaciones generales

- Comparar el tráfico con una línea base adecuada.
- Revisar el proceso completo de conexión TCP y las retransmisiones.
- Correlacionar la captura con registros del firewall y del servidor.
- Evaluar controles defensivos, como SYN cookies o límites de tasa, según la plataforma.
- Conservar la evidencia y documentar el método de análisis.

## 7. Aprendizajes

- Funcionamiento del saludo de tres vías TCP.
- Significado de las banderas TCP relevantes para el establecimiento de conexiones.
- Diferencia entre conexiones incompletas y un ataque confirmado.
- Importancia de combinar distintas fuentes de evidencia.

## 8. Conclusión

Este ejercicio académico permite estudiar patrones TCP que podrían requerir investigación. Una conclusión sobre un posible SYN Flood debe basarse en evidencias adicionales y no únicamente en un número elevado de paquetes SYN.

**Nota académica:** Escenario hipotético con fines educativos, relacionado con la formación en Coursera. No representa un ataque real investigado ni una respuesta en producción.

[⬅️ Volver al portafolio](./README.md)
