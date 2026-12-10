# Revisión narrativa de las infecciones del SNC en urgencias

## Alcance editorial

Redactar en español para quienes atienden al adulto en urgencias. Usar los ocho capítulos como guion, en su orden. Mantener sin cambios los Markdown preexistentes y la autoría vacía tanto en la portada como en los metadatos. Tomar el Word 0.6 de meningitis bacteriana como documento base: conservar el recorrido de sus once apartados y documentar la correspondencia con sus ocho tablas. Desarrollar los otros siete capítulos con esa profundidad práctica, adaptando el guion a cada síndrome. Llevar las correcciones cotejadas al manuscrito y dejar su trazabilidad en el informe.

## Verificación y fuentes

- En métodos, identificar las versiones de los apuntes, las búsquedas concretas, el material accesible y los criterios usados. Para comunicar un resultado, consultar el estudio primario y registrar población, denominador, desenlace y momento de medida. Cuando solo sea accesible un resumen o extracto, precisar su alcance.
- Conservar la prioridad general SEN 2025, ESCMID, NICE NG240 y SEMES 2012. La guía EAN/ESCMID 2026 encabeza encefalitis y la ESCMID 2024 con su corrección encabeza absceso cerebral. Mensa 2026 ocupa el lugar acotado tras SEN para los apartados ya revisados de meningitis, las complicaciones de PL y la hipertensión intracraneal criptocócica. Respetar las excepciones documentadas para manitol y crisis. Identificar las guías específicas que aclaren discrepancias.
- Citar la recomendación de la guía que la formula, con escenario, fuerza y certeza cuando consten. Los cuadros de dosis requieren fármaco, formulación si es relevante, vía, cantidad por toma, intervalo, duración cuando esté definida y circunstancias de ajuste.
- Registrar en INFORME_DE_FALLOS.md capítulo y pasaje, afirmación, original y localización, clasificación y corrección incorporada. Releer por separado todas las cantidades, unidades, formulaciones y atribuciones del manuscrito.

## Asesoría visual de Claude Code

Consultar a Claude Code exclusivamente para el estilo visual y la experiencia de lectura: jerarquía tipográfica, composición de página, contraste, posición de tablas y navegación. Vincular cada tabla a su primera llamada y mantener juntas la leyenda, la tabla y sus notas. Las decisiones clínicas, bibliográficas y de verificación corresponden a los originales y al responsable de la revisión.

## Edición LaTeX

Mantener una maqueta única en `manuscrito.tex`: portada con crédito de la lámina de Vesalio, índice con enlaces y páginas, apertura y sumario por capítulo, tablas con cabecera repetida y bibliografía común. Para compilar deben estar junto al manuscrito `lamina606.png`, `bibliografia.bib` y `vancouver.bst`. Mantener las secciones de introducción, métodos, cuerpo clínico ordenado del 1 al 8 y conclusiones. Usar párrafos narrativos y reservar las tablas para decisiones que se beneficien de una comparación. Numerar las referencias por primera aparición y mantener los registros editables en bibliografia.bib. Se incluye el estilo original Vancouver de BibTeX para que la compilación sea reproducible.

Desde esta carpeta, compilar con `latexmk -pdf -interaction=nonstopmode -halt-on-error manuscrito.tex`. Revisar las citas y remisiones en el registro final y en el PDF, las tablas a tamaño de lectura y los márgenes de todas las páginas. Guardar aquí el PDF y los fuentes necesarios. Comprobar el contenido de los Markdown originales mediante SHA-256 antes y después.
