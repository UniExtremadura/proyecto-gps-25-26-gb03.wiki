## 6. Gestión del Código Fuente

La gestión del código fuente se ha llevado a cabo mediante **Git**, utilizando **GitHub** como plataforma de alojamiento y colaboración. Para estructurar el trabajo se adoptó el modelo **GitFlow**, que permite organizar el desarrollo en ramas especializadas y facilita la integración continua del código generado por los distintos miembros del equipo.

---

### 6.1. Estructura de ramas utilizada

Los repositorios se organizaron siguiendo la estructura estándar de **GitFlow**, con las siguientes ramas principales:

- **main**: contiene el código estable y las versiones oficiales del proyecto.  
- **develop**: rama de integración donde se consolida el trabajo completado en cada sprint antes de su paso a producción.  
- **SCRUM-XXX-descripcion**: ramas de funcionalidad asociadas a cada historia de usuario, derivadas de *develop* y nombradas según el identificador correspondiente en Jira.

---

### 6.2. Creación de ramas por historia de usuario

Cada historia de usuario planificada en Jira fue desarrollada en una rama específica siguiendo la convención de nomenclatura SCRUM-XXX-descripcion. Esta estrategia permitió:

- Mantener el código de cada funcionalidad aislado hasta su finalización.  
- Facilitar la revisión del trabajo antes de su integración.  
- Asegurar la trazabilidad completa entre las tareas de Jira y los cambios realizados en el repositorio.

---

### 6.3. Commits vinculados a Jira

Todos los commits realizados siguieron la convención de incluir el **identificador de la historia de usuario**, junto con un mensaje descriptivo del cambio realizado.

Además, se utilizaron **Smart Commits** para actualizar automáticamente el estado de las tareas en Jira.

Se mantuvo la norma de realizar **un commit por tarea o subtarea**, garantizando que cada cambio quedara correctamente documentado y vinculado a su elemento correspondiente del backlog. Esta disciplina facilitó tanto la revisión del historial como la comprensión del progreso del proyecto.

---

### 6.4. Árbol de commits y merges

Una vez finalizadas y verificadas, las ramas de funcionalidad fueron integradas en la rama **develop** mediante *merge* utilizando la opción **non fast-forward**(--no-ff). Esta práctica permitió:

- Preservar el historial completo de commits.  
- Mantener visible la estructura de ramas dentro del árbol de Git.  
- Garantizar una trazabilidad clara del desarrollo.

El **Scrum Master** supervisó y ejecutó estas integraciones, verificando que el código cumpliera con los criterios de calidad establecidos y resolviendo posibles conflictos. Gracias a ello, la rama *develop* se mantuvo estable y alineada con el avance real del proyecto.

Al finalizar los tres sprints, la rama *develop* fue preparada para su futura integración en *main*, consolidando una versión funcional correspondiente al 90% del desarrollo planificado en la asignatura ASEE. Sin embargo, no se realizó el merge hacia *main*, ya que se decidió reservar la rama principal para incorporar el 10% restante del trabajo pendiente.  
De este modo, se garantizó que **main** reflejara únicamente una entrega totalmente cerrada y estable.

Los gráficos detallados del árbol de commits y del flujo de merges, generados a partir del historial del repositorio, se incluyen en el **Anexo 2**, donde se muestra de manera visual la estructura de ramas y las integraciones realizadas.
