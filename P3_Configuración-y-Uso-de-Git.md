## Configuración del enlace con GitHub

El proyecto se ha configurado utilizando GitHub como plataforma de control de versiones, integrándose directamente con Jira para establecer una trazabilidad completa entre el código desarrollado y las historias de usuario gestionadas en el sistema de seguimiento de tareas.

La configuración inicial del repositorio incluyó:

- **Creación del repositorio remoto**: Se establecieron repositorios en GitHub que sirvieron como repositorios del proyecto para cada componente.
- **Configuración de accesos**: Se configuraron los permisos de acceso para todos los miembros del equipo, asegurando que cada desarrollador pudiera clonar, realizar push y pull según sus responsabilidades.
- **Integración con Jira**: Se vincularon los repositorios de GitHub con el proyecto en Jira mediante la aplicación GitHub for Atlassian, permitiendo la utilización de Smart Commits para automatizar la actualización de issues.
- **Configuración de ramas protegidas**: Se establecieron políticas de protección en las ramas principales (main/master y develop) para garantizar que los cambios pasen por revisión antes de integrarse.

---

## Uso de Smart Commits

Los Smart Commits se implementaron como mecanismo principal para conectar el trabajo de desarrollo con la gestión de tareas en Jira. Esta funcionalidad permite que los mensajes de commit incluyan comandos especiales que automáticamente actualizan el estado de las issues en Jira.

**Formato utilizado**:
```
<CLAVE-ISSUE> #<comando> <argumentos>
```

**Comandos implementados**:

- **#comment**: Añade un comentario a la issue
  - Ejemplo: `SCRUM-123 #comment Implementada la funcionalidad de reproducción`

- **#time**: Registra tiempo trabajado en la issue
  - Ejemplo: `SCRUM-124 #time 2h 30m Desarrollo del componente de búsqueda`

- **Transiciones de estado**: Cambia el estado de la issue
  - Ejemplo: `SCRUM-125 #done Completada la integración con la API`

Esta integración ha permitido mantener una trazabilidad automática entre los cambios de código y las historias de usuario, facilitando el seguimiento del progreso del proyecto y reduciendo el trabajo manual de actualización de tareas.

---

## Informes y métricas

A partir del uso de Git y la integración con Jira, se han extraído diversas métricas que permiten evaluar el progreso del desarrollo y la colaboración del equipo:

- **Número total de commits**: Medición de la actividad de desarrollo a lo largo de los sprints
- **Commits por desarrollador**: Distribución del trabajo entre los miembros del equipo
- **Frecuencia de commits**: Análisis de patrones de trabajo y momentos de mayor actividad
- **Vinculación con historias de usuario**: Porcentaje de commits correctamente vinculados mediante Smart Commits
- **Tiempo registrado**: Suma total de horas registradas automáticamente a través de los commits

Estas métricas se detallan en el **Anexo A – Informes y métricas en Jira**, donde se presentan visualizaciones y análisis más profundos de los datos recopilados durante el desarrollo del proyecto.