# 🌐 Proyecto académico 1 — Diseño conceptual y segmentación segura de una LAN

**Formación:** Certificado Profesional de Ciberseguridad de Google — Coursera (en curso)  
**Tipo:** Ejercicio académico de diseño conceptual  
**Área:** Redes y seguridad de redes  
**Estado:** Propuesta documental; no implementada en una red real.

## 1. Objetivo

Proponer una arquitectura básica de red de área local (LAN) que separe los recursos según su función y reduzca comunicaciones innecesarias mediante segmentación, filtrado y controles de acceso.

## 2. Escenario hipotético

Se considera una organización ficticia con estaciones de trabajo, personal administrativo, servidores internos, infraestructura de administración y una red inalámbrica para visitantes.

El escenario se utiliza únicamente para explicar conceptos. No representa una organización real ni una infraestructura que haya configurado o auditado.

## 3. Componentes considerados

- Router perimetral para la conexión con otras redes.
- Firewall para controlar el tráfico entrante, saliente y entre segmentos.
- Switch administrable con soporte para VLAN.
- Estaciones de trabajo y recursos administrativos.
- Servidores internos.
- Red inalámbrica de invitados separada de los recursos corporativos.
- Segmento de administración de infraestructura.

## 4. Propuesta de segmentación

| Segmento | Uso propuesto | Control recomendado |
| --- | --- | --- |
| VLAN 10 | Administración | Acceso solo a usuarios y servicios autorizados |
| VLAN 20 | Estaciones de trabajo | Permitir únicamente los servicios necesarios |
| VLAN 30 | Servidores | Reglas específicas desde redes autorizadas |
| VLAN 40 | Invitados | Acceso a Internet sin acceso a la LAN interna |
| VLAN 99 | Administración de infraestructura | Acceso restringido y autenticado |

Los identificadores son ilustrativos. No corresponden a una configuración desplegada.

## 5. Controles de seguridad propuestos

### Firewall y filtrado
- Aplicar denegación por defecto cuando sea viable.
- Permitir únicamente los puertos y servicios necesarios.
- Documentar el propósito de cada regla y revisarla periódicamente.

### Segmentación
- Separar usuarios, servidores, invitados y administración.
- Controlar el tráfico entre VLAN mediante reglas de firewall o listas de control de acceso (ACL).
- Evitar que la red de invitados alcance recursos internos.

### Acceso inalámbrico
- Utilizar WPA2-AES o WPA3, según compatibilidad.
- Mantener una red de invitados independiente.
- Cambiar credenciales predeterminadas y deshabilitar funciones innecesarias.

### Administración
- Restringir las interfaces administrativas a personal autorizado.
- Utilizar autenticación robusta.
- Mantener sistemas y firmware actualizados.
- Registrar eventos relevantes.

## 6. Análisis y consideraciones

La segmentación no sustituye al firewall ni garantiza por sí sola que una red sea segura. Es necesario definir qué comunicaciones necesita cada segmento, aplicar reglas coherentes y verificar que los controles funcionen. Una implementación real también requeriría conocer el inventario, los servicios, los requisitos operativos y las políticas de la organización.

## 7. Aprendizajes

- Función de los componentes principales de una LAN.
- Propósito de VLAN, ACL y firewalls.
- Principios de mínimo privilegio y defensa en profundidad.
- Importancia de documentar los flujos de comunicación permitidos.

## 8. Conclusión

El diseño conceptual muestra cómo separar recursos por función y limitar el acceso entre segmentos. La propuesta sirve para estudiar fundamentos de seguridad de redes, pero no debe interpretarse como una implementación probada.

**Nota académica:** Actividad documental relacionada con el proceso de formación en Coursera. No constituye una auditoría, consultoría ni configuración realizada para una empresa.

[⬅️ Volver al portafolio](./README.md)
