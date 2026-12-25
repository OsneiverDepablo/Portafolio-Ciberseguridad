# 🌐 Proyecto académico 1: Diseño y segmentación segura de una red LAN

**Formación:** Certificado Profesional de Ciberseguridad de Google — Coursera  
**Tipo de actividad:** Ejercicio académico de diseño conceptual  
**Área:** Seguridad de redes

## 1. Objetivo

Proponer el diseño conceptual de una red de área local (LAN) que reduzca la exposición de los equipos y servicios mediante segmentación, filtrado del tráfico y controles de acceso.

## 2. Escenario ficticio

Se plantea una organización hipotética con estaciones de trabajo, personal administrativo, servidores internos y una red inalámbrica para visitantes. El objetivo es organizar estos recursos en segmentos separados y limitar las comunicaciones a lo estrictamente necesario.

Este escenario es inventado para fines de aprendizaje. No corresponde a una red real ni a un diseño implementado para una empresa.

## 3. Componentes considerados

- Conexión a Internet y router perimetral.
- Firewall para controlar el tráfico entrante y saliente.
- Switch administrable con soporte para VLAN.
- Segmento de usuarios y estaciones de trabajo.
- Segmento separado para servidores.
- Red inalámbrica de invitados aislada de los recursos internos.
- Punto de administración restringido a personal autorizado.

## 4. Propuesta de segmentación

| Segmento | Uso previsto | Control recomendado |
| --- | --- | --- |
| VLAN 10 | Administración | Acceso limitado a usuarios autorizados |
| VLAN 20 | Estaciones de trabajo | Acceso solo a servicios necesarios |
| VLAN 30 | Servidores | Reglas específicas desde redes autorizadas |
| VLAN 40 | Invitados | Salida a Internet sin acceso a la LAN interna |
| VLAN 99 | Administración de infraestructura | Acceso restringido y autenticado |

Los identificadores y segmentos son una propuesta didáctica, no una configuración existente.

## 5. Controles de seguridad propuestos

### Firewall y filtrado
- Aplicar una política de denegación por defecto.
- Permitir únicamente los puertos y servicios requeridos.
- Revisar y documentar periódicamente las reglas.

### Segmentación
- Separar usuarios, servidores, invitados y administración.
- Controlar el tráfico entre VLAN mediante reglas de firewall o ACL.
- Evitar que la red de invitados alcance recursos internos.

### Acceso inalámbrico
- Utilizar WPA2-AES o WPA3, según compatibilidad.
- Mantener una red de invitados independiente.
- Cambiar credenciales predeterminadas y deshabilitar funciones inseguras.

### Administración
- Limitar el acceso administrativo.
- Utilizar autenticación robusta.
- Mantener firmware y sistemas actualizados.
- Registrar eventos relevantes.

## 6. Aprendizajes

- Función de los principales componentes de una LAN.
- Importancia de separar redes según su función.
- Uso conceptual de VLAN, ACL y firewalls.
- Aplicación de defensa en profundidad y mínimo privilegio.
- Necesidad de documentar los flujos de comunicación permitidos.

## 7. Conclusión

El ejercicio permite comprender que la seguridad debe considerarse desde el diseño de la red. La segmentación y las reglas de acceso pueden reducir el movimiento no autorizado entre áreas y limitar el impacto de un problema de seguridad.

**Nota académica:** Este documento describe una propuesta conceptual ficticia asociada al proceso de formación en Coursera. No representa una implementación real ni una auditoría de infraestructura.

[⬅️ Volver al portafolio](./README.md)
