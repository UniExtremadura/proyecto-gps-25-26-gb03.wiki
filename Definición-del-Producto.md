# **ONDRA**

![Ondra Banner](https://github.com/user-attachments/assets/a834f2e5-c327-4a12-bb5a-31a76078866a)

# Introducción  
El presente documento describe la planificación y diseño conceptual de **Ondra**, una plataforma web para la distribución y reproducción de música en línea, concebida como un prototipo académico inspirado en **Bandcamp**.  

La propuesta tiene una doble vertiente:  
- **Usuarios finales**: ofrecer un entorno sencillo e intuitivo para explorar, reproducir y organizar contenidos musicales.  
- **Artistas**: brindar un espacio digital para publicar y gestionar sus obras musicales de forma accesible y estructurada.  

Desde una perspectiva de negocio, **Ondra** se fundamenta en la creciente demanda de plataformas que integren **acceso inmediato a la música, personalización de la experiencia y cercanía con los creadores**. El prototipo busca demostrar cómo un enfoque basado en **arquitectura de microservicios** puede sostener un modelo **escalable, modular y orientado al usuario**, incluso en un contexto académico.  

### Supuestos iniciales  
- **Ondra** funcionará en un entorno educativo y controlado, con un número limitado de usuarios y contenidos.  
- La pasarela de pagos y otros servicios externos se implementarán de manera **simulada**.  
- Las recomendaciones se basarán en **preferencias iniciales del usuario**, sin recurrir a algoritmos avanzados de aprendizaje automático.  
- La infraestructura será dimensionada para soportar únicamente **fases de prueba y demostración**.  

### Objetivos estratégicos  
- **Accesibilidad**: garantizar una experiencia clara, intuitiva y multiplataforma.  
- **Escalabilidad**: diseñar la arquitectura para admitir crecimiento futuro de usuarios, datos y funcionalidades.  
- **Valor educativo**: servir como prototipo académico que aplique buenas prácticas de ingeniería de software.  
- **Soporte a los artistas**: proporcionar un canal de visibilidad y gestión de contenidos para creadores independientes.  
- **Personalización**: ofrecer recomendaciones y funciones básicas adaptadas a las preferencias de los usuarios.  

# Funcionalidades principales  
Las funcionalidades clave de **Ondra** se organizan en torno a los distintos perfiles de usuario y a los servicios esenciales de la plataforma:  

- **Gestión de cuentas y autenticación**: registro de usuarios, inicio de sesión seguro y administración de roles.  
- **Exploración del catálogo**: búsqueda y filtrado de canciones, álbumes y artistas.  
- **Reproducción musical**: reproductor integrado con controles básicos de streaming.  
- **Gestión de contenidos para artistas**: publicación, edición y administración de canciones y álbumes.  
- **Interacción social básica**: creación de listas de reproducción, posibilidad de seguir a artistas y comentar contenidos.  
- **Recomendaciones**: generación de sugerencias musicales basadas en preferencias iniciales de los usuarios.  
- **Interfaz intuitiva**: diseño responsivo y accesible, orientado a la usabilidad.  