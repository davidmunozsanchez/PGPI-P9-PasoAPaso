# Paso a Paso · Práctica 9 de PGPI

Repositorio de la práctica 9 de *Planificación y Gestión de Proyectos Informáticos* (Máster en
Ingeniería Informática, UGR, curso 2026/2027). Simula la gestión de la configuración de
**Paso a Paso**, la agenda con pictogramas para el alumnado del PTVAL del Colegio Purísima
Concepción: dos tareas que se desarrollan en paralelo con ramas de Git, una versión etiquetada
al terminarlas y una incidencia de Jira resuelta en una segunda versión.

Los ficheros de texto de `src/` hacen de código: lo que importa es cómo se crean, se cambian y se
unen las ramas.

## Equipo

| Persona | Usuario de GitHub |
|---|---|
| Carlos Izquierdo Guzmán | [Merce24](https://github.com/Merce24) |
| David Muñoz Sánchez | [davidmunozsanchez](https://github.com/davidmunozsanchez) |

## Ramas

`main` es la rama principal: solo recibe una tarea cuando está terminada y funciona.

| Rama | Para qué | Quién trabaja en ella | Responsable |
|---|---|---|---|
| `main` | Versión estable | Solo recibe las uniones de las tareas | Los dos |
| `tarea1-tareas-con-pasos` | Tarea 1: tareas personales divididas en pasos (tarea 3.2.1 del plan) | David y Carlos | **David** |
| `Tarea1_David` | Parte de David en la tarea 1: la tarea y su horario (`src/tareas/tarea.txt`) | David | David |
| `Tarea1_Carlos` | Parte de Carlos en la tarea 1: los pasos con pictogramas (`src/tareas/pasos.txt`) | Carlos | Carlos |
| `tarea2-avisos-reloj` | Tarea 2: avisos y reloj visual (tarea 3.4 del plan) | David y Carlos | **Carlos** |
| `Tarea2_Carlos` | Parte de Carlos en la tarea 2: los avisos (`src/avisos/avisos.txt`) | Carlos | Carlos |
| `Tarea2_David` | Parte de David en la tarea 2: el reloj visual (`src/avisos/reloj.txt`) | David | David |
| `PAP-1-aviso-fin-reloj` | Corrección de la incidencia PAP-1 de Jira (versión v1.1.1) | David | David |
| `PAP-2-enlace-jira-readme` | Tarea PAP-2 de Jira: enlace al proyecto desde este README | David | David |
| `docs-rama-dev-recomendada` | Explicación de la rama `dev` recomendada, en este README | David | David |
| `docs-readme-ramas` | Las tres filas anteriores de esta tabla | David | David |

Cómo se trabaja:

1. El responsable de cada tarea crea su rama desde `main` con los ficheros iniciales.
2. Cada miembro crea su rama personal desde la de la tarea, hace al menos dos *commits* y la une
   a la rama de la tarea.
3. Cuando los dos han terminado, el responsable une la rama de la tarea a `main`.
4. Con las dos tareas en `main`, se etiqueta la versión **v1.1.0**.

Cada persona toca ficheros distintos dentro de una tarea, así que las uniones no tienen conflictos.
Las ramas no se borran al unirlas, para que se pueda ver todo el recorrido.

### Lo recomendable: una rama de desarrollo antes de `main`

Aquí las tareas se unen directamente a `main` porque lo pide el cuaderno de la práctica. En un
proyecto real lo recomendable es tener una rama de desarrollo, `dev`:

- las ramas de las tareas se unen a `dev`, donde se integran y se prueban juntas;
- a `main` solo pasan los cambios mayores ya estables, desde `dev`, cuando se cierra una versión, y
  cada paso a `main` lleva su etiqueta;
- las correcciones urgentes (como una incidencia en producción) pueden salir de `main` y volver
  también a `dev`.

Así `main` contiene siempre una versión publicada y `dev`, el trabajo del día a día. Es el modelo
Git Flow que recoge el Tema 9 de la asignatura.

## Versiones

Las versiones siguen el versionado semántico (MAYOR.MENOR.PARCHE):

- **v1.0.0**: la primera etiqueta, puesta al empezar, solo con este README.
- **v1.1.0**: las dos tareas terminadas y unidas a `main`. Sube el número menor porque añade
  funciones.
- **v1.1.1**: la corrección de la incidencia PAP-1 de Jira. Sube el número de parche porque solo
  corrige un error.

## Incidencias

Las incidencias se llevan en el proyecto de Jira
[Paso a Paso (PAP)](https://da01musa.atlassian.net/jira/software/projects/PAP), conectado con este
repositorio. La rama y el *commit* que
resuelven una incidencia llevan su clave al principio (por ejemplo, `PAP-1-...` y
`PAP-1 Corrige ...`), y así Jira los muestra en la incidencia.
