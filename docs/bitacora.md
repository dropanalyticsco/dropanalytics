# DropAnalytics CO - Bitacora

Historial de sesiones. La entrada mas reciente arriba.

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
