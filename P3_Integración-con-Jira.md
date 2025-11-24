<img width="1500" height="360" alt="IntegracionConJira" src="https://github.com/user-attachments/assets/42fa55e0-1f7a-4c06-9df7-f8b80e8b4b18" />
<p align="justify">

La gestión del proyecto se ha llevado a cabo mediante <b>Jira</b>, herramienta que ha permitido organizar el trabajo en sprints, realizar el seguimiento del progreso y vincular las tareas con los cambios realizados en el repositorio de GitHub.
</p>

<hr>

<h2>Configuración del enlace con GitHub</h2>

<p align="justify">
Para establecer la conexión entre Jira y GitHub se configuró la integración nativa proporcionada por Atlassian, que permite asociar automáticamente commits, ramas y pull requests con las incidencias correspondientes en Jira. Esta configuración se realizó al inicio del proyecto y se mantuvo activa durante los tres sprints.
</p>

<p align="justify">
La integración permitió visualizar directamente en cada historia de usuario los commits asociados, las ramas creadas y el estado de las integraciones realizadas, facilitando la revisión del trabajo por parte del Scrum Master y el resto del equipo.
</p>

<hr>

<h2>Uso de Smart Commits</h2>

<p align="justify">
Los <b>Smart Commits</b> fueron el mecanismo principal utilizado para vincular los cambios en el código con las tareas planificadas en Jira. Para asegurar una trazabilidad clara entre el desarrollo y el backlog, se estableció como norma que cada commit incluyera el identificador de la historia de usuario correspondiente, junto con una descripción concisa del trabajo realizado. Esto permitió mantener una relación directa entre cada modificación y la tarea asociada, facilitando el seguimiento del avance del proyecto.
</p>

<p align="justify">
Además de esta convención básica, se emplearon comandos específicos de Jira que permitieron automatizar diversas acciones dentro del flujo de trabajo. Estos comandos se utilizaron para actualizar estados, añadir comentarios y registrar el tiempo invertido. Los más utilizados fueron:
</p>

<ul>
  <li><b>Transición de estado:</b> <code>#in-progress</code>, <code>#done</code></li>
  <li><b>Comentarios asociados al commit:</b> <code>#comment</code></li>
  <li><b>Imputación de tiempo dedicado:</b> <code>#time</code></li>
</ul>

<p align="justify">
El uso de estos comandos garantizó que la información operativa quedara reflejada en Jira sin necesidad de intervenciones manuales adicionales. Asimismo, se mantuvo la práctica de realizar un commit por tarea o subtarea, con el fin de conservar una documentación precisa y ordenada.
</p>

<p align="justify">
A continuación se muestra un ejemplo de Smart Commit para la <b>HU-23</b>:
</p>

```text
SCRUM-307 #comment HU 23 - Sistema de Favoritos Completo completada #time 4h #done
SCRUM-318 #comment HU 23.1 - Modelo y endpoints CRUD favoritos completada #time 2h #done
SCRUM-319 #comment HU 23.2 - Verificación de favoritos completada #time 2h #done
```

<hr>

<h2>Informes y métricas</h2>

<p align="justify">
Jira se empleó para generar diversos informes que permitieron monitorizar el avance del proyecto y analizar la distribución del esfuerzo entre los miembros del equipo. Los principales informes generados fueron:
</p>

<ul>
  <li><b>Gráficos de trabajo hecho:</b> muestran la cantidad de tareas completadas en cada iteración, permitiendo evaluar el rendimiento del equipo.</li>
  <li><b>Diagramas de trabajo pendiente:</b> representan las tareas aún por finalizar, facilitando la identificación de posibles retrasos o acumulaciones de trabajo.</li>
  <li><b>Diagrama de flujo acumulado (CFD):</b> proporciona una visión global del estado del proyecto, reflejando la evolución del trabajo en las distintas etapas del flujo.</li>
  <li><b>Informe de velocidad:</b> recoge la cantidad de trabajo completado en cada sprint, permitiendo analizar la capacidad del equipo y realizar estimaciones más fiables.</li>
</ul>

<p align="justify">
Estos informes se exportaron y se incluyen como anexos en el presente documento, proporcionando evidencia del seguimiento continuo realizado.
</p>