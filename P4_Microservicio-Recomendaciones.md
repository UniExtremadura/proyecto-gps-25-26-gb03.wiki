![Imagen de WhatsApp 2025-12-07 a las 18 21 40_d4d66cb0](https://github.com/user-attachments/assets/d6c06fdb-6569-4f41-87d1-f3b968f25242)
<html>
<body>
<!--StartFragment--><h2 data-start="409" data-end="439">🛠️ Preparación del entorno</h2>
<p data-start="441" data-end="650">Para trabajar de forma independiente, se creó un <strong data-start="474" data-end="498">repositorio propio</strong> a partir del proyecto original del grupo. Este repositorio se dejó como <strong data-start="560" data-end="571">público</strong> con el fin de cumplir los requisitos establecidos en la práctica.</p>
<p data-start="652" data-end="910">Tras preparar el entorno, se añadió la integración con <strong data-start="710" data-end="724">SonarCloud</strong> utilizando una configuración basada en <em data-start="742" data-end="756">GitHub Actions</em>. Con esta conexión activa, se llevó a cabo un <strong data-start="790" data-end="838">análisis inicial del microservicio</strong> para obtener una primera medición sobre el estado real de la calidad del código en <em data-start="897" data-end="912">Recomendaciones</em>.</p>
<hr data-start="913" data-end="916">


<h2 data-start="812" data-end="853">🔍 Problemas detectados por SonarCloud</h2>
<p data-start="855" data-end="951">Durante la primera ejecución, SonarCloud identificó incidencias relacionadas principalmente con:</p>
<ul data-start="953" data-end="1302">
<li data-start="953" data-end="982">
<p data-start="955" data-end="982"><strong data-start="958" data-end="982">Literales duplicados</strong></p>
</li>
<li data-start="983" data-end="1032">
<p data-start="985" data-end="1032"><strong data-start="988" data-end="1032">URIs no parametrizables en clientes HTTP</strong></p>
</li>
<li data-start="1033" data-end="1086">
<p data-start="1035" data-end="1086"><strong data-start="1038" data-end="1086">Complejidad cognitiva en la capa de servicio</strong></p>
</li>
<li data-start="1087" data-end="1132">
<p data-start="1089" data-end="1132"><strong data-start="1092" data-end="1132">Inyección por campo con <code data-start="1118" data-end="1130">@Autowired</code></strong></p>
</li>
<li data-start="1133" data-end="1203">
<p data-start="1135" data-end="1203"><strong data-start="1138" data-end="1203">Tests con configuraciones redundantes e imports no utilizados</strong></p>
</li>
<li data-start="1204" data-end="1253">
<p data-start="1206" data-end="1253"><strong data-start="1209" data-end="1253">Estilo de lambdas y bloques innecesarios</strong></p>
</li>
<li data-start="1254" data-end="1302">
<p data-start="1256" data-end="1302"><strong data-start="1259" data-end="1302">Repetición de claims JWT como literales</strong></p>
</li>
</ul>
<p data-start="1304" data-end="1413">Estas incidencias afectaban tanto a la <strong data-start="1343" data-end="1361">mantenibilidad</strong> como a la <strong data-start="1372" data-end="1399">claridad arquitectónica</strong> del servicio.</p>
<hr data-start="1415" data-end="1418">
<h2 data-start="1420" data-end="1468">✅ Cambios realizados para mejorar el proyecto</h2>

<p data-start="1470" data-end="1694">
A lo largo del proceso de revisión se identificaron y resolvieron un total de 
<strong data-start="1504" data-end="1526">35 incidencias</strong> señaladas por SonarCloud. 
Estas actuaciones permitieron reforzar la calidad interna del microservicio y elevar 
su mantenibilidad, superando ampliamente los requisitos establecidos en la práctica.
<br></br>

<div align="center">
<img width="676" height="619" alt="Gráfico de evolución de issues en SonarCloud" src="https://github.com/user-attachments/assets/8cfcb482-3408-4027-9947-be2d43ed6872" />

</div>

<br></br>

<div align="center">
  <img width="950" height="902" alt="Listado de commits aplicados para resolver las incidencias detectadas en el microservicio Recomendaciones" src="https://github.com/user-attachments/assets/02ee26cf-aa9c-4433-8adb-7ab6a3f6da52" />
</div>

<br></br>
El siguiente apartado recoge una síntesis de las mejoras integradas, 
clasificadas según el tipo de problema detectado por la herramienta.
</p>


<hr data-start="1696" data-end="1699">
<h3 data-start="1701" data-end="1760">A) Literales duplicados y URIs no parametrizables</h3>
<p data-start="1761" data-end="1797"><strong data-start="1761" data-end="1773">Archivo:</strong> <code data-start="1774" data-end="1797">ContenidosClient.java</code></p>
<h4 data-start="1799" data-end="1830">🚨 Problema identificado</h4>
<ul data-start="1831" data-end="2047">
<li data-start="1831" data-end="1877">
<p data-start="1833" data-end="1877">Sonar detectó múltiples literales repetidos.</p>
</li>
<li data-start="1878" data-end="1997">
<p data-start="1880" data-end="1997">Construcción de URIs con concatenaciones como <code data-start="1926" data-end="1960">contenidosUrl + "/generos/" + id</code>, marcadas como <em data-start="1976" data-end="1996">no parametrizables</em>.</p>
</li>
<li data-start="1998" data-end="2047">
<p data-start="2000" data-end="2047">Duplicación de rutas y riesgo de incoherencias.</p>
</li>
</ul>
<h4 data-start="2049" data-end="2078">💡 Solución implementada</h4>
<ul data-start="2079" data-end="2366">
<li data-start="2079" data-end="2140">
<p data-start="2081" data-end="2140">Centralización de rutas base y literales en <strong data-start="2125" data-end="2139">constantes</strong>.</p>
</li>
<li data-start="2141" data-end="2288">
<p data-start="2143" data-end="2173">Creación de métodos <em data-start="2163" data-end="2172">builder</em>:</p>
<ul data-start="2176" data-end="2288">
<li data-start="2176" data-end="2198">
<p data-start="2178" data-end="2198"><code data-start="2178" data-end="2198">buildGeneroUrl(id)</code></p>
</li>
<li data-start="2201" data-end="2244">
<p data-start="2203" data-end="2244"><code data-start="2203" data-end="2244">buildCancionesPorGeneroUrl(id, exclude)</code></p>
</li>
<li data-start="2247" data-end="2288">
<p data-start="2249" data-end="2288"><code data-start="2249" data-end="2288">buildAlbumesPorGeneroUrl(id, exclude)</code></p>
</li>
</ul>
</li>
<li data-start="2289" data-end="2366">
<p data-start="2291" data-end="2366">Parametrización de rutas mediante <code data-start="2325" data-end="2365">@Value("${propiedad:valorPorDefecto}")</code>.</p>
</li>
</ul>
<h4 data-start="2368" data-end="2388">✨ Justificación</h4>
<p data-start="2389" data-end="2549">Mejora la <strong data-start="2399" data-end="2417">mantenibilidad</strong>, evita duplicación y permite una <strong data-start="2451" data-end="2477">configuración flexible</strong>, eliminando las advertencias de Sonar sobre URIs rígidas (regla S1075).</p>
<hr data-start="2551" data-end="2554">
<h3 data-start="2556" data-end="2608">B) Complejidad cognitiva y lógica repetida</h3>
<p data-start="2609" data-end="2651"><strong data-start="2609" data-end="2621">Archivo:</strong> <code data-start="2622" data-end="2651">RecomendacionesService.java</code></p>
<h4 data-start="2653" data-end="2682">🚨 Problema identificado</h4>
<ul data-start="2683" data-end="2845">
<li data-start="2683" data-end="2743">
<p data-start="2685" data-end="2743">Métodos con lógica mezclada (filtrado, validación, mapeo).</p>
</li>
<li data-start="2744" data-end="2801">
<p data-start="2746" data-end="2801">Literales repetidos: <code data-start="2767" data-end="2778">"cancion"</code>, <code data-start="2780" data-end="2789">"album"</code>, <code data-start="2791" data-end="2800">"ambos"</code>.</p>
</li>
<li data-start="2802" data-end="2845">
<p data-start="2804" data-end="2845">Uso innecesario de <code data-start="2823" data-end="2844">Collectors.toList()</code>.</p>
</li>
</ul>
<h4 data-start="2847" data-end="2876">💡 Solución implementada</h4>
<ul data-start="2877" data-end="3233">
<li data-start="2877" data-end="2934">
<p data-start="2879" data-end="2934">Inyección por constructor (<code data-start="2906" data-end="2932">@RequiredArgsConstructor</code>).</p>
</li>
<li data-start="2935" data-end="3044">
<p data-start="2937" data-end="2970">Extracción de métodos auxiliares:</p>
<ul data-start="2973" data-end="3044">
<li data-start="2973" data-end="2987">
<p data-start="2975" data-end="2987">validaciones</p>
</li>
<li data-start="2990" data-end="3021">
<p data-start="2992" data-end="3021">ensamblado de recomendaciones</p>
</li>
<li data-start="3024" data-end="3044">
<p data-start="3026" data-end="3044">filtrados por tipo</p>
</li>
</ul>
</li>
<li data-start="3045" data-end="3158">
<p data-start="3047" data-end="3158">Sustitución de <code data-start="3062" data-end="3083">Collectors.toList()</code> → <code data-start="3086" data-end="3105">stream().toList()</code>, con copia explícita cuando se necesita mutabilidad.</p>
</li>
<li data-start="3159" data-end="3233">
<p data-start="3161" data-end="3233">Definición de <strong data-start="3175" data-end="3198">constantes de tipos</strong> para eliminar literales repetidos.</p>
</li>
</ul>
<h4 data-start="3235" data-end="3255">✨ Justificación</h4>
<p data-start="3256" data-end="3359">Reduce la complejidad ciclomática, mejora la legibilidad y se ajusta a las reglas S1479, S6201 y S1192.</p>
<hr data-start="3361" data-end="3364">
<h3 data-start="3366" data-end="3413">C) Sustitución de inyección por campo</h3>
<p data-start="3414" data-end="3472"><strong data-start="3414" data-end="3427">Archivos:</strong> Controladores y servicios de Recomendaciones</p>
<ul data-start="3474" data-end="3618">
<li data-start="3474" data-end="3515">
<p data-start="3476" data-end="3515"><code data-start="3476" data-end="3515">RecomendacionesArtistaController.java</code></p>
</li>
<li data-start="3516" data-end="3557">
<p data-start="3518" data-end="3557"><code data-start="3518" data-end="3557">RecomendacionesUsuarioController.java</code></p>
</li>
<li data-start="3558" data-end="3589">
<p data-start="3560" data-end="3589"><code data-start="3560" data-end="3589">PreferenciasController.java</code></p>
</li>
<li data-start="3590" data-end="3618">
<p data-start="3592" data-end="3618"><code data-start="3592" data-end="3618">PreferenciasService.java</code></p>
</li>
</ul>
<h4 data-start="3620" data-end="3649">🚨 Problema identificado</h4>
<p data-start="3650" data-end="3721">Sonar marcó <code data-start="3662" data-end="3674">@Autowired</code> en campos como <em data-start="3690" data-end="3702">code smell</em> de mantenibilidad.</p>
<h4 data-start="3723" data-end="3752">💡 Solución implementada</h4>
<ul data-start="3753" data-end="3880">
<li data-start="3753" data-end="3808">
<p data-start="3755" data-end="3808">Reemplazo completo por <strong data-start="3778" data-end="3807">inyección por constructor</strong>.</p>
</li>
<li data-start="3809" data-end="3833">
<p data-start="3811" data-end="3833">Uso de campos <code data-start="3825" data-end="3832">final</code>.</p>
</li>
<li data-start="3834" data-end="3880">
<p data-start="3836" data-end="3880">Incorporación de <code data-start="3853" data-end="3879">@RequiredArgsConstructor</code>.</p>
</li>
</ul>
<h4 data-start="3882" data-end="3902">✨ Justificación</h4>
<p data-start="3903" data-end="3980">Mejora testabilidad, evita nullability implícita y cumple con la regla S3306.</p>
<hr data-start="3982" data-end="3985">
<h3 data-start="3987" data-end="4034">D) Literales duplicados en claims JWT</h3>
<p data-start="4035" data-end="4078"><strong data-start="4035" data-end="4047">Archivo:</strong> <code data-start="4048" data-end="4078">JwtAuthenticationFilter.java</code></p>
<h4 data-start="4080" data-end="4109">🚨 Problema identificado</h4>
<p data-start="4110" data-end="4184">Repetición de claves <code data-start="4131" data-end="4141">"userId"</code>, <code data-start="4143" data-end="4152">"email"</code>, <code data-start="4154" data-end="4169">"tipoUsuario"</code>, <code data-start="4171" data-end="4183">"artistId"</code>.</p>
<h4 data-start="4186" data-end="4215">💡 Solución implementada</h4>
<ul data-start="4216" data-end="4288">
<li data-start="4216" data-end="4253">
<p data-start="4218" data-end="4253">Definición de constantes <code data-start="4243" data-end="4252">CLAIM_*</code>.</p>
</li>
<li data-start="4254" data-end="4288">
<p data-start="4256" data-end="4288">Uso unificado en todo el filtro.</p>
</li>
</ul>
<h4 data-start="4290" data-end="4310">✨ Justificación</h4>
<p data-start="4311" data-end="4360">Reduce riesgo de errores y cumple la regla S1192.</p>
<hr data-start="4362" data-end="4365">
<h3 data-start="4367" data-end="4426">E) Simplificación de tests e imports innecesarios</h3>
<p data-start="4427" data-end="4440"><strong data-start="4427" data-end="4440">Archivos:</strong></p>
<ul data-start="4441" data-end="4568">
<li data-start="4441" data-end="4486">
<p data-start="4443" data-end="4486"><code data-start="4443" data-end="4486">RecomendacionesArtistaControllerTest.java</code></p>
</li>
<li data-start="4487" data-end="4532">
<p data-start="4489" data-end="4532"><code data-start="4489" data-end="4532">RecomendacionesUsuarioControllerTest.java</code></p>
</li>
<li data-start="4533" data-end="4568">
<p data-start="4535" data-end="4568"><code data-start="4535" data-end="4568">PreferenciasControllerTest.java</code></p>
</li>
</ul>
<h4 data-start="4570" data-end="4599">🚨 Problema identificado</h4>
<ul data-start="4600" data-end="4701">
<li data-start="4600" data-end="4639">
<p data-start="4602" data-end="4639">Uso innecesario de <code data-start="4621" data-end="4627">eq()</code> en Mockito.</p>
</li>
<li data-start="4640" data-end="4680">
<p data-start="4642" data-end="4680"><code data-start="4642" data-end="4663">@TestPropertySource</code> sin efecto real.</p>
</li>
<li data-start="4681" data-end="4701">
<p data-start="4683" data-end="4701">Imports sobrantes.</p>
</li>
</ul>
<h4 data-start="4703" data-end="4732">💡 Solución implementada</h4>
<ul data-start="4733" data-end="4834">
<li data-start="4733" data-end="4767">
<p data-start="4735" data-end="4767">Simplificación de stubs y mocks.</p>
</li>
<li data-start="4768" data-end="4811">
<p data-start="4770" data-end="4811">Eliminación de configuraciones no usadas.</p>
</li>
<li data-start="4812" data-end="4834">
<p data-start="4814" data-end="4834">Limpieza de imports.</p>
</li>
</ul>
<h4 data-start="4836" data-end="4856">✨ Justificación</h4>
<p data-start="4857" data-end="4928">Tests más claros, rápidos de leer y sin ruido, cumpliendo S1128, S3415.</p>
<hr data-start="4930" data-end="4933">
<h3 data-start="4935" data-end="4986">F) Estilo de lambdas y llaves redundantes</h3>
<p data-start="4987" data-end="5000"><strong data-start="4987" data-end="5000">Archivos:</strong></p>
<ul data-start="5001" data-end="5056">
<li data-start="5001" data-end="5032">
<p data-start="5003" data-end="5032"><code data-start="5003" data-end="5032">GlobalExceptionHandler.java</code></p>
</li>
<li data-start="5033" data-end="5056">
<p data-start="5035" data-end="5056"><code data-start="5035" data-end="5056">SecurityConfig.java</code></p>
</li>
</ul>
<h4 data-start="5058" data-end="5087">🚨 Problema identificado</h4>
<ul data-start="5088" data-end="5154">
<li data-start="5088" data-end="5126">
<p data-start="5090" data-end="5126">Lambdas con paréntesis innecesarios.</p>
</li>
<li data-start="5127" data-end="5154">
<p data-start="5129" data-end="5154">Bloques <code data-start="5137" data-end="5141">{}</code> redundantes.</p>
</li>
</ul>
<h4 data-start="5156" data-end="5185">💡 Solución implementada</h4>
<ul data-start="5186" data-end="5268">
<li data-start="5186" data-end="5225">
<p data-start="5188" data-end="5225">Simplificación de expresiones lambda.</p>
</li>
<li data-start="5226" data-end="5268">
<p data-start="5228" data-end="5268">Eliminación de estructuras innecesarias.</p>
</li>
</ul>
<h4 data-start="5270" data-end="5290">✨ Justificación</h4>
<p data-start="5291" data-end="5345">Código más limpio y moderno, cumpliendo S1116 y S1602.</p>
<hr data-start="5347" data-end="5350">
<h2 data-start="5352" data-end="5388">📊 Evaluación del código tras las modificaciones</h2>
<p data-start="5390" data-end="5620">Tras aplicar todas las correcciones, se ejecutó un <strong data-start="5441" data-end="5470">nuevo análisis automático</strong> mediante GitHub Actions.<br data-start="5495" data-end="5498">
En este análisis, SonarCloud reflejó una mejora clara en la <strong data-start="5558" data-end="5576">mantenibilidad</strong> y la <strong data-start="5582" data-end="5601">calidad general</strong> del microservicio.</p>
<hr data-start="5622" data-end="5625">

<blockquote data-start="5678" data-end="5726">
<img width="1129" height="645" alt="imagen" src="https://github.com/user-attachments/assets/8e1f3c34-6172-4578-be6b-010bb58aa090" />

</blockquote>
<p data-start="5728" data-end="5804">Los resultados finales mostraron mejoras en todas las dimensiones evaluadas.</p>
<hr data-start="5806" data-end="5809">

</div>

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
<td align="center"><a href="https://github.com/Miguelit011/ondra-gps-25-26-gb03-recomendaciones">https://github.com/Miguelit011/ondra-gps-25-26-gb03-recomendaciones</a></td>
</tr>
<tr>
<td align="center"><strong>SonarCloud</strong></td>
<td align="center"><a href="https://sonarcloud.io/project/overview?id=Miguelit011_ondra-gps-25-26-gb03-recomendaciones">https://sonarcloud.io/project/overview?id=Miguelit011_ondra-gps-25-26-gb03-recomendaciones</a></td>
</tr>
</tbody>
</table>

<br>
</div>

<blockquote>
<p style="text-align: justify;">
💡 Ambas URLs permiten acceder a toda la información requerida para la evaluación de la práctica.
</p>
</blockquote>

</div>
<hr data-start="6611" data-end="6614">
<h2 data-start="6616" data-end="6632">📘 Conclusión</h2>
<p data-start="6634" data-end="7062">El análisis con SonarCloud permitió identificar áreas de mejora en la arquitectura, estilo y claridad del microservicio.<br data-start="6754" data-end="6757">
Tras abordar las incidencias (duplicación de literales, parametrización de URIs, inyección por constructor, simplificación de lógica y limpieza de tests) el microservicio alcanzó una <strong data-start="6940" data-end="6959">calidad elevada</strong>, cumpliendo todos los requisitos establecidos por la práctica y obteniendo un <strong data-start="7038" data-end="7061">Quality Gate PASSED</strong>.</p>
<p data-start="7064" data-end="7226">La mantenibilidad y claridad del código mejoraron significativamente, reforzando la estabilidad y escalabilidad del microservicio dentro de la arquitectura ONDRA.</p><!--EndFragment-->
</body>
</html>