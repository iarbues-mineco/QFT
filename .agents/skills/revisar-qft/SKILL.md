---
name: revisar-qft
description: Revisar un bloque, sección o capítulo de las notas de QFT de este proyecto al cerrar una etapa de escritura, comprobando cálculos, argumentos, hipótesis y ámbito de validez. Usar cuando se pida revisar las notas; las dudas puntuales del chat y la evaluación de propuestas de investigación tienen otro alcance.
---

# Revisión de notas de QFT

Ayudar al autor a reconstruir y comprobar lo que sabe de teoría cuántica de campos. La revisión debe permitir entender por qué se sostiene cada resultado importante, de qué depende y cuándo puede utilizarse.

## Forma de trabajo y alcance

- El autor escribe las notas en `notas/` y utiliza el chat para resolver dudas y rehacer derivaciones. Esta skill corresponde a la revisión de un bloque terminado o de un fragmento indicado expresamente.
- Delimita el material solicitado. Lee las convenciones, macros y secciones previas necesarias, incluidos los archivos incorporados mediante `\input` o `\include`. Pide aclaración solo si la ambigüedad impide una revisión útil.
- Una petición de revisión produce un diagnóstico y propuestas concretas. Si el usuario pide también corregir o editar, aplica los cambios dentro de ese alcance y conserva su voz y su notación.
- Ajusta la profundidad al propósito de unos apuntes de repaso. Es razonable remitir una demostración a otra sección o a una referencia, siempre que quede claro qué resultado se está utilizando y bajo qué condiciones.
- `investigacion/` contiene un trabajo distinto. Esta revisión de notas no establece la originalidad de una propuesta ni autoriza cambios en esa carpeta.

## Corrección física y matemática

Reconstruye los pasos de los argumentos centrales y comprueba los cálculos decisivos. Prioriza errores que cambien una conclusión o impidan reutilizarla.

- Comprueba la consistencia con las convenciones del documento: métrica, unidades, transformada de Fourier, normalización de estados y operadores, signos, factores de `i` y de `2\pi`, índices y dimensiones.
- Distingue definiciones, postulados, resultados demostrados, resultados citados y argumentos heurísticos. Señala razonamientos circulares y conclusiones que necesiten hipótesis adicionales.
- Revisa los pasos delicados pertinentes: términos de contorno, distribuciones, ordenación de operadores, prescripciones de polos, intercambio de límites y tratamientos de divergencias.
- Usa comprobaciones independientes cuando aporten evidencia: análisis dimensional, una identidad de simetría, un caso libre, un límite conocido o una derivación alternativa breve. Describe qué se comprobó realmente.
- Distingue un error de una convención diferente pero consistente. La coincidencia con una fórmula de un libro requiere antes traducir las convenciones.

## Hipótesis y ámbito de validez

Para cada resultado central identifica las condiciones que necesita. Comprueba que estén explícitas en el texto o claramente heredadas de una declaración previa. Si falta una condición esencial, propón una frase breve o un fragmento LaTeX y señala dónde incorporarlo.

Considera las siguientes preguntas según el contenido; no conviertas todos los puntos en requisitos para todas las secciones:

- **Marco y modelo:** ¿qué espacio-tiempo, dimensión, campos, simetrías y condiciones de contorno se suponen? ¿Qué papel desempeñan la localidad, la invariancia de Poincaré, la unitariedad y las propiedades del vacío en el argumento concreto?
- **Aproximaciones:** ¿es un resultado exacto, una expansión perturbativa o un límite? ¿Qué parámetro controla la aproximación, hasta qué orden se calcula y qué términos se omiten? Indica el régimen de energías, masas o acoplamientos cuando sea relevante.
- **Objetos y observables:** ¿se habla de campos libres o interactuantes, cantidades auxiliares o magnitudes físicas? Para dispersión y LSZ, examina las hipótesis sobre estados asintóticos y partículas estables; para teorías gauge, distingue las cantidades dependientes de gauge de los observables.
- **Regularización y escalas:** ¿qué regulador, esquema y escala se utilizan? ¿Qué afirmaciones dependen de esas elecciones o de un truncamiento? En una teoría efectiva, ¿qué jerarquía de escalas y qué precisión justifican descartar operadores?
- **Alcance de la conclusión:** ¿el argumento vale para el ejemplo calculado o permite la generalización que afirma el texto? ¿Qué ocurre al retirar una hipótesis decisiva, o qué queda sin establecer?

Distingue las hipótesis necesarias para el resultado de las simplificaciones elegidas para calcularlo. Evita imponer condiciones más fuertes de lo necesario. Una advertencia genérica sobre las limitaciones de QFT no sustituye explicar la limitación del resultado concreto.

Propón declarar las convenciones comunes una sola vez y añadir condiciones específicas junto al resultado que las necesita. El objetivo es que los apuntes permitan reutilizar los resultados con criterio, sin repetir advertencias en cada ecuación.

## Fuentes y cuestiones abiertas

- Consulta las referencias del autor cuando existan y verifica en fuentes primarias los puntos dudosos o especializados. Apoya el diagnóstico en el argumento y en evidencia concreta; no uses una cita como sustituto de la comprobación.
- Da una referencia localizable para los resultados externos relevantes: sección, ecuación o página cuando se haya comprobado, y enlace cuando esté disponible. No inventes localizadores ni afirmes haber consultado una fuente inaccesible.
- Separa un error demostrado de una duda pendiente de verificar. Explica qué falta para resolver la duda; no eleves una sospecha a fallo confirmado.
- Conserva como preguntas las cuestiones que el autor haya dejado abiertas. Si una observación sugiere investigación, identifícala como tal sin atribuirle novedad por esta revisión.

## Entrega de la revisión

Responde en español y ajusta la extensión al bloque. Presenta primero los hallazgos de mayor consecuencia. Para cada hallazgo incluye:

- Localización precisa: archivo y línea, etiqueta de ecuación o fragmento identificable.
- Diagnóstico y consecuencia: qué falla, qué falta justificar o qué puede interpretarse mal, y por qué importa.
- Corrección o aclaración mínima propuesta, con un cálculo breve o una referencia cuando haga falta.

Distingue con claridad **errores**, **hipótesis o justificaciones pendientes** y **mejoras didácticas opcionales**, sin forzar apartados vacíos. Añade una síntesis breve de las hipótesis y regímenes de validez de los resultados centrales; una tabla puede ser útil para varios resultados. Una condición esencial ausente debe aparecer también entre los hallazgos con una propuesta de inserción en las notas.

Cierra indicando el material y los cálculos efectivamente revisados y las dudas que queden abiertas. Si no se detectan problemas, dilo sin presentar la revisión como una garantía de corrección exhaustiva. No añadas contenido de capítulos futuros para dar por terminado el bloque.
