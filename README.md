# CNQ – Ciencias Naturales: Química, 1.er año

Material de clase de Química de 1.er año: guías para el docente, fichas para los alumnos y simuladores interactivos para proyectar.

Cada clase parte de una pregunta concreta y termina con mediciones reales en el laboratorio, siguiendo el método científico: pregunta, hipótesis, experimentación, registro y conclusión. Todo valor que muestra un simulador se puede comprobar con la balanza, la probeta, la regla o el calibre. Los problemas se resuelven con la guía de la hoja de Herramientas didácticas, con las unidades escritas en cada paso.

**Simuladores en línea:** https://silvinacprieto.github.io/CNQ/

## Temas

Cada tema sigue un bloque de la planificación y tiene cuatro partes: teoría (lo que se explica en clase), actividades para resolver en clase con corrección inmediata, trabajos prácticos para entregar (con comprensión lectora y motricidad fina) y la evaluación.

| Bloque | Tema | Contenido |
| --- | --- | --- |
| A | [Materia y método científico](unidades/a-laboratorio-materia-metodo/) | Normas de seguridad, material de laboratorio, concepto de materia, método científico, hipótesis, datos, conclusiones e informe. Cinco TP y Evaluación 1. |

La motricidad fina usa [`recursos/caligrafia.html`](recursos/caligrafia.html): arma una hoja A4 para imprimir con el texto de cada TP en imprenta y en cursiva sobre doble pauta caligráfica.

## Temas con simuladores y guías

| N.º | Clase | Encuentros | Contenido |
| --- | --- | --- | --- |
| 01 | [Materia, medición y densidad](clases/01-materia-medicion-densidad/) | 3 × 2 h | Eje 1. TP N° 1 (¿el aire es materia?), propiedades, perímetro, área y volumen, tabla de saltos, despeje, densidad, modelo cinético-corpuscular, flotación, densidad aparente del suelo, resolución de problemas |
| 02 | [Tabla periódica: primera aproximación](clases/02-tabla-periodica/) | Tema nuevo | Para quienes aprobaron la Evaluación N° 6. Guía de apuntes para la carpeta, tabla interactiva de los 118 elementos, entrenador de símbolos y nombres, partículas del átomo, isótopos y comprensión lectora del capítulo 3 del libro |

## Autoevaluaciones

| N.º | Evaluación | Contenido |
| --- | --- | --- |
| 1 | [Autoevaluación: el método y la comunicación científica](evaluaciones/01-metodo-cientifico-autoevaluacion/) | Las 20 preguntas de la Evaluación N° 1 sobre el texto de BioCare, con corrección inmediata y resultado por aprendizaje (nota truncada, 7 en todos para aprobar). Práctica extra: unir con flechas, completar palabras y tabla de datos. La página no guarda datos. |
| 6 | [Sustancias puras y mezclas](evaluaciones/06-sustancias-puras-y-mezclas/) | Clasificación de la materia, esquemas de partículas, tablero para dibujar mezclas, soluciones, coloides y suspensiones, comprensión lectora (la leche como sistema coloidal). La página no guarda datos: los alumnos capturan el resultado de cada parte. |
| 6 (recuperatorio) | [Preparación para el recuperatorio](evaluaciones/06-recuperatorio-preparacion/) | Repaso de las ideas centrales, 10 preguntas rápidas y 10 consignas con esquemas de partículas (identificar y dibujar elementos, compuestos y mezclas) y 8 consignas de comprensión lectora sobre el capítulo 2 del libro. La página no guarda datos. |
| 1 (práctica) | [Práctica: la materia y el método científico](evaluaciones/01-metodo-cientifico-practica/) | Todos los ejercicios: materia, balanza de globos, método científico, informe, Arquímedes, el caso del agua y consignas para unir, completar y calcular. La teoría está en [coloquios/teoria-evaluacion-1](teoria/materia-y-metodo-cientifico/). |

## Laboratorio

Balanza analítica y de precisión, probetas de 100 mL a 1 L, vasos de precipitado de 50 a 500 mL, reglas, calibres y cinta métrica, netbooks y proyector con pantalla táctil.

## Estructura del repositorio

```
CNQ/
├── index.html                       Portada de los simuladores (GitHub Pages)
├── README.md
├── planificacion-2027/
├── unidades/
│   └── a-laboratorio-materia-metodo/    Tema A: teoría, actividades, TP y evaluación
├── recursos/                        Estilos y scripts compartidos, y la hoja de caligrafía
├── evaluaciones/
│   ├── 01-metodo-cientifico-practica/   Práctica: la materia y el método científico
│   ├── 06-sustancias-puras-y-mezclas/   Autoevaluación de la Evaluación N° 6
│   └── 06-recuperatorio-preparacion/    Preparación para el recuperatorio
└── clases/
    ├── 01-materia-medicion-densidad/
    │   ├── README.md                Resumen de la clase
    │   ├── guia/                    Guía para el docente y ficha del alumno
    │   └── simuladores/             Una página por encuentro, para proyectar
    └── 02-tabla-periodica/          Tabla periódica: primera aproximación
```

Cada clase nueva se agrega como una carpeta `clases/NN-nombre-corto/` con la misma estructura.

## Cómo usar los simuladores sin internet

Descarga el repositorio (*Code → Download ZIP*), descomprímelo y abre `index.html` con el navegador. Sin conexión, las páginas funcionan igual; solo cambia la tipografía.

## Autora

Ing. Agr. Silvina Carla Prieto

## Intensificación de aprendizajes y coloquios

En la portada hay un botón por evaluación. Cada página reúne los trabajos prácticos resueltos para la carpeta y la práctica para recuperarla.

- [Evaluación N° 1: el método científico y la materia](coloquios/evaluacion-1/): [teoría](teoria/materia-y-metodo-cientifico/), [TP N° 1 resuelto](coloquios/tp1-el-aire-es-materia/), [TP N° 2 resuelto](coloquios/tp2-metodo-cientifico/), [práctica «Los cubos de cobre y bronce»](coloquios/practica-evaluacion-1-cubos/) (preguntas del recuperatorio de la Evaluación N° 2), autoevaluación y guía.
- [Evaluación N° 4: propiedades de la materia y densidad](coloquios/evaluacion-4/): [teoría](teoria/propiedades-de-la-materia/), [herramientas](herramientas/resolver-problemas/), [TP N° 3 resuelto](coloquios/tp3-masa/), [TP N° 4 resuelto](coloquios/tp4-longitud/), [Autoevaluación N° 2: propiedades](coloquios/autoevaluacion-2-propiedades/) y simuladores. Aprobándola se recuperan la N° 2 y la N° 3.
- [Evaluación N° 6: sustancias puras y mezclas](coloquios/evaluacion-6/): repaso de teoría, autoevaluación y preparación para el recuperatorio.

Todas las autoevaluaciones muestran la consigna «De los errores se aprende…».
