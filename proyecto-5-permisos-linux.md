# 💻 Laboratorio 5: Administración de permisos de archivos y directorios en Linux

🎓 **Tipo:** Proyecto académico  
📚 **Formación:** Certificado Profesional de Ciberseguridad de Google – Coursera  
🛠️ **Entorno:** Linux y terminal Bash  
🔐 **Área:** Administración y seguridad de sistemas

## 🎯 1. Objetivo

Estudiar cómo inspeccionar y modificar los permisos de archivos y directorios en Linux mediante comandos de Bash, aplicando el principio de mínimo privilegio.

## 📝 2. Descripción del escenario

El ejercicio considera un entorno Linux de práctica con archivos, directorios, usuarios y grupos. El propósito es comprender cómo se asignan los permisos y cómo pueden modificarse para limitar accesos innecesarios.

## 🔎 3. Inspección de permisos

Para consultar los archivos y directorios se utilizan comandos como:

```bash
ls -l
ls -la
```

- `ls -l`: muestra información detallada, incluidos permisos, propietario y grupo.
- `ls -la`: incluye también los archivos ocultos.

## 📚 4. Interpretación de permisos

Ejemplo: `-rwxr-x---`

- **Propietario:** permisos de lectura, escritura y ejecución.
- **Grupo:** permisos de lectura y ejecución.
- **Otros usuarios:** no tienen permisos.

Permisos básicos:

- `r`: lectura.
- `w`: escritura.
- `x`: ejecución.

En los directorios, el permiso `x` permite acceder o atravesar el directorio, mientras que `r` permite listar su contenido.

## ⚙️ 5. Modificación de permisos con chmod

La herramienta `chmod` permite modificar los permisos de archivos y directorios.

Ejemplos de comandos utilizados en ejercicios de práctica:

```bash
chmod o-w archivo_ejemplo.txt
chmod g-w informe_ejemplo.txt
chmod o-r datos_ejemplo.txt
ls -l
```

También se puede trabajar con archivos ocultos:

```bash
ls -la
chmod u-w,g-w,o-r .archivo_ejemplo.txt
```

Para consultar los permisos de un directorio:

```bash
ls -ld carpeta_ejemplo
```

Después de realizar modificaciones es importante revisar nuevamente los permisos para comprobar los cambios.

## 🛡️ 6. Buenas prácticas

- Revisar el propietario y grupo de cada archivo.
- Evitar permisos más amplios de lo necesario.
- Aplicar el principio de mínimo privilegio.
- Comprender el efecto de los permisos en archivos y directorios.
- Verificar los cambios después de utilizar chmod.

## 🧠 7. Conocimientos adquiridos

- Uso de comandos básicos de Bash.
- Inspección de archivos con ls.
- Interpretación de permisos de Linux.
- Administración de accesos mediante chmod.
- Aplicación del principio de mínimo privilegio.

## 📌 8. Conclusión

Este laboratorio permitió estudiar la administración de permisos en Linux y comprender cómo los controles de acceso ayudan a proteger archivos y directorios. El uso adecuado de ls y chmod facilita la revisión y gestión de permisos en un sistema.

**Nota:** Actividad académica relacionada con el Certificado Profesional de Ciberseguridad de Google en Coursera.

---

[⬅️ Volver al portafolio principal](./README.md)
