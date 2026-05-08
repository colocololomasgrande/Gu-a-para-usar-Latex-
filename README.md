# Gu-a-para-usar-Latex-
Una guía para usar Latex 
# 📄 Guía de LaTeX

> Una guía completa para aprender a usar LaTeX desde cero, ideal para estudiantes y profesionales que necesitan crear documentos de alta calidad tipográfica.

---

## 📚 Tabla de Contenidos

1. [¿Qué es LaTeX?](#-qué-es-latex)
2. [Instalación](#-instalación)
3. [Estructura de un documento](#-estructura-de-un-documento)
4. [Formato de texto](#-formato-de-texto)
5. [Listas](#-listas)
6. [Matemáticas](#-matemáticas)
7. [Tablas](#-tablas)
8. [Figuras e imágenes](#-figuras-e-imágenes)
9. [Referencias y bibliografía](#-referencias-y-bibliografía)
10. [Paquetes útiles](#-paquetes-útiles)
11. [Recursos adicionales](#-recursos-adicionales)

---

## 🔎 ¿Qué es LaTeX?

LaTeX es un sistema de composición tipográfica de alta calidad, especialmente popular en el ámbito académico, científico y técnico. A diferencia de procesadores como Word, en LaTeX el autor escribe texto plano con comandos de marcado y el sistema se encarga del diseño final.

**¿Por qué usar LaTeX?**

- ✅ Tipografía profesional y consistente
- ✅ Manejo excelente de fórmulas matemáticas
- ✅ Gestión automática de referencias, índices y numeración
- ✅ Ideal para documentos largos: tesis, artículos, libros

---

## 💻 Instalación

### Opción 1 — Online *(recomendada para principiantes)*

Usá **[Overleaf](https://www.overleaf.com)** — no requiere instalar nada, funciona directo desde el navegador.

### Opción 2 — Local

| Sistema Operativo | Distribución recomendada |
|---|---|
| Windows | [MiKTeX](https://miktex.org/) o [TeX Live](https://www.tug.org/texlive/) |
| macOS | [MacTeX](https://www.tug.org/mactex/) |
| Linux | `sudo apt install texlive-full` |

**Editores recomendados:** [TeXstudio](https://www.texstudio.org/) o VS Code con la extensión [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop).

---

## 🏗️ Estructura de un documento

Todo documento LaTeX sigue esta estructura básica:

```latex
\documentclass{article}       % Tipo de documento

% ── Preámbulo ──────────────────────────────
\usepackage[utf8]{inputenc}   % Codificación de caracteres
\usepackage[spanish]{babel}   % Idioma español
\usepackage{amsmath}          % Fórmulas matemáticas

\title{Mi Primer Documento}
\author{Tu Nombre}
\date{\today}

% ── Cuerpo ─────────────────────────────────
\begin{document}

\maketitle                    % Genera el título automáticamente

\section{Introducción}
Hola, este es mi primer documento en \LaTeX.

\end{document}
```

### Clases de documento más usadas

| Clase | Uso típico |
|---|---|
| `article` | Artículos cortos e informes |
| `report` | Informes largos y tesis |
| `book` | Libros |
| `beamer` | Presentaciones con diapositivas |

---

## ✏️ Formato de texto

```latex
\textbf{Negrita}
\textit{Cursiva}
\underline{Subrayado}
\texttt{Monoespaciado (código)}
\textbf{\textit{Negrita y cursiva}}

% Tamaños de texto (de menor a mayor)
{\tiny muy pequeño}  {\small pequeño}  {\normalsize normal}
{\large grande}  {\Large más grande}  {\huge enorme}

% Alineación
\begin{center}     Texto centrado      \end{center}
\begin{flushleft}  Texto a la izquierda \end{flushleft}
\begin{flushright} Texto a la derecha  \end{flushright}
```

---

## 📋 Listas

```latex
% Lista no ordenada
\begin{itemize}
  \item Primer elemento
  \item Segundo elemento
  \item Tercer elemento
\end{itemize}

% Lista ordenada
\begin{enumerate}
  \item Primero
  \item Segundo
  \item Tercero
\end{enumerate}

% Lista descriptiva
\begin{description}
  \item[LaTeX]  Sistema de composición tipográfica
  \item[BibTeX] Herramienta para gestionar bibliografías
\end{description}
```

---

## ➗ Matemáticas

LaTeX es especialmente potente para escribir fórmulas matemáticas.

```latex
% Fórmula en línea (dentro del texto)
El teorema de Pitágoras establece que $a^2 + b^2 = c^2$.

% Fórmula en bloque (centrada, sin número)
\[
  E = mc^2
\]

% Ecuación numerada
\begin{equation}
  \int_{a}^{b} f(x)\, dx = F(b) - F(a)
\end{equation}

% Fórmula cuadrática
\[
  x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
\]

% Sumatoria
\[
  \sum_{i=1}^{n} i = \frac{n(n+1)}{2}
\]

% Límite
\[
  \lim_{x \to \infty} \frac{1}{x} = 0
\]

% Matriz
\[
  A = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}
\]
```

---

## 📊 Tablas

```latex
\begin{table}[h]
  \centering
  \begin{tabular}{|l|c|r|}
    \hline
    \textbf{Nombre} & \textbf{Edad} & \textbf{País} \\
    \hline
    Ana    & 23 & Uruguay   \\
    Pedro  & 31 & Argentina \\
    María  & 27 & Brasil    \\
    \hline
  \end{tabular}
  \caption{Ejemplo de tabla con tres columnas}
  \label{tab:ejemplo}
\end{table}
```

**Especificadores de columna:**

| Símbolo | Significado |
|---|---|
| `l` | Alineado a la izquierda |
| `c` | Centrado |
| `r` | Alineado a la derecha |
| `\|` | Línea vertical separadora |

---

## 🖼️ Figuras e imágenes

```latex
% En el preámbulo:
\usepackage{graphicx}

% En el cuerpo:
\begin{figure}[h]
  \centering
  \includegraphics[width=0.6\textwidth]{imagen.png}
  \caption{Descripción de la imagen}
  \label{fig:mi-imagen}
\end{figure}
```

Para referenciar la figura en el texto:

```latex
Como se puede observar en la Figura \ref{fig:mi-imagen}, ...
```

> 💡 La imagen debe estar en la misma carpeta que el archivo `.tex` o indicar la ruta relativa.

---

## 📖 Referencias y bibliografía

```latex
% En el texto, citar así:
Según \cite{knuth1984}, LaTeX es muy poderoso.

% Al final del documento:
\bibliographystyle{plain}
\bibliography{referencias}    % Apunta al archivo referencias.bib
```

Contenido del archivo `referencias.bib`:

```bibtex
@book{knuth1984,
  author    = {Donald E. Knuth},
  title     = {The TeXbook},
  year      = {1984},
  publisher = {Addison-Wesley}
}

@article{lamport1986,
  author  = {Leslie Lamport},
  title   = {LaTeX: A Document Preparation System},
  year    = {1986},
  journal = {User's Guide and Reference Manual}
}
```

---

## 📦 Paquetes útiles

| Paquete | Descripción |
|---|---|
| `amsmath` | Fórmulas matemáticas avanzadas |
| `graphicx` | Insertar y escalar imágenes |
| `babel` | Soporte multilingüe |
| `geometry` | Configurar márgenes de página |
| `hyperref` | Links clicables en el PDF |
| `listings` | Resaltado de código fuente |
| `xcolor` | Colores en texto y elementos |
| `tikz` | Diagramas y gráficos vectoriales |
| `booktabs` | Tablas con estilo profesional |
| `fancyhdr` | Encabezados y pies de página personalizados |
| `caption` | Personalizar pies de figura/tabla |
| `subcaption` | Subfiguras dentro de una figura |

---

## 🌐 Recursos adicionales

| Recurso | Descripción |
|---|---|
| [Overleaf Docs](https://www.overleaf.com/learn) | La referencia online más completa |
| [The Not So Short Intro to LaTeX](https://tobi.oetiker.ch/lshort/lshort.pdf) | Guía clásica gratuita en PDF |
| [LaTeX Wikibook](https://en.wikibooks.org/wiki/LaTeX) | Wiki colaborativa muy completa |
| [Detexify](https://detexify.kirelabs.org/) | Dibujá un símbolo → te da el comando |
| [LaTeX Stack Exchange](https://tex.stackexchange.com/) | Comunidad de preguntas y respuestas |

---

<div align="center">
  <sub>Guía creada con fines académicos · ¡Las contribuciones son bienvenidas! 🙌</sub>
</div>
```
