# 🌐 Laboratorio 1: Diseño y segmentación segura de una red LAN

🎓 **Tipo:** Proyecto académico  
📚 **Formación:** Certificado Profesional de Ciberseguridad de Google – Coursera  
🔐 **Área:** Redes y seguridad de redes

## 🎯 1. Objetivo

Diseñar una propuesta de red de área local (LAN) que permita organizar los dispositivos y recursos de una organización, incorporando medidas de seguridad como segmentación, filtrado de tráfico y mínimo privilegio.

## 📝 2. Descripción del escenario

El ejercicio plantea una organización ficticia que cuenta con estaciones de trabajo, servidores, equipos administrativos y una red inalámbrica para visitantes.

A partir de este escenario se identifican los componentes principales de una infraestructura LAN y se consideran controles que pueden ayudar a proteger los recursos internos.

### Componentes considerados

- 🌐 Router para la conexión con otras redes.
- 🧱 Firewall para controlar el tráfico.
- 🔀 Switch administrable con soporte para VLAN.
- 📶 Punto de acceso inalámbrico.
- 🖥️ Servidores y estaciones de trabajo.
- 🔐 Segmento de administración de infraestructura.

## 🔀 3. Propuesta de segmentación

| Segmento | Uso propuesto | Control recomendado |
| --- | --- | --- |
| VLAN 10 | Administración | Acceso limitado a usuarios autorizados |
| VLAN 20 | Estaciones de trabajo | Acceso a servicios necesarios |
| VLAN 30 | Servidores | Reglas específicas de comunicación |
| VLAN 40 | Invitados | Acceso a Internet separado de la LAN |
| VLAN 99 | Administración de red | Acceso restringido |

Los identificadores de VLAN son ejemplos para organizar el diseño.

## 🔐 4. Controles de seguridad considerados

### Filtrado perimetral
- Definir reglas de firewall según los servicios necesarios.
- Limitar las comunicaciones entre segmentos.
- Revisar periódicamente las reglas de acceso.

### Segmentación de redes
- Separar estaciones de trabajo, servidores, invitados y administración.
- Utilizar VLAN y listas de control de acceso (ACL).
- Evitar que la red de invitados acceda a recursos internos.

### Seguridad inalámbrica
- Utilizar WPA2-AES o WPA3, según la compatibilidad.
- Mantener separada la red de visitantes.
- Evitar configuraciones y credenciales predeterminadas.

### Administración segura
- Restringir el acceso a interfaces administrativas.
- Utilizar autenticación robusta.
- Mantener actualizados los dispositivos de red.

## 🛡️ 5. Recomendaciones

- Aplicar el principio de mínimo privilegio.
- Permitir únicamente las comunicaciones necesarias.
- Mantener inventario de dispositivos y servicios.
- Documentar las reglas de firewall y ACL.
- Revisar los accesos y registros de actividad.

## 🧠 6. Conocimientos adquiridos

- Componentes y arquitectura de una red LAN.
- Segmentación mediante VLAN.
- Funcionamiento general de firewalls y ACL.
- Seguridad de redes inalámbricas.
- Defensa en profundidad y mínimo privilegio.

## 📌 7. Conclusión

Este proyecto permitió estudiar cómo organizar una red LAN considerando la seguridad desde su diseño. La segmentación y el filtrado de tráfico ayudan a limitar las comunicaciones innecesarias y a proteger los recursos internos.

**Nota:** Propuesta conceptual desarrollada con fines académicos como parte de la formación en Coursera.

---

[⬅️ Volver al portafolio principal](./README.md)
