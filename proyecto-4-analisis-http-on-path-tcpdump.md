# 🌐 Proyecto académico 4 — Tráfico HTTP y riesgo On-Path

**Formación:** Certificado Profesional de Ciberseguridad de Google — Coursera (en curso)  
**Tipo:** Ejercicio académico de análisis conceptual  
**Herramienta estudiada:** tcpdump  
**Estado:** Guía documental; no se adjunta una captura de tráfico ejecutada.

## 1. Objetivo

Estudiar cómo se relacionan DNS, TCP y HTTP, y comprender los riesgos de transmitir información sin cifrado y el concepto de un posible ataque On-Path.

## 2. Escenario hipotético

El ejercicio plantea tráfico web de ejemplo hacia dominios de una organización imaginaria. Se propone estudiar qué información podría observarse en tráfico HTTP sin TLS y qué datos adicionales serían necesarios para investigar una posible manipulación de comunicaciones.

Las direcciones de documentación, como `192.0.2.0/24` y `203.0.113.0/24`, están reservadas para ejemplos y no representan sistemas públicos maliciosos.

## 3. Conceptos principales

- **DNS:** permite resolver nombres de dominio a direcciones IP.
- **TCP:** proporciona transporte orientado a conexión.
- **HTTP:** cuando se utiliza sin TLS, no cifra el contenido de aplicación.
- **HTTPS:** utiliza TLS para proteger la confidencialidad e integridad de la comunicación.
- **On-Path:** describe una situación en la que un tercero situado en el camino de comunicación puede observar o intentar alterar el tráfico.

## 4. Elementos que se estudiarían con tcpdump

- Consultas y respuestas DNS.
- Establecimiento de conexiones TCP.
- Direcciones y puertos involucrados.
- Solicitudes HTTP que puedan leerse cuando el tráfico no está cifrado.
- Respuestas HTTP y encabezados relevantes, como `Location`, cuando estén presentes.

## 5. Interpretación de observaciones

| Observación posible | Qué permite afirmar |
| --- | --- |
| Consulta DNS | El equipo solicitó resolver un nombre |
| Tráfico dirigido al puerto 80 | Se observó o intentó una comunicación HTTP convencional |
| Solicitud HTTP legible | El contenido observado no está protegido por TLS |
| Cambio de dominio | Es un dato que requiere contexto; no confirma una redirección maliciosa |

Para afirmar que ocurrió una redirección deben revisarse la respuesta HTTP y encabezados como `Location`. Para atribuir una manipulación a un actor On-Path se necesitarían evidencias adicionales, como registros del endpoint, respuestas DNS comparables y capturas de distintos puntos de la comunicación.

## 6. Medidas de protección recomendadas

- Utilizar HTTPS con TLS correctamente configurado.
- Redirigir HTTP a HTTPS cuando corresponda.
- Considerar HSTS en sitios compatibles.
- Validar certificados y atender las advertencias del navegador.
- Investigar resoluciones DNS inesperadas.
- Conservar registros relevantes siguiendo procedimientos adecuados.

## 7. Aprendizajes

- Diferencias entre DNS, TCP, HTTP y HTTPS.
- Qué información puede quedar expuesta en tráfico HTTP sin cifrar.
- Concepto general de ataque On-Path.
- Diferencia entre una observación de red y una conclusión de incidente.
- Importancia de reunir evidencias antes de atribuir una manipulación.

## 8. Conclusión

El ejercicio ayuda a comprender la importancia del cifrado HTTPS y los elementos que podrían estudiarse en una captura de red. Observar tráfico HTTP sin cifrar demuestra una exposición potencial, pero no confirma por sí solo que haya ocurrido un ataque On-Path.

**Nota académica:** Escenario hipotético elaborado con fines educativos en el contexto de Coursera. No describe una investigación de tráfico de una organización real.

[⬅️ Volver al portafolio](./README.md)
