<img width="1500" height="360" alt="IntroduccionyObjetivos" src="https://github.com/user-attachments/assets/37a9c62e-ad7f-47b6-abd3-9f54873e230f" />
## Introducción

<p align="justify">
Este trabajo se enmarca en la asignatura de <b>Gestión de Proyectos Software</b> y tiene como objetivo profundizar en la <b>integración entre herramientas de gestión de tareas y el desarrollo de software</b>. Se centra en la conexión entre <b>Jira</b> y los <b>repositorios de GitHub</b>, utilizando mecanismos como <b>Smart Commits</b> y un flujo de trabajo basado en <b>GitFlow</b>.
</p>

<p align="justify">
La práctica se desarrolla sobre un proyecto definido en la asignatura <b>Arquitecturas Software para Entornos Empresariales</b>, compuesto por tres microservicios (<b>Usuarios, Contenidos y Recomendaciones</b>) y un módulo de <b>frontend</b>. Cada microservicio sigue un proceso iterativo mediante <b>sprints</b>, gestionando requisitos, tareas y subtareas en <b>Jira</b>, mientras que el código se organiza en <b>ramas asociadas a cada historia de usuario</b>, asegurando trazabilidad entre planificación, implementación y verificación.
</p>

<p align="justify">
El trabajo busca tanto la <b>integración técnica</b> entre herramientas como el desarrollo de competencias clave en la industria: <b>control de versiones distribuido, gestión colaborativa de proyectos, seguimiento del esfuerzo</b> y disciplina en la <b>integración de código</b>, replicando un <b>entorno de desarrollo realista</b> donde la organización del trabajo y la calidad del software dependen de la coordinación efectiva del equipo y del uso correcto de las herramientas tecnológicas.
</p>

---

## Objetivos

<p align="justify">
El trabajo tiene como finalidad establecer un <b>entorno de desarrollo integrado</b> que combine la gestión de requisitos, la planificación del esfuerzo y el control de versiones mediante herramientas utilizadas en la industria. Los objetivos específicos son:
</p>

1. <b>Integrar Jira y GitHub:</b> Configurar la conexión para utilizar <b>Smart Commits</b>, asegurando trazabilidad directa entre actividades de desarrollo y elementos del backlog.  
2. <b>Aplicar GitFlow:</b> Estructurar el repositorio con ramas estables y ramas de funcionalidad asociadas a historias de usuario, garantizando un control riguroso del ciclo de vida del código.  
3. <b>Organizar mediante sprints:</b> Utilizar Jira para la planificación, descomposición del trabajo en historias de usuario, tareas y subtareas, permitiendo un seguimiento detallado del progreso en cada iteración.  
4. <b>Registrar tiempo y esfuerzo:</b> Mediante la imputación en Jira, generar métricas sobre carga de trabajo, distribución de responsabilidades y avance global del proyecto.  
5. <b>Asegurar trazabilidad completa:</b> Vincular cada cambio en el repositorio a un elemento planificado, facilitando revisión y cumplimiento de criterios de calidad.  
6. <b>Desarrollar el proyecto ASEE:</b> Alcanzar aproximadamente un <b>90 % del desarrollo funcional previsto</b>, reconociendo la existencia de incidencias menores que se corregirán en la versión final.  
7. <b>Reproducir un entorno profesional:</b> Integrar metodologías ágiles, herramientas colaborativas y prácticas de control de versiones para simular un escenario real de desarrollo distribuido.  

---

## Descripción del proyecto y estructura

<p align="justify">
El proyecto se basa en una <b>arquitectura modular orientada a microservicios</b>, diseñada para permitir una separación clara de responsabilidades, facilitar la escalabilidad y promover el desarrollo autónomo de cada componente del sistema.
</p>

<p align="justify">
El sistema se estructura en <b>tres microservicios independientes</b> y un módulo adicional de <b>frontend</b>, que en conjunto implementan la funcionalidad requerida por el proyecto de la asignatura <i>Arquitecturas Software para Entornos Empresariales (ASEE)</i>. Cada microservicio gestiona un dominio funcional concreto y expone sus capacidades mediante <b>interfaces bien definidas</b>, asegurando una integración consistente entre ellos.
</p>

---

### Microservicio de Usuarios

<p align="justify">
El microservicio de <b>Usuarios</b> centraliza toda la lógica relacionada con la gestión de identidades, autenticación, perfiles y relaciones sociales dentro de la plataforma. Sus responsabilidades principales incluyen:
</p>

- Gestión de <b>usuarios y artistas</b>, considerando atributos específicos de los artistas, como nombre artístico u otra información asociada a su actividad.  
- Gestión de <b>tokens</b> y servicios de envío de correos electrónicos para recuperación de contraseñas, verificación de cuentas y otros procesos automáticos.  
- Integración con mecanismos de <b>autenticación externa</b>, incluyendo OAuth2 y login mediante Google.  
- Gestión de <b>redes sociales</b> asociadas a los perfiles de artistas.  
- Manejo del sistema de <b>seguimientos</b> entre usuarios y artistas, estableciendo relaciones de interés y actualizando la experiencia de la plataforma.  
- Gestión de <b>imágenes de perfil</b> para usuarios y artistas, utilizando servicios externos como Cloudinary.  
- Administración de <b>métodos de pago</b> para usuarios y métodos de cobro para artistas, habilitando la adquisición y monetización de contenido.  

> Este microservicio constituye la base del **Sprint 1** y proporciona el núcleo de identidad que el resto del sistema utiliza.

---

### Microservicio de Contenidos

<p align="justify">
El microservicio de <b>Contenidos</b> gestiona la información central de la plataforma, relacionada con la producción musical, la interacción de los usuarios y los procesos comerciales. Sus funciones principales incluyen:
</p>

- Gestión de <b>álbumes y canciones</b>, estableciendo relaciones jerárquicas entre ellos.  
- Gestión de <b>favoritos</b>, permitiendo a los usuarios marcar álbumes o canciones de interés.  
- Administración de <b>compras</b>, tanto de álbumes completos como de canciones individuales.  
- Gestión del <b>carrito de compra</b>, incluyendo ítems y flujo simulado de adquisición.  
- Gestión de <b>comentarios y valoraciones</b> asociados a canciones y álbumes.  
- Manejo de <b>contenido multimedia</b> (portadas y archivos de audio) mediante Cloudinary.  
- Gestión de <b>géneros musicales</b>, utilizados para clasificación y recomendaciones.  

> Este microservicio se desarrolló principalmente en el **Sprint 2** y se completó parcialmente en el **Sprint 3**.

---

### Microservicio de Recomendaciones

<p align="justify">
El microservicio de <b>Recomendaciones</b> proporciona funcionalidades inteligentes de contenido personalizado. Sus responsabilidades incluyen:
</p>

- Gestión de <b>preferencias de género</b> de usuarios o artistas, obtenidas explícita o implícitamente.  
- Generación de <b>recomendaciones personalizadas</b> basadas en géneros favoritos y actividad previa: canciones o álbumes comprados, marcados como favoritos o creados por artistas con estilos similares.  

> Este microservicio completa la funcionalidad del sistema en el **Sprint 3**.

---

### Frontend

<p align="justify">
El <b>frontend</b> actúa como punto de acceso para el usuario final. Consume los servicios expuestos por los microservicios y presenta una <b>interfaz unificada</b>, permitiendo gestionar autenticación, consulta e interacción con contenido, compras y recomendaciones personalizadas.
</p>

> Su integración ha evolucionado paralelamente al desarrollo del backend, incorporando funcionalidades conforme los microservicios se iban implementando.