<img width="1500" height="360" alt="Microservicio Usuarios SonarCloud" src="https://github.com/user-attachments/assets/244ca53d-80af-42b5-9faf-8dc57a14bd12" />


## 🛠️ Preparación del entorno

<p style="text-align: justify;">
Se realizó un <strong>fork individual</strong> del proyecto del grupo y se configuró el repositorio como público, conforme a los requisitos establecidos en la práctica.
</p>

<p style="text-align: justify;">
Posteriormente, se integró el proyecto con <strong>SonarCloud</strong> mediante GitHub Actions, ejecutando un primer análisis sin modificaciones para establecer la línea base de calidad del código.
</p>

---

## 🔍 Problemas detectados por SonarCloud

<p style="text-align: justify;">
Durante el análisis inicial, SonarCloud identificó diversas incidencias relacionadas con:
</p>

- 🔧 **Mantenibilidad del código**
- 🔒 **Buenas prácticas de seguridad**
- 📑 **Código duplicado**
- 🔤 **Uso incorrecto de literales repetidos**
- 📦 **Imports no utilizados**
- ⚙️ **Peticiones susceptibles de parametrizarse**
- ⚠️ **Gestión incorrecta o innecesaria de excepciones**
- 🔢 **Problemas de overflow en operaciones numéricas**
- 🔐 **Configuración insegura de cifrado AES**

---

## ✅ Cambios realizados para mejorar el proyecto

<p style="text-align: justify;">
Se resolvieron <strong>más de diez incidencias</strong>, superando ampliamente el requisito mínimo establecido. A continuación se detallan las modificaciones más relevantes:
</p>

### A) Sustitución de Random por SecureRandom

<p style="text-align: justify;">
<strong>🚨 Problema identificado:</strong><br>
El uso de <code>Random</code> no resulta adecuado en escenarios donde se requiere mayor robustez o seguridad criptográfica, además de generar problemas de rendimiento por múltiples instanciaciones.
</p>

<p style="text-align: justify;">
<strong>💡 Solución implementada:</strong>
</p>

- Reemplazo de `Random` por `SecureRandom` en todos los servicios
- Reutilización de instancia única de `SecureRandom` para optimizar rendimiento
- Aplicación en métodos como `generarCodigoAleatorio()`

<p style="text-align: justify;">
<strong>✨ Justificación:</strong><br>
Esta modificación mejora la seguridad del sistema, elimina los warnings generados por SonarCloud y cumple con las buenas prácticas recomendadas en el desarrollo de software.
</p>

---

### B) Corrección de problemas de overflow numérico

<p style="text-align: justify;">
<strong>🚨 Problema identificado:</strong><br>
Operaciones aritméticas con enteros que podían causar overflow al superar los límites de tipo <code>int</code>.
</p>

<p style="text-align: justify;">
<strong>💡 Solución implementada:</strong>
</p>

- Aplicación de casteo a `long` en operaciones con riesgo de overflow
- Corrección del cálculo de tamaño máximo
- Conversión de operandos a `long` en métodos de generación

<p style="text-align: justify;">
<strong>✨ Justificación:</strong><br>
Prevenir errores silenciosos en cálculos que podrían comprometer la integridad de los datos.
</p>

---

### C) Corrección de cálculos de fechas

<p style="text-align: justify;">
<strong>🚨 Problema identificado:</strong><br>
Incumplimiento de reglas S2184 y S1905 de SonarCloud en operaciones con fechas.
</p>

<p style="text-align: justify;">
<strong>💡 Solución implementada:</strong><br>
Refactorización de métodos de cálculo de fechas para cumplir con los estándares establecidos.
</p>

<p style="text-align: justify;">
<strong>✨ Justificación:</strong><br>
Garantizar la correcta manipulación de fechas y evitar comportamientos inesperados.
</p>

---

### D) Mejoras en seguridad (CORS, CSRF y cifrado AES)

<p style="text-align: justify;">
<strong>🚨 Problema identificado:</strong>
</p>

- Configuración de CORS demasiado permisiva
- Falta de documentación sobre protección CSRF
- Uso de modo inseguro en cifrado AES

<p style="text-align: justify;">
<strong>💡 Solución implementada:</strong>
</p>

- Limitación de configuración CORS
- Documentación de mecanismos CSRF
- Migración a modo seguro AES/GCM con padding adecuado

<p style="text-align: justify;">
<strong>✨ Justificación:</strong><br>
Fortalecer la seguridad de la aplicación siguiendo las mejores prácticas del sector.
</p>

---

### E) Mejoras de código y mantenibilidad

<p style="text-align: justify;">
<strong>🚨 Problema identificado:</strong>
</p>

- Asignaciones inútiles de variables
- Normalización de texto ineficiente para slugs

<p style="text-align: justify;">
<strong>💡 Solución implementada:</strong>
</p>

- Eliminación de asignaciones innecesarias
- Mejora del algoritmo de normalización de texto para slugs

<p style="text-align: justify;">
<strong>✨ Justificación:</strong><br>
Reducir complejidad innecesaria y mejorar la eficiencia del código.
</p>

---

## 📊 Ejecución del segundo análisis

<p style="text-align: justify;">
Una vez implementados los cambios descritos, se ejecutó automáticamente un nuevo análisis de SonarCloud mediante GitHub Actions.
</p>

---

### 🎯 Estado Final del Quality Gate: ✅ **PASSED**

<div align="center">
<br>

<img width="922" height="503" alt="passed" src="https://github.com/user-attachments/assets/a91628b5-6295-48bc-9995-07de6c70a536" />

<br>
</div>

<br>

<p style="text-align: justify;">
En el apartado <strong>Overall Code</strong> del proyecto se observaron las siguientes métricas:
</p>

<div align="center">
<br>

<table>
<thead>
<tr>
<th align="center">🏆 Categoría</th>
<th align="center">📊 Métrica</th>
<th align="center">🎯 Rating</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center"><strong>Security</strong></td>
<td align="center">0 Open issues</td>
<td align="center"><strong>A</strong></td>
</tr>
<tr>
<td align="center"><strong>Reliability</strong></td>
<td align="center">0 Open issues</td>
<td align="center"><strong>A</strong></td>
</tr>
<tr>
<td align="center"><strong>Maintainability</strong></td>
<td align="center">29 Open issues</td>
<td align="center"><strong>A</strong></td>
</tr>
<tr>
<td align="center"><strong>Security Hotspots</strong></td>
<td align="center">0</td>
<td align="center">✅</td>
</tr>
<tr>
<td align="center"><strong>Duplications</strong></td>
<td align="center">0.0% en 11k líneas</td>
<td align="center">✅</td>
</tr>
<tr>
<td align="center"><strong>Accepted Issues</strong></td>
<td align="center">2</td>
<td align="center">⚠️</td>
</tr>
</tbody>
</table>

<br>
</div>

<blockquote>
<p style="text-align: justify;">
🎯 <strong>La calidad general del proyecto aumentó notablemente, logrando una calificación A en todas las categorías principales.</strong>
</p>
</blockquote>

---

### 📝 Nota sobre Accepted Issues

<p style="text-align: justify;">
Las <strong>2 Accepted Issues</strong> corresponden a advertencias de seguridad relacionadas con el uso de contraseñas genéricas en el seeder de la aplicación:
</p>

- **Usuario2025!** - Contraseña genérica para usuarios de prueba
- **Artista2025!** - Contraseña genérica para artistas de prueba

<p style="text-align: justify;">
<strong>Justificación de la aceptación:</strong><br>
Estas contraseñas forman parte del código de inicialización de datos (seeder) necesario para el desarrollo y las pruebas del sistema. Se han aceptado conscientemente estas issues porque:
</p>

1. ✅ Son exclusivas del entorno de desarrollo y testing
2. ✅ Facilitan la creación rápida de datos de prueba
3. ✅ No se utilizan en entornos de producción
4. ✅ Los seeders no se ejecutan en despliegues productivos

---

## 🔗 URLs requeridas para la entrega

<div align="center">
<br>

<table>
<thead>
<tr>
<th align="center">📌 Recurso</th>
<th align="center">🌐 URL</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center"><strong>GitHub Fork</strong></td>
<td align="center"><a href="https://github.com/cesarsm24/ondra-gps-25-26-gb03-usuarios">https://github.com/cesarsm24/ondra-gps-25-26-gb03-usuarios</a></td>
</tr>
<tr>
<td align="center"><strong>SonarCloud</strong></td>
<td align="center"><a href="https://sonarcloud.io/project/overview?id=cesarsm24_ondra-gps-25-26-gb03-usuarios">https://sonarcloud.io/project/overview?id=cesarsm24_ondra-gps-25-26-gb03-usuarios</a></td>
</tr>
</tbody>
</table>

<br>
</div>

<blockquote>
<p style="text-align: justify;">
💡 Ambas URLs permiten visualizar toda la información necesaria según los requisitos establecidos en la práctica.
</p>
</blockquote>