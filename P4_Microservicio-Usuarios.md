## 🛠️ Preparación del entorno

Se realizó un **fork individual** del proyecto del grupo y se configuró el repositorio como público, conforme a los requisitos establecidos en la práctica. 

Posteriormente, se integró el proyecto con **SonarCloud** mediante GitHub Actions, ejecutando un primer análisis sin modificaciones para establecer la línea base de calidad del código.

---

## 🔍 Problemas detectados por SonarCloud

Durante el análisis inicial, SonarCloud identificó diversas incidencias relacionadas con:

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

Se resolvieron **más de diez incidencias**, superando ampliamente el requisito mínimo establecido. A continuación se detallan las modificaciones más relevantes:

### A) Sustitución de Random por SecureRandom

**🚨 Problema identificado:** 
El uso de `Random` no resulta adecuado en escenarios donde se requiere mayor robustez o seguridad criptográfica, además de generar problemas de rendimiento por múltiples instanciaciones.

**💡 Solución implementada:** 
- Reemplazo de `Random` por `SecureRandom` en todos los servicios
- Reutilización de instancia única de `SecureRandom` para optimizar rendimiento
- Aplicación en métodos como `generarCodigoAleatorio()`

**✨ Justificación:** 
Esta modificación mejora la seguridad del sistema, elimina los warnings generados por SonarCloud y cumple con las buenas prácticas recomendadas en el desarrollo de software.

---

### B) Corrección de problemas de overflow numérico

**🚨 Problema identificado:** 
Operaciones aritméticas con enteros que podían causar overflow al superar los límites de tipo `int`.

**💡 Solución implementada:** 
- Aplicación de casteo a `long` en operaciones con riesgo de overflow
- Corrección del cálculo de tamaño máximo
- Conversión de operandos a `long` en métodos de generación

**✨ Justificación:** 
Prevenir errores silenciosos en cálculos que podrían comprometer la integridad de los datos.

---

### C) Corrección de cálculos de fechas

**🚨 Problema identificado:** 
Incumplimiento de reglas S2184 y S1905 de SonarCloud en operaciones con fechas.

**💡 Solución implementada:** 
Refactorización de métodos de cálculo de fechas para cumplir con los estándares establecidos.

**✨ Justificación:** 
Garantizar la correcta manipulación de fechas y evitar comportamientos inesperados.

---

### D) Mejoras en seguridad (CORS, CSRF y cifrado AES)

**🚨 Problema identificado:** 
- Configuración de CORS demasiado permisiva
- Falta de documentación sobre protección CSRF
- Uso de modo inseguro en cifrado AES

**💡 Solución implementada:** 
- Limitación de configuración CORS
- Documentación de mecanismos CSRF
- Migración a modo seguro AES/GCM con padding adecuado

**✨ Justificación:** 
Fortalecer la seguridad de la aplicación siguiendo las mejores prácticas del sector.

---

### E) Mejoras de código y mantenibilidad

**🚨 Problema identificado:** 
- Asignaciones inútiles de variables
- Normalización de texto ineficiente para slugs

**💡 Solución implementada:** 
- Eliminación de asignaciones innecesarias
- Mejora del algoritmo de normalización de texto para slugs

**✨ Justificación:** 
Reducir complejidad innecesaria y mejorar la eficiencia del código.

---

## 📊 Ejecución del segundo análisis

Una vez implementados los cambios descritos, se ejecutó automáticamente un nuevo análisis de SonarCloud mediante GitHub Actions. 

### 🎯 Estado Final del Quality Gate: ✅ **PASSED**

<div align="center">
<br>

<img width="922" height="503" alt="passed" src="https://github.com/user-attachments/assets/a91628b5-6295-48bc-9995-07de6c70a536" />

<br>
</div>

<br>
En el apartado **Overall Code** del proyecto se observaron las siguientes métricas:

<div align="center">
<br>

| 🏆 Categoría | 📊 Métrica | 🎯 Rating |
|--------------|-----------|-----------|
| **Security** | 0 Open issues | **A** |
| **Reliability** | 0 Open issues | **A** |
| **Maintainability** | 29 Open issues | **A** |
| **Security Hotspots** | 0 | ✅ |
| **Duplications** | 0.0% en 11k líneas | ✅ |
| **Accepted Issues** | 2 | ⚠️ |

<br>
</div>

> 🎯 **La calidad general del proyecto aumentó notablemente, logrando una calificación A en todas las categorías principales.**

---

### 📝 Nota sobre Accepted Issues

Las **2 Accepted Issues** corresponden a advertencias de seguridad relacionadas con el uso de contraseñas genéricas en el seeder de la aplicación:

- **Usuario2025!** - Contraseña genérica para usuarios de prueba
- **Artista2025!** - Contraseña genérica para artistas de prueba

**Justificación de la aceptación:**
Estas contraseñas forman parte del código de inicialización de datos (seeder) necesario para el desarrollo y las pruebas del sistema. Se han aceptado conscientemente estas issues porque:

1. ✅ Son exclusivas del entorno de desarrollo y testing
2. ✅ Facilitan la creación rápida de datos de prueba
3. ✅ No se utilizan en entornos de producción
4. ✅ Los seeders no se ejecutan en despliegues productivos

---

## 🔗 URLs requeridas para la entrega

<div align="center">
<br>

| 📌 Recurso | 🌐 URL |
|-----------|--------|
| **GitHub Fork** | [https://github.com/cesarsm24/ondra-gps-25-26-gb03-usuarios](https://github.com/cesarsm24/ondra-gps-25-26-gb03-usuarios) |
| **SonarCloud** | [https://sonarcloud.io/project/overview?id=cesarsm24_ondra-gps-25-26-gb03-usuarios](https://sonarcloud.io/project/overview?id=cesarsm24_ondra-gps-25-26-gb03-usuarios) |

<br>
</div>

> 💡 Ambas URLs permiten visualizar toda la información necesaria según los requisitos establecidos en la práctica.