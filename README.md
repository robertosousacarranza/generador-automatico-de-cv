# 📄 Generador Automático de CV (Bilingüe)

¡Escribe tu CV una vez y compílalo en Inglés y Español automáticamente en la nube!

Esta plantilla utiliza **LaTeX** y **GitHub Actions** para que no tengas que instalar nada en tu computadora. Solo editas el texto y GitHub te entregará los PDFs limpios y con un diseño profesional.

## 🚀 ¿Cómo usar esta plantilla?

**1. Crea tu propia copia**
Haz clic en el botón verde **"Use this template"** (arriba a la derecha) para crear una copia de este repositorio en tu cuenta de GitHub.

**2. Edita tu información**
Dentro de la carpeta 'sections/' haz click en el archivo que quieras modificar (por ejemplo, 'projects.tex'). Aquí es donde escribirás todo tu currículum.
Para que el sistema funcione en ambos idiomas, usa el siguiente comando mágico en cada frase o sección que necesite traducción:

`\lang{Texto en Inglés}{Texto en Español}`

_Ejemplo:_ `\section{\lang{Professional Summary}{Resumen Profesional}}`

**3. Oculta o mueve secciones (Opcional)**
Si quieres cambiar el orden de tu CV (por ejemplo, poner la Educación arriba de la Experiencia) o quieres ocultar alguna sección, simplemente abre el archivo `cv_main.tex` y cambia de orden o borra la línea que dice `\input{sections/...}` correspondiente.

**4. Genera tus PDFs (La Magia)**
Cuando tu CV esté listo, sigue estos pasos para generar los PDFs:

1. Ve a la sección **"Releases"** (en la columna derecha de tu repositorio).
2. Haz clic en **"Draft a new release"**.
3. En **"Choose a tag"**, escribe el nombre de tu versión (por ejemplo, `v1.0`) y selecciona **"Create new tag: v1.0 on publish"**.
4. Ponle un título y haz clic en el botón verde **"Publish release"**.

¡Listo! Espera un par de minutos, recarga la página y verás tus archivos `cv_en.pdf` y `cv_es.pdf` listos para descargar.
