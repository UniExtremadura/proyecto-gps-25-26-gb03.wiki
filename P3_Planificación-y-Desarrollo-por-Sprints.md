<img alt="PlanificacionYDesarrollo" src="https://github.com/user-attachments/assets/3add4a29-b454-4645-837f-1db20f1583ed" />

<p align="justify">
La planificación del proyecto se estructuró en tres sprints, siguiendo el modelo ágil establecido y validado mediante la herramienta ProjectLibre. Esta planificación permitió estimar la capacidad del equipo y confirmar la viabilidad del reparto de horas propuesto para cada iteración.
</p>

<p align="justify">
El esfuerzo total se distribuyó de forma proporcional entre los distintos roles, manteniendo una carga equilibrada y asegurando la participación continua de todos los miembros del equipo. Durante el desarrollo fue necesario adaptar el flujo de trabajo a la situación de una integrante que no formaba parte del mismo grupo en la asignatura de ASEE. Para integrar sus aportaciones se emplearon herramientas de Git como <b>bundle</b> y <b>patch</b>, manteniendo la coherencia del proyecto y aprendiendo técnicas de intercambio de cambios en entornos distribuidos.
</p>

<p align="justify">
Los roles establecidos al inicio del proyecto se mantuvieron durante los tres sprints. El Scrum Master coordinó el trabajo del equipo y gestionó las integraciones en el repositorio, realizando los merges correspondientes y asegurando el correcto uso del flujo <b>GitFlow</b>.
</p>

---

## Sprint 1 - Infraestructura y autenticación de usuarios

<p align="justify">
El primer sprint se centró en la implementación completa del microservicio de <b>Usuarios</b>, proporcionando funcionalidades de autenticación, gestión de perfiles, seguimientos, métodos de pago e integración con servicios externos como Cloudinary y OAuth2.
</p>

<p align="justify">
Durante este sprint se abordaron 14 historias de usuario, todas finalizadas satisfactoriamente:
</p>

<div align="center">

| Código     | Historia de usuario                         | Responsable    | Prioridad | Fecha fin   |
|------------|--------------------------------------------|----------------|-----------|------------|
| SCRUM-200  | HU 01. Registro de usuario                  | Alberto        | Highest   | 30 oct 2025|
| SCRUM-201  | HU 02. Inicio de sesión                      | Alberto        | Highest   | 31 oct 2025|
| SCRUM-202  | HU 03. Cierre de sesión y recuperación     | Alberto        | High      | 31 oct 2025|
| SCRUM-203  | HU 04. Gestión perfil usuario               | César          | High      | 30 oct 2025|
| SCRUM-204  | HU 05. Gestión perfil artista               | César          | High      | 31 oct 2025|
| SCRUM-205  | HU 06. Sistema seguimientos                 | Eugenia        | Medium    | 30 oct 2025|
| SCRUM-206  | HU 07. Gestión imágenes                      | Eugenia        | Medium    | 30 oct 2025|
| SCRUM-207  | HU 08. Métodos pago usuario                 | Eugenia        | High      | 31 oct 2025|
| SCRUM-208  | HU 09. Métodos pago artista                 | Eugenia        | High      | 31 oct 2025|
| SCRUM-209  | HU 10. Redes sociales artista               | José María     | Low       | 30 oct 2025|
| SCRUM-210  | HU 11. Navegación y componentes compartidos| Miguel Ángel   | Medium    | 30 oct 2025|
| SCRUM-211  | HU 12. Autenticación de usuarios            | Miguel Ángel   | Highest   | 31 oct 2025|
| SCRUM-212  | HU 13. Gestión de perfil de usuario         | José María     | High      | 31 oct 2025|
| SCRUM-213  | HU 14. Gestión de perfil de artista         | José María     | High      | 3 nov 2025 |

</div>

---

## Sprint 2 - Gestión de contenido musical y reproducción funcional

<p align="justify">
El segundo sprint se centró en el microservicio de <b>Contenidos</b>, abarcando gestión completa de canciones y álbumes, sistema de reproducción, búsqueda de contenido y panel de administración para artistas.
</p>

<p align="justify">
Se abordaron 7 historias de usuario, todas finalizadas satisfactoriamente:
</p>

<div align="center">

| Código     | Historia de usuario                    | Responsable   | Prioridad | Fecha fin   |
|------------|---------------------------------------|---------------|-----------|------------|
| SCRUM-273  | HU 15. Sistema de Géneros y Cloudinary| Eugenia       | Medium    | 6 nov 2025 |
| SCRUM-274  | HU 16. CRUD Completo de Canciones     | César         | Highest   | 6 nov 2025 |
| SCRUM-275  | HU 17. CRUD Completo de Álbumes       | Miguel Ángel  | Highest   | 7 nov 2025 |
| SCRUM-276  | HU 18. Sistema de Productos y Ventas  | José María    | High      | 6 nov 2025 |
| SCRUM-277  | HU 19. Reproductor de Audio Completo  | Eugenia       | High      | 7 nov 2025 |
| SCRUM-278  | HU 20. Búsqueda y Exploración         | Alberto       | High      | 7 nov 2025 |
| SCRUM-279  | HU 21. Panel de Gestión para Artistas | José María    | High      | 7 nov 2025 |

</div>

---

## Sprint 3 - Funcionalidades sociales, recomendaciones y cierre

<p align="justify">
El tercer sprint completó funcionalidades pendientes del microservicio de Contenidos (carrito de compras, favoritos, comentarios y valoraciones) e implementó íntegramente el microservicio de <b>Recomendaciones</b>. También se abordaron mejoras de UI y páginas estáticas.
</p>

<p align="justify">
Se planificaron 9 historias de usuario, todas finalizadas satisfactoriamente:
</p>

<div align="center">

| Código     | Historia de usuario                          | Responsable   | Prioridad | Fecha fin   |
|------------|---------------------------------------------|---------------|-----------|------------|
| SCRUM-306  | HU 22. Sistema de Carrito de Compras        | José María    | Medium    | 13 nov 2025|
| SCRUM-307  | HU 23. Sistema de Favoritos Completo        | Miguel Ángel  | Medium    | 13 nov 2025|
| SCRUM-308  | HU 24. Sistema de Comentarios y Valoraciones| José María    | Medium    | 13 nov 2025|
| SCRUM-309  | HU 25. Carrito de Compras                    | Miguel Ángel  | Medium    | 13 nov 2025|
| SCRUM-310  | HU 26. Microservicio Recomendaciones Completo| Alberto      | Highest   | 14 nov 2025|
| SCRUM-311  | HU 27. Sistema de Favoritos y Comentarios   | Eugenia       | Medium    | 14 nov 2025|
| SCRUM-312  | HU 28. Sistema de Recomendaciones           | Miguel Ángel  | High      | 14 nov 2025|
| SCRUM-313  | HU 29. Páginas Estáticas                     | José María    | Low       | 14 nov 2025|
| SCRUM-314  | HU 30. Mejoras UI/UX y Testing Final        | César         | Highest   | 19 nov 2025|

</div>