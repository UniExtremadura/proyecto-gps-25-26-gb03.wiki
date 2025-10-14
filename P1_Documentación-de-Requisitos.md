## Introducción

Este apartado recoge y organiza los requisitos del sistema desarrollado en el marco del proyecto académico ONDRA.

Su objetivo es definir, de forma clara y estructurada, los siguientes aspectos:

- Las **funcionalidades principales** que el sistema debe ofrecer.
- Las **condiciones de calidad** necesarias para garantizar seguridad, rendimiento, compatibilidad y escalabilidad.
- Las **limitaciones y exclusiones** que delimitan el alcance del proyecto.
- Las **relaciones entre requisitos**, permitiendo analizar dependencias, conflictos y la cobertura de calidad.

Los requisitos se expresan de manera granular y verificable, siguiendo el formato de historias de usuario con criterios de aceptación definidos. Se clasifican en tres categorías:

- **Requisitos funcionales (RF)**: describen lo que el sistema debe hacer desde la perspectiva de los distintos roles (invitado, usuario registrado y músico).
- **Requisitos no funcionales (RNF)**: establecen las condiciones de calidad y comportamiento técnico del sistema.
- **Requisitos fuera de alcance (FO)**: especifican las funcionalidades que no serán implementadas en esta fase del proyecto.

---

## Requisitos Funcionales

<br>

| Código | Descripción | Criterios de aceptación |
|--------|-------------|-------------------------|
| **RF-01** | Como invitado, quiero registrarme en la plataforma para acceder a funcionalidades adicionales. | Registro validado con correo único y contraseña segura. |
| **RF-02** | Como usuario registrado, quiero iniciar sesión de forma segura para acceder a mi perfil. | Autenticación correcta con credenciales y persistencia con token. |
| **RF-03** | Como usuario registrado, quiero cerrar sesión para proteger mi cuenta. | El token expira y el usuario vuelve al estado de invitado. |
| **RF-04** | Como usuario registrado, quiero editar mi perfil (nombre, foto, contraseña) para mantener mi información actualizada. | Cambios almacenados en base de datos y reflejados en la interfaz. |
| **RF-05** | Como músico, quiero crear y editar mi perfil artístico (biografía, redes sociales, foto) para mostrar mi obra. | Cambios guardados y visibles públicamente en el perfil. |
| **RF-06** | Como músico, quiero subir canciones para que otros usuarios puedan escucharlas. | Subida de archivos de audio con validación de formato. |
| **RF-07** | Como músico, quiero organizar canciones en álbumes para ofrecer un catálogo coherente. | Asociación de canciones a álbumes y visualización agrupada. |
| **RF-08** | Como músico, quiero editar o eliminar mis canciones y álbumes para mantener actualizado mi catálogo. | Endpoints que permitan actualización o eliminación de contenido. |
| **RF-09** | Como usuario registrado, quiero buscar canciones, álbumes y artistas mediante filtros para encontrar música fácilmente. | Filtros por título, género y artista con paginación. |
| **RF-10** | Como invitado, quiero escuchar una vista previa de canciones para decidir si me interesa registrarme. | Reproducción limitada a 30 segundos. |
| **RF-11** | Como usuario registrado, quiero reproducir canciones completas desde el navegador. | Reproductor con controles básicos (play, pausa, stop). |
| **RF-12** | Como usuario registrado, quiero añadir canciones a una lista de favoritos. | Lista persistente y accesible desde el perfil. |
| **RF-13** | Como usuario registrado, quiero valorar canciones con puntuaciones. | Valoración almacenada y promedio visible. |
| **RF-14** | Como usuario registrado, quiero comentar en canciones o álbumes. | Comentarios persistentes con autor y fecha. |
| **RF-15** | Como usuario registrado, quiero recibir recomendaciones musicales según mis preferencias. | Recomendaciones basadas en géneros elegidos en el registro. |
| **RF-16** | Como usuario registrado, quiero consultar el historial de recomendaciones. | Sugerencias ordenadas por fecha. |
| **RF-17** | Como músico, quiero ver estadísticas básicas de mis canciones. | Estadísticas disponibles en panel de músico. |
| **RF-18** | Como usuario registrado, quiero simular la compra de canciones o álbumes. | Pago simulado con token y confirmación de transacción. |
| **RF-19** | Como usuario registrado, quiero recibir confirmación del resultado de mi compra. | Mensaje de éxito o error tras cada pago. |
| **RF-20** | Como usuario registrado, quiero consultar un historial de compras simuladas. | Listado persistente de transacciones realizadas. |

<br>

---

## Requisitos No Funcionales

<br>

| Código | Descripción |
|--------|-------------|
| **RNF-01** | Arquitectura modular basada en microservicios conectados mediante APIs REST. |
| **RNF-02** | Contraseñas y tokens deben almacenarse cifrados. |
| **RNF-03** | Tiempo de respuesta ≤ 2 segundos en operaciones principales. |
| **RNF-04** | Disponibilidad mínima del 95% en entorno de pruebas. |
| **RNF-05** | Compatibilidad con navegadores modernos (Chrome, Firefox, Edge). |
| **RNF-06** | Escalabilidad para decenas de usuarios en pruebas y ampliable teóricamente a cientos. |
| **RNF-07** | Cumplimiento de estándares WCAG de accesibilidad web. |
| **RNF-08** | Portabilidad mediante ejecución en contenedores Docker. |
| **RNF-09** | Recuperación ante fallos con mensajes claros al usuario. |
| **RNF-10** | Código documentado y estandarizado para facilitar el trabajo colaborativo. |

<br>

---

## Requisitos Fuera de Alcance

<br>

| Código | Descripción |
|--------|-------------|
| **FO-01** | Integración con pasarelas de pago reales (Stripe, PayPal). Solo se simulan los pagos. |
| **FO-02** | Algoritmos avanzados de aprendizaje automático para recomendaciones. |
| **FO-03** | Uso de CDN o almacenamiento distribuido para streaming avanzado. |
| **FO-04** | Escalabilidad a miles de usuarios concurrentes. El sistema se limita al contexto académico. |

<br>

---

## Diagrama de dependencias entre requisitos
```mermaid
graph TB
    Registro[Registro]
    Login[Login]
    PerfilArtistico[Perfil Artístico]
    SubirCanciones[Subir Canciones]
    Albumes[Álbumes]
    Reproducir[Reproducir]
    Favoritos[Favoritos]
    Valoraciones[Valoraciones]
    Recomendaciones[Recomendaciones]
    Estadisticas[Estadísticas]
    Compras[Compras]
    Seguridad[Seguridad]
    
    Seguridad --> Registro
    Registro --> Login
    Login --> PerfilArtistico
    Login --> Reproducir
    Login --> Compras
    PerfilArtistico --> SubirCanciones
    SubirCanciones --> Albumes
    Reproducir --> Favoritos
    Reproducir --> Valoraciones
    Favoritos --> Recomendaciones
    Valoraciones --> Recomendaciones
    Valoraciones --> Estadisticas
    
    style Registro fill:#1a2332
    style Login fill:#1a2332
    style PerfilArtistico fill:#1a5a7a
    style SubirCanciones fill:#1a5a7a
    style Albumes fill:#1e3a8a
    style Reproducir fill:#4169e1
    style Favoritos fill:#4a90e2
    style Valoraciones fill:#4a90e2
    style Recomendaciones fill:#5b9bd5
    style Estadisticas fill:#3b82f6
    style Compras fill:#7eb3dd
    style Seguridad fill:#5b9bd5
```

---

## Granularidad de los requisitos

La especificación de requisitos del proyecto se redacta con un nivel de granularidad adecuado para permitir su implementación, verificación y trazabilidad de forma independiente.

- En los **requisitos funcionales** (RF-01 a RF-20), cada historia describe una acción concreta asociada a un rol y un resultado observable, lo que facilita la elaboración de pruebas unitarias y de aceptación.
- En los **requisitos no funcionales**, la granularidad se expresa mediante atributos medibles (por ejemplo, tiempo de respuesta ≤ 2 segundos o cumplimiento de estándares WCAG), lo que posibilita su verificación transversal.
- En los **requisitos fuera de alcance**, la explicitación de exclusiones delimita el tamaño efectivo de las historias y evita la expansión del alcance del proyecto.

Esta granularidad se refuerza mediante el diagrama de dependencias, que representa visualmente cómo ciertos requisitos funcionales dependen de otros dentro del sistema.

---

## Priorización de los requisitos

La priorización de requisitos es un proceso fundamental que permite al equipo de desarrollo establecer un orden lógico de implementación, maximizando el valor entregado en cada iteración y garantizando que las funcionalidades más críticas se desarrollen en primer lugar.

Para el proyecto ONDRA se ha adoptado el **método MoSCoW**, adaptado a una escala numérica de 0 a 10:

- **Must have (Imprescindible) – Prioridad 8-10**: Requisitos esenciales sin los cuales el sistema no puede funcionar o carece de valor.
- **Should have (Importante) – Prioridad 5-7**: Requisitos importantes que aportan valor significativo al usuario, pero cuya ausencia temporal no impide el funcionamiento básico.
- **Could have (Valor añadido) – Prioridad 2-4**: Requisitos deseables que mejoran la experiencia de usuario, pero no son críticos.
- **Won't have (Descartados) – Prioridad 0-1**: Requisitos identificados pero no implementados en esta fase.

### Criterios de priorización

Para asignar la prioridad a cada requisito se han considerado:

**Requisitos funcionales:**
- Dependencias técnicas entre requisitos
- Valor aportado al usuario final
- Riesgo técnico e impacto arquitectónico
- Distinción entre requisitos estructurales (mayor prioridad) y no estructurales

**Requisitos no funcionales:**
- Impacto transversal en el sistema
- Aspectos críticos de seguridad y cumplimiento normativo
- Requisitos esenciales para la viabilidad del desarrollo

---

## Prioridad en los requisitos funcionales

<br>

| Código | Descripción | Tipo | Prioridad | Justificación |
|--------|-------------|------|-----------|---------------|
| **RF-01** | Registro de usuario | Estructural | 10 | Sin registro no existe acceso al sistema. |
| **RF-02** | Inicio de sesión | Estructural | 10 | Imprescindible para autenticar usuarios y gestionar sesiones. |
| **RF-03** | Cierre de sesión | Estructural | 8 | Completa el ciclo de autenticación. Crítico para seguridad. |
| **RF-04** | Edición de perfil de usuario | No Estructural | 6 | Permite personalización sin afectar el núcleo del sistema. |
| **RF-05** | Perfil artístico de músico | Estructural | 9 | Crítico para el modelo de negocio. Base para la publicación de contenido. |
| **RF-06** | Subida de canciones | Estructural | 10 | Funcionalidad core del sistema. Sin contenido musical la plataforma pierde su propósito principal. |
| **RF-07** | Organización en álbumes | No Estructural | 6 | Las canciones pueden existir sin álbumes inicialmente. |
| **RF-08** | Edición/eliminación de contenido | Estructural | 8 | Necesario para la gestión del catálogo por parte de músicos. |
| **RF-09** | Búsqueda de música | Estructural | 9 | Funcionalidad esencial. Sin búsqueda, el catálogo es inaccesible. |
| **RF-10** | Vista previa para invitados | No estructural | 5 | Valor añadido para captación de usuarios, pero no crítico. |
| **RF-11** | Reproducción completa | Estructural | 10 | Es el propósito principal de la plataforma desde la perspectiva del usuario. |
| **RF-12** | Lista de favoritos | No estructural | 5 | Mejora la experiencia de usuario, pero no es crítico inicialmente. |
| **RF-13** | Valoración de canciones | No estructural | 4 | Aporta valor, pero es funcionalidad complementaria. |
| **RF-14** | Comentarios | No estructural | 3 | Fomenta interacción social, pero no es esencial. |
| **RF-15** | Recomendaciones musicales | No estructural | 7 | Importante para mejorar la experiencia y el descubrimiento. |
| **RF-16** | Historial de recomendaciones | No estructural | 4 | Complemento de RF-15, aporta valor añadido pero no es prioritario. |
| **RF-17** | Estadísticas para músicos | No estructural | 6 | Importante para músicos, pero no bloquea funcionalidades básicas. |
| **RF-18** | Compra simulada | No estructural | 7 | Importante para validar el modelo de monetización. |
| **RF-19** | Confirmación de compra | No estructural | 6 | Necesario para completar el flujo de RF-18. |
| **RF-20** | Historial de compras | No estructural | 5 | Complemento de RF-18 y RF-19, mejora trazabilidad pero no es crítico. |

<br>

---

## Prioridad en los requisitos no funcionales

<br>

| Código | Descripción | Tipo | Prioridad | Justificación |
|--------|-------------|------|-----------|---------------|
| **RNF-01** | Arquitectura basada en microservicios | Estructural | 10 | Decisión arquitectónica fundamental que define todo el desarrollo. |
| **RNF-02** | Cifrado de contraseñas y tokens | Estructural | 10 | Requisito crítico de seguridad. Obligatorio para proteger datos sensibles. |
| **RNF-03** | Tiempo de respuesta ≤ 2 segundos | No estructural | 7 | Importante para experiencia de usuario, optimizable progresivamente. |
| **RNF-04** | Disponibilidad del 95% | No estructural | 6 | Importante para pruebas, pero el contexto académico permite flexibilidad. |
| **RNF-05** | Compatibilidad con navegadores modernos | Estructural | 8 | Esencial para garantizar accesibilidad del sistema a los usuarios objetivo. |
| **RNF-06** | Escalabilidad para decenas de usuarios | Estructural | 7 | Necesario para las pruebas académicas. Define límites técnicos del prototipo. |
| **RNF-07** | Cumplimiento de estándares WCAG | No estructural | 5 | Importante para accesibilidad, implementable incrementalmente. |
| **RNF-08** | Portabilidad mediante Docker | Estructural | 9 | Fundamental para despliegue y trabajo colaborativo. Facilita reproducibilidad. |
| **RNF-09** | Recuperación ante fallos | Estructural | 7 | Importante para robustez del sistema. Mejora experiencia ante errores. |
| **RNF-10** | Código documentado y estandarizado | Estructural | 8 | Esencial para trabajo colaborativo y mantenibilidad del proyecto. |

<br>

---

## Síntesis de la priorización general

<br>

| Categoría (MoSCoW) | Rango | Nº requisitos | Porcentaje aprox. | Comentario |
|-------------------|-------|---------------|-------------------|------------|
| **Must Have** | 8–10 | 15 | 50% | Requisitos críticos que aseguran funcionalidad y seguridad. |
| **Should Have** | 5–7 | 10 | 33% | Aportan valor significativo y completan la experiencia de usuario. |
| **Could Have** | 2–4 | 5 | 17% | Funcionalidades de valor añadido. |
| **Won't Have** | 0–1 | 0 | 0% | No se identifican requisitos descartados. |

<br>

La priorización permite establecer una secuencia de desarrollo incremental y de valor creciente. En las primeras iteraciones se implementarán los requisitos **Must Have**, que garantizan la operatividad mínima y la seguridad del sistema. Posteriormente, los **Should Have** consolidarán la experiencia del usuario, y finalmente los **Could Have** aportarán valor añadido en fases complementarias.

---

## Estimación de los requisitos

La estimación del esfuerzo de desarrollo del sistema se ha realizado mediante el uso de **puntos de historia (Story Points)**, técnica que permite expresar el esfuerzo relativo de implementación de cada funcionalidad en función de su complejidad, dependencias y alcance técnico.

Cada punto de historia se ha considerado equivalente a **1 hora de trabajo efectivo**, incluyendo el tiempo destinado a análisis, desarrollo, pruebas y documentación.

---

### Estimación de requisitos funcionales

<br>

| Código | Descripción breve | Puntos de historia | Horas estimadas | Justificación breve |
|--------|-------------------|-------------------|-----------------|---------------------|
| **RF-01** | Registro de usuario | 6 | 6 h | Validación avanzada y pruebas de registro. |
| **RF-02** | Inicio de sesión | 6 | 6 h | Autenticación y persistencia segura. |
| **RF-03** | Cierre de sesión | 3 | 3 h | Expiración y control de tokens. |
| **RF-04** | Edición de perfil de usuario | 4 | 4 h | Actualización, validación e interfaz. |
| **RF-05** | Perfil artístico de músico | 6 | 6 h | Configuración de perfil público y pruebas. |
| **RF-06** | Subida de canciones | 10 | 10 h | Manejo de archivos y validaciones. |
| **RF-07** | Organización en álbumes | 6 | 6 h | Asociación de canciones y visualización agrupada. |
| **RF-08** | Edición/eliminación de contenido | 5 | 5 h | Control de permisos y mantenimiento de datos. |
| **RF-09** | Búsqueda de música | 9 | 9 h | Filtros, paginación y optimización. |
| **RF-10** | Vista previa de canciones | 4 | 4 h | Reproductor limitado y validación UX. |
| **RF-11** | Reproducción completa | 10 | 10 h | Reproductor funcional, pruebas de audio. |
| **RF-12** | Lista de favoritos | 4 | 4 h | Persistencia y pruebas de integración. |
| **RF-13** | Valoración de canciones | 4 | 4 h | Cálculo de promedios y validación. |
| **RF-14** | Comentarios | 6 | 6 h | CRUD completo con validación y UI. |
| **RF-15** | Recomendaciones musicales | 10 | 10 h | Generación basada en géneros, validación. |
| **RF-16** | Historial de recomendaciones | 4 | 4 h | Persistencia de sugerencias previas. |
| **RF-17** | Estadísticas para músicos | 6 | 6 h | Cálculo y visualización de métricas. |
| **RF-18** | Compra simulada | 6 | 6 h | Simulación y verificación de transacciones. |
| **RF-19** | Confirmación de compra | 3 | 3 h | Mensajes de éxito/error y pruebas. |
| **RF-20** | Historial de compras | 4 | 4 h | Registro y visualización de transacciones. |
| **Subtotal RF** | | **116** | **116 h** | |

---

### Estimación de requisitos no funcionales

<br>

| Código | Descripción breve | Puntos de historia | Horas estimadas | Justificación breve |
|--------|-------------------|-------------------|-----------------|---------------------|
| **RNF-01** | Arquitectura basada en microservicios | 12 | 12 h | Diseño e implementación de estructura base. |
| **RNF-02** | Cifrado de contraseñas y tokens | 10 | 10 h | Seguridad avanzada y verificación. |
| **RNF-03** | Tiempo de respuesta ≤ 2 s | 6 | 6 h | Pruebas de rendimiento y optimización. |
| **RNF-04** | Disponibilidad mínima del 95% | 4 | 4 h | Configuración y monitoreo básico. |
| **RNF-05** | Compatibilidad con navegadores modernos | 6 | 6 h | Validación multiplataforma. |
| **RNF-06** | Escalabilidad para decenas de usuarios | 5 | 5 h | Pruebas de carga básicas. |
| **RNF-07** | Cumplimiento de estándares WCAG | 5 | 5 h | Revisión de accesibilidad y UI. |
| **RNF-08** | Portabilidad mediante Docker | 10 | 10 h | Contenedorización y despliegue reproducible. |
| **RNF-09** | Recuperación ante fallos | 6 | 6 h | Manejo de errores y tolerancia a fallos. |
| **RNF-10** | Código documentado y estandarizado | 6 | 6 h | Documentación técnica del proyecto. |
| **Subtotal RNF** | | **70** | **70 h** | |

---

### Actividades transversales (QA, integración, documentación)

<br>

| Código | Descripción breve | Puntos de historia | Horas estimadas | Justificación breve |
|--------|-------------------|-------------------|-----------------|---------------------|
| **QA-01** | Pruebas unitarias y de integración | 10 | 10 h | Validación continua por sprint. |
| **QA-02** | Pruebas de aceptación y revisión de sprint | 5 | 5 h | Validación funcional con criterios de aceptación. |
| **QA-03** | Documentación de endpoints, APIs y despliegue | 5 | 5 h | Soporte técnico y reproducibilidad del sistema. |
| **Subtotal QA** | | **20** | **20 h** | |

---

## Resumen global de estimación

<br>

| Tipo de requisito | Puntos totales | Horas estimadas | Porcentaje sobre el total |
|-------------------|----------------|-----------------|---------------------------|
| **Requisitos funcionales** | 116 | 116 h | 56,32% |
| **Requisitos no funcionales** | 70 | 70 h | 33,98% |
| **Actividades QA y documentación** | 20 | 20 h | 9,70% |
| **Totales del proyecto** | **206** | **206 h** | **100%** |

El esfuerzo total estimado asciende a **206 horas de trabajo efectivo**, distribuidas entre los cinco miembros del equipo, lo que supone una carga promedio de **41 horas por persona** durante las tres semanas del proyecto.