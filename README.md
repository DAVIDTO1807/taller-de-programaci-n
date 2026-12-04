# Taller de Código

App web para aprender a programar haciendo: **87 lecciones prácticas** de JavaScript, Python, HTML, CSS y Java, en cinco niveles: Desde cero (para quien nunca ha programado), Principiante, Intermedio, Avanzado y Profesional.

Cada lección trae una explicación corta, un ejemplo que se puede ejecutar y un reto que se comprueba con pruebas automáticas.

## Cómo funciona

| Lenguaje   | Ejecución                                                        |
|------------|------------------------------------------------------------------|
| JavaScript | En el navegador (Web Worker con límite de tiempo)                |
| Python     | En el navegador con [Pyodide](https://pyodide.org)               |
| HTML / CSS | Vista previa en vivo; las pruebas revisan el DOM y los estilos   |
| Java       | Revisión de estructura (no hay JVM en el navegador); se indica la salida esperada |

- Sin backend, sin cuentas y sin rastreo: el progreso se guarda en el `localStorage` de cada navegador.
- Todo está en un solo archivo: `index.html`.
- Atajos: `Ctrl+Enter` ejecuta y `Ctrl+Shift+Enter` comprueba.

## Ejecutar en local

Abre `index.html` en el navegador o sírvelo con cualquier servidor estático:

```bash
python -m http.server 8000
```

## Agregar lecciones

Las lecciones están en bloques `<script type="text/plain" id="d-LENGUAJE">` dentro de `index.html`, con este formato:

```
@@ js-13 | Avanzado | Título de la lección
## theory
<p>Explicación en HTML</p>
## example
código de ejemplo
## task
<p>Enunciado del reto</p>
## start
código inicial
## solution
solución
## hint
pista
## tests
expresión que debe ser verdadera ::: mensaje para el estudiante
```
