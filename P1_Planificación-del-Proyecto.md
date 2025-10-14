
![Planificación del Proyecto](https://github.com/user-attachments/assets/4ca6dc5f-20b8-4fea-a8bf-e97050d3478e)

## Definición de sprints/iteraciones

El proyecto se estructura en **tres sprints principales** de una semana de duración cada uno, adaptados al calendario académico y a la disponibilidad del equipo.

Cada sprint se organiza de manera que se obtenga un incremento funcional del sistema al final de cada iteración, garantizando la entrega continua de valor y la validación progresiva de los requisitos definidos.

La planificación temporal total del desarrollo contempla una dedicación estimada de **206 horas**, distribuidas equilibradamente entre los tres sprints, lo que representa un aprovechamiento medio del **89%** de la capacidad del equipo.

- **Sprint 1 – Configuración e implementación base:** Enfocado en la configuración del entorno, la arquitectura del sistema y las funcionalidades esenciales para el inicio de sesión, registro y gestión de usuarios.

- **Sprint 2 – Desarrollo funcional y servicios principales:** Dedicado a la integración del módulo de reproducción, gestión de contenido musical y funcionalidades de interacción básica entre usuarios.

- **Sprint 3 – Pruebas, optimización y documentación final:** Orientado a la validación completa del sistema, la revisión de calidad, la documentación técnica y la presentación del producto final.

---

## Asignación de requisitos a sprints

La distribución de requisitos se ha realizado teniendo en cuenta la prioridad MoSCoW y la dependencia técnica entre ellos, garantizando que los elementos estructurales se desarrollen antes que las funcionalidades complementarias.

<br>

| Sprint | Duración | Horas estimadas | % Capacidad | Requisitos |
|--------|----------|-----------------|-------------|-----------|
| **Sprint 1** | Semana 1 | 70 h | 91% | RF-01, RF-02, RF-03, RF-05 + RNF-01, RNF-02, RNF-05, RNF-08, RNF-10, QA-03 |
| **Sprint 2** | Semana 2 | 71 h | 92% | RF-06, RF-07, RF-08, RF-09, RF-10, RF-11 + RNF-03, RNF-06, RNF-09, QA-01 |
| **Sprint 3** | Semana 3 | 65 h | 84% | RF-04, RF-12, RF-13, RF-14, RF-15, RF-16, RF-17, RF-18, RF-19, RF-20 + RNF-04, RNF-07, QA-02 |
| **Total** | 3 semanas | 206 h | 89% (media) | - |

<br>

Cada sprint sigue una estructura común con una duración de 1 semana, que incluye una reunión de planificación inicial donde se definen objetivos y tareas, una revisión semanal del progreso y resolución de incidencias, y cierra con una demostración del incremento funcional y definición de mejoras.

---

## Asignación de carga de trabajo por sprint y rol

La distribución de horas por sprint se ha realizado de manera proporcional a la capacidad estimada de cada rol, manteniendo un equilibrio constante de carga de trabajo durante todo el desarrollo.

<br>

| Miembro | Rol | Sprint 1 | Sprint 2 | Sprint 3 | Total |
|---------|-----|----------|----------|----------|-------|
| Eugenia | Product Owner | 13,5 h | 13,5 h | 13 h | 40 h |
| César | Scrum Master | 13,5 h | 13,5 h | 13 h | 40 h |
| José María | Tech Lead | 14,5 h | 15 h | 13 h | 42,5 h |
| Miguel Ángel | DevOps/QA | 14 h | 14 h | 13 h | 41 h |
| Alberto | Developer | 14,5 h | 15 h | 13 h | 42,5 h |
| **Total sprint** | | **70 h** | **71 h** | **65 h** | **206 h** |

<br>

---

## Planificación detallada por épica

Los requisitos se agrupan en épicas temáticas que representan áreas funcionales del sistema:

<br>

| Épica | Requisitos | Sprint | Descripción |
|-------|-----------|--------|------------|
| Arquitectura y seguridad base | RNF-01, RNF-02, RNF-08 | Sprint 1 | Diseño e implementación de microservicios, contenedorización y seguridad básica |
| Autenticación y gestión de usuarios | RF-01, RF-02, RF-03, RF-04 | Sprint 1 | Registro, login, logout y edición de perfil de usuario |
| Edición de perfil de usuario | RF-04 | Sprint 3 | Modificación de datos, validaciones y pruebas |
| Perfil artístico de músico | RF-05 | Sprint 2 | Creación y gestión del perfil público, CRUD y formulario frontend |
| Gestión de contenido musical | RF-06, RF-07, RF-08 | Sprint 2 | Subida de canciones, organización en álbumes y edición/eliminación |
| Exploración y reproducción de música | RF-09, RF-10, RF-11 | Sprint 2 | Búsqueda, filtrado, paginación y reproducción completa |
| Lista de favoritos | RF-12 | Sprint 3 | Implementación con persistencia y pruebas de integración |
| Valoración de canciones | RF-13 | Sprint 3 | Cálculo de valoraciones, promedios y pruebas |
| Comentarios | RF-14 | Sprint 3 | CRUD de comentarios con autor, fecha, validaciones y UI |
| Recomendaciones y estadísticas | RF-15, RF-16, RF-17 | Sprint 3 | Generación de recomendaciones, historial y métricas |
| Monetización simulada | RF-18, RF-19, RF-20 | Sprint 3 | Compra simulada, confirmación e historial de transacciones |

<br>

---

## Identificación del camino crítico

El camino crítico del proyecto ONDRA consiste en la secuencia de tareas interdependientes que determina la duración mínima del proyecto. Cualquier retraso afectará directamente la fecha de finalización.

- **Sprint 1: Infraestructura Técnica**
  - Arquitectura de microservicios (RNF-01): Diseño arquitectónico, configuración de servicios base y comunicación entre servicios
  - Contenedorización Docker (RNF-08): Dockerfiles, docker-compose y pruebas de despliegue local
  - Mecanismos de seguridad (RNF-02): Cifrado bcrypt, tokens JWT y pruebas de seguridad
  - Sistema de autenticación: Registro, login con validación de tokens y logout

- **Sprint 2: Funcionalidades Principales del Sistema Musical**
  - Subida de canciones (RF-06): Modelo de datos, endpoint, validación, almacenamiento y pruebas
  - Organización en álbumes (RF-07): CRUD de álbumes y asociación de canciones
  - Sistema de búsqueda (RF-09): Filtros, paginación e implementación de endpoint
  - Reproductor musical (RF-11): Controles de reproducción, streaming y pruebas exhaustivas

- **Sprint 3: Funcionalidades de Valor Añadido**
  - Sistema de recomendaciones (RF-15): Diseño, algoritmo basado en géneros, endpoint GET y pruebas
  - Monetización simulada (RF-18, RF-19, RF-20): Modelo de datos, endpoint de compra, token de pago, confirmación e historial
  - Pruebas de aceptación (QA-02): Validación completa de criterios de aceptación y reporte final

**Duración total del camino crítico:** 206 horas

Esta secuencia asegura que la infraestructura técnica esté completamente operativa antes de las funcionalidades principales y que el núcleo funcional se complete de manera secuencial, permitiendo que componentes de valor añadido se integren sobre una base sólida y validada.

---

## Gestión de riesgos

- **Riesgo 1: Retraso en la arquitectura base**
  - **Impacto:** Alto - Todas las funcionalidades dependen de ella
  - **Mitigación:** Revisión temprana de la arquitectura para asegurar que los elementos fundamentales estén correctamente implementados antes de avanzar

- **Riesgo 2: Integración frontend-backend**
  - **Impacto:** Alto - Errores en comunicación y gestión de datos
  - **Mitigación:** Validación continua de la interacción entre capas, garantizando que cada componente funcione correctamente antes de avanzar

- **Riesgo 3: Sobrecarga de trabajo en roles clave**
  - **Impacto:** Medio - Retrasos en desarrolladores y líder técnico
  - **Mitigación:** Priorización de tareas críticas, ajuste dinámico de la asignación de trabajo según carga real, postergación de funcionalidades secundarias si es necesario

---

## Herramientas utilizadas para la planificación

<br>

| Categoría | Herramienta | Uso principal |
|-----------|-------------|--------------|
| Planificación temporal | ProjectLibre | Diagrama de Gantt, asignación de recursos y dependencias |
| Cálculos y gráficos | Excel | Costes, distribución de horas por sprint y gráficas |
| Comunicación interna | Discord | Coordinación, reuniones virtuales y resolución de incidencias |
| Documentación / Wiki | GitHub | Gestión de wiki, registro de decisiones y documentación técnica |

<br>

El uso conjunto de estas herramientas ha permitido mantener una visión clara del progreso, mejorar la colaboración del equipo y asegurar la entrega progresiva de valor en cada iteración.