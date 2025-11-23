## Introducción

Este trabajo se enmarca en la asignatura de **Gestión de Proyectos Software** y tiene como objetivo profundizar en la **integración entre herramientas de gestión de tareas y el desarrollo de software**. Se centra en la conexión entre **Jira** y los **repositorios de GitHub**, utilizando mecanismos como **Smart Commits** y un flujo de trabajo basado en **GitFlow**.

La práctica se desarrolla sobre un proyecto definido en la asignatura **Arquitecturas Software para Entornos Empresariales**, compuesto por tres microservicios (**Usuarios, Contenidos y Recomendaciones**) y un módulo de **frontend**. Cada microservicio sigue un proceso iterativo mediante **sprints**, gestionando requisitos, tareas y subtareas en **Jira**, mientras que el código se organiza en **ramas asociadas a cada historia de usuario**, asegurando trazabilidad entre planificación, implementación y verificación.

El trabajo busca tanto la **integración técnica** entre herramientas como el desarrollo de competencias clave en la industria: **control de versiones distribuido, gestión colaborativa de proyectos, seguimiento del esfuerzo** y disciplina en la **integración de código**, replicando un **entorno de desarrollo realista** donde la organización del trabajo y la calidad del software dependen de la coordinación efectiva del equipo y del uso correcto de las herramientas tecnológicas.

--- 

## Objetivos

El trabajo tiene como finalidad establecer un **entorno de desarrollo integrado** que combine la gestión de requisitos, la planificación del esfuerzo y el control de versiones mediante herramientas utilizadas en la industria. Los objetivos específicos son:

1. **Integrar Jira y GitHub:** Configurar la conexión para utilizar **Smart Commits**, asegurando trazabilidad directa entre actividades de desarrollo y elementos del backlog.

2. **Aplicar GitFlow:** Estructurar el repositorio con ramas estables y ramas de funcionalidad asociadas a historias de usuario, garantizando un control riguroso del ciclo de vida del código.

3. **Organizar mediante sprints:** Utilizar Jira para la planificación, descomposición del trabajo en historias de usuario, tareas y subtareas, permitiendo un seguimiento detallado del progreso en cada iteración.

4. **Registrar tiempo y esfuerzo:** Mediante la imputación en Jira, generar métricas sobre carga de trabajo, distribución de responsabilidades y avance global del proyecto.

5. **Asegurar trazabilidad completa:** Vincular cada cambio en el repositorio a un elemento planificado, facilitando revisión y cumplimiento de criterios de calidad.

6. **Desarrollar el proyecto ASEE:** Alcanzar aproximadamente un **90 % del desarrollo funcional previsto**, reconociendo la existencia de incidencias menores que se corregirán en la versión final.

7. **Reproducir un entorno profesional:** Integrar metodologías ágiles, herramientas colaborativas y prácticas de control de versiones para simular un escenario real de desarrollo distribuido.

---

## Descripción del proyecto y estructura

El proyecto se basa en una **arquitectura modular orientada a microservicios**, diseñada para permitir una separación clara de responsabilidades, facilitar la escalabilidad y promover el desarrollo autónomo de cada componente del sistema.

El sistema se estructura en **tres microservicios independientes** y un módulo adicional de **frontend**, que en conjunto implementan la funcionalidad requerida por el proyecto de la asignatura *Arquitecturas Software para Entornos Empresariales (ASEE)*. Cada microservicio gestiona un dominio funcional concreto y expone sus capacidades mediante **interfaces bien definidas**, asegurando una integración consistente entre ellos.

---

### Microservicio de Usuarios

El microservicio de **Usuarios** centraliza toda la lógica relacionada con la gestión de identidades, autenticación, perfiles y relaciones sociales dentro de la plataforma. Sus responsabilidades principales incluyen:

- Gestión de **usuarios y artistas**, considerando atributos específicos de los artistas, como nombre artístico u otra información asociada a su actividad.
- Gestión de **tokens** y servicios de envío de correos electrónicos para recuperación de contraseñas, verificación de cuentas y otros procesos automáticos.
- Integración con mecanismos de **autenticación externa**, incluyendo OAuth2 y login mediante Google.
- Gestión de **redes sociales** asociadas a los perfiles de artistas.
- Manejo del sistema de **seguimientos** entre usuarios y artistas, estableciendo relaciones de interés y actualizando la experiencia de la plataforma.
- Gestión de **imágenes de perfil** para usuarios y artistas, utilizando servicios externos como Cloudinary.
- Administración de **métodos de pago** para usuarios y métodos de cobro para artistas, habilitando la adquisición y monetización de contenido.

> Este microservicio constituye la base del **Sprint 1** y proporciona el núcleo de identidad que el resto del sistema utiliza.

---

### Microservicio de Contenidos

El microservicio de **Contenidos** gestiona la información central de la plataforma, relacionada con la producción musical, la interacción de los usuarios y los procesos comerciales. Sus funciones principales incluyen:

- Gestión de **álbumes y canciones**, estableciendo relaciones jerárquicas entre ellos.
- Gestión de **favoritos**, permitiendo a los usuarios marcar álbumes o canciones de interés.
- Administración de **compras**, tanto de álbumes completos como de canciones individuales.
- Gestión del **carrito de compra**, incluyendo ítems y flujo simulado de adquisición.
- Gestión de **comentarios y valoraciones** asociados a canciones y álbumes.
- Manejo de **contenido multimedia** (portadas y archivos de audio) mediante Cloudinary.
- Gestión de **géneros musicales**, utilizados para clasificación y recomendaciones.

> Este microservicio se desarrolló principalmente en el **Sprint 2** y se completó parcialmente en el **Sprint 3**.

---

### Microservicio de Recomendaciones

El microservicio de **Recomendaciones** proporciona funcionalidades inteligentes de contenido personalizado. Sus responsabilidades incluyen:

- Gestión de **preferencias de género** de usuarios o artistas, obtenidas explícita o implícitamente.
- Generación de **recomendaciones personalizadas** basadas en géneros favoritos y actividad previa: canciones o álbumes comprados, marcados como favoritos o creados por artistas con estilos similares.

> Este microservicio completa la funcionalidad del sistema en el **Sprint 3**.

---

### Frontend

El **frontend** actúa como punto de acceso para el usuario final. Consume los servicios expuestos por los microservicios y presenta una **interfaz unificada**, permitiendo gestionar:

- Autenticación de usuarios.
- Consulta e interacción con contenido.
- Compras y gestión de favoritos.
- Recomendaciones personalizadas.

> Su integración ha evolucionado paralelamente al desarrollo del backend, incorporando funcionalidades conforme los microservicios se iban implementando.