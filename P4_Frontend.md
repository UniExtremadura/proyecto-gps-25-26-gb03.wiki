<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Documentación de Correcciones SonarCloud</h1>
<h2>Resumen</h2>
<p>Este documento detalla las correcciones realizadas para resolver 2 incidencias reportadas por SonarCloud en el proyecto, relacionadas con mejores prácticas de TypeScript y accesibilidad web.</p>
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
<h2>📊 Resumen de Impacto</h2>

Incidencia | Archivo | Cambio | Beneficio
-- | -- | -- | --
Number.isNaN | album.service.ts | isNaN() → Number.isNaN() | ✅ Código más robusto y predecible
Label asociado | upload-album.component.html | Añadidos for e id | ✅ Accesibilidad mejorada (WCAG)


<hr>
<h2>🎯 Conclusión</h2>
<p>Estas correcciones mejoran la calidad del código y la accesibilidad de la aplicación:</p>
<ul>
<li><strong>TypeScript moderno:</strong> Uso de métodos estáticos de Number para mayor confiabilidad</li>
<li><strong>Accesibilidad web:</strong> Cumplimiento de estándares WCAG para usuarios con discapacidades</li>
<li><strong>Mejores prácticas:</strong> Código más mantenible y profesional</li>
</ul>
<hr>
<p><strong>Fecha:</strong> Diciembre 2024<br>
<strong>Proyecto:</strong> Upload Album Component &amp; Album Service</p></body></html><!--EndFragment-->
</body>
</html>