# 🔎 Laboratorio 3: Análisis de tráfico TCP y posible SYN Flood con Wireshark

🎓 **Tipo:** Proyecto académico  
📚 **Formación:** Certificado Profesional de Ciberseguridad de Google – Coursera  
🛠️ **Herramienta:** Wireshark  
🔐 **Área:** Análisis de tráfico de red

## 🎯 1. Objetivo

Estudiar el establecimiento de conexiones TCP y reconocer patrones de tráfico que podrían estar relacionados con un posible SYN Flood.

## 📝 2. Descripción del escenario

El ejercicio plantea un escenario de laboratorio en el que un servicio web presenta tiempos de espera. Se revisan los conceptos necesarios para analizar solicitudes de conexión TCP y comprender qué elementos pueden llamar la atención durante una revisión de tráfico.

## 📚 3. Conceptos revisados: saludo de tres vías TCP

Una conexión TCP comienza habitualmente con tres pasos:

1. **SYN:** el cliente solicita iniciar una conexión.
2. **SYN-ACK:** el servidor responde a la solicitud.
3. **ACK:** el cliente confirma la respuesta y se completa el establecimiento.

La presencia de muchas solicitudes SYN que no completan el intercambio puede ser un indicador que merece revisión, aunque también puede tener otras causas.

## 🔍 4. Elementos de análisis en Wireshark

- Paquetes con la bandera SYN.
- Respuestas SYN-ACK.
- Paquetes ACK finales.
- Conexiones incompletas y retransmisiones.
- Direcciones IP y puertos de origen y destino.
- Marcas de tiempo y secuencia de los paquetes.

## 📊 5. Interpretación de posibles observaciones

| Elemento | Interpretación |
| --- | --- |
| Solicitudes SYN repetidas | Patrón que puede requerir una revisión adicional |
| Conexiones que no completan el saludo | Pueden indicar conexiones incompletas |
| Retransmisiones TCP | Pueden relacionarse con pérdida o congestión |
| Errores de tiempo de espera | Requieren correlación con otros registros |

Para comprender la causa de un problema es importante comparar la captura con métricas del servidor, registros de red y el comportamiento habitual del servicio.

## 🛡️ 6. Recomendaciones

- Revisar el intercambio TCP completo.
- Comparar el tráfico con una línea base.
- Correlacionar las observaciones con registros del servidor y firewall.
- Estudiar medidas defensivas como SYN cookies, según la plataforma.
- Documentar los elementos relevantes del análisis.

## 🧠 7. Conocimientos adquiridos

- Funcionamiento del saludo de tres vías TCP.
- Identificación de banderas TCP.
- Lectura de paquetes mediante Wireshark.
- Reconocimiento de conexiones incompletas.
- Diferencia entre un patrón sospechoso y un incidente confirmado.

## 📌 8. Conclusión

Este laboratorio permitió estudiar el proceso de establecimiento de conexiones TCP y los elementos que pueden revisarse al investigar un posible SYN Flood. El análisis de tráfico debe complementarse con información de otros sistemas para comprender correctamente lo ocurrido.

**Nota:** Ejercicio académico relacionado con la formación en Coursera.

---

[⬅️ Volver al portafolio principal](./README.md)
