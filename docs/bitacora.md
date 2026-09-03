# DropAnalytics CO - Bitacora

Historial de sesiones. La entrada mas reciente arriba.

---

## Sesion 2 - 3 de septiembre de 2026

**Tipo:** mixta. Empezo como spikes de datos (Fase 0) y termino en una decision de arquitectura (DA-17, reversion de DA-6). Se escribio un script (`spike_shopify.py`), pero no hay codigo de producto.

**Punto de partida:** Fase 0 sin cerrar. Bloqueaban A1 (fuente real de `ventas_estimadas`), A4 (descubrimiento de tiendas colombianas) y A8 (desfase entre publicacion y primera venta, la apuesta central de DA-9).

### Camino recorrido

1. **Se definio como abordar los spikes.** Antes de escribir codigo se discutio por que la imagen es la llave de match entre plataformas (DA-7) y como conseguirla sin infringir derechos (fotos de catalogo publico, no de terceros).
2. **Se redacto y publico DA-16**: una excepcion puntual y acotada a DA-6, autorizando snapshots ligeros de stock de Dropi solo para medir A8, con metodologia explicita para evitar sesgo de supervivencia (seguir toda la cohorte de productos nuevos, no preseleccionar "ganadores"). Se verifico el push contra GitHub, incluido un caso de cache de CDN desactualizada que se resolvio consultando la URL del commit especifico.
3. **Se retomo A4 (descubrimiento de tiendas).** El usuario reporto 5 dias de busqueda manual sin encontrar una sola tienda colombiana conectada a Dropi - solo telefonos de WhatsApp y ofertas para crear tienda. Esto disparo la sospecha de que Colombia funciona mas por WhatsApp/Instagram/TikTok que por tiendas propias.
4. **Se investigo el tamano del universo Shopify en Colombia** (StoreCensus, StoreRadar) para separar "no hay tiendas" de "las tiendas no se dejan encontrar". Los tres numeros obtenidos (65.625, 40.791, 9.082) resultaron mutuamente inconsistentes, pero todos coinciden en "decenas de miles" - la poblacion existe, el metodo de busqueda era el problema.
5. **Se escribio y ejecuto `spike_shopify.py`** contra 20 dominios (muestra gratuita de StoreRadar): consulta `/products.json`, extrae `vendor`/SKUs/fechas de publicacion, revisa mencion de "dropi" en el HTML. Resultado: 0 de 20 confirmadas. Se verifico ademas en navegador real (con inspeccion de red) sobre los dos candidatos mas prometedores (vendors con nombre de placeholder por defecto de Shopify) - tambien negativo.
6. **Se exploro un giro hacia AliExpress "hot products" cruzado con Amazon/Mercado Libre** (lo que no esta en esos dos ya "no sirve" para vender, lo nuevo si), con Dropi como filtro de catalogo disponible en Colombia. Se verifico que la API de afiliados de AliExpress si tiene un endpoint real de hot-products (no solo busqueda por palabra clave). Se descarto tras analizar que el resultado seria una senal de "tendencia global + disponible para traer", no la senal de "adopcion colombiana real" que es la promesa central del producto - una promesa distinta y menor a la documentada.
7. **El usuario aporto evidencia de campo de Dropdata** en tres capturas: un correo de marketing suyo (producto "liderando en Colombia", con cifras de ventas inferidas y pie de pagina que dice literalmente "estimados a partir de la variacion de stock en Dropi"), resultados de busqueda dentro del catalogo real de Dropi (IDs numericos de ~7 digitos, campo SKU opcional de texto libre, campo "Proveedor" como nombre del vendedor), y la landing page de Dropdata ("ventas reales de Dropi, Dropea y DropLatam").
8. **Decision final:** con la ruta de Shopify agotada empiricamente y la prueba de que el stock-diff de Dropi es una tecnica madura y monetizada en produccion por al menos un competidor, el usuario ratifico revertir DA-6. Se redacto **DA-17**, reversion formal, con sus consecuencias documentadas sobre DA-9 (A8 pasa de "abierta" a "superada, no resuelta") y sobre el foso del producto (se apoya en DA-2 e DA-12, no en el momento de deteccion). Se agrego A9 (mitigaciones de riesgo de produccion del scraping).

### Que cambio en la documentacion

- **DA-6**: marcada REVERTIDA, contenido original preservado sin editar.
- **DA-17** (nueva): Dropi (stock-diff) pasa a ser fuente de produccion.
- **DA-9**: nota de sesion 2 en el MATIZ, senalando que A8 queda superada, no resuelta.
- **DA-15**: agregado el hallazgo de que Dropdata tambien usa Dropea y DropLatam, mas una seccion de evidencia de campo (correo + landing page).
- **DA-16**: queda absorbida por DA-17 (ya no es una excepcion puntual, es el mecanismo de produccion).
- **Decisiones abiertas**: A1 resuelta, A8 superada, A9 nueva.
- **A4**: agregada seccion de resultado empirico negativo, con diagnostico (WhatsApp/redes por encima de tienda propia).
- **producto.md**: reposicionamiento competitivo (el diferenciador ya no es "lo vemos primero"), MVP items 1 y 4 reescritos, checklist de Fase 0 actualizado, DT-5 revisado, DT-9 nueva (riesgo de produccion del scraping).

### Aprendizajes de la sesion

- **Una hipotesis de arquitectura se abandona con evidencia, no con cansancio.** DA-9 se sostuvo durante toda la sesion pese a las dudas del usuario, hasta que se agoto la ruta empirica (spike negativo) Y aparecio evidencia directa de que la alternativa funciona en produccion (Dropdata). Ninguna de las dos solas hubiera bastado para revertir DA-6
- **"No lo encuentro" no prueba "no existe" - hay que medir el universo antes de rendirse.** La busqueda manual de 5 dias sugeria que Colombia no tenia tiendas Shopify. Medir el tamano del universo (StoreCensus/StoreRadar) mostro que el problema era de metodo de descubrimiento, no de poblacion - aunque el spike real confirmo que, de esa poblacion, casi ninguna sirve para el proposito buscado
- **Una fuente inconsistente entre si sigue siendo evidencia util si todas apuntan en la misma direccion.** Tres cifras contradictorias del tamano de Shopify en Colombia no sirven como dato duro, pero las tres coincidiendo en "decenas de miles" si sirvio para descartar una hipotesis
- **Verificar la herramienta antes de confiar en su resultado.** `WebFetch` pudo alcanzar dominios que `curl` sandboxed no podia, pero fallo al reproducir JSON exacto y datos temporales (fechas) - bueno para reconocimiento, no confiable para extraccion de datos criticos. De ahi la necesidad del script real
- **Un cambio de arquitectura no invalida todo el trabajo previo.** DA-16 (la excepcion puntual) no se borro: se documenta como absorbida por DA-17, y el `spike_shopify.py` sigue siendo util para DA-7/DA-8 aunque ya no sea el mecanismo central de descubrimiento
- **Evitar sesgo de supervivencia exige disenar la medicion antes de tener datos.** La correccion de seguir toda la cohorte de productos nuevos (no solo "ganadores" conocidos) para medir A8, aunque A8 termino superada antes de ejecutarse, es un patron reutilizable para cualquier medicion futura de este tipo

### Continuacion (mismo dia): aparece Dropkiller, se cierra el proyecto

Con DA-17 ya decidido, se reviso una pregunta suelta: si el nivel absoluto de stock de un proveedor en Dropi (mas de 1.000 unidades vs menos de 100) sirve como senal de tendencia. Se descarto: un numero estatico no distingue "proveedor apostando fuerte" de "producto estancado sin rotar", y cruza mal entre categorias con lotes de tamano muy distinto. Sin la dimension de tiempo (stock-diff, ya decidido en DA-17), el nivel absoluto no aporta nada nuevo.

De ahi surgio la pregunta practica de como capturar el stock-diff en produccion. Se reviso el catalogo de Dropi con la cuenta del usuario (creada pero sin validar) y aparecio un hallazgo que afecta el riesgo de DA-17: Dropi bloquea el catalogo completo (precios y stock reales) detras de una validacion de cuenta tipo KYC de negocio. La vista sin validar solo muestra "Stock" / "Agotado" en texto, nunca el numero. El acceso "publico" al stock puede no ser tan publico como DA-17 asumio - queda anotado dentro de A9.

El usuario aporto una pista nueva: **dropkiller.com**, un competidor bastante mas grande que Dropdata. La investigacion en vivo (paginas de producto, precios, comparativas, y la ficha de su extension en la Chrome Web Store) mostro:

- Catalogo LATAM de mas de 1,4 millones de productos con "ventas, stock y precios reales", cruzando **8 fuentes tipo Dropi** (Dropi + DropLatam + 6 mas), no solo una
- El mismo mensaje central que DA-9 perseguia - "que esta subiendo ahora, no que fue ganador hace tres meses", con medicion de saturacion por pais - ya construido y vendido
- Precio USD 18,99-24,99/mes, muy por debajo de las herramientas internacionales contra las que ellos mismos se comparan (Minea, AdSpy, PiPiAds)
- Un testimonio de "Luis Alberto Ramos, CEO de Dropi" entre sus resenas, que sugiere una relacion reconocida con la plataforma, no solo scraping externo
- 20.000 usuarios instalados en su extension de Chrome, 4,6/5 en resenas - producto real, no experimento
- Su calculadora de margen, revisada a fondo, sigue siendo 100% internacional (COGS + envio + publicidad): **el hueco de DA-12 (CIF, arancel por subpartida, DIAN) queda confirmado por segunda vez**

Con permiso explicito del usuario, se descargo e inspecciono el `.crx` de la extension de Dropkiller (via un visor publico de extensiones, porque la red del entorno de Claude no alcanza el endpoint de descarga de Google, igual que paso antes con los dominios de Shopify). El `manifest.json` revelo:

- El script que pinta ventas de Dropi corre sobre **16 dominios de Dropi por pais** (CO, MX, CL, PE, EC, PA, GT, CR, SV, HN, NI, DO, BO, AR, ES, PY) mas Shiipy (MX/CO), Seventyblock y DropLatam (BR) - el ecosistema de plataformas tipo Dropi en LATAM es mucho mas grande de lo que se tenia documentado
- Permisos muy amplios (`cookies`, `<all_urls>`, `declarativeNetRequestWithHostAccess`) - superficie de privacidad agresiva para sus 20.000 usuarios, algo a evitar si algun dia se retoma este tipo de producto
- El espionaje de anuncios de Meta/TikTok no llama ninguna API oficial: inyecta un script en la propia pagina de Facebook/TikTok para leer los anuncios que la pagina ya cargo - confirma en produccion la tecnica que ya se tenia identificada en A4/DA-5
- El dato de Dropi se sirve desde un backend centralizado propio de Dropkiller (el content script solo pregunta por ID de producto), no en vivo desde la sesion de quien instalo la extension
- No se encontro ningun endpoint sin autenticar: todo vuelve al dashboard de pago (`app.dropkiller.com`). Se establecio con el usuario la linea que no se iba a cruzar aunque fuera tecnicamente posible: leer como lo hacen es analisis competitivo legitimo; consumir su backend pagado sin ser cliente no lo es

**Decision final: se cierra el proyecto (DA-18 en `arquitectura.md`).** Razonamiento: no es un competidor, son dos - Dropdata y Dropkiller - ya resolviendo la senal central (DA-9) mejor, mas barato y con distribucion real. El unico diferenciador que sobrevivio dos rondas de escrutinio (DA-12) se evaluo como pivote independiente y se descarto igual: sin canal de distribucion (DT-7, abierto desde la sesion 1), ni siquiera un producto mas angosto tiene por donde llegar a un usuario real.

### Aprendizajes del cierre

- **Revisar competidores grandes es mas barato que meses de spikes propios.** Leer la ficha de Chrome Web Store e inspeccionar la extension de un competidor dio en una tarde mas certeza sobre el mercado que semanas de spikes tecnicos propios
- **Un hueco de producto confirmado dos veces (DA-12) sigue sin ser un negocio si falta canal de distribucion.** DT-7 se anoto desde la sesion 1 como riesgo abierto; termino siendo, en retrospectiva, mas decisivo que cualquier feature
- **Reconocer cuando una arquitectura entera deja de tener sentido, no solo una decision suelta.** DA-17 revirtio DA-6 unas horas antes en esta misma sesion; poco despues, evidencia nueva (Dropkiller) hizo que hasta esa version revisada dejara de sostenerse. La disciplina de nunca borrar decisiones (DA-### con REVERTIDA en vez de eliminadas) permitio ver ese cambio de rumbo completo sin perder el hilo de por que se tomo cada una
- **Leer codigo de cliente (extension, pagina publica) es analisis competitivo legitimo; consumir el backend pagado de otro sin ser cliente no lo es.** La linea se mantuvo clara incluso cuando la curiosidad tecnica pedia cruzarla
- **Cerrar un proyecto con la misma disciplina de documentacion que abrirlo tiene valor.** Las decisiones DA-1 a DA-17 quedan intactas como aprendizaje tecnico reusable, aunque el producto no se construya

---

## Sesion 1 - 8 de agosto de 2026

**Tipo:** definicion. Cero codigo escrito.

**Punto de partida:** brief del proyecto fechado el 5 de agosto, con stack, schema tentativo en Realtime Database, 10 funcionalidades y plan de 4 semanas.

### Que se decidio
DA-1 a DA-14. Ver `arquitectura.md`.

Las tres de mayor impacto:

1. **DA-9 cambio el producto.** Se paso de "rankings de mas vendidos" a "velocidad de adopcion entre tiendas". El brief original apuntaba a la senal equivocada
2. **DA-6 cambio la estrategia de datos.** De scrapear Dropi a construir sobre Mercado Libre, `products.json` de Shopify y AliExpress
3. **DA-1 cambio la base de datos.** De Realtime Database a Firestore

### Que se invalido del brief
- El espia de anuncios "oficial, sin riesgo legal" no existe para Colombia (DA-5). Era una de las 5 funcionalidades del MVP
- El brief se contradecia solo: el stack decia Realtime Database pero la semana 2 y las decisiones pendientes decian Firestore
- El freemium filtrado en cliente era un agujero de seguridad, no una decision de producto
- La formula de la calculadora de importacion estaba mal (base FOB en vez de CIF, arancel como constante)
- La recomendacion de "UI primero" se revirtio: valida lo que ya se sabe que funciona y difiere el riesgo real

### Aprendizajes de la sesion

- **Verificar la cobertura geografica de una API antes de disenar una feature encima.** Meta y TikTok "tienen API de anuncios" - ninguna de las dos sirve para Colombia. El brief clasifico la feature como riesgo legal "ninguno" cuando en realidad era inviable
- **"Tiene API" no es lo mismo que "tiene la API que necesito".** La Marketing API de TikTok existe y esta documentada, pero sirve para gestionar campanas propias
- **El exceso, no la escasez, es el problema del usuario.** Dropi tiene 160.000 productos. Una herramienta que agregue mas opciones no ayuda. De aqui salio la pregunta rectora
- **Los rankings de mas vendidos ordenan por saturacion.** Es contraintuitivo y es el corazon del diferenciador
- **La reutilizacion literal de fotos entre proveedores chinos y dropshippers convierte la imagen en la llave de union.** El texto no sirve para matching entre plataformas
- **La familiaridad con un stack no es argumento arquitectonico.** RTDB es correcta para Organiza2 y equivocada aqui, por patrones de acceso distintos
- **Borrar historico parecia obvio ("las modas son pasajeras") y es el peor error posible.** El valor no esta en el producto viejo sino en el patron que revela. Sin historico no hay alertas de saturacion, no hay estacionalidad y no hay foso

### Cierre: repositorio creado

- Repo: `github.com/dropanalyticsco/dropanalytics`, publico, rama `main`
- Local: `C:\Projects\dropanalyticsco\dropanalytics`
- Commit raiz `223feff` - "docs: estructura inicial del proyecto y reglas de trabajo", 7 archivos
- Regla de Oro verificada: `raw.githubusercontent.com/dropanalyticsco/dropanalytics/main/[path]` responde. A partir de ahora se verifica contra el codigo, no contra el resumen
- GitHub Pages: pendiente de activar, sin urgencia hasta que exista `index.html`

**Convencion confirmada:** el Skill se versiona DENTRO del repo, en `.claude/skills/<nombre-del-skill>/SKILL.md`. Se verifico contra los otros dos proyectos: `follower-app/follower/.claude/skills/follower/` y `organiza2/hogar/.claude/skills/organiza2/`. La subcarpeta lleva el nombre del skill, no el de la organizacion - por eso es `dropanalytics` y no `dropanalyticsco`. **La copia del repo es la fuente de verdad**; si existe otra en la carpeta de skills de la cuenta, manda la del repo.

**Tropiezos del montaje (para no repetirlos):**
- Se creo primero un repo `dropanalyticsco` bajo la cuenta personal y despues la organizacion del mismo nombre. No hay conflicto tecnico (son espacios de nombres distintos), pero el repo estaba en el lugar equivocado. Se descarto Transfer ownership porque no renombra: habria quedado como `dropanalyticsco/dropanalyticsco`. Se borro y se creo de nuevo
- `$lineas = @(...)` y `Set-Content` en una sola linea necesitan `;` entre medio, o PowerShell lanza "Unexpected token"
- `Rename-Item` recibe solo el nombre nuevo en `-NewName`, nunca una ruta completa
- El `.gitignore` quedo bien: `git check-ignore -v .env` respondio por la linea 3 (`*.env`), no por la 2. El comodin matchea primero, el resultado es el mismo
- Los warnings de LF/CRLF en Windows son ruido, no un problema

### Evidencia de campo (primera, sesion 1)

Dos casos, ambos principiantes: el fundador y una conocida. Los dos intentaron buscar productos ganadores y los dos lo describieron como un problema. Clasificacion: **hipotesis**, no confirmado.

De ahi salio A7 (segmento objetivo). La hipotesis es que el producto es para quien recien empieza, porque los experimentados ya tienen metodo propio.

**Sesgo reconocido:** los dos casos son principiantes, asi que no pueden decir nada sobre si los expertos sienten o no el problema. La muestra confirma que el dolor existe en ese segmento; no confirma que no exista en el otro.

Pendiente de preguntar a ambos casos, para convertir la impresion en dato:
- cuanto tiempo dedicaron a buscar producto antes de escoger uno
- que miraban exactamente para decidir
- cuantos productos probaron y cuantos funcionaron
- que los hizo abandonar un producto

**Consecuencia:** DT-2 (hablar con dropshippers) queda abierto pero NO bloqueante. El fundador no tiene acceso directo a mas dropshippers - lo cual es informacion de negocio en si misma: si no hay canal para preguntarles, tampoco lo hay para venderles. El spike A4 (descubrir tiendas colombianas) produce como subproducto la lista de contactos, asi que resuelve las dos cosas.

### Investigacion competitiva: Dropdata (sesion 1)

Se recorrio el producto como usuario del plan gratuito, incluidos los tooltips de "como se calcula". Hallazgos completos en `arquitectura.md`, DA-15.

**Lo que cambio:**
- A1 resuelta parcialmente: las ventas no son reportadas por nadie, son inferidas con stock-diff
- DA-9 matizada: la competencia SI tiene senal de aceleracion. El diferenciador se estrecha
- DA-6 ratificada conscientemente: no scrapear Dropi pasa de "no se puede" a "elegimos no hacerlo"
- A8 nueva, y es la decision mas importante del proyecto
- DT-7 nuevo: no hay canal de distribucion
- La calculadora de importacion sube de feature #4 a diferenciador #2, confirmado como hueco

**Dos errores de Claude durante la investigacion, registrados para no repetirlos:**

1. Al ver cifras exactas de ventas (631, 10.747) se afirmo que eran datos reportados y que solo podian venir de sesiones autenticadas via la extension. **Falso.** El tooltip decia literalmente que era stock-diff. Se razono desde la apariencia del dato en vez de buscar la explicacion que la propia interfaz ofrecia
2. Se afirmo que Dropdata "solo mira mas vendidos" tras ver cuatro pantallas. **Falso.** La pantalla de planes mostraba Radar de Aceleracion. Se concluyo sobre el producto completo con evidencia parcial

Ambos son la misma falla: concluir antes de agotar la evidencia disponible. En un proyecto cuya regla central es "verificar contra la fuente, no contra el resumen", conviene que quede escrito.

**Tambien se corrigio una alarma infundada:** al ver "$29.690.000 COP" de revenue mensual se sugirio que el mercado colombiano era demasiado pequeno para sostener el modelo. Ese numero era el revenue de los 30 productos curados del mes, no del mercado. El GMV real ronda los $3.100 millones COP diarios. El tamano del mercado no es el problema; el numero de dropshippers dispuestos a pagar suscripcion sigue sin saberse.

### Hallazgo de posicionamiento: el competidor real es el tiempo

Surgio al trabajar A4. Para descubrir tiendas colombianas hay que armar un diccionario de terminos, hacer decenas de consultas en la biblioteca de Meta, cruzar resultados y verificar dominios. Es exactamente lo que hace el dropshipper principiante buscando producto - solo que el lo repite cada semana y sin saber que esta buscando.

**El argumento de venta no es "tenemos mejores datos". Es el tiempo.** No competimos contra Dropdata, competimos contra las horas semanales que alguien pierde mirando catalogos. Si el producto devuelve cinco de esas seis horas, los $24.900 no se comparan contra el precio de Dropdata sino contra el tiempo del usuario.

**Advertencia registrada para no engañarse:** "es dificil y toma tiempo" no implica "pagarian por resolverlo". Mucha gente tolera problemas costosos sin pagar por soluciones. Lo que convierte molestia en negocio son tres condiciones:
- que el dolor sea **frecuente** - se cumple, buscar producto es semanal
- que sea **consciente** - parece cumplirse, dos personas lo describieron sin que nadie preguntara
- que el ahorro sea **visible** - SIN VERIFICAR, y depende de que la lista sea corta y acertada, no de que tenga mas datos

Esto devuelve todo a la pregunta rectora: si el producto reduce de 160.000 a 10, ahorra tiempo. Si reduce de 160.000 a 200 con filtros, sigue siendo trabajo.

### Correccion sobre la biblioteca de Meta (A4)

Durante la sesion se dudo de si la biblioteca de Meta permite filtrar por pais. **Si permite** - el filtro de pais es obligatorio en la interfaz web y se combina con la categoria "todos los anuncios". La confusion venia de DA-5, que dice que la **API** no cubre anuncios comerciales fuera de UE/UK. Ambas cosas son ciertas y se refieren a canales distintos: API no, web si.

La limitacion real es otra y quedo documentada en A4: la busqueda solo cubre el texto del anuncio y el nombre del anunciante, sin OCR. Un producto nombrado unicamente en el video es invisible.

### Estado al cierre
- Documentacion creada y publicada: `SKILL.md`, `README.md`, `REGLAS_IA.md`, `docs/arquitectura.md`, `docs/producto.md`, `docs/bitacora.md`
- Schema Firestore: no escrito, bloqueado por Fase 0
- 6 decisiones abiertas (A1-A6 en `arquitectura.md`)
- Cero codigo de producto. Sigue siendo un proyecto de definicion

### Proxima sesion
Fase 0: spikes de datos. Concretamente A1 (fuente de `ventas_estimadas`) y A4 (descubrimiento de tiendas), que son los que bloquean el schema.
