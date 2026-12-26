# 🗄️ Proyecto académico 6 — Consultas SQL sobre registros de práctica

**Formación:** Certificado Profesional de Ciberseguridad de Google — Coursera (en curso)  
**Tipo:** Ejercicio académico guiado  
**Tecnología estudiada:** SQL  
**Estado:** Consultas de ejemplo sobre tablas y datos ficticios; no se afirma haber consultado bases de datos empresariales.

> [!IMPORTANT]
> Los nombres de tablas, empleados, fechas y registros son ilustrativos o pertenecen a conjuntos de datos de práctica. No representan información real de una organización.

## 1. Objetivo

Estudiar cómo utilizar consultas SQL para filtrar registros de intentos de inicio de sesión y datos de empleados mediante `SELECT`, `WHERE`, `AND`, `OR`, `NOT` y `LIKE`.

## 2. Consultas sobre registros de autenticación

Los ejemplos suponen una tabla de práctica llamada `log_in_attempts`.

### Intentos fallidos después de una hora determinada

```sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00' AND success = 0;
```

La consulta combina dos condiciones: hora posterior a las 18:00 e intento no exitoso. La interpretación de `success = 0` depende de cómo esté definido el campo en la tabla utilizada.

### Intentos en dos fechas específicas

```sql
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-08'
   OR login_date = '2022-05-09';
```

`OR` permite incluir filas que coincidan con cualquiera de las fechas indicadas.

### Registros cuyo país no comienza con un prefijo

```sql
SELECT *
FROM log_in_attempts
WHERE NOT country LIKE 'MEX%';
```

`LIKE` permite buscar patrones de texto y `%` representa cero o más caracteres. `NOT` invierte la condición.

## 3. Consultas sobre empleados ficticios

Los siguientes ejemplos utilizan una tabla ilustrativa llamada `employees`.

### Personal de Marketing en oficinas cuyo nombre comienza con East

```sql
SELECT *
FROM employees
WHERE department = 'Marketing'
  AND office LIKE 'East%';
```

### Personal de Finanzas o Ventas

```sql
SELECT *
FROM employees
WHERE department = 'Finance'
   OR department = 'Sales';
```

### Excluir al departamento de Tecnología de la Información

```sql
SELECT *
FROM employees
WHERE NOT department = 'Information Technology';
```

## 4. Resumen de operadores

| Operador | Función | Ejemplo de uso |
| --- | --- | --- |
| `SELECT` | Selecciona columnas o registros | Consultar una tabla |
| `WHERE` | Filtra filas según una condición | Buscar registros específicos |
| `AND` | Exige que se cumplan todas las condiciones | Hora y estado del intento |
| `OR` | Acepta cualquiera de las condiciones | Dos fechas o departamentos |
| `NOT` | Niega una condición | Excluir un departamento |
| `LIKE` | Busca coincidencias con patrones | Prefijos de país u oficina |
| `%` | Representa cero o más caracteres | `East%` |

## 5. Consideraciones para interpretar resultados

- Confirmar los nombres y tipos de columnas antes de ejecutar una consulta.
- Verificar cómo se representan los intentos exitosos y fallidos.
- Revisar los formatos de fecha y hora.
- Tener en cuenta valores nulos y diferencias de mayúsculas/minúsculas según el motor SQL.
- No interpretar un resultado filtrado como prueba de actividad maliciosa sin contexto adicional.

## 6. Aprendizajes

- Consultar información mediante `SELECT`.
- Filtrar filas con `WHERE`.
- Combinar condiciones con `AND` y `OR`.
- Excluir registros con `NOT`.
- Buscar patrones con `LIKE` y el comodín `%`.
- Comprender por qué el esquema y el contexto de los datos importan en un análisis.

## 7. Conclusión

La actividad permite estudiar consultas que ayudan a localizar información relevante dentro de conjuntos de datos. SQL es una herramienta útil para explorar registros, siempre teniendo en cuenta el esquema, el contexto y las limitaciones de los datos.

**Nota académica:** Este documento presenta ejemplos educativos con tablas y datos ficticios, relacionados con la formación en Coursera. No afirma que se hayan analizado registros reales de empleados ni de una empresa.

[⬅️ Volver al portafolio](./README.md)
