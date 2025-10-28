## Introducción
Este informe documenta el proceso de configuración y gestión del proyecto GPS en JIRA, detallando las estrategias de conversión desde la planificación inicial, la asignación de tareas al equipo y el análisis de los informes generados por la herramienta.  

El objetivo es proporcionar una visión completa del estado actual del proyecto, las decisiones tomadas durante la planificación y las áreas que requieren atención para garantizar el éxito del desarrollo.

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

#### Distribución Temporal de las Épicas

![Distribución Épicas](https://github.com/user-attachments/assets/dceb8ce4-7704-4458-a2a3-d55ff80af7cb)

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

## Estado Actual del Proyecto y Análisis de Backlog

El equipo está trabajando activamente en detallar las descripciones, ajustar estimaciones, establecer dependencias y organizar el backlog. Las 40 tareas creadas recientemente demuestran que la planificación continúa evolucionando, con nuevas tareas identificadas a medida que el equipo profundiza en los detalles del sistema a construir.

<div align="center">
  <img src="URL_DE_LA_IMAGEN_ESTADO_GENERAL" alt="Estado General del Proyecto" />
</div>

La visualización del estado general de las actividades confirma que las **158 tareas del proyecto** están actualmente en estado **"To Do"**, representando el 100% del trabajo planificado.  

---

## Distribución de Tipos de Trabajo

<div align="center">
  <img src="URL_DE_LA_IMAGEN_TIPOS_TRABAJO" alt="Distribución de Tipos de Trabajo" />
</div>

El análisis de la distribución por tipos de trabajo revela que:  

- Las **subtareas** representan el **73% del trabajo total**, indicando un desglose detallado que facilita seguimiento, estimaciones precisas y detección temprana de impedimentos.  
- Las **historias de usuario** representan el **13% del trabajo**, actuando como contenedores lógicos para subtareas relacionadas y manteniendo visible la perspectiva de valor para el usuario.  
- Los **requisitos, épicas y tareas de calidad** tienen proporciones menores, reflejando su naturaleza más escasa pero fundamental.

Esta distribución muestra un proyecto bien estructurado con múltiples niveles de organización, desde visión estratégica hasta actividades operacionales diarias.

---

## Priorización de Actividades

<div align="center">
  <img src="URL_DE_LA_IMAGEN_PRIORIDADES" alt="Priorización de Actividades" />
</div>

- La mayoría de actividades (**~130**, 82%) tiene prioridad **Medium**, coherente con la fase inicial de planificación.  
- Prioridad **Highest** (~10 tareas, 6%) y **High** (~8 tareas, 5%) representan el **11%** del trabajo, enfocadas en elementos críticos del Sprint 1.  
- Prioridades **Low y Lowest** representan mejoras opcionales o documentación complementaria, asegurando foco en el trabajo esencial.

---

## Observaciones sobre los Sprints

- Todos los sprints muestran **"Sin promedio"** en la métrica de compromiso, esperado para un proyecto inicial sin histórico.  
- Ningún sprint tiene definido un **objetivo específico**, lo cual debe resolverse antes del inicio para proporcionar foco y dirección.  
- Las **horas recomendadas** aparecen como "Aún no disponible" debido a falta de histórico de velocidad.  
- La **distribución temporal** refleja un flujo lógico: Sprint 1 (base y análisis), Sprint 2 (pico de desarrollo) y Sprint 3 (integración y testing).  

---

## Alertas y Seguimiento

- **EP-03 (Microservicio de Usuarios, Sprint 2):** riesgo de retrasos por dependencias o complejidad técnica; requiere monitoreo cercano y posibles ajustes de recursos.  
- **EP-05 (Microservicio de Recomendaciones, Sprint 3):** riesgo menor pero crítico para final del proyecto; requiere plan de contingencia y priorización de funcionalidades esenciales.  

Estas alertas subrayan la necesidad de revisiones regulares del progreso real versus planificado.

---

## Conclusiones

### Fortalezas de la Planificación
- Estructura clara y jerárquica (épicas, historias, subtareas).  
- Nivel de desglose detallado (73% subtareas).  
- Carga de trabajo equilibrada y trazabilidad completa.  
- Flexibilidad en sprints y organización del trabajo.

### Áreas de Mejora Identificadas
- Definir **objetivos SMART** para cada sprint.  
- Revisar y calibrar estimaciones de EP-03 y EP-05.  
- Establecer velocidad del equipo en Sprint 1.  
- Completar asignación de tareas faltantes (ej. José María Gordillo).  
- Definir KPIs y métricas de seguimiento.

### Riesgos Identificados y Estrategias de Mitigación
- Desviación en estimaciones → revisión semanal y replanificación ágil.  
- Dependencias bloqueantes → identificar rutas críticas y monitorear daily standups.  
- Sobrecarga en Sprint 2 → monitoreo diario y reasignación de tareas si necesario.  
- Falta de tiempo para testing → integración de testing desde Sprint 1.  
- 19 tareas con vencimiento próximo → acción inmediata en kickoff Sprint 1.

### Próximos Pasos
- **Inmediato:** kickoff Sprint 1, definir objetivos SMART, validar estimaciones, establecer daily standups.  
- **Corto plazo (Sprint 1):** ejecución disciplinada, registrar tiempo real vs estimado, realizar retrospectiva.  
- **Medio plazo (Sprints 2 y 3):** aplicar lecciones aprendidas, optimizar flujo de trabajo, preparar documentación final.

---

## Referencias y Métricas Clave
- Documentación oficial JIRA: [https://support.atlassian.com/jira/](https://support.atlassian.com/jira/)  
- Guía Scrum: [https://scrumguides.org/](https://scrumguides.org/)  
- Planificación inicial del proyecto (Práctica 1)  
- Actas de reuniones del equipo  

**Métricas clave:**  
- Duración total: 6 semanas (28/10 – 6/12)  
- 3 sprints, total **206 horas**, promedio 68.67 h/sprint  
- **158 actividades** bajo 7 épicas, distribuidas en 5 miembros  
- **73% del trabajo en subtareas** → alto nivel de detalle para seguimiento efectivo

