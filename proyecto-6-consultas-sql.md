# 🗄️ Proyecto académico 6: Filtrado de registros de seguridad y empleados con SQL

**Formación:** Certificado Profesional de Ciberseguridad de Google — Coursera  
**Tipo de actividad:** Ejercicio académico guiado  
**Tecnología:** SQL

> **Aviso:** Las tablas, empleados, fechas y registros de este ejercicio son ficticios o pertenecen a un conjunto de datos de práctica. No representan información real de una organización.

## 1. Objetivo

Practicar consultas SQL para filtrar registros de intentos de inicio de sesión y datos de empleados utilizando \`SELECT\`, \`WHERE\`, \`AND\`, \`OR\`, \`NOT\` y \`LIKE\`.

## 2. Consultas sobre registros de autenticación

Los ejemplos suponen una tabla llamada \`log_in_attempts\`.

### Intentos fallidos después del horario indicado

\`\`\`sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00' AND success = 0;
\`\`\`

La consulta combina dos condiciones: hora posterior a las 18:00 e intento no exitoso. La interpretación de \`success = 0\` depende del esquema de la tabla de práctica.

### Intentos en dos fechas específicas

\`\`\`sql
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-08'
   OR login_date = '2022-05-09';
\`\`\`

\`OR\` permite incluir filas que coincidan con cualquiera de las dos fechas.

### Registros cuyo país no comienza con un prefijo

\`\`\`sql
SELECT *
FROM log_in_attempts
WHERE NOT country LIKE 'MEX%';
\`\`\`

\`LIKE\` busca patrones de texto y \`%\` representa cero o más caracteres. \`NOT\` invierte la condición.

## 3. Consultas sobre empleados

Los siguientes ejemplos utilizan una tabla ficticia llamada \`employees\`.

### Personal de Marketing en oficinas cuyo nombre comienza con East

\`\`\`sql
SELECT *
FROM employees
WHERE department = 'Marketing'
  AND office LIKE 'East%';
\`\`\`

### Personal de Finanzas o Ventas

\`\`\`sql
SELECT *
FROM employees
WHERE department = 'Finance'
   OR department = 'Sales';
\`\`\`

### Excluir al departamento de Tecnología de la Información

\`\`\`sql
SELECT *
FROM employees
WHERE NOT department = 'Information Technology';
\`\`\`

## 4. Resumen de operadores

| Operador | Función | Ejemplo de uso |
| --- | --- | --- |
| \`SELECT\` | Selecciona columnas o registros | Consultar una tabla |
| \`WHERE\` | Filtra filas según una condición | Buscar registros específicos |
| \`AND\` | Exige que se cumplan todas las condiciones | Hora y estado del intento |
| \`OR\` | Acepta cualquiera de las condiciones | Dos fechas o departamentos |
| \`NOT\` | Niega una condición | Excluir un departamento |
| \`LIKE\` | Busca coincidencias con patrones | Prefijos de país u oficina |
| \`%\` | Representa cero o más caracteres | \`East%\` |

## 5. Consideraciones de análisis

- Confirmar los nombres y tipos de columnas antes de ejecutar consultas.
- Verificar cómo representa la tabla los intentos exitosos y fallidos.
- Revisar formatos de fecha y hora.
- Tener en cuenta valores nulos y diferencias de mayúsculas/minúsculas según el motor SQL.
- No interpretar un resultado filtrado como prueba de actividad maliciosa sin contexto adicional.

## 6. Aprendizajes

- Consultar datos mediante \`SELECT\`.
- Filtrar información con \`WHERE\`.
- Combinar condiciones con \`AND\` y \`OR\`.
- Excluir registros con \`NOT\`.
- Buscar patrones con \`LIKE\` y \`%\`.
- Utilizar SQL para explorar conjuntos de datos relacionados con seguridad.

## 7. Conclusión

Este ejercicio permite practicar consultas que ayudan a localizar información relevante dentro de conjuntos de datos. SQL es una habilidad útil para revisar registros, siempre teniendo en cuenta el esquema, el contexto y las limitaciones de los datos.

**Nota académica:** Este documento describe una práctica con datos ficticios o de laboratorio vinculada a la formación en Coursera. No se afirma haber analizado registros reales de empleados ni de una empresa.

[⬅️ Volver al portafolio](./README.md)
