# 🌐 Laboratorio 4: Análisis de tráfico HTTP y riesgo On-Path con tcpdump

🎓 **Tipo:** Proyecto académico  
📚 **Formación:** Certificado Profesional de Ciberseguridad de Google – Coursera  
🛠️ **Herramienta:** tcpdump  
🔐 **Área:** Protocolos y seguridad de redes

## 🎯 1. Objetivo

Estudiar el tráfico DNS, TCP y HTTP, y comprender los riesgos asociados a la transmisión de información sin cifrado y al posible ataque On-Path.

## 📝 2. Descripción del escenario

El ejercicio utiliza un escenario académico de navegación web para revisar cómo se relacionan las consultas DNS y las conexiones HTTP. También permite comprender qué información puede quedar expuesta cuando una comunicación no utiliza cifrado TLS.

## 📚 3. Protocolos y conceptos

- **DNS:** permite resolver nombres de dominio a direcciones IP.
- **TCP:** proporciona transporte orientado a conexión.
- **HTTP:** transmite datos de aplicación sin cifrado cuando no utiliza TLS.
- **HTTPS:** protege la comunicación HTTP mediante TLS.
- **On-Path:** situación en la que un tercero situado en el camino de comunicación puede observar o intentar modificar el tráfico.

## 🔍 4. Elementos de análisis con tcpdump

- Consultas y respuestas DNS.
- Conexiones TCP y puertos involucrados.
- Solicitudes HTTP.
- Respuestas del servidor y encabezados relevantes.
- Diferencias entre tráfico HTTP y HTTPS.

## 📊 5. Interpretación de observaciones

| Observación | Qué permite identificar |
| --- | --- |
| Consulta DNS | Solicitud de resolución de un nombre |
| Conexión al puerto 80 | Comunicación HTTP convencional |
| Solicitud HTTP legible | Información transmitida sin protección TLS |
| Cambio de dominio | Elemento que requiere contexto adicional |

Para estudiar una posible redirección se pueden revisar códigos de respuesta HTTP y encabezados como `Location`. Un cambio de dominio, por sí solo, no confirma una manipulación maliciosa.

## 🛡️ 6. Medidas de protección

- Utilizar HTTPS con TLS correctamente configurado.
- Redirigir HTTP a HTTPS cuando corresponda.
- Considerar HSTS en sitios compatibles.
- Revisar resoluciones DNS inesperadas.
- Validar los certificados del sitio web.
- Mantener actualizados los navegadores y sistemas.

## 🧠 7. Conocimientos adquiridos

- Diferencias entre DNS, TCP, HTTP y HTTPS.
- Identificación de conexiones y solicitudes web.
- Información que puede exponerse en tráfico sin cifrar.
- Concepto de ataque On-Path.
- Importancia de revisar evidencias antes de llegar a una conclusión.

## 📌 8. Conclusión

Este laboratorio permitió comprender la relación entre los protocolos utilizados durante la navegación web y los riesgos de transmitir información sin cifrado. También permitió estudiar cómo herramientas como tcpdump pueden ayudar a observar el tráfico de red.

**Nota:** Ejercicio académico desarrollado en el contexto de la formación en Coursera.

---

[⬅️ Volver al portafolio principal](./README.md)
