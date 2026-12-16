# Lean para principiantes · Lean for Beginners

**Verificar demostraciones con una computadora** · *Checking proofs with a computer*

José de Jesús Ángel Ángel · Facultad de Ingeniería, Universidad Anáhuac México · 2026

---

## Español

Libro de 18 capítulos sobre **Lean 4**, el asistente de demostración, en tres niveles:

- **Parte I. Nivel básico (capítulos 1–6).** Qué es Lean y su lugar entre otras herramientas, lógica proposicional, cuantificadores, inducción, y la diferencia entre calcular y demostrar. Se usa Lean tal como se instala, sin Mathlib.
- **Parte II. Nivel intermedio (capítulos 7–11).** Mathlib, teoremas clásicos (infinitud de los primos, irracionalidad de √2), aritmética modular y RSA, límites con ε y δ, y programas verificados.
- **Parte III. Nivel investigadores (capítulos 12–18).** Formalizaciones grandes y *blueprints*, definiciones, criptografía verificada, verificación a fondo (`lake check`, `comparator`, verificadores independientes), el caso de la hipótesis de Riemann en Lean (2026), Lean como juez de la IA, y cómo contribuir a Mathlib.

Todo el código de Lean y todas sus respuestas que aparecen en el libro se verificaron en diciembre de 2026 con Lean 4.37.0 (parte I) y Lean 4.37.0-rc2 con Mathlib (partes II y III), en Windows 11.

**Archivo:** [`Lean_para_principiantes.pdf`](Lean_para_principiantes.pdf)

## English

An 18-chapter book on **Lean 4**, the proof assistant, at three levels:

- **Part I. Basic level (Chapters 1–6).** What Lean is and where it stands among other tools, propositional logic, quantifiers, induction, and the difference between computing and proving. Lean is used as installed, without Mathlib.
- **Part II. Intermediate level (Chapters 7–11).** Mathlib, classical theorems (infinitude of primes, irrationality of √2), modular arithmetic and RSA, limits with ε and δ, and verified programs.
- **Part III. Research level (Chapters 12–18).** Large formalizations and blueprints, definitions, verified cryptography, in-depth verification (`lake check`, `comparator`, independent checkers), the case of the Riemann hypothesis in Lean (2026), Lean as a judge for AI, and contributing to Mathlib.

All the Lean code and outputs in the book were verified in December 2026 with Lean 4.37.0 (Part I) and Lean 4.37.0-rc2 with Mathlib (Parts II and III), on Windows 11.

**File:** [`Lean_for_Beginners.pdf`](Lean_for_Beginners.pdf)

## Probar el código · Try the code

**Español.** Para probar los ejemplos sin instalar nada, copie el código del libro en el editor web oficial de Lean: **https://live.lean-lang.org**. Para los capítulos que usan Mathlib (`import Mathlib`), elija la opción *Mathlib stable* en el menú del editor. El editor web sirve para ejemplos cortos; para los capítulos 15 y 17 (proyectos con `lake`, `comparator` y el juez en Python) y para proyectos propios más grandes, es mejor instalar y usar Lean de manera local, como explica el capítulo 2 del libro (VS Code con la extensión de Lean). La versión del editor web puede ser más reciente que la usada en el libro, por lo que algún mensaje puede variar ligeramente.

**English.** To try the examples without installing anything, paste the code from the book into Lean's official web editor: **https://live.lean-lang.org**. For the chapters that use Mathlib (`import Mathlib`), choose *Mathlib stable* in the editor's menu. The web editor is meant for short examples; for Chapters 15 and 17 (projects with `lake`, `comparator` and the Python judge) and for larger projects of your own, it is better to install and use Lean locally, as Chapter 2 of the book explains (VS Code with the Lean extension). The web editor may run a newer version than the one used in the book, so some messages may differ slightly.

---

## Licencia · License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Puede copiarse, compartirse y adaptarse libremente para la enseñanza y la investigación, con crédito al autor, sin fines comerciales y con la misma licencia. · Free to copy, share and adapt for teaching and research, with attribution, for non-commercial purposes, and under the same license. See [`LICENSE.md`](LICENSE.md).

## Cómo citar · How to cite

> Ángel Ángel, J. J. (2026). *Lean para principiantes: verificar demostraciones con una computadora* / *Lean for Beginners: Checking proofs with a computer*. Universidad Anáhuac México.

GitHub muestra el botón *Cite this repository* a partir de [`CITATION.cff`](CITATION.cff). · GitHub shows a *Cite this repository* button from `CITATION.cff`.
