# DropAnalytics CO - Arquitectura

**PROYECTO CERRADO en sesion 2 (3 de septiembre de 2026) - ver DA-18.** Este documento queda como registro tecnico. Nada de lo de abajo se va a construir.

Documento vivo. Las decisiones se numeran DA-### y no se borran: si una decision se revierte, se marca REVERTIDA con la DA que la reemplaza.

Estado de implementacion: **ninguna DA implementada.** El repo no existe todavia. Todo lo de abajo es decision de diseno pre-codigo.

---

## Fuentes de datos y su clasificacion

Toda fuente debe estar en esta tabla antes de usarse. Ver "Regla de Oro de datos" en el SKILL.

| Fuente | Clasificacion | Estado | Notas |
|---|---|---|---|
| Mercado Libre API | oficial | por validar | Requiere registrar app y token OAuth. `sold_quantity` viene en rangos referenciales, no exacto |
| Shopify `products.json` | publica | por validar | Endpoint del storefront. Algunas tiendas lo bloquean. Trae `created_at` / `published_at` |
| AliExpress afiliados | oficial | por validar | Para trazar precio de origen |
| Meta Ad Library API | oficial pero INUTIL para CO | descartada | Solo anuncios politicos globalmente + todos los tipos en UE/UK. Colombia devuelve vacio |
| TikTok Commercial Content Library | oficial pero INUTIL para CO | descartada | Solo EEE, Suiza y Reino Unido |
| Biblioteca web de Meta | scraping | sin decidir | Si muestra anuncios comerciales de Colombia, pero por via no oficial |
| TikTok Creative Center | scraping | sin decidir | Web publica, no limitada a Europa |
| Dropi | scraping | fuente de produccion (ver DA-17) | DA-6 revertida en sesion 2. Snapshots de stock publico dos veces al dia, tecnica igual a Dropdata (ver DA-15) |
| Mastershop | scraping | fase 2 | |
| Temu / Shein | scraping | solo referencia manual | Anti-bot agresivo. Sirven como techo de precio al consumidor, no como costo de origen |

---

## DA-1 - Firestore, no Realtime Database

**Decision:** la base de datos es Cloud Firestore.

**Razon:** el patron de acceso es analitico, no de sincronizacion en vivo. Se necesitan filtros compuestos (plataforma + categoria), rangos con ordenamiento por otro campo, paginacion con cursores y lectura parcial de documentos. RTDB permite un solo `orderByChild`, no combina filtro y orden sobre campos distintos, y al leer un nodo descarga todo el subarbol.

Ademas las reglas de RTDB cascadean hacia abajo: conceder lectura en un nodo la concede sobre todo lo que cuelga debajo, lo que hace inviable el freemium por niveles.

**Contraargumento aceptado:** Firestore cobra por documento leido. Se mitiga con DA-4.

**Lo que NO cambia:** Firebase Auth, Hosting y el resto de la plataforma siguen igual. Firestore es parte de Firebase.

---

## DA-2 - El historico se comprime, nunca se borra

**Decision:** los datos historicos se conservan indefinidamente, bajando resolucion con la antiguedad.

| Antiguedad | Granularidad |
|---|---|
| 0-90 dias | diaria |
| 90 dias - 1 ano | semanal |
| mas de 1 ano | mensual |

**Razon:** tres, en orden de peso.

1. Sin historico no hay alertas de saturacion. "Saturado" es una curva (subio, se aplano, cae). Con 30 dias no se distingue saturacion de una mala semana. Minimo 90 dias para senal confiable.
2. La estacionalidad colombiana es el dato mas valioso y no se puede scrapear retroactivamente. Que se vendio en Amor y Amistad del ano pasado solo existe si se guardo.
3. Es el unico foso defensible. La UI se copia en un mes; un archivo de dos anos de datos colombianos no.

Ademas: si el plan Pro promete historial ilimitado y se borra a los 90 dias, no hay plan Pro.

---

## DA-3 - Historial en documentos mensuales

**Decision:** un documento por producto por mes (`historial/{productoId}_{YYYYMM}`) con un mapa de dias adentro. No un documento por dia.

**Razon:** 12 documentos al ano por producto en vez de 365. Una grafica de 90 dias cuesta 4 lecturas en vez de 90.

---

## DA-4 - Rankings denormalizados

**Decision:** el ranking diario se guarda como un unico documento por plataforma por dia, con el arreglo de productos adentro (`rankings/{YYYYMMDD}_{plataforma}`).

**Razon:** el dashboard es la pantalla mas visitada. Con documentos individuales cuesta 25 lecturas por carga (unas 2.000 cargas diarias dentro de la cuota gratis); denormalizado cuesta 1 (unas 50.000). Es la diferencia entre agotar la cuota con 200 usuarios activos o no agotarla en la fase de validacion.

Los documentos individuales por producto se reservan para el buscador y el detalle, donde si se necesitan queries.

---

## DA-5 - El espia de anuncios via API oficial NO es viable en Colombia

**Decision:** se invalida la feature tal como estaba descrita en el brief ("Meta Ads Library + TikTok Ads API, oficial, sin riesgo legal").

**Razon:** la API de Meta Ad Library cubre anuncios politicos y de temas sociales a nivel global, y todos los tipos de anuncio solo en UE y Reino Unido por requisitos del DSA. Una consulta con `ad_reached_countries=['CO']` y `ad_type=ALL` devuelve vacio. La Commercial Content Library de TikTok cubre solo EEE, Suiza y Reino Unido. La Marketing API de TikTok sirve para gestionar campanas propias, no para observar las de terceros.

La biblioteca web de Meta si muestra anuncios comerciales colombianos, pero acceder programaticamente es scraping.

**Estado:** PENDIENTE decidir entre (a) sacar del MVP y marcar "proximamente", (b) hacerlo por scraping asumiendo el riesgo, (c) reemplazar por una senal derivada de datos propios.

---

## DA-6 - Fuentes legitimas primero, cero scraping de Dropi en el MVP

**ESTADO: REVERTIDA en sesion 2 por DA-17.** Se deja el contenido original completo abajo, sin editar, por la regla de no borrar decisiones - ver DA-17 para la decision vigente y el porque del cambio.

**Decision:** el MVP se construye sobre Mercado Libre API + Shopify `products.json` + AliExpress afiliados. Dropi no se scrapea.

**Razon:** tres fuentes sin riesgo de ToS ya dan producto vendible. Dropi se reincorpora despues via extension de navegador, donde el usuario accede a sus propios datos y consiente compartirlos - mucho mas defendible que scraping directo.

**Riesgo de negocio anotado:** revelar que el proveedor de Dropi cobra 5x el precio de AliExpress es lo que el usuario quiere y lo que Dropi no quiere. No depender de una sola fuente.

### RATIFICACION (sesion 1, tras investigar a Dropdata)

Esta DA se tomo asumiendo, entre otras cosas, que el dato de ventas de Dropi era inaccesible sin credenciales. **Eso resulto falso.** Dropdata lo obtiene con snapshots del stock publico de Dropi dos veces al dia, restando el stock de antes y despues (ver DA-15). Es una tecnica replicable, sin acceso privilegiado.

Por tanto la decision de no scrapear Dropi **no es una limitacion tecnica: es una eleccion de riesgo.** Se ratifica igual, por ToS y por dependencia de una sola fuente, pero queda escrito que es una eleccion revisable y no una imposibilidad. Si algun dia se revierte, sera con una DA nueva que lo diga explicitamente.

---

## DA-7 - Identidad de producto por hash perceptual de imagen

**Decision:** la union de un mismo producto entre plataformas y en el tiempo se hace por hash perceptual (pHash/dHash) de la imagen, con un campo `producto_maestro_id` que agrupa duplicados.

**Razon:** el match por texto no funciona (nombres genericos, espanol vs traduccion automatica). Los proveedores chinos y los dropshippers reutilizan literalmente las mismas fotos, lo que convierte la imagen en la llave mas confiable. Es barato: `imagehash` en Python, sin GPU, comparacion por distancia de Hamming (umbral inicial <= 10).

**Limitacion conocida:** falla si recortan la foto o le ponen marca de agua.

**Estructura:** el ID nativo de la plataforma se guarda como campo, no como clave primaria. La clave primaria es propia.

---

## DA-8 - Deteccion de tiendas conectadas a Dropi

**Decision:** se detecta si una tienda usa Dropi, por senales publicas, en este orden de fiabilidad.

1. **Scripts del checkout de un paso de Dropify** en el HTML de la pagina de producto. Practicamente confirmacion
2. **Patron de SKU** en `products.json` - Dropify arrastra el ID interno de Dropi. Es el fingerprint mas barato de evaluar a escala
3. **Campo `vendor`** - suele quedar con el nombre del proveedor de Dropi
4. **Titulos y descripciones por defecto** - la mayoria no los edita
5. **Hash perceptual del catalogo** - respaldo universal, funciona sin importar como conectaron la tienda

WooCommerce es mas facil todavia: el plugin Dropify deja rutas publicas tipo `/wp-content/plugins/wc-dropi-integration/`.

**Sesgo de muestra anotado:** Dropi tiene mas de 63.000 dropshippers en LATAM y no exige tienda (se puede vender por WhatsApp con ordenes manuales). Las tiendas con Shopify conectado son una fraccion, probablemente la mas profesional. Presentar la muestra como "tiendas serias", nunca como "el mercado".

---

## DA-9 - La senal central es la velocidad de adopcion, no el top de ventas

**Decision:** el ranking principal del producto ordena por derivada (tiendas nuevas que publicaron el producto por unidad de tiempo), no por volumen absoluto.

**Razon:** un producto que ya es #1 en ventas esta saturado. Los rankings de mas vendidos ordenan por saturacion, no por oportunidad. La ventana util es entre 5 y 15 tiendas y subiendo.

Se calcula desde `created_at` / `published_at` de `products.json` cruzado entre la red de tiendas colombianas rastreadas. No requiere estimar ventas ni tocar Dropi.

**Senales de apoyo:**
- tendencia de precio a la baja entre tiendas = guerra de precios iniciada, saturacion anticipada
- longevidad del anuncio = prueba de que el producto convierte, no solo de que se publico
- cruce con el mismo periodo del ano anterior = distingue tendencia real de estacionalidad

### MATIZ (sesion 1, tras investigar a Dropdata)

La formulacion original de esta DA asumia que la competencia solo ordenaba por volumen acumulado. **Es falso.** Dropdata tiene "Radar de Aceleracion" en su plan Elite: productos despegando dia a dia antes de que exploten en los rankings. Conceptualmente es la misma idea.

La diferencia real no es que ellos midan volumen y nosotros derivada. **Ambos medimos derivada; la diferencia es en que capa de la cadena se dispara la senal.**

```
Publica  ->  Anuncia  ->  Vende  ->  Stock Dropi baja
   ^                                        ^
DropAnalytics                           Dropdata
(products.json)                        (stock-diff)
```

El vendedor publica el producto antes de anunciarlo, y lo anuncia antes de vender. El stock de Dropi solo se mueve al final. Por eso la senal de adopcion es estructuralmente anterior a la de stock-diff.

**Esto es una apuesta, no un hecho.** Cuanto tiempo separa la publicacion de la primera venta es una pregunta empirica sin responder (ver A8). Si son dos dias, la ventaja no existe. Si son dos semanas, es el producto entero. El spike de Fase 0 tiene que medirlo.

**Nota (sesion 2, DA-17):** el spike de Fase 0 que este parrafo pedia se hizo, y no pudo ejecutarse tal como estaba planteado - no porque fallara la medicion, sino porque la poblacion de tiendas Shopify colombianas detectables resulto insuficiente (ver A4 y DA-17). La pregunta de A8 queda superada, no resuelta: DA-17 revierte DA-6 y construye sobre stock-diff de Dropi directamente, en vez de intentar adelantarsele.

---

## DA-10 - El campo `plan` es escribible solo desde servidor

**Decision:** `usuarios/{uid}.plan` se escribe unicamente desde el webhook de Wompi con Admin SDK. Las reglas de Firestore prohiben la escritura desde el cliente.

Las reglas validan `request.query.limit` contra el plan y comparan `fecha_vencimiento` contra `request.time`.

**Pendiente:** definir que pasa al vencer (degradacion automatica a free vs periodo de gracia).

---

## DA-11 - Toda clave de fecha se calcula en America/Bogota

**Decision:** el "dia" del producto es el dia colombiano. El cron de GitHub Actions corre a las 11:00 UTC (6am Colombia) y la clave `YYYYMMDD` se calcula convirtiendo a America/Bogota.

**Razon:** hay tres relojes en juego - GitHub Actions en UTC, los usuarios en UTC-5, y la cuota de Firestore que se reinicia a medianoche del Pacifico. Sin esto aparecen dias duplicados o faltantes en los cambios de fecha.

---

## DA-12 - La calculadora de importacion usa base CIF y subpartida

**Decision:** el calculo es `(CIF x (1 + arancel)) x (1 + IVA)`, con `arancel` tomado de un campo `subpartida` por categoria. No es una constante.

**Razon:** el brief tenia la formula mal en dos puntos. El arancel se calcula sobre CIF (costo + seguro + flete), no sobre FOB, y el IVA se calcula sobre CIF + arancel. Ademas el arancel va de 0% a 35% segun subpartida NANDINA.

Hay umbrales que cambian el resultado radicalmente: exclusion de IVA para trafico postal y envios urgentes que no excedan USD 50, y umbral de USD 200 FOB para trafico postal o entrega rapida. El calculo debe distinguir "courier bajo USD 50" de "importacion formal".

**Verificar antes de implementar:** las cifras de umbrales cambian por decreto. Confirmar contra la DIAN en el momento de codificar.

---

## DA-13 - Tope de rastreo: top 200 por plataforma por dia

**Decision:** solo entra al sistema lo que aparece en el top 200 diario de cada plataforma. Un producto que no aparece en rankings por 60 dias se marca `activo: false` y se deja de actualizar, pero conserva su curva historica.

**Razon:** con la rotacion tipica esto da 3.000-5.000 productos unicos el primer ano, no 50.000. Rastrear el catalogo completo de Dropi (160.000+) no aporta senal y revienta las cuotas.

---

## DA-14 - El freemium se diferencia por tiempo, no solo por cantidad

**Decision:** el plan Free ve la lista de productos en ventana con retraso; el plan Pro la ve el dia que se calcula.

**Razon:** la ventana de oportunidad dura unas tres semanas. Adelantarse siete dias vale mas que ver 25 productos en vez de 5. Ademas evita la canibalizacion del free: con "top 5 diario" la mayoria de usuarios nunca necesitaria pagar.

Los limites por cantidad se mantienen como capa secundaria.

---

## DA-15 - Analisis competitivo: Dropdata

Investigado en sesion 1 recorriendo el producto como usuario del plan gratuito. Clasificacion: **confirmado en la app**, salvo donde se indique.

### Que es
Plataforma regional para 11 paises (CL, CO, MX, PY, EC, PE, PA, AR, GT, ES y "Dropea" Europa). Colombia es uno mas, no el foco.

### Como obtienen el dato (lo mas importante)
Snapshot del stock de Dropi dos veces al dia. La diferencia entre el stock de antes y despues = unidades vendidas. Revenue = unidades x precio promedio. Textual de su tooltip.

**Actualizacion (sesion 2):** la landing page de Dropdata dice textualmente "ventas reales de Dropi, Dropea y DropLatam" - no es solo Dropi. Aplican la misma tecnica de stock-diff sobre al menos tres plataformas de fulfillment/dropshipping regionales, no una sola. Esto refuerza que la tecnica es generica (cualquier plataforma con catalogo de stock publico es candidata) y que "depender de una sola fuente" (el riesgo que motivaba DA-6) es precisamente lo que Dropdata ya evito diversificando.

**Consecuencias:**
- No hay foso de datos. Es una tecnica sobre datos publicos de Dropi, replicable
- Todo su producto sale de ese unico calculo: rankings, tendencias, historial, revenue
- Es una inferencia fragil: el stock tambien baja por ajustes de inventario, reservas y devoluciones, y si el proveedor reabastece entre snapshots la venta desaparece del calculo
- Ellos lo saben. En un tooltip advierten que caidas grandes de stock pueden inflar el ranking, y en otro escriben "ventas inferidas". Pero la interfaz titula la columna "VENTAS" a secas

### Su producto

| Pantalla | Que mide |
|---|---|
| Ventas por dia | volumen diario |
| Top 25 (14 dias) | volumen acumulado |
| Tendencias | persistencia - dias con bajada continua. Producto evergreen, NO emergente |
| Productos del mes | curado **a mano** por su equipo |
| Radar de Aceleracion | productos despegando antes de explotar (plan Elite) |
| Meta Ads Spy | plan Elite. Existe para Colombia |
| Espia TikTok Trends | plan Pro |
| Creativos IA | 5/10/20 plantillas de ads al mes segun plan |
| Calculadora de ganancias | gratis, **sin importacion** |

Su producto de mayor valor (Productos del mes) es manual. Con datos automatizados de 11 paises, la recomendacion premium la arma una persona: su senal automatica no les basta. Interpretacion posible en ambos sentidos - o lo manual no escala y es su debilidad, o el juicio humano es irreemplazable y es nuestra apuesta la que falla.

### Precios
$14,99 / $24,99 / $34,99 USD al mes. Al cambio, aprox $60.000 / $100.000 / $140.000 COP. Facturacion trimestral con 20% de descuento. El brief original decia "$14.99 USD" sin desglosar los tres planes.

### Freemium
Muestran las cifras de ventas y ocultan la **identidad** del producto (`ID ****`, precio `****`). Al reves de lo obvio: te demuestran que el dato existe y te cobran por saber a que corresponde. Rotacion diaria con contador de expiracion - diferenciacion por tiempo, igual que DA-14.

### Extension de Chrome
Es de **salida, no de entrada**: inyecta sus datos en el catalogo de Dropi para que el usuario los vea mientras navega. No es el mecanismo de captura. Y valida el plan en cada consulta, del lado del servidor - la arquitectura correcta, igual que DA-10.

### Tamano del mercado colombiano (segun sus propias cifras)
87.685 unidades diarias, 4.053 productos activos, 801 proveedores, ticket promedio $35.608. Eso da un GMV del orden de $3.100 millones COP diarios. Son ventas inferidas, no reportadas.

Nota para DA-13: si el mercado activo son ~4.000 productos, el tope de top 200 diario es el 5%. Ahora hay un denominador real contra el cual calibrarlo.

### Evidencia de campo (sesion 2)

Dos piezas de evidencia directa, no inferida:

1. **Correo de marketing de Dropdata**, recibido por un usuario real del producto: titular "Un producto esta liderando esta semana en Colombia", producto "GOTAS DRENAJE LINFATICO", 6.791 ventas en 14 dias, precio promedio $13.000, "Hay 7 productos mas en el ranking. En conjunto registraron 36.812 ventas en 14 dias". Pie de pagina: "Datos de ventas estimados a partir de la variacion de stock en Dropi" - son transparentes con sus propios usuarios sobre el metodo, en letra pequena.
2. **Landing page de Dropdata**, titular "Descubre que se vende HOY con ventas reales de Dropi", subtitulo "Rankings, proveedores y tendencias con las ventas verificadas de Dropi, Dropea y DropLatam. Encuentra tu proximo ganador antes de que se sature."

Confirma dos cosas a la vez: que el negocio de vender esta senal via correo/suscripcion funciona en la practica (no es una funcionalidad secundaria, es el gancho de marketing), y que la fuente real son tres plataformas, no una.

### Lo que NO tienen
- **Ninguna metrica sobre cuantas tiendas venden un producto.** Su extension ve dentro de Dropi, no ve el pais. Es una separacion estructural, no una omision que corrijan en un sprint
- **Calculo de importacion.** Su calculadora es 100% nacional: proveedor, envio, ads, despacho. Cero CIF, cero arancel, cero subpartida. Y no lo van a construir porque no escala a 11 paises
- **Profundidad local colombiana.** Estacionalidad, DIAN, umbrales de courier

### Lo que tienen y nosotros no
- Cobertura de 11 paises y tiempo acumulado de datos
- **Comunidad de dropshippers.** Es su canal de distribucion, y es exactamente lo que nos falta (ver DT-7)

---

## DA-16 - Excepcion puntual: stock-diff de Dropi solo para medir A8

**Decision:** se autoriza una unica excepcion a DA-6: leer el stock publico de Dropi con snapshots ligeros (requests directos, no scraping con navegador) para calcular el desfase entre `published_at` de un producto en tiendas monitoreadas y el primer movimiento de stock que se le detecte en Dropi.

**Alcance, para que no se confunda con revertir DA-6:**
- Es instrumento de medicion para A8, no fuente de produccion. No entra al pipeline de ingesta ni al schema del producto
- Se limita a los productos publicados por el panel de tiendas que salga de A4, no al catalogo completo de Dropi
- Tiene fecha de cierre: termina cuando A8 quede resuelta, no es una integracion permanente
- Si en algun momento se decide usar stock-diff de Dropi como fuente de produccion, eso requiere su propia DA explicita marcando DA-6 como revertida - esta DA-16 no lo hace

**Metodologia (para que A8 no quede circular):** no se preselecciona una lista de "productos ganadores". Se hace seguimiento a TODOS los productos nuevos que publiquen las tiendas del panel durante la ventana de observacion, sin saber de antemano cuales van a escalar en tiendas (DA-9) y cuales no. La comparacion valida es entre el subgrupo que si escalo despues y el que no - no un numero aislado sobre productos elegidos porque ya se sabia que ganaron.

**Tamano de muestra:** no fijado a priori (se descartaron 10/20 como numeros arbitrarios). Lo determina el ritmo real de publicacion de productos nuevos en el panel de tiendas, medido en el spike de Shopify. Si el ritmo es demasiado bajo para una muestra util, se alarga la ventana de observacion en vez de forzar un numero.

**Pendiente:** el panel de tiendas (A4) y el ritmo de publicacion (spike Shopify) todavia no existen. Esta DA se activa cuando esos dos esten resueltos.

---

## DA-17 - Reversion de DA-6: Dropi (stock-diff) como fuente de produccion

**Decision:** se revierte DA-6. Dropi deja de ser una fuente excluida y pasa a ser la fuente de produccion principal, via snapshots de su stock publico dos veces al dia (la misma tecnica de DA-15/DA-16), no via scraping de HTML con navegador ni acceso a cuentas de terceros.

**Razon (dos hechos independientes, sesion 2):**

1. **La ruta de DA-9 se agoto empiricamente, no en teoria.** El spike de Shopify (20 dominios, ver A4 y `spike_shopify.py`) no encontro ni una sola tienda colombiana confirmada como conectada a Dropi con el detector de DA-8. Una busqueda manual paralela de 5 dias tampoco encontro tiendas via redes sociales o grupos - solo telefonos de WhatsApp y ofertas para crear tienda, nunca vendedores activos con tienda propia. La hipotesis de que el dropshipper colombiano vende desde una tienda Shopify rastreable es, en la practica, minoritaria: la mayoria opera por WhatsApp/Instagram/TikTok con pedido manual, consistente con el sesgo de muestra que ya anotaba DA-8.

2. **Dropdata (DA-15) es prueba de que la tecnica funciona y se monetiza.** Evidencia de campo (correo de marketing de Dropdata mostrando un producto "liderando en Colombia", 6.791 ventas en 14 dias; landing page de Dropdata: "ventas reales de Dropi, Dropea y DropLatam"). No es una idea de laboratorio: es un producto en produccion, cobrando suscripcion, sobre exactamente este dato.

**Consecuencia sobre el diferenciador (DA-9):** la apuesta original de DA-9 -que la senal de adopcion se dispara antes que el stock-diff porque publicar precede a vender- queda **sin poder probarse por la ruta planeada**, porque esa ruta (rastrear `published_at` de tiendas Shopify colombianas) no tiene suficiente poblacion real para sostener el producto. A8 queda superada: no es que se haya resuelto, es que la pregunta deja de ser el camino critico. Se documenta como A8 superada, no como A8 resuelta.

**Consecuencia sobre el foso:** sin el diferenciador de "detectar antes que Dropdata", el foso deja de ser el momento de deteccion y pasa a apoyarse en lo que ya estaba en DA-2 y DA-12: profundidad de historico y calculadora de importacion real (CIF, subpartida, DIAN), que Dropdata no construye porque no le escala a 11 paises. Tambien queda abierta la posibilidad de replicar el hallazgo de Dropdata de sumar Dropea y DropLatam como fuentes adicionales, si en el futuro se expande a otros paises.

**DA-16 queda absorbida.** Su alcance (snapshots ligeros de stock, solo para medir A8) queda contenido dentro de esta decision mas amplia. Ya no aplica la restriccion de "no es fuente de produccion" ni la fecha de cierre atada a A8: el mecanismo de captura de DA-16 es ahora, con esta DA, el mecanismo de produccion.

**Lo que NO cambia:** el `products.json` de Shopify no se descarta - sigue siendo utilizable donde haya tienda real detectada (DA-7, DA-8), y para el calculo eventual de un A8 revisado. Simplemente deja de ser la fuente unica ni la que carga el schema completo.

**Riesgo que se asume, dicho explicitamente:** scrapear el stock publico de Dropi sigue siendo, tecnicamente, un acceso no autorizado a datos de un tercero sin acuerdo explicito - el mismo riesgo de ToS que motivo DA-6 originalmente. Se decide asumirlo porque Dropdata (y, segun su propia landing page, Dropea y DropLatam) ya operan asi sin haber sido bloqueados de forma publica y documentada. No hay garantia de que eso siga siendo cierto. Ver A9.

**Nueva pregunta abierta (A9):** que mitigaciones de riesgo de produccion hacen falta antes de depender de esto en serio - rotacion de IPs, limites de frecuencia de consulta, un plan B si Dropi bloquea el acceso, y si vale la pena replicar tambien Dropea/DropLatam para no depender de una sola fuente (la misma logica de diversificacion que ya motivaba DA-6). Ver "Decisiones abiertas".

---

## DA-18 - Cierre del proyecto

**Decision:** se cierra DropAnalytics CO. No se construye ninguna version del producto - ni la original de DA-9 (adopcion via Shopify), ni la revisada de DA-17 (stock-diff de Dropi), ni un pivote reducido a la calculadora de importacion de DA-12.

**Razon:** la investigacion competitiva de esta misma sesion encontro no uno sino dos competidores ya operando el mecanismo central del producto (DA-9: velocidad de adopcion, no ranking de mas vendidos) sobre datos de Dropi y plataformas equivalentes.

1. **Dropdata** (DA-15): Radar de Aceleracion, stock-diff sobre Dropi + Dropea + DropLatam.
2. **Dropkiller** (nuevo, sesion 2): mas grande, mas barato y con distribucion real. Catalogo de 1,4 millones de productos cruzando 8 fuentes tipo Dropi. Su propia extension de Chrome (inspeccionada con permiso del usuario, ver bitacora.md) confirma monitoreo sobre 16 dominios de Dropi por pais (CO, MX, CL, PE, EC, PA, GT, CR, SV, HN, NI, DO, BO, AR, ES, PY) mas Shiipy, Seventyblock y DropLatam - el ecosistema real es mucho mas grande de lo que se tenia documentado. Precio USD 18,99-24,99/mes, 20.000 usuarios en su extension, y un testimonio de "Luis Alberto Ramos, CEO de Dropi" entre sus resenas, que sugiere una relacion reconocida con la plataforma.

Se evaluo reducir el alcance a lo unico que sobrevivio la comparacion contra ambos competidores: DA-12 (calculadora de importacion real, CIF + arancel por subpartida + DIAN), que ni Dropdata ni Dropkiller construyen. Se descarto tambien: sin canal de distribucion propio (DT-7, abierto desde la sesion 1 y nunca resuelto), ni siquiera un producto mas angosto tiene por donde llegar a un usuario real. Dropkiller ya tiene ese canal - marketing de creadores de e-commerce y, aparentemente, una relacion reconocida con Dropi mismo.

**Lo que se descarta explicitamente por esta decision:**
- Construir cualquier version de DA-9, por el mecanismo original o el de DA-17
- Construir DA-12 como producto independiente
- Cualquier trabajo de Fase 1 en adelante (Firestore, Firebase, PWA) - nunca se llego a ese punto

**Lo que NO se descarta:** las decisiones DA-1 a DA-17 quedan intactas como documentacion. No fueron erroneas dado lo que se sabia en el momento en que se tomaron - la Fase 0 (spikes de datos) funciono exactamente como estaba disenada: encontrar por que un proyecto no es viable ANTES de escribir codigo de produccion, no despues. Ese era el resultado que se buscaba desde la sesion 1 al descartar "UI primero".

**Nota para una futura idea:** si algun dia se retoma algo parecido, dos cosas cambiarian el orden del analisis: (a) tener un canal de distribucion identificado antes de evaluar la arquitectura de datos, no despues; y (b) revisar la extension de Chrome y la ficha de producto de los competidores grandes en la primera sesion, no en la segunda - hubiera ahorrado la mayor parte del trabajo de Fase 0.

---

## Decisiones abiertas

| # | Decision | Bloquea |
|---|---|---|
| A1 | ~~Fuente real de `ventas_estimadas`~~ **RESUELTA (sesion 2)** - ver DA-17 | - |
| A2 | Destino final del espia de anuncios (DA-5) | roadmap |
| A3 | Que pasa al vencer un plan: degradacion o gracia (DA-10) | reglas de seguridad |
| A4 | Como se descubre la lista inicial de tiendas colombianas | todo el pipeline |
| A5 | Umbral de distancia de Hamming para el match de imagenes (DA-7) | calidad del producto maestro |
| A6 | Nombre definitivo y dominio | nada, se puede diferir |
| A7 | Segmento objetivo: principiantes, expertos o ambos? | precio, producto, mensaje, foso |
| A8 | ~~Cuanto tiempo separa la publicacion de un producto de su primera venta?~~ **SUPERADA (sesion 2)** - ver DA-17 | - |
| A9 | Mitigaciones de riesgo de produccion para depender de stock-diff de Dropi (ver DA-17) | produccion / ingesta |

**A1 - resuelta (sesion 2).** Sabemos como lo hace la competencia: stock-diff sobre el catalogo publico de Dropi (DA-15), y con DA-17 se adopta la misma tecnica como fuente de produccion propia. `ventas_estimadas` SI entra al schema del MVP, pero como campo **inferido**, nunca como dato reportado - ver la regla de etiquetado honesto en `producto.md`.

**A8 - superada, no resuelta (sesion 2).** DA-9 apostaba a que la senal de adopcion se dispara antes que el stock-diff. La pregunta dejo de ser el camino critico porque la ruta que la iba a responder (tiendas Shopify colombianas rastreables) no tiene poblacion suficiente en la practica (ver A4 y DA-17). Se documenta como superada para no perder el razonamiento, no como si se hubiera medido.

**A9 - nueva (sesion 2).** Ver DA-17 para el detalle. Bloquea que el stock-diff de Dropi se use en serio en produccion sin haber pensado rotacion de IPs, limites de frecuencia, plan B si Dropi bloquea, y si conviene diversificar hacia Dropea/DropLatam.

---

## A4 - Descubrimiento de tiendas colombianas (abierta, bloquea el pipeline)

Detectar que un dominio es Shopify es trivial: DNS apuntando a infraestructura de Shopify (CNAME a `shops.myshopify.com` o su IP fija), confirmado con `dominio.com/products.json`. **El problema es de donde salen los dominios candidatos.**

### Opcion A - Anunciantes en la biblioteca web de Meta

**Verificado en sesion 1:** la interfaz web SI permite filtrar por Colombia. El filtro de pais es obligatorio y se combina con la categoria "todos los anuncios". Esto no contradice DA-5: lo que no cubre Colombia es la **API**, no la web.

Para anuncios comerciales solo se ve texto, imagen, fecha de inicio y plataforma - sin gasto ni impresiones, que quedan reservados a anuncios politicos. Para A4 basta: se necesita el dominio de destino y la fecha, no la inversion.

**Limitaciones que importan (verificadas):**
- La busqueda por palabra clave cubre solo el texto del anuncio y el nombre del anunciante
- Varias palabras usan logica AND, no hay operador OR, no hay coincidencia aproximada ("auricular" puede no encontrar "auriculares")
- **No hay OCR**: el texto incrustado en la imagen o el video no es buscable. Si el dropshipper solo nombra el producto en el video, es invisible

Consecuencia: no es una consulta que barre Colombia entera. Son **muchas consultas por termino**, y la cobertura depende de la calidad del diccionario de busqueda. Mas laborioso de lo que parecia al plantearlo.

A favor: una tienda que paga publicidad esta activa, y de paso da nombres y contactos - resuelve DT-7 en paralelo.

### Opcion B - DNS masivo sobre dominios `.co` y `.com.co`
Fuentes de dominios: Common Crawl (gratis, con indice consultable), listas tipo Tranco, o servicios de deteccion de stack como PublicWWW o BuiltWith (de pago). Cobertura amplia y reproducible, pero trae marcas establecidas, tiendas muertas y negocios que no son dropshipping. Ademas las tiendas de dropshipping son nuevas, que es lo que peor cubren las listas de dominios populares.

### Opcion C - Redes sociales y comunidades
TikTok e Instagram de dropshippers colombianos con enlace en bio. Grupos de Facebook de Dropi y Mastershop. Manual y lento - decenas, no cientos - pero son dropshippers reales y verificables, y son personas con las que se puede hablar.

### Recomendacion: C primero, A como motor
C da 15-20 tiendas en media hora. Sirve para dos cosas antes de automatizar nada: calibrar el detector de DA-8, y **extraer el vocabulario real que usan los anuncios colombianos**, que es lo que hace productiva la Opcion A.

B queda de reserva si A se queda corta.

Razon de fondo para preferir A sobre B: para medir A8 no hacen falta todas las tiendas del pais, solo las que publican productos nuevos con frecuencia. Una tienda que anuncia es una tienda que esta probando productos - exactamente la poblacion que genera la senal de adopcion.

### Resultado empirico (sesion 2)

Se probaron las tres rutas en paralelo, con resultado negativo en las tres para el proposito original (encontrar tiendas colombianas Shopify conectadas a Dropi, en volumen suficiente para medir A8):

- **Opcion C (redes sociales/comunidades):** 5 dias de busqueda manual, cero tiendas encontradas. Los grupos de Facebook/comunidades solo ofrecen crear tiendas, no hay vendedores activos publicando ahi. TikTok devuelve telefonos de WhatsApp, no tiendas.
- **Opcion B (DNS/listas de dominios):** se investigaron StoreCensus y StoreRadar como fuentes gratuitas del tamano del universo Shopify en Colombia. Los tres numeros obtenidos (65.625 y 40.791 de StoreCensus segun la pagina consultada, 9.082 de StoreRadar) son mutuamente inconsistentes y no deben citarse como dato duro - pero los tres coinciden en que la poblacion es de decenas de miles, lo que descarta que el problema sea falta de tiendas Shopify en el pais.
- **Se ejecuto `spike_shopify.py`** contra una muestra de 20 dominios de la version gratuita de StoreRadar. Resultado: 0 de 20 confirmadas como conectadas a Dropi con el detector de DA-8 (verificado ademas en navegador real, con inspeccion de red, en los dos candidatos mas prometedores). Detalle en `spike_shopify.py` y `resultados_spike_shopify.csv` (no versionados en el repo, son artefactos de spike).

**Diagnostico:** el problema no es de metodo de busqueda, es de poblacion. La mayoria del dropshipping colombiano no opera desde una tienda propia rastreable por DNS - opera por WhatsApp/Instagram/TikTok con pedido manual. Esto es consistente con estadisticas regionales: 72% de los consumidores LATAM han comprado por app de mensajeria (vs 38% Norteamerica, 45% Europa), y Colombia especifico ronda 73% de penetracion de WhatsApp Business. No es una particularidad colombiana corregible cambiando de pais - varios paises de la region muestran el patron igual o mas marcado.

**Consecuencia:** A4 sigue abierta para el proposito de "encontrar tiendas para contactar" (DT-7), pero deja de ser la ruta para llegar a la senal de adopcion del producto. Ver DA-17.

---

## A7 - Segmento objetivo (abierta, alta prioridad)

**Hipotesis de campo (sesion 1):** el producto es para quien recien empieza. Los dropshippers con experiencia ya tienen metodo propio - proveedores de confianza, grupos privados, olfato - y no sienten el problema con la misma intensidad.

Evidencia: dos casos, el fundador y una conocida. Ambos principiantes, ambos con el mismo problema. Clasificacion: **hipotesis**, no confirmado. Muestra pequena y con sesgo - los dos son principiantes, asi que no pueden decir nada sobre si los expertos sienten o no el problema.

**Lo que cambia si el segmento es el principiante:**

- **Precio.** Un principiante todavia no factura: esta gastando, no ganando. El argumento de DT-1 para subir a $39.900 se invierte - puede que $9.900 sea el precio que importa y $24.900 ya sea caro
- **Producto.** El experto quiere datos crudos y saca sus conclusiones. El principiante no sabe que mirar. Refuerza "vendemos una decision, no un dashboard", y sugiere que hace falta explicar POR QUE un producto esta en ventana, no solo listarlo
- **Foso.** Aqui esta el riesgo real: si el usuario aprende, deja de necesitar el producto. El principiante de hoy es el experto con metodo propio de manana. Es rotacion estructural, no un problema de retencion que se arregle con features

**Salidas posibles para la rotacion (sin resolver):**
1. El mercado se renueva lo bastante rapido como para que la rotacion no importe
2. El producto crece con el usuario y ofrece algo que el experto siga queriendo

**Pregunta que vale mas que diez encuestas a principiantes:** por que los expertos tienen metodo propio? Si es porque encontraron una senal que funciona, esa senal es el producto. Entender que miran ellos es mas valioso que preguntarle a diez novatos que les gustaria tener.
