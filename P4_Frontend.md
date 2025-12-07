<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Documentación de Correcciones SonarCloud</h1>

![Imagen de WhatsApp 2025-12-07 a las 18 22 35_89dd6162](https://github.com/user-attachments/assets/0df45594-41b8-4930-847d-f74a6162fe03)

<p>Este documento detalla las correcciones realizadas para resolver 4 incidencias (1,2 --> Proyecto 1,; 3,4 --> Proyecto 2) reportadas por SonarCloud en el proyecto, relacionadas con mejores prácticas de TypeScript y accesibilidad web.</p>
<hr>
<h2>1. Preferir <code>Number.isNaN</code> sobre <code>isNaN</code></h2>
<h3>📋 Información de la Incidencia</h3>
<ul>
<li><strong>Tipo:</strong> Code Smell (Minor)</li>
<li><strong>Impacto:</strong> Reliability (Medium), Maintainability (Low)</li>
<li><strong>Regla:</strong> <code>typescript:S7773</code></li>
<li><strong>Tag:</strong> convention</li>
<li><strong>Ubicación:</strong> <code>src/app/core/services/album.service.ts</code> - Línea 211</li>
</ul>
<h3>❌ Código Original</h3>
<pre><code class="language-typescript">const songIds = tracks.map(track =&gt; Number(track.id)).filter(id =&gt; !isNaN(id));
</code></pre>
<h3>✅ Código Corregido</h3>
<pre><code class="language-typescript">const songIds = tracks.map(track =&gt; Number(track.id)).filter(id =&gt; !Number.isNaN(id));
</code></pre>
<h3>📖 Explicación</h3>
<p><strong>Problema con <code>isNaN()</code>:</strong></p>
<ul>
<li>Realiza coerción de tipos antes de verificar</li>
<li><code>isNaN("123")</code> → <code>false</code> (convierte el string a número)</li>
<li><code>isNaN(" ")</code> → <code>false</code> (el espacio vacío se convierte a 0)</li>
<li>Puede causar comportamientos inesperados</li>
</ul>
<p><strong>Ventajas de <code>Number.isNaN()</code>:</strong></p>
<ul>
<li>No realiza conversión de tipos</li>
<li>Solo retorna <code>true</code> si el valor es <strong>realmente</strong> NaN</li>
<li><code>Number.isNaN(NaN)</code> → <code>true</code></li>
<li><code>Number.isNaN("123")</code> → <code>false</code> (es un string, no NaN)</li>
<li>Más predecible y confiable</li>
</ul>
<p><strong>Contexto:</strong> En este código, se filtran IDs de canciones que son números válidos. Como ya se está convirtiendo explícitamente con <code>Number(track.id)</code>, usar <code>Number.isNaN()</code> es la opción correcta.</p>
<hr>
<h2>2. Asociar Label con Control de Formulario</h2>
<h3>📋 Información de la Incidencia</h3>
<ul>
<li><strong>Tipo:</strong> Code Smell (Major)</li>
<li><strong>Impacto:</strong> Reliability (Medium)</li>
<li><strong>Regla:</strong> <code>Web:S6853</code></li>
<li><strong>Tag:</strong> accessibility</li>
<li><strong>Ubicación:</strong> <code>src/app/features/albums/upload-album/upload-album.component.html</code> - Línea 193</li>
</ul>
<h3>❌ Código Original</h3>
<pre><code class="language-html">&lt;label class="block text-sm font-medium text-gray-700 mb-2"&gt;
  Título del álbum &lt;span class="text-red-500"&gt;*&lt;/span&gt;
&lt;/label&gt;
&lt;input
  type="text"
  formControlName="tituloAlbum"
  placeholder="Ej: Mi Mejor Álbum"
  class="w-full px-4 py-3 border rounded-lg..."&gt;
</code></pre>
<h3>✅ Código Corregido</h3>
<pre><code class="language-html">&lt;label for="tituloAlbum" class="block text-sm font-medium text-gray-700 mb-2"&gt;
  Título del álbum &lt;span class="text-red-500"&gt;*&lt;/span&gt;
&lt;/label&gt;
&lt;input
  id="tituloAlbum"
  type="text"
  formControlName="tituloAlbum"
  placeholder="Ej: Mi Mejor Álbum"
  class="w-full px-4 py-3 border rounded-lg..."&gt;
</code></pre>
<h3>📖 Explicación</h3>
<p><strong>¿Por qué es importante?</strong></p>
<p>Los elementos <code>&lt;label&gt;</code> deben estar asociados con sus controles de formulario para cumplir con estándares de accesibilidad (WCAG).</p>
<p><strong>Beneficios:</strong></p>
<ol>
<li><strong>Lectores de pantalla:</strong> Los usuarios con discapacidad visual entienden qué campo están completando</li>
<li><strong>Mejor usabilidad:</strong> Al hacer clic en el label, el foco se mueve automáticamente al input</li>
<li><strong>Cumplimiento de estándares:</strong> Sigue las pautas WCAG de accesibilidad web</li>
</ol>
<p><strong>Cómo funciona la asociación:</strong></p>
<ul>
<li>Atributo <code>for="tituloAlbum"</code> en el <code>&lt;label&gt;</code></li>
<li>Atributo <code>id="tituloAlbum"</code> en el <code>&lt;input&gt;</code></li>
<li>Ambos valores deben coincidir exactamente</li>
</ul>
<hr>
<h2>3. Proveer una compare function para evitar ordenación alfabética implícita</h2>
<h3>📋 Información de la Incidencia</h3>
<ul>
<li><strong>Tipo:</strong> Bug (Major)</li>
<li><strong>Impacto:</strong> Maintainability (High)</li>
<li><strong>Ubicación:</strong> <code>src/.../features/music/pages/explore/explore.component.ts</code></li>
</ul>
<h3>❌ Código Original</h3>
<pre><code class="language-typescript">this.availableGenres = entries
  .map(g => (typeof g === 'string' ? g : g.nombre))
  .filter(Boolean)
  .sort();
</code></pre>
<h3>✅ Código Corregido</h3>
<pre><code class="language-typescript">this.availableGenres = entries
  .map(g => (typeof g === 'string' ? g : g.nombre))
  .filter(Boolean)
  .sort((a: string, b: string) => {
      return a.localeCompare(b);
  });
</code></pre>
<h3>📖 Explicación</h3>
<p><strong>Problema con <code>.sort()</code> sin función de comparación:</strong></p>
<ul>
<li>Realiza ordenación lexicográfica implícita convirtiendo elementos a string</li>
<li><code>["rock", "Pop", "electrónica"].sort()</code> → <code>["Pop", "electrónica", "rock"]</code></li>
<li>Las mayúsculas tienen prioridad sobre minúsculas (ASCII)</li>
<li>No respeta reglas lingüísticas de acentos ni caracteres especiales</li>
<li>Puede causar resultados inesperados y poco intuitivos para el usuario</li>
</ul>
<p><strong>Ventajas de <code>localeCompare()</code>:</strong></p>
<ul>
<li>Compara strings según reglas lingüísticas reales del idioma</li>
<li>Respeta correctamente: mayúsculas/minúsculas, acentos (á, é, í), ñ, ç, etc.</li>
<li><code>"electrónica".localeCompare("rock")</code> → <code>-1</code> (orden alfabético correcto)</li>
<li>Ordenación predecible y coherente con las expectativas del usuario</li>
<li>Hace explícita la intención de ordenación (requisito de SonarCloud)</li>
</ul>
<p><strong>Contexto:</strong> En la funcionalidad de preferencias, la lista de géneros musicales se presenta al usuario para que seleccione sus favoritos. Una ordenación alfabética correcta y culturalmente apropiada mejora la experiencia de usuario y la accesibilidad.</p>
<hr>
<h2>4. Evitar selector duplicado: <code>.genero-chip</code></h2>
<h3>📋 Información de la Incidencia</h3>
<ul>
<li><strong>Tipo:</strong> Code Smell (Major)</li>
<li><strong>Impacto:</strong> Maintainability (Medium)</li>
<li><strong>Ubicación:</strong> <code>src/.../auth/configurar-preferencias/configurar-preferencias.component.scss</code></li>
</ul>
<h3>❌ Código Original</h3>
<pre><code class="language-scss">.genero-chip {
  animation: fadeIn 0.3s ease-out;
}
// ============================================
// EFECTOS HOVER ADICIONALES
// ============================================
.genero-chip {
  &:active {
    transform: scale(0.98);
  }
}
</code></pre>
<h3>✅ Código Corregido</h3>
<pre><code class="language-scss">.genero-chip {
  animation: fadeIn 0.3s ease-out;
  &:active {
    transform: scale(0.98);
  }
}
</code></pre>
<h3>📖 Explicación</h3>
<p><strong>Problema con selectores duplicados:</strong></p>
<ul>
<li>El selector <code>.genero-chip</code> aparece definido dos veces en el archivo</li>
<li>Fragmenta estilos relacionados que deberían estar juntos</li>
<li>Dificulta la localización rápida de todas las propiedades de un elemento</li>
<li>Puede causar sobrescrituras accidentales si se modifica solo una declaración</li>
<li>Incrementa la complejidad de mantenimiento del código</li>
</ul>
<p><strong>Ventajas de consolidar selectores:</strong></p>
<ul>
<li>Todas las propiedades del elemento están en un único bloque</li>
<li>Mejora la legibilidad y trazabilidad del código</li>
<li>Reduce riesgo de inconsistencias y conflictos de estilos</li>
<li>Facilita modificaciones futuras (un solo lugar donde buscar)</li>
<li>Cumple con convenciones de buenas prácticas de CSS/SCSS</li>
</ul>
<p><strong>Contexto:</strong> El componente <code>.genero-chip</code> representa cada género musical en la interfaz de selección. Consolidar sus estilos en un único bloque mejora la mantenibilidad del código y cumple con las reglas de calidad establecidas por SonarCloud.</p>
<hr>
<h2>📊 Resumen de Impacto</h2>

Incidencia | Archivo | Cambio | Beneficio
-- | -- | -- | --
Number.isNaN | album.service.ts | isNaN() → Number.isNaN() | ✅ Código más robusto y predecible
Label asociado | upload-album.component.html | Añadidos for e id | ✅ Accesibilidad mejorada (WCAG)
Función compare en sort() | explore.component.ts | .sort() → .sort(localeCompare) | ✅ Ordenación alfabética correcta y lingüística
Selector duplicado | configurar-preferencias.component.scss | Consolidar .genero-chip | ✅ Mejor mantenibilidad y claridad

<hr>
<h2>🎯 Conclusión</h2>
<p>Estas correcciones mejoran la calidad del código y la accesibilidad de la aplicación:</p>
<ul>
<li><strong>TypeScript moderno:</strong> Uso de métodos estáticos de Number para mayor confiabilidad</li>
<li><strong>Accesibilidad web:</strong> Cumplimiento de estándares WCAG para usuarios con discapacidades</li>
<li><strong>Mejores prácticas:</strong> Código más mantenible y profesional</li>
</ul>
<hr>
<p><strong>Fecha:</strong> Diciembre 2025<br>
<strong>Proyecto:</strong> OndraSounds: Frontend</p></body></html><!--EndFragment-->
<hr>
<h3> 🔗 URLs requeridas para la entrega </h3>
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
<td align="center"><strong>GitHub Fork 1</strong></td>
<td align="center"><a href="https://github.com/JoseMarii14/ondra-gps-25-26-gb03-frontend.git">https://github.com/JoseMarii14/ondra-gps-25-26-gb03-frontend.git</a></td>
</tr>
<tr>
<td align="center"><strong>SonarCloud 1</strong></td>
<td align="center"><a href="https://sonarcloud.io/project/overview?id=JoseMarii14_ondra-gps-25-26-gb03-frontend">https://sonarcloud.io/project/overview?id=JoseMarii14_ondra-gps-25-26-gb03-frontend</a></td>
</tr>
<tr>
<td align="center"><strong>GitHub Fork 2</strong></td>
<td align="center"><a href="https://github.com/asimon02/ondra-gps-25-26-gb03-frontend.git">https://github.com/asimon02/ondra-gps-25-26-gb03-frontend.git</a></td>
</tr>
<tr>
<td align="center"><strong>SonarCloud 2</strong></td>
<td align="center"><a href="https://sonarcloud.io/project/overview?id=asimon02_ondra-gps-25-26-gb03-frontend">https://sonarcloud.io/project/overview?id=asimon02_ondra-gps-25-26-gb03-frontend</a></td>
</tr>
</tbody>
</table>
<br>
</div>
<blockquote>
<p style="text-align: justify;">
💡 Existen 4 URL debeido a que esta sección ha sido desarrollada por dos estudiantes, por lo que hay dos proyectos SonarCloud y dos proyecto GitHub Fork
</p>
</blockquote>