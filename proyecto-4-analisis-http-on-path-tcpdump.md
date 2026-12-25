# 🌐 Proyecto académico 4: Análisis de tráfico HTTP y riesgo On-Path con tcpdump

**Formación:** Certificado Profesional de Ciberseguridad de Google — Coursera  
**Tipo de actividad:** Ejercicio académico de análisis de tráfico  
**Herramienta estudiada:** tcpdump

## 1. Objetivo

Estudiar cómo se identifican consultas DNS y conexiones HTTP en una captura de red, y comprender los riesgos de transmitir información sin cifrado y el concepto de ataque On-Path.

## 2. Escenario ficticio

El ejercicio plantea tráfico web de ejemplo hacia dominios de una organización imaginaria. Se propone revisar consultas DNS y conexiones TCP para comprender qué información puede quedar expuesta cuando se utiliza HTTP sin TLS.

Las direcciones de documentación, como \`192.0.2.0/24\` y \`203.0.113.0/24\`, son rangos reservados para ejemplos y no representan sistemas públicos maliciosos.

## 3. Conceptos principales

- **DNS:** traduce nombres de dominio a direcciones IP.
- **TCP:** proporciona transporte orientado a conexión.
- **HTTP:** sin TLS, no cifra los datos de aplicación.
- **HTTPS:** utiliza TLS para proteger la confidencialidad e integridad de la comunicación.
- **On-Path:** situación en la que un tercero puede observar o intentar alterar comunicaciones que atraviesan el camino de red.

## 4. Elementos que se revisarían con tcpdump

- Consultas y respuestas DNS.
- Establecimiento de conexiones TCP.
- Puerto de destino y direcciones involucradas.
- Solicitudes HTTP visibles, si el tráfico no está cifrado.
- Respuestas HTTP y encabezados de redirección, cuando estén presentes.

## 5. Interpretación de observaciones

| Observación | Qué permite afirmar |
| --- | --- |
| Consulta DNS | El equipo solicitó resolver un nombre |
| Conexión al puerto 80 | Se intentó o estableció una conexión HTTP convencional |
| Solicitud HTTP legible | El contenido observado no está protegido por TLS |
| Cambio de dominio | Debe investigarse; no confirma por sí solo una redirección maliciosa |

Para afirmar que ocurrió una redirección deben revisarse la respuesta HTTP y encabezados como \`Location\`. Para atribuir una manipulación a un actor On-Path se necesitarían evidencias adicionales, por ejemplo registros del endpoint, respuestas DNS comparables y capturas de distintos puntos de la comunicación.

## 6. Medidas de mitigación recomendadas

- Utilizar HTTPS con TLS correctamente configurado.
- Redirigir HTTP a HTTPS cuando corresponda.
- Considerar HSTS en sitios compatibles.
- Validar certificados y atender las advertencias del navegador.
- Revisar resoluciones DNS inesperadas.
- Conservar capturas y registros relevantes para una investigación reproducible.

## 7. Aprendizajes

- Diferencias entre DNS, TCP, HTTP y HTTPS.
- Identificación de tráfico web en capturas.
- Riesgos de transmitir información sin cifrado.
- Concepto de ataque On-Path.
- Importancia de no confundir una observación con una conclusión de ataque confirmado.

## 8. Conclusión

El ejercicio permite comprender por qué el cifrado HTTPS es importante y qué elementos pueden revisarse en una captura de tráfico. Observar HTTP sin cifrar demuestra exposición potencial, pero no confirma por sí solo que haya ocurrido un ataque On-Path.

**Nota académica:** El escenario es ficticio y forma parte de la documentación de aprendizaje relacionada con Coursera. No describe una investigación de tráfico de una organización real.

[⬅️ Volver al portafolio](./README.md)
