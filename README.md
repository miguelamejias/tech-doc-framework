# 📚 Tech Doc Framework v2.0

![GitHub](https://img.shields.io/github/license/miguelmejia/tech-doc-framework)
![GitHub last commit](https://img.shields.io/github/last-commit/miguelmejia/tech-doc-framework)
![Markdown Lint](https://github.com/miguelmejia/tech-doc-framework/workflows/Markdown%20Lint/badge.svg)
![Link Checker](https://github.com/miguelmejia/tech-doc-framework/workflows/Check%20Links/badge.svg)
![GitHub stars](https://img.shields.io/github/stars/miguelmejia/tech-doc-framework?style=social)

**Un framework profesional de documentación técnica estándar – Plantillas, protocolos y guías para crear documentación clara, consistente y preparada para IA.**

Este repositorio es la evolución del sistema de documentación que implementé en **SOUTH AMERICA SOFTWARE COMPANY S.A.S. (SASOFTCO)** como **Documenter**. La versión original (1.0) se creaba con Google Workspace y Microsoft Office; la versión 2.0 ha sido **refactorizada con IA** (Claude, Copilot, Gemini) para ofrecer una estructura modular, diagramas avanzados con Mermaid, y un enfoque **IA-friendly** que facilita la interacción con agentes de IA y la automatización de procesos.

---

## 📌 Tabla de Contenido

- [¿Por qué este framework?](#por-qué-este-framework)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Cómo empezar](#cómo-empezar)
- [Actualización con IA](#actualización-con-ia)
- [Impacto real en SASOFTCO](#impacto-real-en-sasoftco)
- [Mapeo con ISO/IEC 29110](#mapeo-con-isoiec-29110)
- [Tecnologías utilizadas](#tecnologías-utilizadas)
- [Licencia](#licencia)
- [Contribuciones](#contribuciones)
- [Citación](#citación)

---

## ¿Por qué este framework?

Durante mi experiencia en SASOFTCO, logré implementar la norma **ISO/IEC 29110**, lo que llevó los proyectos exitosos (en tiempo y costo) del **30% al 85%** y estableció una cultura de documentación donde antes no existía. Este framework recoge esas lecciones y las lleva al siguiente nivel, aprovechando herramientas modernas como Markdown y Mermaid para:

- Reducir el tiempo de creación de documentos en más de un **70%**.
- Garantizar consistencia en estilo y estructura.
- Facilitar la revisión y el mantenimiento.
- Ser **legible por IA** para automatizaciones y asistentes.

---

## 🗂️ Estructura del repositorio

tech-doc-framework/
├── .github/
│ └── workflows/
│ ├── markdown-lint.yml # Validación automática de Markdown
│ └── check-links.yml # Verificación de enlaces rotos (semanal)
├── assets/ # Imágenes, diagramas, recursos
├── docs/
│ ├── CONTRIBUTING.md # Cómo contribuir
│ ├── ROADMAP.md # Hoja de ruta del framework
│ └── technical-guide.md # Explicación técnica del diseño
├── examples/ # Ejemplos completos de documentación
│ ├── user-manual/ # Ejemplo manual de usuario
│ ├── architecture-guide/ # Ejemplo guía de arquitectura
│ ├── requirements/ # Ejemplo levantamiento de requisitos
│ ├── installation-manual/ # Ejemplo manual de instalación
│ └── business-rules/ # Ejemplo análisis de reglas de negocio
├── guides/ # Guías de uso del framework
│ ├── how-to-use-templates.md
│ ├── mermaid-cheatsheet.md
│ └── iso-29110-mapping.md # Mapeo explícito a la norma
├── scripts/ # Scripts de automatización (IA-friendly)
│ └── extract_requirements.py # Ejemplo de extracción de requisitos con IA
├── templates/ # Plantillas bilingües
│ ├── user-manual_template_es.md
│ ├── user-manual_template_en.md
│ ├── architecture-guide_template_es.md
│ ├── architecture-guide_template_en.md
│ ├── requirements_template_es.md
│ ├── requirements_template_en.md
│ ├── installation-manual_template_es.md
│ ├── installation-manual_template_en.md
│ ├── business-rules_template_es.md
│ └── business-rules_template_en.md
├── .gitignore
├── CITATION.cff # Formato de citación académica
├── LICENSE
├── mkdocs.yml # Configuración para MkDocs (opcional)
├── README.md
└── style-guide.md # Guía de estilo documental


---

## 🚀 Cómo empezar

1. **Clona** este repositorio o descarga los archivos.
2. Revisa la [guía de estilo](style-guide.md) para entender las convenciones.
3. Elige la plantilla que necesitas en la carpeta `templates/` (español o inglés).
4. Completa los marcadores `[ ]` y añade diagramas Mermaid donde corresponda.
5. Consulta los ejemplos en `examples/` para ver aplicaciones reales.
6. Si deseas automatizar la extracción de información, explora el script en `scripts/`.

---

## 🤖 Actualización con IA

Este framework ha sido **refactorizado completamente con inteligencia artificial** para:

- Unificar el estilo y la terminología.
- Incorporar diagramas Mermaid automatizables.
- Hacer que cada plantilla sea **fácilmente procesable por agentes de IA** (por ejemplo, para extraer requisitos o generar documentación automática).
- Añadir comentarios técnicos en los archivos que explican las decisiones de diseño (útiles para contribuciones futuras).

El script [`extract_requirements.py`](scripts/extract_requirements.py) demuestra cómo un agente de IA (o un proceso automatizado) puede extraer todos los requisitos de un documento siguiendo los marcadores `[REQUISITO]`.

---

## 📈 Impacto real en SASOFTCO

| Antes del framework (v1.0) | Después de la implementación (v2.0) |
|----------------------------|--------------------------------------|
| Documentación inexistente o desorganizada | Documentación estructurada y centralizada |
| 30% de proyectos exitosos en tiempo y costo | 85% de proyectos exitosos |
| Cada documento con formato propio | Estilo unificado y reutilizable |
| Dificultad para reutilizar información | Plantillas modulares y bilingües |
| Procesos manuales y propensos a errores | Automatización parcial con IA y CI |

*Fuente: Datos internos de SASOFTCO (2022-2023) basados en la implementación de ISO/IEC 29110.*

---

## 🔗 Mapeo con ISO/IEC 29110

El framework está alineado con los procesos de la norma **ISO/IEC 29110 (Perfil Básico)**. A continuación, se muestra la correspondencia entre las plantillas y los procesos definidos en la norma:

| Proceso ISO/IEC 29110 | Plantilla asociada |
|-----------------------|--------------------|
| Gestión de Proyectos (PM) | `requirements_template` (alcance), `business-rules_template` (riesgos) |
| Implementación de Software (SI) | `architecture-guide_template`, `installation-manual_template` |
| Gestión de Requisitos (REQ) | `requirements_template` |
| Validación y Verificación (VV) | `user-manual_template` (pruebas de aceptación) |

Para más detalle, consulta la [guía de mapeo ISO 29110](guides/iso-29110-mapping.md).

---

## 🛠️ Tecnologías utilizadas

- **Markdown** – Formato principal.
- **Mermaid** – Diagramas de flujo, secuencia, Gantt, etc.
- **GitHub Actions** – Validación automática de sintaxis y links.
- **Python** – Script de ejemplo para extracción de requisitos.
- **MkDocs** – (Opcional) Para generar un sitio web estático con la documentación.
- **Claude, Copilot, Gemini** – Asistencia en la refactorización y mejora continua.

---

## 📄 Licencia

Este proyecto está bajo la licencia **MIT**. Si usas este framework, agradecemos una mención, pero no es obligatorio.

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Revisa [`docs/CONTRIBUTING.md`](docs/CONTRIBUTING.md) para más detalles.

---

## 📝 Citación

Si deseas citar este framework en publicaciones o informes, utiliza el formato [`CITATION.cff`](CITATION.cff) o la siguiente referencia:

> Mejía Sánchez, M. Á. (2025). *Tech Doc Framework* (Versión 2.0) [Software]. GitHub. https://github.com/miguelmejia/tech-doc-framework

---

**Hecho con ❤️ por Miguel Ángel Mejía Sánchez**  
*IT Professional | Technical Writer | Project Coordinator*
