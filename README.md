# Electrodinámica Clásica 

Apunte de **Electrodinámica Clásica** en desarrollo. El contenido busca integrar los temas estudiados durante el pregrado de **Ciencias Físicas**, especialmente en los cursos de **Electrodinámica 1** y **Electrodinámica 2**.

El material se construye a partir de notas tomadas en clases, problemas resueltos en tareas, simulaciones numéricas de sistemas físicos específicos y apuntes elaborados desde textos de referencia, como *Introduction to Electrodynamics* de Griffiths.

## Lectura

[Ver el apunte completo en PDF](electrodinamica_clasica.pdf)

- **Capítulo 0. [Campos, fuentes y potenciales](chapters/00_campos_fuentes_y_potenciales.tex)**. Borrador introductorio sobre campos escalares y vectoriales, carga, corriente, fuerza de Lorentz, potenciales y condiciones de borde.
- **Capítulo 1. [Electrostática en el vacío](chapters/01_electrostatica_en_el_vacio.tex)**. Primera transcripción de 43 páginas manuscritas. Conserva anotaciones de estudio y pasos intermedios pendientes de revisión, incluidos signos y factores en algunas ecuaciones.
- **Capítulos 2 a 5.** Estructura local de la electrodinámica clásica, ondas electromagnéticas, potenciales y gauge, potenciales retardados y fuentes en movimiento.
- **Capítulos 6 a 8.** Secciones previstas para medios materiales, energía y momentum, y formulación covariante.
- **Apéndices.** Gauge, óptica ondulatoria, ortogonalidad y Fourier.

## Estructura del repositorio

```text
main.tex
preamble.tex
frontmatter.tex
logo-udec.png
electrodinamica_clasica.pdf
README.md
chapters/
  00_introduccion.tex
  00_campos_fuentes_y_potenciales.tex
  01_electrostatica_en_el_vacio.tex
  01_estructura_local_de_la_electrodinamica_clasica.tex
  02_ecuaciones_de_onda_electromagneticas_en_el_vacio.tex
  03_potenciales_electromagneticos_y_gauge.tex
  04_potenciales_retardados_y_fuentes_en_movimiento.tex
  05_electrodinamica_en_medios_materiales.tex
  06_energia_momentum_y_formulacion_tensorial.tex
  07_relatividad_especial_y_formulacion_covariante.tex
  ap_a_nota_breve_sobre_la_palabra_gauge.tex
  ap_b_conexion_util_con_el_apunte_de_optica_ondulatoria.tex
  ap_c_comentario_matematico_sobre_l_2_ortogonalidad_y_fourier.tex
```

El orden de los capítulos lo fija `main.tex`. Los capítulos anteriores conservan sus nombres de archivo. En el capítulo 1, los comentarios `% Foto` identifican las hojas del manuscrito en orden de captura.

El archivo principal del libro es:

```text
main.tex
```

Los archivos dentro de `chapters/` pueden editarse de forma individual y también compilarse por separado gracias al paquete `subfiles`.

## Compilación

Para compilar el libro completo:

```bash
latexmk -pdf main.tex
```

También puede compilarse con `pdflatex`:

```bash
pdflatex main.tex
pdflatex main.tex
```
