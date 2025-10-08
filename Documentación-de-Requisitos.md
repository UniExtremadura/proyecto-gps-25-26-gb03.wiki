
<img width="1216" height="450" alt="Banner Req (3)" src="https://github.com/user-attachments/assets/d3edaef1-c621-45e1-b643-b5fde35b031d" />

## Introducción

Esta página recoge y organiza los requisitos del sistema a desarrollar.  

Su propósito es definir de manera clara y estructurada:

- Las **funcionalidades principales** que el sistema debe ofrecer.  
- Las **condiciones de calidad** que debe cumplir para asegurar seguridad, rendimiento, compatibilidad y escalabilidad.  
- Las **limitaciones y exclusiones** que acotan el alcance del proyecto.  
- Las **relaciones entre requisitos**, lo que permite analizar dependencias, conflictos y cobertura de calidad mediante una matriz de trazabilidad.  

Los requisitos se expresan de forma granular y verificable, en forma de historias de usuario con criterios de aceptación, y se clasifican en tres categorías:

- **Requisitos funcionales**: describen lo que el sistema debe hacer desde la perspectiva de los distintos roles (invitado, usuario registrado y músico).  
- **Requisitos no funcionales**: establecen cómo debe comportarse el sistema en términos técnicos y de calidad.  
- **Requisitos fuera de alcance**: señalan las funcionalidades que no se implementarán en esta fase del proyecto. 

---

## Requisitos Funcionales

1. **RF-01**: Como invitado, quiero registrarme en la plataforma para acceder a funcionalidades adicionales.  
   - Criterios de aceptación: Registro validado con correo único y contraseña segura.

2. **RF-02**: Como usuario registrado, quiero iniciar sesión de forma segura para acceder a mi perfil.  
   - Criterios de aceptación: Autenticación correcta con credenciales y persistencia con token.

3. **RF-03**: Como usuario registrado, quiero cerrar sesión para proteger mi cuenta.  
   - Criterios de aceptación: El token expira y el usuario vuelve al estado de invitado.

4. **RF-04**: Como usuario registrado, quiero editar mi perfil (nombre, foto, contraseña) para mantener mi información actualizada.  
   - Criterios de aceptación: Cambios almacenados en la base de datos y reflejados en la interfaz.

5. **RF-05**: Como músico, quiero crear y editar mi perfil artístico (biografía, redes sociales, foto) para mostrar mi obra.  
   - Criterios de aceptación: Los cambios se guardan y se visualizan públicamente en el perfil.

6. **RF-06**: Como músico, quiero subir canciones para que otros usuarios puedan escucharlas.  
   - Criterios de aceptación: Subida de archivo de audio con validación de formato.

7. **RF-07**: Como músico, quiero organizar canciones en álbumes para ofrecer un catálogo coherente.  
   - Criterios de aceptación: Asociación de canciones a álbumes y visualización agrupada.

8. **RF-08**: Como músico, quiero editar o eliminar mis canciones y álbumes para mantener actualizado mi catálogo.  
   - Criterios de aceptación: Endpoints que permitan actualización o eliminación de contenido.

9. **RF-09**: Como usuario registrado, quiero buscar canciones, álbumes y artistas mediante filtros para encontrar música fácilmente.  
   - Criterios de aceptación: Filtros por título, género y artista con paginación de resultados.

10. **RF-10**: Como invitado, quiero escuchar una vista previa de canciones para decidir si me interesa registrarme.  
    - Criterios de aceptación: Limitación de 30 segundos en la reproducción.

11. **RF-11**: Como usuario registrado, quiero reproducir canciones completas desde el navegador.  
    - Criterios de aceptación: Reproductor con controles básicos (play, pausa, stop).

12. **RF-12**: Como usuario registrado, quiero añadir canciones a una lista de favoritos para guardarlas.  
    - Criterios de aceptación: Lista persistente y accesible desde el perfil.

13. **RF-13**: Como usuario registrado, quiero valorar canciones con puntuaciones (ej. estrellas) para expresar mi opinión.  
    - Criterios de aceptación: Valoración almacenada y promedio visible.

14. **RF-14**: Como usuario registrado, quiero comentar en canciones o álbumes para compartir opiniones.  
    - Criterios de aceptación: Comentarios persistentes con autor y fecha.

15. **RF-15**: Como usuario registrado, quiero recibir recomendaciones musicales según mis preferencias para descubrir música nueva.  
    - Criterios de aceptación: Recomendaciones basadas en géneros elegidos en el registro.

16. **RF-16**: Como usuario registrado, quiero consultar el historial de recomendaciones para revisar sugerencias pasadas.  
    - Criterios de aceptación: Endpoint que muestre sugerencias ordenadas por fecha.

17. **RF-17**: Como músico, quiero ver estadísticas básicas (reproducciones, valoraciones, comentarios) de mis canciones para conocer su impacto.  
    - Criterios de aceptación: Estadísticas disponibles en panel de músico.

18. **RF-18**: Como usuario registrado, quiero simular la compra de canciones o álbumes para experimentar el flujo de pago.  
    - Criterios de aceptación: Pago simulado con token y confirmación de transacción.

19. **RF-19**: Como usuario registrado, quiero recibir confirmación clara del resultado de mi compra simulada.  
    - Criterios de aceptación: Mensaje de éxito o error tras cada pago.

20. **RF-20**: Como usuario registrado, quiero consultar un historial de compras simuladas para revisar mis adquisiciones.  
    - Criterios de aceptación: Listado persistente de transacciones realizadas.

---

## Requisitos No Funcionales

1. **RNF-01**: Arquitectura modular. El sistema debe implementarse con microservicios independientes comunicados por APIs REST.  
2. **RNF-02**: Seguridad de datos. Contraseñas y tokens deben almacenarse cifrados.  
3. **RNF-03**: Rendimiento. El tiempo de respuesta debe ser ≤ 2 segundos en operaciones principales (registro, login, reproducción).  
4. **RNF-04**: Disponibilidad. El sistema debe estar disponible al menos un 95% del tiempo en el entorno de pruebas.  
5. **RNF-05**: Compatibilidad. La aplicación debe ser compatible con navegadores modernos (Chrome, Firefox, Edge).  
6. **RNF-06**: Escalabilidad académica. El sistema debe soportar decenas de usuarios en pruebas y ser ampliable a cientos en teoría.
7. **RNF-07**: Usabilidad y accesibilidad. El sistema debe cumplir con estándares WCAG para accesibilidad web.  
8. **RNF-08**: Portabilidad. Los microservicios deben poder ejecutarse en contenedores Docker y desplegarse en entornos locales o en la nube.
9. **RNF-09**: Tolerancia a fallos. El sistema debe recuperarse ante caídas parciales mostrando mensajes claros al usuario. 
10. **RNF-10**: Mantenibilidad. El código debe seguir estándares de estilo y estar documentado para facilitar colaboración académica.    

---

## Requisitos Fuera de Alcance

1. **FO-01**: Integración con pasarelas de pago reales (Stripe, PayPal). Solo se contemplan pagos simulados para fines educativos.  
2. **FO-02**: Algoritmos avanzados de machine learning para recomendaciones. Se usarán recomendaciones simples basadas en géneros seleccionados.  
3. **FO-03**: Streaming avanzado con CDN o almacenamiento distribuido. Se utilizará almacenamiento básico de archivos asociado a canciones/álbumes.  
4. **FO-04**: Escalabilidad en producción a miles de usuarios concurrentes. El proyecto está pensado para un entorno académico y demostrativo.  

---

## Matriz de Trazabilidad de Requisitos

La matriz de trazabilidad permite visualizar de manera clara las relaciones entre los **Requisitos Funcionales (RF)**, los **Requisitos No Funcionales (RNF)** y los **Requisitos Fuera de Alcance (FO)**.  
Su objetivo es asegurar que cada funcionalidad cumpla con los criterios de calidad establecidos y que se identifiquen dependencias o limitaciones del sistema. 

| Requisito Funcional | Relacionado con RNF | Relacionado con FO | Comentario |
|---------------------|-------------------|-----------------|-------------|
| **RF-01** Registro de usuario | RNF-02, RNF-03 | - | Requiere validación de correo y almacenamiento seguro. |
| **RF-02** Inicio de sesión | RNF-02, RNF-04 | - | Depende de RF-01. Autenticación cifrada con token. |
| **RF-03** Cierre de sesión | RNF-02 | - | Relacionado con manejo de tokens. |
| **RF-04** Edición de perfil | RNF-07, RNF-10 | - | Cambios persistentes y reflejados en interfaz. |
| **RF-05** Perfil artístico músico | RNF-07, RNF-08 | - | Impacta en la experiencia de otros usuarios. |
| **RF-06** Subida de canciones | RNF-03, RNF-09 | FO-03 | Validación de archivos, sin streaming avanzado. |
| **RF-07** Organización en álbumes | RNF-10 | - | Requiere buena gestión de datos en microservicios. |
| **RF-08** Edición/eliminación canciones | RNF-10 | - | Relacionado con auditoría de cambios. |
| **RF-09** Búsqueda de música | RNF-03, RNF-07 | - | Incluye filtros, debe ser eficiente. |
| **RF-10** Vista previa canciones | RNF-05 | FO-03 | Reproducción limitada a 30s. |
| **RF-11** Reproducción completa | RNF-03, RNF-04 | FO-03 | Depende de RNF-09 en caso de fallos. |
| **RF-12** Favoritos | RNF-06 | - | Datos persistentes asociados al usuario. |
| **RF-13** Valoraciones | RNF-06 | - | Afecta estadísticas de canciones. |
| **RF-14** Comentarios | RNF-07, RNF-10 | - | Se debe moderar contenido inapropiado. |
| **RF-15** Recomendaciones | RNF-09 | FO-02 | Basadas en géneros, no en ML avanzado. |
| **RF-16** Historial de recomendaciones | RNF-10 | FO-02 | Persistencia de sugerencias previas. |
| **RF-17** Estadísticas músicos | RNF-10 | - | Relacionado con RF-13 y RF-14. |
| **RF-18** Compra simulada | RNF-02, RNF-04 | FO-01 | Solo pagos simulados, sin pasarelas reales. |
| **RF-19** Confirmación de compra | RNF-07 | FO-01 | Mensajes claros de éxito o error. |
| **RF-20** Historial de compras | RNF-10 | FO-01 | Persistencia en base de datos de usuario. |

---

## Granularidad de los requisitos

La especificación de requisitos de este proyecto se redacta con un nivel de granularidad que permite implementar, verificar y trazar cada funcionalidad de forma independiente, expresándola como historia de usuario con criterios de aceptación objetivos y medibles vinculados a condiciones de calidad y alcance definido.

- En los requisitos funcionales (RF-01 a RF-20), cada historia describe una acción concreta de un rol y su resultado observable (p. ej., validación de correo único, vistas previas de 30 segundos, filtros de búsqueda, confirmación de compra), lo que facilita pruebas unitarias y de aceptación por requisito.

- En los requisitos no funcionales, la granularidad se refleja en umbrales y atributos medibles (p. ej., respuesta ≤ 2 s, WCAG, compatibilidad de navegadores, contenedorización), posibilitando su verificación transversal y su asociación explícita con las historias afectadas.

- En los requisitos fuera de alcance, la explicitación de exclusiones (p. ej., pasarelas reales, ML avanzado, CDN) acota el tamaño efectivo de las historias y evita sobredimensionar el alcance, manteniendo una granularidad manejable en el contexto académico.

Esta granularidad queda reforzada por la matriz de trazabilidad, que relaciona cada RF con sus RNF y FO correspondientes, identificando dependencias, conflictos y cobertura de calidad, y asegurando consistencia y verificabilidad a lo largo del ciclo de vida del proyecto.

---

## Priorización de Requisitos
La priorización de requisitos es un proceso fundamental que permite al equipo de desarrollo establecer un orden lógico de implementación, maximizando el valor entregado en cada iteración y garantizando que las funcionalidades más críticas se desarrollen en primer lugar.

Para el proyecto ONDRA se ha adoptado el método MoSCoW, adaptado a una escala numérica de 0 a 10, que facilita la toma de decisiones y la planificación de sprints. Esta metodología clasifica los requisitos en cuatro categorías principales:

- **Must have (Imprescindible) - Prioridad 8-10**: Requisitos esenciales sin los cuales el sistema no puede funcionar o carece de valor. Su ausencia impide el cumplimiento de los objetivos mínimos del proyecto.

- **Should have (Importante) - Prioridad 5-7**: Requisitos importantes que aportan valor significativo al usuario, pero cuya ausencia temporal no impide el funcionamiento básico del sistema.

- **Could have (Valor añadido) - Prioridad 2-4**: Requisitos deseables que mejoran la experiencia de usuario o añaden funcionalidades complementarias, pero no son críticos para el éxito del proyecto.

- **Won't have (Descartados) - Prioridad 0-1**: Requisitos que se han identificado pero que no se implementarán en esta fase del proyecto.

Para asignar la prioridad a cada requisito se han considerado los siguientes criterios:

- **Requisitos funcionales**: dependencias técnicas entre requisitos, valor aportado al usuario final, riesgo técnico e impacto arquitectónico, y distinción entre requisitos estructurales (mayor prioridad) y no estructurales.
- **Requisitos no funcionales**: impacto transversal en el sistema, aspectos críticos de seguridad y cumplimiento normativo, y requisitos esenciales para la viabilidad del desarrollo.
### Prioridad en Requisitos Funcionales

Código | Descripción | Tipo | Prioridad | Justificación
-- | -- | -- | -- | --
RF-01 | Registro de usuario | Estructural | 10 | Requisito fundamental que habilita todas las funcionalidades de usuario registrado. Sin registro no existe acceso al sistema.
RF-02 | Inicio de sesión | Estructural | 10 | Imprescindible para autenticar usuarios y gestionar sesiones. Depende de RF-01 y es base para todas las operaciones autenticadas.
RF-03 | Cierre de sesión | Estructural | 8 | Esencial para la seguridad del sistema y protección de cuentas de usuario. Completa el ciclo de autenticación.
RF-04 | Edición de perfil de usuario | No estructural | 5 | Importante para la experiencia de usuario, permite personalización, pero no bloquea funcionalidades core.
RF-05 | Perfil artístico de músico | Estructural | 9 | Critical para el modelo de negocio. Diferencia entre usuarios y músicos. Base para la publicación de contenido.
RF-06 | Subida de canciones | Estructural | 10 | Funcionalidad core del sistema. Sin contenido musical la plataforma pierde su propósito principal.
RF-07 | Organización en álbumes | No estructural | 6 | Importante para la estructura del catálogo, pero las canciones pueden existir sin álbumes inicialmente.
RF-08 | Edición/eliminación de contenido | Estructural | 7 | Necesario para la gestión del catálogo por parte de músicos. Importante para mantener contenido actualizado.
RF-09 | Búsqueda de música | Estructural | 9 | Funcionalidad esencial para la navegación y descubrimiento de contenido. Sin búsqueda, el catálogo es inaccesible.
RF-10 | Vista previa para invitados | No estructural | 4 | Valor añadido para captación de usuarios, pero no crítico para el funcionamiento del sistema.
RF-11 | Reproducción completa | Estructural | 10 | Funcionalidad core. Es el propósito principal de la plataforma desde la perspectiva del usuario.
RF-12 | Lista de favoritos | No estructural | 5 | Mejora la experiencia de usuario y fomenta el engagement, pero no es crítico inicialmente.
RF-13 | Valoración de canciones | No estructural | 4 | Aporta valor a la comunidad y ayuda al descubrimiento, pero es funcionalidad complementaria.
RF-14 | Comentarios | No estructural | 3 | Fomenta interacción social, pero no es esencial para las funciones principales de la plataforma.
RF-15 | Recomendaciones musicales | No estructural | 6 | Importante para mejorar la experiencia y el descubrimiento, diferenciador competitivo moderado.
RF-16 | Historial de recomendaciones | No estructural | 3 | Complemento de RF-15, aporta valor añadido pero no es prioritario.
RF-17 | Estadísticas para músicos | No estructural | 5 | Importante para músicos, aporta valor al modelo de negocio, pero no bloquea funcionalidades básicas.
RF-18 | Compra simulada | No estructural | 7 | Importante para validar el modelo de monetización académico, aunque sea simulado.
RF-19 | Confirmación de compra | No estructural | 6 | Necesario para completar el flujo de RF-18 y proporcionar feedback al usuario.
RF-20 | Historial de compras | No estructural | 4 | Complemento de RF-18 y RF-19, mejora trazabilidad pero no es crítico.


### Prioridad en Requisitos NO funcionales


| Código | Descripción | Tipo | Prioridad | Justificación |
|--------|-------------|------|-----------|---------------|
| RNF-01 | Arquitectura basada en microservicios | Estructural | 10 | Decisión arquitectónica fundamental que define todo el desarrollo. Impacta en escalabilidad y modularidad. |
| RNF-02 | Cifrado de contraseñas y tokens | Estructural | 10 | Requisito crítico de seguridad. Obligatorio para proteger datos sensibles de usuarios. |
| RNF-03 | Tiempo de respuesta ≤ 2 segundos | No estructural | 7 | Importante para experiencia de usuario, pero puede optimizarse progresivamente. |
| RNF-04 | Disponibilidad del 95% | No estructural | 6 | Importante para pruebas, pero el contexto académico permite cierta flexibilidad. |
| RNF-05 | Compatibilidad con navegadores modernos | Estructural | 8 | Esencial para garantizar accesibilidad del sistema a los usuarios objetivo. |
| RNF-06 | Escalabilidad para decenas de usuarios | Estructural | 7 | Necesario para las pruebas académicas. Define límites técnicos del prototipo. |
| RNF-07 | Cumplimiento de estándares WCAG | No estructural | 5 | Importante para accesibilidad e inclusión, pero puede implementarse incrementalmente. |
| RNF-08 | Portabilidad mediante Docker | Estructural | 9 | Fundamental para despliegue y trabajo colaborativo del equipo. Facilita reproducibilidad. |
| RNF-09 | Recuperación ante fallos | Estructural | 7 | Importante para robustez del sistema. Mejora experiencia de usuario ante errores. |
| RNF-10 | Código documentado y estandarizado | Estructural | 8 | Esencial para trabajo colaborativo y mantenibilidad del proyecto académico. |