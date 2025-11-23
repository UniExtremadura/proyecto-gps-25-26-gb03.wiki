# 5. Integración con Jira
La gestión del proyecto se ha llevado a cabo mediante Jira, herramienta que ha permitido organizar el trabajo en sprints, realizar el seguimiento del progreso y vincular las tareas con los cambios realizados en el repositorio de GitHub.

---

## 5.1. Configuración del enlace con GitHub
Para establecer la conexión entre Jira y GitHub se configuró la integración nativa proporcionada por Atlassian, que permite asociar automáticamente commits, ramas y pull requests con las incidencias correspondientes en Jira. Esta configuración se realizó al inicio del proyecto y se mantuvo activa durante los tres sprints.

La integración permitió visualizar directamente en cada historia de usuario los commits asociados, las ramas creadas y el estado de las integraciones realizadas, facilitando la revisión del trabajo por parte del Scrum Master y el resto del equipo. 

---

## 5.2. Uso de Smart Commits
Los Smart Commits fueron el mecanismo principal utilizado para vincular los cambios en el código con las tareas planificadas en Jira. Para asegurar una trazabilidad clara entre el desarrollo y el backlog, se estableció como norma que cada commit incluyera el identificador de la historia de usuario correspondiente, junto con una descripción concisa del trabajo realizado. Esto permitió mantener una relación directa entre cada modificación y la tarea asociada, facilitando el seguimiento del avance del proyecto.

Además de esta convención básica, se emplearon comandos específicos de Jira que permitieron automatizar diversas acciones dentro del flujo de trabajo. Estos comandos se utilizaron para actualizar estados, añadir comentarios y registrar el tiempo invertido. Los más utilizados fueron:

* **Transición de estado:** `#in-progress`, `#done`
* **Comentarios asociados al commit:** `#comment`
* **Imputación de tiempo dedicado:** `#time`

El uso de estos comandos garantizó que la información operativa quedara reflejada en Jira sin necesidad de intervenciones manuales adicionales. Asimismo, se mantuvo la práctica de realizar un commit por tarea o subtarea, con el fin de conservar una documentación precisa y ordenada.

A continuación se muestra un ejemplo de Smart Commit para la **HU-23**:
<img width="722" height="153" alt="image" src="https://github.com/user-attachments/assets/679d07fc-a4fc-4f28-ac02-27939bbe3044" />

---

## 5.3. Informes y métricas
Jira se empleó para generar diversos informes que permitieron monitorizar el avance del proyecto y analizar la distribución del esfuerzo entre los miembros del equipo. Los principales informes generados fueron:

* **Gráficos de trabajo hecho:** muestran la cantidad de tareas completadas en cada iteración, permitiendo evaluar el rendimiento del equipo.
* **Diagramas de trabajo pendiente:** representan las tareas aún por finalizar, facilitando la identificación de posibles retrasos o acumulaciones de trabajo.
* **Diagrama de flujo acumulado (CFD):** proporciona una visión global del estado del proyecto, reflejando la evolución del trabajo en las distintas etapas del flujo.
* **Informe de velocidad:** recoge la cantidad de trabajo completado en cada sprint, permitiendo analizar la capacidad del equipo y realizar estimaciones más fiables.

Estos informes se exportaron y se incluyen como anexos en el presente documento, proporcionando evidencia del seguimiento continuo realizado.