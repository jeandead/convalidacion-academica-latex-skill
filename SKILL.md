---
name: convalidacion-academica-latex
description: >-
  Genera expedientes formales en LaTeX para solicitar convalidación de asignaturas universitarias. Mapea sílabos, genera argumentación académica objetiva y sin exageraciones, estructura tablas comparativas (Créditos, Contenidos, Resultados de Aprendizaje) y compila un PDF unificado adjuntando evidencia documental (programas y guías).
---

# Convalidación Académica LaTeX

## Overview
Esta skill guía al agente paso a paso para crear un expediente de convalidación académica en LaTeX de alta calidad. Utiliza una plantilla estructurada y reglas de redacción estrictas para asegurar que el documento suene objetivo, institucional y maduro (sin exagerar los logros del alumno). También maneja la inclusión y referenciación correcta de PDFs de evidencia.

## Dependencies
None.

## Quick Start
Cuando el usuario pida: "Crea un expediente de convalidación para [Ramo Destino] usando [Ramo Base 1] y [Ramo Base 2]", simplemente sigue los pasos detallados en la sección **Workflow**.

## Workflow

### 1. Ingesta de Insumos
- Revisa el directorio de trabajo para identificar los sílabos/programas del ramo de destino (PUCV) y del/los ramo(s) base (UTFSM).
- Identifica toda la evidencia documental (guías de laboratorio, rúbricas, certámenes) disponibles en PDF.

### 2. Creación del Archivo Base
- Crea un archivo `.tex` (ej. `expediente_convalidacion.tex`) copiando la estructura de la plantilla ubicada en `templates/expediente_base.tex` (dentro de esta skill).
- Si no puedes leer el template local, asegúrate de recrear una estructura equivalente basada en `extarticle` (9pt), incluyendo paquetes como `pdfpages`, `tabularx`, `hyperref` y `booktabs`.

### 3. Redacción de Argumentos (Reglas Estrictas)
Debes rellenar los placeholders de las tablas siguiendo estas **reglas de estilo de redacción**:
- **Cero Exageraciones:** Nunca uses adjetivos calificativos superlativos ni absolutos (ej. NUNCA uses "altas tensiones", "exhaustiva", "estricta", "experto", "intensivo"). Usa descripciones concretas y fácticas (ej. "uso de instrumentación", "verificación empírica", "metodología presencial").
- **Tono Institucional:** Escribe de manera objetiva y neutra.
- **Sustento Real:** Para cada Unidad/Competencia, busca evidencia real en las guías de laboratorio. En la columna de evidencia, añade la etiqueta explícita de qué sección cubre esto (ej. `Guía Lab 1 (Secciones I, II.2)`).
- **El tag (100%):** Siempre añade el tag `\textbf{(100\%)}` junto a los objetivos de la universidad destino para reafirmar que se cubrieron por completo, ya que así lo exige el estándar.

### 4. Ejemplos de Redacción (Gold Standard)
Para garantizar que se mantenga el tono exacto y sin exageraciones, básate en estos ejemplos reales del documento final pulido:
- *Ejemplo de Unidad (Bueno):* `Medición empírica de parámetros eléctricos y consumo de potencia. \newline \hyperref[target:lab1]{Guía Lab 1 (Sección I)}` (Observa cómo dice "Medición empírica", sin adjetivos grandilocuentes como "exhaustiva").
- *Ejemplo de Competencia (Bueno):* `Resolución matemática de redes y verificación empírica en todas las experiencias.`
- *Ejemplo de Competencia Práctica (Bueno):* `Metodología presencial operando equipos y fuentes de poder en banco.` (Observa cómo evita términos exagerados como "altas tensiones" o "experto", manteniendo un tono seguro y maduro).
- *Ejemplo Analítico (Bueno):* `Contraste entre cálculo analítico, simulación y datos medidos.` (Evita usar "contraste metódico" y "cálculo riguroso").

### 5. Estructura de Tablas LaTeX
- Usa el entorno `\begin{tabularx}{\textwidth}{@{}l X X@{}}` para la Tabla 1 y `\begin{tabularx}{\textwidth}{@{}X X X@{}}` para la Tabla 2 y 3.
- Utiliza `\hyperref[target:label]{Texto Visible}` para enlazar a la evidencia.

### 6. Compilación del Documento
Para compilar sin errores de `pdfpages` o referencias cruzadas, ejecuta estrictamente este bloque de comandos mediante la herramienta `run_command` (powershell):

```powershell
Remove-Item -Path *.aux, *.toc, *.out, *.log -ErrorAction SilentlyContinue
xelatex -interaction=nonstopmode tu_archivo.tex
xelatex -interaction=nonstopmode tu_archivo.tex
```

## Common Mistakes
- **Dejar exageraciones en la tabla:** Revisa siempre una segunda vez si has escrito palabras como "exhaustivo". Si es así, quítalas.
- **Olvidar el `addtotoc`:** Cuando incluyas un PDF con `\includepdf`, debes usar `addtotoc={1,subsection,2,Título del Anexo,target:label}` para que se indexe y funcione el `\hyperref`.
- **Fallos en referencias:** Ocurren si se olvida compilar dos veces seguidas con `xelatex`. Siempre limpia los `.aux` primero.
