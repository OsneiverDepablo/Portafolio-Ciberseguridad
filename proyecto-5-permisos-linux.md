# 💻 Proyecto académico 5 — Permisos de archivos y directorios en Linux

**Formación:** Certificado Profesional de Ciberseguridad de Google — Coursera (en curso)  
**Tipo:** Ejercicio académico guiado  
**Herramientas y comandos estudiados:** Terminal Bash, `ls` y `chmod`  
**Estado:** Ejemplos de comandos para un entorno de práctica; no se presentan como evidencia de una auditoría real.

## 1. Objetivo

Aprender a interpretar permisos de archivos y directorios en Linux y estudiar cómo modificarlos para aplicar el principio de mínimo privilegio.

## 2. Escenario de práctica ilustrativo

Se considera un entorno Linux de aprendizaje con usuarios, grupos y archivos de ejemplo. Los nombres y rutas son ilustrativos y no corresponden a sistemas de una empresa real.

## 3. Inspección de permisos

Los siguientes comandos son ejemplos para un directorio de práctica:

```bash
cd /home/usuario/proyectos
ls -l
ls -la
```

- `ls -l` muestra información detallada, incluidos permisos, propietario y grupo.
- `ls -la` incluye también los archivos ocultos.

La ruta debe existir en el entorno donde se realice el ejercicio; no debe asumirse que está presente en todos los sistemas.

## 4. Interpretación de permisos

Ejemplo de cadena: `-rwxr-x---`

- El primer carácter indica el tipo de elemento.
- Los siguientes tres caracteres corresponden al propietario.
- Los tres siguientes corresponden al grupo.
- Los últimos tres corresponden a otros usuarios.

Permisos básicos:

- `r`: lectura.
- `w`: escritura.
- `x`: ejecución.

En directorios, `x` permite atravesar el directorio; `r` permite listar su contenido y `w` permite modificar entradas, normalmente junto con `x`.

## 5. Ejemplos de modificación con chmod

La notación simbólica de `chmod` permite agregar o retirar permisos. Los siguientes comandos son ejemplos y deben probarse únicamente sobre archivos de práctica:

```bash
chmod o-w archivo_ejemplo.txt
chmod g-w informe_ejemplo.txt
chmod o-r datos_ejemplo.txt
ls -l
```

- `u`: propietario.
- `g`: grupo.
- `o`: otros usuarios.
- `-`: retirar el permiso indicado.

Después de cada cambio se puede consultar nuevamente `ls -l` para comprobar el estado de los permisos.

### Archivos ocultos

Los nombres que comienzan con punto se muestran con `ls -la`. Ejemplo:

```bash
chmod u-w,g-w,o-r .archivo_oculto.txt
ls -la
```

### Directorios

Ejemplo para retirar permisos de ejecución al grupo y a otros usuarios en un directorio de práctica:

```bash
chmod g-x,o-x carpeta_ejemplo
ls -ld carpeta_ejemplo
```

`ls -ld` muestra los permisos del directorio en sí. Retirar el permiso `x` puede impedir que esos usuarios atraviesen el directorio, por lo que se debe comprender el impacto antes de aplicar el cambio.

## 6. Buenas prácticas

- Revisar propietario y grupo antes de cambiar permisos.
- Evitar permisos más amplios de lo necesario.
- Comprender el efecto de `x` en directorios.
- Verificar los cambios después de cada comando.
- Probar primero en archivos y directorios de práctica.
- Evitar comandos recursivos sin revisar su alcance.

## 7. Aprendizajes

- Uso de `ls -l` y `ls -la`.
- Interpretación de permisos de propietario, grupo y otros.
- Modificación de permisos mediante `chmod`.
- Diferencias entre permisos de archivos y directorios.
- Aplicación del principio de mínimo privilegio.

## 8. Conclusión

La actividad permite estudiar cómo Linux controla el acceso a archivos y directorios. La revisión cuidadosa de permisos y la verificación posterior son prácticas importantes para reducir accesos innecesarios.

**Nota académica:** Los comandos y rutas se presentan como ejemplos educativos relacionados con la formación en Coursera. Este documento no afirma que se haya auditado un sistema real ni modificado equipos de una organización.

[⬅️ Volver al portafolio](./README.md)
