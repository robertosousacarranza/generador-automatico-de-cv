# 📄 Generador Automático de CV Bilingüe v2.0

> **Escribe tu CV una vez. Obtén PDFs en Inglés y Español al instante. Sin instalar nada.**

[![Compilar CV](https://github.com/robertosousacarranza/generador-automatico-de-cv/actions/workflows/compile.yml/badge.svg)](https://github.com/robertosousacarranza/generador-automatico-de-cv/actions/workflows/compile.yml)

---

## 🎯 ¿Qué es esto?

Una **plantilla de CV profesional** en LaTeX que:

1. ✅ **Genera automáticamente** versiones en Inglés y Español
2. 🎨 **Diseño moderno** con Palatino (URWPalladioL) — la tipografía clásica de libros
3. 🚀 **Compila en la nube** via GitHub Actions — no necesitas instalar LaTeX
4. 📱 **Listo para ATS** — legible por sistemas de reclutamiento
5. 🎭 **Personalizable**: cambia colores, fuente, secciones

---

## 🚀 Cómo usar (30 segundos)

### 1. Crea tu copia personal

Haz clic en **"Use this template"** (el botón verde arriba a la derecha) para crear tu propio repositorio.

### 2. Edita tu información

Abre el archivo **`cv_main.tex`** y reemplaza los datos de ejemplo con los tuyos:

```latex
% Encuentra esta sección y edítala:
{\Huge\textbf{\color{textlight}\lang{Full Name}{Nombre Completo}}}  ← Cambia por tu nombre
{\small\color{accentlt}\lang{Professional Title}{Título Profesional}}  ← Cambia por tu título
```

Para los textos bilingües usa el comando mágico:

```latex
% Formato:
\lang{Texto en Inglés}{Texto en Español}

% Ejemplo real:
\lang{Data Scientist}{Científico de Datos}
```

### 3. ¡Listo! Los PDFs se generan solos

Cada vez que hagas `git push`, **GitHub Actions compila automáticamente** tu CV y genera:

- 📄 `cv_es.pdf` — Versión en Español
- 📄 `cv_en.pdf` — Versión en Inglés

Los PDFs aparecen en **Actions > Compilar CV > Artifacts**.

---

## 🎨 Personalización avanzada

### Cambiar colores

En `cv_main.tex`, busca esta sección:

```latex
\definecolor{headerbg}{HTML}{1B2A4A}   % Azul noche
\definecolor{accent}{HTML}{E67E22}     % Naranja vibrante
```

Cambia los códigos hex por los colores de tu marca:

```latex
\definecolor{headerbg}{HTML}{2C3E50}   % Gris azulado
\definecolor{accent}{HTML}{3498DB}     % Azul claro
```

### Cambiar tamaño

Ajusta el margen en la línea:

```latex
\usepackage[margin=0.6in,top=0.5in,bottom=0.5in]{geometry}
```

Más pequeño = más espacio. Recomendado: `0.5in` para CVs con mucha experiencia.

### Reordenar secciones

El orden de las secciones sigue el orden en que aparecen en `cv_main.tex`:

```latex
\section{\lang{Profile}{Perfil}}
\section{\lang{Technical Skills}{Habilidades Técnicas}}
\section{\lang{Experience}{Experiencia}}
\section{\lang{Education}{Formación}}
\section{\lang{Projects}{Proyectos}}
```

Simplemente mueve las líneas para reordenar, o elimínalas si no las necesitas.

---

## 📋 Estructura del proyecto

```
generador-automatico-de-cv/
├── cv_main.tex        ← Plantilla principal (edita aquí tu info)
├── cv_es.tex          ← Wrapper para Español
├── cv_en.tex          ← Wrapper para Inglés
├── .github/
│   └── workflows/
│       └── compile.yml  ← GitHub Actions (compilación automática)
└── README.md          ← Esta documentación
```

Solo necesitas editar **`cv_main.tex`**. Los demás archivos ya están configurados.

---

## 💡 Tips para un CV killer

| Tip | Por qué |
|---|---|
| **1 página** | Los reclutadores pasan ~6 segundos por CV |
| **Logros, no tareas** | "Aumenté ventas 20%" > "Responsable de ventas" |
| **Números concretos** | "Gestioné $500K anuales" vs "Manejo presupuestos" |
| **Sé honesto** | La autenticidad se nota y se valora |
| **Formato ATS** | Este template es 100% legible por máquinas |

---

## 📸 Preview

| Español | English |
|---|---|
| CV con header azul noche y acento naranja | Mismo diseño, contenido en inglés |
| 1 página, tipografía Palatino | Compilado automáticamente en GitHub |

---

## 🛠️ Stack técnico

- **LaTeX** con `mathpazo` (Palatino)
- **GitHub Actions** para CI/CD
- **xcolor + hyperref + titlesec** para diseño moderno
- **Sistema bilingüe** con `etoolbox`

---

## 📝 Licencia

MIT — haz lo que quieras. Si te sirve, da una ⭐ y compártelo.

---

<p align="center">
  <sub>Hecho con ❤️ por <a href="https://github.com/robertosousacarranza">Roberto Sousa</a></sub>
  <br>
  <sub>Matemático · Analista de Datos · Machine Learning</sub>
</p>