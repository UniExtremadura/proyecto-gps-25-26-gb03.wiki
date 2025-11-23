## Uso de Git y Gitflow

La gestión del código fuente se ha llevado a cabo mediante Git, utilizando GitHub como plataforma de alojamiento y colaboración. Para estructurar el trabajo se adoptó el modelo GitFlow, que permite organizar el desarrollo en ramas especializadas y facilita la integración del código generado por los distintos miembros del equipo.

---

## Estructura de ramas utilizada

Los repositorios se organizaron siguiendo la estructura estándar de GitFlow, con las siguientes ramas principales:

- **main**: rama principal que contiene el código estable y las versiones oficiales del proyecto.
- **develop**: rama de integración donde se consolida el trabajo completado en cada sprint antes de su paso a producción.
- **SCRUM-XXX-descripción**: ramas de funcionalidad asociadas a cada historia de usuario, derivadas de develop y nombradas según el identificador de Jira correspondiente.

---

## Creación de ramas por historia de usuario

Cada historia de usuario planificada en Jira fue desarrollada en una rama específica, siguiendo la convención de nomenclatura SCRUM-XXX-descripción. Esta estrategia permitió:

- Mantener el código de cada funcionalidad aislado hasta su finalización.
- Facilitar la revisión del trabajo antes de su integración.
- Asegurar la trazabilidad completa entre las tareas de Jira y los cambios realizados en el repositorio.

---

## Commits vinculados a Jira

Como se mencionó anteriormente, todos los commits realizados en el repositorio siguieron la convención de incluir el identificador de la historia de usuario correspondiente, tanto en el mensaje descriptivo como también se realizó mediante Smart Commits para actualizar automáticamente el estado de las tareas en Jira.

Se mantuvo la norma de realizar un **commit por tarea o subtarea**, garantizando que cada cambio quedara correctamente documentado y asociado a su elemento correspondiente.