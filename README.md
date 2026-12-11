# Taller de Código

Programa de formación en desarrollo de software, organizado como un pénsum universitario.

| # | Curso | Lenguaje | Estado |
|---|-------|----------|--------|
| 1 | Fundamentos de Programación | JavaScript | Disponible: 9 unidades, 23 temas, 40 ejercicios, 69 preguntas |
| 2 | Estructura de páginas web | HTML | Disponible: 7 unidades, 14 temas, 24 ejercicios, 42 preguntas |
| 3 | Diseño y maquetación web | CSS | Disponible: 8 unidades, 15 temas, 23 ejercicios, 45 preguntas |
| 4 | Programación con Python | Python | Disponible: 9 unidades, 19 temas, 33 ejercicios, 57 preguntas |
| 5 | Programación orientada a objetos | Java | Disponible: 10 unidades, 23 temas, 25 ejercicios (con pruebas JUnit 5), 69 preguntas |

Cada tema tiene ocho secciones: objetivos, explicación, anatomía del código, ejecución paso a paso, errores comunes, práctica con pruebas automáticas, evaluación y resumen. Un tema se aprueba al superar todos sus ejercicios y responder bien toda la evaluación.

El **Laboratorio** (`taller.html`) reúne 87 ejercicios prácticos de JavaScript, Python, HTML, CSS y Java.

- Sin backend, sin cuentas y sin rastreo: el progreso se guarda en el navegador (`localStorage`).
- El código de los estudiantes se ejecuta en el navegador (Web Worker con límite de tiempo; Python con Pyodide en el laboratorio).

## Estructura del contenido

Los temas de cada curso están en bloques `<script type="text/plain" id="c-js">`, `id="c-html"`, etc., de `index.html`:

```
@@ 2.2 | Unidad 2 · Datos y variables | Variables y constantes
## objetivos      líneas que empiezan con "- "
## teoria         HTML
## anatomia       código, luego filas ">> parte ::: explicación"
## paso           código, luego filas ">> línea ::: qué ocurre ::: resultado"
## errores        bloques "!! título", código, ":: mensaje", "=> corrección"
## ejercicio      "### título", enunciado y secciones --- start / solution / hint / tests
## quiz           "? pregunta", opciones "- ", correcta "* ", explicación "= "
## resumen        líneas que empiezan con "- "
```

## Ejecutar en local

```bash
python -m http.server 8000
```
