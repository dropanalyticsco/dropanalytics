---
name: "dropanalytics"
description: "Contexto del proyecto DropAnalytics CO: SaaS de inteligencia de mercado para dropshippers en Colombia. Detecta productos ganadores midiendo velocidad de adopcion entre tiendas, no rankings de mas vendidos. Usalo cuando se trabaje en diseno, codigo, arquitectura o producto de DropAnalytics - schema Firestore, fuentes de datos, ingesta, freemium, decisiones de arquitectura (DA/DT/BUG)."
---

# DropAnalytics CO - Contexto del proyecto

## Que es
SaaS en espanol para dropshippers colombianos. Detecta que productos estan entrando en tendencia midiendo la velocidad con que se propagan por la red de tiendas del pais, antes de que se saturen.

**Pregunta rectora de producto (aplicar a toda decision):**
Esto reduce el numero de productos que el dropshipper tiene que evaluar, o lo aumenta? Si agrega opciones en vez de eliminarlas, no es feature: es ruido.

## Vision central
El dropshipper colombiano no sufre de falta de productos. Dropi solo ya tiene mas de 160.000 en catalogo. Sufre de exceso. El trabajo del producto es convertir 160.000 en 10.

Consecuencia directa: **el ranking de mas vendidos es el ranking equivocado.** Cuando un producto es el #1 en ventas ya esta saturado, con veinte competidores pujando por el mismo publico. Lo que vale es la derivada, no el valor absoluto.

Curva de adopcion (marco mental central):
```
1-3 tiendas       -> muy pronto, la mayoria muere aqui
5-15 y subiendo   -> LA VENTANA, aqui se gana dinero
40+ tiendas       -> saturado, guerra de precios, no entrar
```

El entregable no es un dashboard con filtros. Es una lista corta y fechada: "esta semana, estos 7 productos entraron en ventana". Dropdata vende datos; DropAnalytics vende una decision.

Diferenciador de plan: la ventaja del plan pago es **tiempo**, no cantidad. Free ve la lista de la semana pasada, Pro la ve el lunes. En un mercado donde la ventana dura tres semanas, adelantarse siete dias vale mas que ver 25 productos en vez de 5.

## Modelo de datos (forma conceptual)
```
tiendas -> publicaciones (con fecha) -> producto maestro -> senales derivadas
```
Los rankings son una salida calculada, no la tabla principal. La union entre plataformas se hace por hash perceptual de imagen (ver DA-7).

## Stack tecnico
HTML/CSS/JS vanilla - sin frameworks, sin npm, sin build step. Firestore + Firebase Auth (Google), SDK compat por CDN. GitHub Pages. PWA con Service Worker. Ingesta en Python sobre GitHub Actions (cron), carpeta `ingesta/`. Pagos con Wompi. Imagenes procesadas con imagehash (pHash/dHash).

Firestore, NO Realtime Database (ver DA-1). Organiza2 usa RTDB; el patron de acceso aqui es distinto y no se debe copiar por inercia.

## Regla de Oro (critica - aplicar siempre)
La documentacion es fotografia estatica. El arbitro real es el codigo en GitHub. Antes de editar o afirmar el estado de cualquier archivo, traer la version viva desde `raw.githubusercontent.com/dropanalyticsco/dropanalytics/main/[path]` (usar `?cb=$(date +%s)` para evitar cache de CDN). Ante cualquier "ya quedo hecho", verificar contra el codigo, no contra el resumen.

Repo local: `C:\Projects\dropanalyticsco\dropanalytics`

**Como se ejecuta:** con `curl` desde el contenedor contra `raw.githubusercontent.com`, no con fetch web. Siempre con `?cb=$(date +%s)` para descartar cache del CDN. Es solo lectura y solo funciona porque el repo es publico. `api.github.com` tiene limite sin autenticar; `raw` no. La red del contenedor esta en lista blanca: no alcanza APIs de terceros como Mercado Libre o Shopify - esas consultas se corren en la maquina local. Detalle completo en `REGLAS_IA.md` seccion 1.

## Regla de Oro de datos (especifica de este proyecto)
Toda fuente de datos se clasifica explicitamente antes de usarse:
- **oficial** - API documentada con registro (Mercado Libre, AliExpress afiliados)
- **publica** - endpoint del storefront disenado para ser publico (Shopify `products.json`)
- **scraping** - acceso no previsto por la plataforma, con riesgo de ToS y bloqueo

Ninguna fuente entra al producto sin esa etiqueta escrita en `arquitectura.md`. No se repite el error del brief original, que clasifico el espia de anuncios como "oficial, sin riesgo legal" cuando la API no cubre Colombia (ver DA-5).

## Donde vive el estado dinamico (no lo asumas, ve a buscarlo)
Buscar en un solo documento NO es buscar. Las DA viven en arquitectura.md y los DT/BUG en producto.md. Antes de responder sobre el estado actual del proyecto, consulta:
- `docs/arquitectura.md` - decisiones DA-1 en adelante, fuentes de datos y su clasificacion
- `docs/producto.md` - vision de producto, planes, roadmap, DT y BUG
- `docs/bitacora.md` - historial de sesiones y aprendizajes

Estos documentos cambian cada sesion. Este Skill NO los duplica - solo indica que existen y donde estan.

## Convenciones de sesion (fijas, no cambian)
- Una decision a la vez; opciones como A/B/C con recomendacion y razonamiento; el usuario ratifica antes de implementar
- Cero codigo durante sesiones de diseno/definicion
- Mockup interactivo antes de implementar cualquier cambio de UI/UX
- Cambios quirurgicos - leer el archivo actual antes de modificarlo, nunca reescribir desde cero
- sw.js se commitea al final, por separado, con bump de CACHE_NAME
- PowerShell en Windows: sin `&&` para encadenar comandos; mensajes de commit sin caracteres acentuados
- PowerShell: nunca escribir archivos de configuracion con redireccion `>` (los guarda en UTF-16 LE y git los lee como UTF-8). Usar Set-Content con -Encoding ascii
- Commits de codigo y de documentacion siempre separados. Tipos: feat . fix . docs . refactor
- La documentacion se actualiza en la misma sesion que el codigo, nunca de forma especulativa

## Sistema de tickets
- DA-###: decisiones de arquitectura (en `arquitectura.md`)
- DT-###: deuda tecnica (en `producto.md`)
- BUG-###: bugs (en `producto.md`)
- Historial de sesiones en `bitacora.md`

## Disciplina de validacion
- Toda cifra de ventas se etiqueta como "reportada por la fuente", "estimada por nosotros" o "inferida de senales indirectas". Nunca presentar una inferencia como dato duro al usuario final
- Guardar siempre las senales crudas ademas del estimado - la formula va a cambiar y no se pueden recuperar los insumos despues
- Hallazgos clasificados como "hipotesis", "confirmado en API" o "confirmado en campo"
- Antes de construir sobre una fuente, spike de 2 dias verificando que campos existen realmente y que tan estables son

## Seguridad (critico - el dato es el producto)
- Todo filtrado por plan es **server-side**. Filtrar en el cliente equivale a regalar el producto: cualquiera abre DevTools y tiene Pro gratis
- El campo `plan` del usuario es escribible SOLO desde servidor via webhook de Wompi. Nunca desde el cliente
- Las reglas de Firestore validan `request.query.limit` contra el plan del usuario
- Antes de activar Blaze: alertas de presupuesto en Google Cloud Billing, reglas cerradas, limite de escrituras por corrida en la ingesta. Firebase no tiene tope duro de gasto

## Lecciones aprendidas (aplicar, no repetir el error)
- La API de Meta Ad Library solo cubre anuncios comerciales en UE/UK por el DSA. Para Colombia devuelve vacio. Lo mismo la Commercial Content Library de TikTok. Verificar cobertura geografica de toda API antes de disenar una feature encima
- La API de Marketing de TikTok sirve para gestionar tus propios anuncios, no para espiar competidores. No confundir "tiene API" con "tiene la API que necesito"
- Firestore cobra por documento leido. Un dashboard mal denormalizado cuesta 25 lecturas donde podria costar 1. Disenar la denormalizacion antes de escribir la primera consulta
- Borrar historico es irreversible y el costo de guardarlo es casi cero. Comprimir por antiguedad, nunca borrar
- Los proveedores chinos y los dropshippers reutilizan literalmente las mismas fotos de producto. Eso hace del hash perceptual una llave de union mucho mas confiable que el texto
- Los titulos y descripciones por defecto de Dropi quedan sin editar en la mayoria de tiendas - es un fingerprint textual gratis
- El arancel colombiano no es una constante: va de 0% a 35% segun subpartida NANDINA, se calcula sobre CIF (no FOB) y el IVA se calcula sobre CIF+arancel. Una calculadora con formula fija esta mal
- Que Organiza2 use una tecnologia no es argumento para usarla aqui. Los patrones de acceso mandan sobre la familiaridad con el stack

## Al trabajar visualmente (Claude Design)
- El sistema de diseno esta sin definir. Antes de proponer interfaz, definirlo y documentarlo en `producto.md`
- Cualquier propuesta de interfaz debe evaluarse contra la pregunta rectora: reduce las opciones a evaluar o las aumenta?
- La pantalla principal no es un dashboard de filtros. Es una lista corta y fechada. Si un mockup empieza a parecerse a un panel de BI, se descarto la vision central

## Al trabajar en codigo (Claude Code)
- Aplicar la Regla de Oro: fetch del archivo real desde GitHub antes de editar
- Ninguna consulta nueva a Firestore sin verificar su costo en lecturas
- Toda clave de fecha se calcula en America/Bogota, nunca en UTC (ver DA-11)
- No escribir codigo durante sesiones marcadas como "diseno/definicion"
