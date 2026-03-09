# RPTU Beamer Theme

A reusable **LaTeX Beamer theme** for lecture slides at\
**Rheinland-Pfälzische Technische Universität Kaiserslautern‑Landau
(RPTU)**.

This theme provides a clean, minimal design following the RPTU corporate
colors with a white background, deep blue titles, and a subtle watermark
logo.

------------------------------------------------------------------------

# Features

• Clean white slide layout\
• RPTU corporate colors\
• Title slide with dark blue band and logo\
• Automatic section divider slides\
• Subtle faded RPTU logo watermark on normal slides\
• Simple footer with slide numbers\
• Styled blocks for definitions, examples, and alerts\
• Designed for **16:9 lecture slides**

------------------------------------------------------------------------

# Color Palette

The theme uses official RPTU colors.

### Dark Blue

HEX: `#042C58`\
RGB: `4 44 88`\
Pantone: 294 C

### Light Blue

HEX: `#6AB2E7`\
RGB: `106 178 231`\
Pantone: 292 C

------------------------------------------------------------------------

# Project Structure

    rptu-beamer-theme/
    ├── README.md
    ├── theme/
    │   ├── beamerthemerptu.sty
    │   ├── beamercolorthemerptu.sty
    │   ├── beamerinnerthemerptu.sty
    │   ├── beamerouterthemerptu.sty
    │   └── rptu_logo.png
    └── example/
        └── lecture_template.tex

### theme/

Contains the reusable Beamer theme files.

### example/

Contains a minimal working lecture slide example.

------------------------------------------------------------------------

# Usage

Compile the example file:

``` bash
cd example
pdflatex lecture_template.tex
pdflatex lecture_template.tex
```

or with latexmk

``` bash
latexmk -pdf lecture_template.tex
```

------------------------------------------------------------------------

# Using the Theme in Your Own Slides

    \documentclass[aspectratio=169]{beamer}

    \usepackage{../theme/beamerthemerptu}

    \title[Short Title]{Full Lecture Title}
    \subtitle{Lecture Subtitle}
    \author[Short Name]{Your Name}
    \institute[RPTU]{Rheinland-Pfälzische Technische Universität Kaiserslautern-Landau}
    \date{\today}

    \begin{document}

    \begin{frame}[plain]
    \titlepage
    \end{frame}

    \begin{frame}{Example}
    Hello world.
    \end{frame}

    \end{document}

------------------------------------------------------------------------

# Automatic Section Slides

The theme automatically inserts a divider slide at every section.

Example:

    \section{Mixture Models}

This will automatically produce a section slide.

------------------------------------------------------------------------

# Blocks

The theme supports standard Beamer blocks.

### Definition

    \begin{block}{Definition}
    Text
    \end{block}

### Example

    \begin{exampleblock}{Example}
    Text
    \end{exampleblock}

### Important

    \begin{alertblock}{Important}
    Text
    \end{alertblock}

------------------------------------------------------------------------

# Sharing with Others

Clone the repository:

``` bash
git clone https://github.com/YOUR_GITHUB_USERNAME/rptu-beamer-theme.git
```

Then compile the example slides or use the theme in new lecture
projects.

------------------------------------------------------------------------

# Recommended Workflow

Create one repository for the theme:

    rptu-beamer-theme

Then create lecture repositories such as

    lecture-mixture-models
    lecture-data-science
    lecture-statistical-programming

Copy the `theme/` folder into each lecture repository.

This keeps the theme consistent across courses.

------------------------------------------------------------------------

# License

Internal academic use at RPTU.
