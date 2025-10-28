<img width="1500" height="360" alt="banner jira" src="https://github.com/user-attachments/assets/2ba37242-2132-4aee-8581-5dcbe650b3a8" />

<br>
<br>

Este informe documenta la configuración y gestión del proyecto **ONDRA** del grupo **GB03 de GPS** en **JIRA**, una plataforma ágil para la planificación y coordinación del trabajo en equipo. El proyecto se basa en un sistema de **microservicios** organizado en **siete épicas** y desarrollado mediante la metodología **Scrum** en **tres sprints** del **29 de octubre al 18 de noviembre de 2025**.  

Se detalla la creación de la **organización y proyecto GB03-GPS25**, junto con la estructura formada por las épicas **EP-01 a EP-07**, que abarcan desde la **gestión del proyecto** hasta la **documentación y despliegue**. El objetivo es ofrecer una visión general de la planificación, estructura y decisiones clave que sustentan el desarrollo del sistema **ONDRA**.

---

## Configuración del Entorno

### Creación de la Organización y Proyecto
Se ha configurado el entorno de trabajo en JIRA siguiendo las especificaciones del enunciado de la práctica.  

- La organización se ha denominado **GB03-GPS25**.  
- Dentro de ella se ha creado el proyecto **GB03-GPS25**, utilizando la metodología **Scrum**.  
- Se planificaron **3 sprints** para cubrir el período completo de desarrollo desde el **29 de octubre hasta el 18 de noviembre de 2025**.

### Estructura del Proyecto
El proyecto se ha estructurado en **7 épicas principales** que representan las diferentes fases y componentes del desarrollo del sistema de microservicios. Estas épicas son:

1. **EP-01:** Gestión del proyecto  
2. **EP-02:** Planificación y Análisis  
3. **EP-03:** Microservicio de Usuarios  
4. **EP-04:** Microservicio de Contenidos  
5. **EP-05:** Microservicio de Recomendaciones  
6. **EP-06:** Integración y Testing  
7. **EP-07:** Documentación y Despliegue  

### Distribución Temporal de las Épicas
![Captura de pantalla 2025-10-29 002440](https://github.com/user-attachments/assets/664b6521-aea9-4c87-a83c-ec42ee69485c)

Como se puede observar en la imagen anterior, la distribución temporal de las épicas a lo largo de los tres sprints muestra una planificación coherente con el desarrollo incremental.  

- Algunas épicas como la **gestión del proyecto (EP-01)**, el **microservicio de contenidos (EP-04)** y la **integración y testing (EP-06)** se extienden a lo largo de múltiples sprints, dado que representan actividades transversales o que requieren continuidad.  
- Por el contrario, otras épicas están más concentradas en períodos específicos, permitiendo un **foco intenso en su desarrollo**.

---

## Estrategias de Conversión de Project a JIRA

### Uso de Épicas para Agrupar Tareas
Las épicas se han utilizado estratégicamente para representar módulos funcionales completos del sistema, agrupando todas las historias de usuario, requisitos y tareas relacionadas con cada componente específico.  

Esta decisión facilita la gestión del proyecto al nivel macro, permitiendo visualizar rápidamente el progreso de cada módulo principal del sistema. Cada épica actúa como un contenedor lógico que agrupa trabajo relacionado, lo que facilita tanto la planificación como el seguimiento del progreso.  

Por ejemplo, la épica del Microservicio de Usuarios contiene todas las historias de usuario relacionadas con el registro, autenticación y gestión de usuarios, y cada una de estas historias se desglosa posteriormente en subtareas específicas como el diseño de la base de datos, la implementación de la API REST y las pruebas unitarias correspondientes.

### Subtareas para Especificar y Dividir Trabajo
La creación de subtareas ha sido fundamental para lograr el nivel de detalle necesario en la planificación.  

Las subtareas cumplen tres propósitos principales en este proyecto:  

1. Permiten la especificación detallada de tareas complejas, desglosándolas en actividades más pequeñas y manejables que pueden completarse en períodos de tiempo razonables.  
2. Facilitan la división del trabajo cuando una tarea requiere la participación de múltiples miembros del equipo, permitiendo asignar diferentes aspectos de la misma funcionalidad a distintos desarrolladores según sus especializaciones.  
3. Ayudan a identificar oportunidades de paralelización del trabajo, donde varias subtareas pueden ejecutarse simultáneamente sin crear dependencias bloqueantes.  

Esta estrategia resulta especialmente útil en las historias de usuario complejas, donde cada subtarea puede tener un responsable específico y una estimación de tiempo independiente.

### Codificación y Nomenclatura
Se ha implementado un sistema de codificación consistente y descriptivo para todas las tareas del proyecto:  

- **Épicas:** prefijo `EP` seguido de un número correlativo (EP-01, EP-02, etc.).  
- **Historias de Usuario:** prefijo `HU` seguido de un número correlativo (HU-01, HU-02, etc.).  
- **Requisitos No Funcionales:** prefijo `RNF` seguido de un número correlativo (RNF-01, RNF-02, etc.).  
- **Tareas de QA / Calidad:** prefijo `QA` seguido de un número correlativo (QA-01, QA-02, etc.).  
- **Tareas de Gestión:** prefijo `MGT` seguido de un número correlativo (MGT-01, MGT-02, etc.).  
- **Tareas individuales de desarrollo:** prefijos descriptivos como "Microservicio de...", "Integración y...", "Documentación...".  

Esta convención permite ordenar tareas lógicamente en listas, facilita la identificación rápida de la fase del proyecto y simplifica búsquedas y filtros en JIRA. Mantener consistencia ayuda al equipo a comprender rápidamente la naturaleza y contexto de cada tarea.

### Configuración de Sprints
La planificación del proyecto se ha estructurado en **tres sprints** de aproximadamente una semana cada uno:

- **Sprint 1:** 29 de octubre – 5 de noviembre, 70 horas, enfocado en gestión inicial, planificación detallada y análisis de requisitos.  

<div align="center">
  <img width="356" height="549" alt="backlog sprint1" src="https://github.com/user-attachments/assets/4184e4a2-4afc-4af6-8119-189e3f36aacf" />
</div>

- **Sprint 2:** 5 – 12 de noviembre, 71 horas, enfocado en desarrollo activo de microservicios de usuarios y contenidos.  

<div align="center">
  <img width="354" height="498" alt="sprint 2 backlog" src="https://github.com/user-attachments/assets/6ede6ab2-4848-4ac1-8692-baaf33e70070" />
</div>

- **Sprint 3:** 12 - 19 de noviembre, 65 horas, enfocado en integración, testing y documentación final.  

<div align="center">
  <img width="357" height="499" alt="sprint3 backlog" src="https://github.com/user-attachments/assets/fb43f466-141a-468d-8c4c-66c321475e9b" />
</div>

---

## Análisis de Informes de JIRA
### Estado General del Proyecto

<p align="center">
![Captura de pantalla 2025-10-29 002847](https://github.com/user-attachments/assets/1dab86df-2054-453e-ad1e-ab4178ee95ee)
  <img width="934" height="64" alt="resumen" src="https://github.com/user-attachments/assets/7addb7e1-ec05-4234-b846-83c84955e9d3" />
</p>

Durante la última semana:

- No se han finalizado tareas, normal para la fase inicial de planificación.
- **134 tareas actualizadas** indican trabajo activo en definición y refinamiento de tareas.
- **40 tareas creadas recientemente** muestran evolución continua del backlog.

Actualmente, **158 tareas** están en estado **"To Do"** (100% del trabajo planificado).  
**19 tareas vencen en los próximos 7 días**, lo que requiere atención durante el kickoff del Sprint 1 para validar fechas y prerequisitos.

<p align="center">
  <img width="463" height="268" alt="dedr" src="https://github.com/user-attachments/assets/bf674ab9-defc-473d-91c2-eb213329d534" />
</p>

### Distribución de Tipos de Trabajo

<p align="center">
  <img width="448" height="257" alt="tipos trabajo" src="https://github.com/user-attachments/assets/913d384d-d926-4782-9747-42eba8531f8b" />
</p>

- **Subtareas:** 73% del total, reflejando un desglose detallado del trabajo.
- **Historias de usuario:** 13%, agrupando subtareas y manteniendo enfoque en el valor de negocio.
- **Requisitos, épicas y QA:** proporciones menores, pero fundamentales.

Este desglose permite seguimiento granular, mejor gestión diaria y detección temprana de impedimentos.

### Priorización de Actividades

<p align="center">
  <img width="447" height="252" alt="adadsdsd" src="https://github.com/user-attachments/assets/80839168-ff75-4025-8184-8b146d890b69" />
</p>

- **Medium:** 82% del total (≈130 tareas), apropiado para fase inicial.
- **Highest:** 6% (≈10 tareas)
- **High:** 5% (≈8 tareas)
- **Low y Lowest:** proporciones mínimas, reservadas para mejoras opcionales.

Estas prioridades guían al equipo durante la ejecución, permitiendo decisiones informadas sobre qué tareas abordar primero.