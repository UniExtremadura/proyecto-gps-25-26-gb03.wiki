<img width="1500" height="360" alt="UsodeGityGitflow" src="https://github.com/user-attachments/assets/4587f596-fdcc-4dc0-a7bc-c549c48e8049" />

<p align="justify">
La gestión del código fuente se ha llevado a cabo mediante <b>Git</b>, utilizando <b>GitHub</b> como plataforma de alojamiento y colaboración. Para estructurar el trabajo se adoptó el modelo <b>Gitflow</b>, que permite organizar el desarrollo en ramas especializadas y facilita la integración continua del código generado por los distintos miembros del equipo.
</p>

<hr>

<h3>Estructura de ramas utilizada</h3>

<p align="justify">
Los repositorios se organizaron siguiendo la estructura estándar de <b>GitFlow</b>, con las siguientes ramas principales:
</p>

<ul>
  <li><b>main</b>: contiene el código estable y las versiones oficiales del proyecto.</li>
  <li><b>develop</b>: rama de integración donde se consolida el trabajo completado en cada sprint antes de su paso a producción.</li>
  <li><b>SCRUM-XXX-descripcion</b>: ramas de funcionalidad asociadas a cada historia de usuario, derivadas de <i>develop</i> y nombradas según el identificador correspondiente en Jira.</li>
</ul>

<hr>

<h3>Creación de ramas por historia de usuario</h3>

<p align="justify">
Cada historia de usuario planificada en Jira fue desarrollada en una rama específica siguiendo la convención de nomenclatura SCRUM-XXX-descripcion. Esta estrategia permitió:
</p>

<ul>
  <li>Mantener el código de cada funcionalidad aislado hasta su finalización.</li>
  <li>Facilitar la revisión del trabajo antes de su integración.</li>
  <li>Asegurar la trazabilidad completa entre las tareas de Jira y los cambios realizados en el repositorio.</li>
</ul>

<hr>

<h3>Commits vinculados a Jira</h3>

<p align="justify">
Todos los commits realizados siguieron la convención de incluir el <b>identificador de la historia de usuario</b>, junto con un mensaje descriptivo del cambio realizado. Además, se utilizaron <b>Smart Commits</b> para actualizar automáticamente el estado de las tareas en Jira.
</p>

<p align="justify">
Se mantuvo la norma de realizar <b>un commit por tarea o subtarea</b>, garantizando que cada cambio quedara correctamente documentado y vinculado a su elemento correspondiente del backlog. Esta disciplina facilitó tanto la revisión del historial como la comprensión del progreso del proyecto.
</p>

<hr>

<h3>Árbol de commits y merges</h3>

<p align="justify">
Una vez finalizadas y verificadas, las ramas de funcionalidad fueron integradas en la rama <b>develop</b> mediante <i>merge</i> utilizando la opción <b>non fast-forward (--no-ff)</b>. Esta práctica permitió:
</p>

<ul>
  <li>Preservar el historial completo de commits.</li>
  <li>Mantener visible la estructura de ramas dentro del árbol de Git.</li>
  <li>Garantizar una trazabilidad clara del desarrollo.</li>
</ul>

<p align="justify">
El <b>Scrum Master</b> supervisó y ejecutó estas integraciones, verificando que el código cumpliera con los criterios de calidad establecidos y resolviendo posibles conflictos. Gracias a ello, la rama <i>develop</i> se mantuvo estable y alineada con el avance real del proyecto.
</p>

<p align="justify">
Al finalizar los tres sprints, la rama <i>develop</i> fue preparada para su futura integración en <i>main</i>, consolidando una versión funcional correspondiente al 90% del desarrollo planificado en la asignatura ASEE. Sin embargo, no se realizó el merge hacia <i>main</i>, ya que se decidió reservar la rama principal para incorporar el 10% restante del trabajo pendiente. De este modo, se garantizó que <b>main</b> reflejara únicamente una entrega totalmente cerrada y estable.
</p>

<p align="justify">
Los gráficos detallados del árbol de commits y del flujo de merges, generados a partir del historial del repositorio, se incluyen en el 
<a href="https://github.com/UniExtremadura/proyecto-gps-25-26-gb03/wiki/P3_Anexos#anexo-b--visualizacion-de-repositorios-en-github">
<b>Anexo B</b>
</a>, donde se muestra de manera visual la estructura de ramas y las integraciones realizadas.
</p>