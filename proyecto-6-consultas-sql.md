# 🗄️ Laboratorio 6: Filtrado de registros de seguridad y empleados con SQL

🎓 **Tipo:** Proyecto académico guiado  
📚 **Formación:** Certificado Profesional de Ciberseguridad de Google – Coursera  
🛠️ **Tecnología:** SQL  
🔐 **Área:** Análisis y filtrado de datos

## 🎯 1. Objetivo

Practicar consultas SQL para filtrar registros de intentos de inicio de sesión y datos de empleados utilizando operadores lógicos y condiciones de búsqueda.

## 📝 2. Descripción del ejercicio

La actividad utiliza tablas de práctica llamadas `log_in_attempts` y `employees`. A través de diferentes consultas se estudia cómo localizar registros que cumplen determinadas condiciones.

Los datos y nombres de las tablas corresponden al ejercicio académico.

## 🔎 3. Consultas de registros de autenticación

### 1. Intentos fallidos después de las 18:00

```sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00' AND success = 0;
```

Esta consulta combina dos condiciones: la hora del intento y su estado.

### 2. Intentos registrados en dos fechas

```sql
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-08'
   OR login_date = '2022-05-09';
```

El operador `OR` permite incluir registros que coincidan con cualquiera de las fechas.

### 3. Filtrar registros por país

```sql
SELECT *
FROM log_in_attempts
WHERE NOT country LIKE 'MEX%';
```

La consulta utiliza `NOT` y `LIKE` para excluir los registros cuyo país comienza con el prefijo indicado.

## 👥 4. Consultas sobre empleados

### 4. Empleados de Marketing en oficinas cuyo nombre comienza con East

```sql
SELECT *
FROM employees
WHERE department = 'Marketing'
  AND office LIKE 'East%';
```

### 5. Empleados de Finanzas o Ventas

```sql
SELECT *
FROM employees
WHERE department = 'Finance'
   OR department = 'Sales';
```

### 6. Excluir empleados del departamento de Tecnología de la Información

```sql
SELECT *
FROM employees
WHERE NOT department = 'Information Technology';
```

## 📊 5. Operadores SQL utilizados

| Operador | Función |
| --- | --- |
| `SELECT` | Seleccionar datos de una tabla |
| `WHERE` | Filtrar registros |
| `AND` | Exigir que se cumplan varias condiciones |
| `OR` | Aceptar cualquiera de las condiciones |
| `NOT` | Excluir registros que cumplen una condición |
| `LIKE` | Buscar coincidencias con patrones |
| `%` | Representar cero o más caracteres |

## 🧠 6. Conocimientos adquiridos

- Consultas de datos con SELECT.
- Filtrado de registros con WHERE.
- Uso de operadores lógicos AND, OR y NOT.
- Búsqueda de patrones con LIKE.
- Aplicación de consultas SQL a registros de autenticación.
- Organización y revisión de información mediante filtros.

## 📌 7. Conclusión

Esta práctica permitió reforzar el uso de consultas SQL para localizar información específica dentro de conjuntos de datos. Los operadores lógicos y filtros facilitan la revisión de registros y son una base útil para tareas de análisis de información en ciberseguridad.

**Nota:** Ejercicio académico con datos de práctica, relacionado con la formación en Coursera.

---

[⬅️ Volver al portafolio principal](./README.md)
