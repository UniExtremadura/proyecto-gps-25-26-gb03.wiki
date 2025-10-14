# ONDRA

![Ondra Banner](https://github.com/user-attachments/assets/a834f2e5-c327-4a12-bb5a-31a76078866a)

**Ondra** es una plataforma web para la distribución y reproducción de música en línea, concebida como un prototipo académico inspirado en **Bandcamp**.  

La propuesta tiene dos vertientes principales:  

- **Usuarios finales:** ofrecer un entorno sencillo e intuitivo para explorar, reproducir y organizar contenidos musicales.  
- **Artistas:** brindar un espacio digital para publicar y gestionar sus obras musicales de forma accesible y estructurada.  

Desde la perspectiva de negocio, **Ondra** se fundamenta en la creciente demanda de plataformas que integren **acceso inmediato a la música, personalización de la experiencia y cercanía con los creadores**. El prototipo demuestra cómo un enfoque basado en **arquitectura de microservicios** puede sostener un modelo **escalable, modular y orientado al usuario**, incluso en un contexto académico.

---

## Contexto
El desarrollo de **Ondra** se realiza en un entorno académico con el objetivo de aplicar **metodologías ágiles, patrones arquitectónicos modernos y buenas prácticas de ingeniería de software**.  

Se busca representar un caso práctico de aplicación realista de los conceptos estudiados, integrando las dimensiones **técnica, organizativa y de usuario** en un entorno controlado.

---

## Supuestos iniciales
- Funcionamiento en un entorno educativo y controlado, con un número limitado de usuarios y contenidos.  
- Pasarela de pagos y otros servicios externos implementados de manera **simulada**.  
- Recomendaciones basadas en **preferencias iniciales del usuario**, sin algoritmos avanzados de aprendizaje automático.  
- Infraestructura dimensionada para soportar únicamente **fases de prueba y demostración**.  
- Prioridad en la **modularidad y mantenibilidad** sobre optimización de rendimiento o escalabilidad masiva.

---

## Objetivos estratégicos
- **Accesibilidad:** experiencia clara, intuitiva y multiplataforma.  
- **Escalabilidad:** arquitectura preparada para crecimiento futuro de usuarios, datos y funcionalidades.  
- **Valor educativo:** prototipo académico aplicando buenas prácticas de ingeniería de software.  
- **Soporte a artistas:** canal de visibilidad y gestión de contenidos para creadores independientes.  
- **Personalización:** recomendaciones y funciones básicas adaptadas a las preferencias del usuario. 

---

## Métricas de éxito

<br>

| Categoría | Indicador | Criterio de éxito |
|-----------|-----------|-----------------|
| Usabilidad | Tiempo medio para completar una acción básica (registro, búsqueda, reproducción) | < 10 segundos |
| Estabilidad | Porcentaje de pruebas superadas sin errores críticos | ≥ 95 % |
| Rendimiento | Tiempo medio de carga de página | ≤ 2 segundos |
| Cobertura funcional | Funcionalidades implementadas respecto a las planificadas | ≥ 90 % |
| Satisfacción del usuario | Valoración media en cuestionarios internos | ≥ 8/10 |
| Documentación técnica | Porcentaje de módulos correctamente documentados | 100 % |
| Cumplimiento académico | Alineación con los objetivos del trabajo y entregables previstos | 100 % |

<br>

Estas métricas permiten evaluar de forma objetiva la **eficacia del desarrollo**, la **calidad del producto final** y la **coherencia con los objetivos estratégicos** planteados.

---

## Funcionalidades principales
Las funcionalidades clave se organizan según los perfiles de usuario y los servicios esenciales:  

- **Gestión de cuentas y autenticación:** registro, inicio de sesión seguro y administración de roles.  
- **Exploración del catálogo:** búsqueda y filtrado de canciones, álbumes y artistas.  
- **Reproducción musical:** reproductor integrado con controles básicos de streaming.  
- **Gestión de contenidos para artistas:** publicación, edición y administración de canciones y álbumes.  
- **Interacción social básica:** listas de reproducción, seguir a artistas y comentarios.  
- **Recomendaciones:** sugerencias musicales basadas en preferencias iniciales del usuario.  
- **Interfaz intuitiva:** diseño responsivo, accesible y orientado a la usabilidad.