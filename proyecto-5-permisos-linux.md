# 💻 Proyecto académico 5: Auditoría de permisos de archivos y directorios en Linux

**Formación:** Certificado Profesional de Ciberseguridad de Google — Coursera  
**Tipo de actividad:** Práctica académica en entorno Linux de ejemplo  
**Herramientas:** Terminal Bash y \`chmod\`

## 1. Objetivo

Aprender a inspeccionar e interpretar permisos de archivos y directorios en Linux, y comprender cómo modificarlos para aplicar el principio de mínimo privilegio.

## 2. Escenario simulado

Se plantea un entorno Linux académico con usuarios, grupos y archivos de ejemplo. Los nombres de usuario y las rutas que aparecen en este documento son ilustrativos y no corresponden a sistemas de una empresa real.

## 3. Inspección de permisos

Los comandos siguientes permiten navegar al directorio de práctica y mostrar sus archivos:

\`\`\`bash
cd /home/usuario/proyectos
ls -l
ls -la
\`\`\`

\`ls -l\` muestra información detallada de los elementos y \`ls -la\` incluye también los archivos ocultos.

## 4. Cómo interpretar los permisos

Ejemplo de cadena: \`-rwxr-x---\`

- El primer carácter indica el tipo de elemento.
- Los siguientes tres caracteres corresponden al propietario.
- Los tres siguientes corresponden al grupo.
- Los últimos tres corresponden a otros usuarios.

Los permisos básicos son:

- \`r\`: lectura.
- \`w\`: escritura.
- \`x\`: ejecución.

En directorios, \`x\` permite atravesar el directorio; \`r\` permite listar su contenido y \`w\` permite modificar entradas, normalmente junto con \`x\`.

## 5. Modificación de permisos con chmod

La notación simbólica de \`chmod\` permite agregar o retirar permisos. Ejemplos didácticos:

\`\`\`bash
chmod o-w archivo_ejemplo.txt
chmod g-w informe_ejemplo.txt
chmod o-r datos_ejemplo.txt
ls -l
\`\`\`

- \`u\`: propietario.
- \`g\`: grupo.
- \`o\`: otros usuarios.
- \`-\`: retirar el permiso indicado.

Después de cada cambio se debe revisar la salida de \`ls -l\` para verificar el estado final.

### Archivos ocultos

Los archivos cuyo nombre comienza con punto se muestran mediante \`ls -la\`. Un ejemplo de modificación sería:

\`\`\`bash
chmod u-w,g-w,o-r .archivo_oculto.txt
ls -la
\`\`\`

### Directorios

Para retirar permisos de ejecución al grupo y a otros usuarios en un directorio de ejemplo:

\`\`\`bash
chmod g-x,o-x carpeta_ejemplo
ls -ld carpeta_ejemplo
\`\`\`

\`ls -ld\` muestra los permisos del directorio en sí, en lugar de listar su contenido.

## 6. Buenas prácticas

- Evitar permisos más amplios de lo necesario.
- Revisar propietario y grupo antes de cambiar permisos.
- Comprender el efecto de \`x\` en directorios.
- Verificar cada modificación.
- No aplicar comandos recursivos sin revisar previamente su alcance.

## 7. Aprendizajes

- Uso de \`ls -l\` y \`ls -la\`.
- Interpretación de permisos de propietario, grupo y otros.
- Modificación de permisos con \`chmod\`.
- Diferencias entre permisos de archivos y directorios.
- Aplicación del principio de mínimo privilegio.

## 8. Conclusión

La práctica permite entender cómo Linux controla el acceso a archivos y directorios. La revisión cuidadosa de permisos y la verificación posterior ayudan a reducir accesos innecesarios.

**Nota académica:** Los comandos y rutas se presentan como ejemplos de aprendizaje asociados a la formación en Coursera. No se afirma haber auditado sistemas reales ni haber modificado equipos de una organización.

[⬅️ Volver al portafolio](./README.md)
