<img width="1083" height="260" alt="Microservicio Usuarios SonarCloud" src="![IMG-20251207-WA0002](https://github.com/user-attachments/assets/87192e1f-901f-43b8-b0f6-24b9c9cbada0)" />
<br>
<br>

Este informe documenta todas las acciones realizadas para mejorar la **mantenibilidad** y la **calidad del código** en el microservicio de contenidos del proyecto **ONDRA** (grupo GB03 de GPS), siguiendo las recomendaciones de SonarCloud y buenas prácticas de desarrollo.  

---

## Issues de Mantenibilidad Solucionadas

### 1. Eliminación de etiquetas TODO
Se eliminaron comentarios `TODO` pendientes en el código para evitar tareas sin seguimiento y mejorar la claridad.

### 2. Eliminación de imports innecesarios
Se eliminaron imports de clases del mismo paquete en los DTOs, simplificando la estructura de los archivos y evitando redundancias.

### 3. Retornar colecciones vacías en vez de null
En el cliente de usuarios (`UsuariosClient`), se retorna un mapa vacío (`Collections.emptyMap()`) en vez de `null`, previniendo errores de null pointer y facilitando el manejo de respuestas.

### 4. Uso de constantes para literales duplicados
Se definieron constantes para los literales `"SUCCESS"` en `CarritoController` y `"idMetodoCobro"` en `CobroController`, eliminando la duplicación de cadenas y facilitando futuros cambios.

### 5. Uso de Stream.toList() en vez de Collectors.toList()
Se reemplazó el uso de `.collect(Collectors.toList())` por `.toList()` en los mappers (`AlbumMapper` y `CancionMapper`) para obtener listas inmutables y cumplir con las recomendaciones de Sonar.

### 6. Eliminación de métodos y APIs obsoletas
Se eliminó el uso de métodos deprecated como `setConnectTimeout` en la configuración de `RestTemplateConfig`, usando alternativas recomendadas.

### 7. Simplificación de sentencias booleanas
Se simplificaron sentencias `if-then-else` por un único `return` en métodos como `shouldNotFilter` de `JwtAuthenticationFilter`, mejorando la legibilidad.

### 8. Añadidos tests unitarios para nuevas líneas
Se implementaron tests unitarios para los mappers (`AlbumMapperTest` y `CancionMapperTest`) asegurando la cobertura de las líneas nuevas y el cumplimiento de los quality gates de SonarCloud.

## Links de Sonar y Github
- https://sonarcloud.io/project/overview?id=eandujars_ondra-gps-25-26-gb03-contenidos2

- https://github.com/eandujars/ondra-gps-25-26-gb03-contenidos.git
