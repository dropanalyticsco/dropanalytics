# DropAnalytics CO

Inteligencia de mercado para dropshippers en Colombia.

Detecta que productos estan entrando en tendencia midiendo la velocidad con que se propagan por la red de tiendas del pais, antes de que se saturen.

> **Estado: pre-codigo.** El proyecto esta en fase de definicion. No hay implementacion todavia. Ver `docs/producto.md` para el roadmap.

---

## El problema

El dropshipper colombiano no sufre de falta de productos: Dropi solo tiene mas de 160.000 en catalogo. Sufre de exceso.

Las herramientas existentes ordenan por mas vendidos, lo cual es un ranking de **saturacion**: cuando un producto llega al top, ya hay veinte competidores pujando por el mismo publico y el costo de adquisicion esta por las nubes.

## El enfoque

Ordenar por la derivada, no por el valor absoluto.

```
1-3 tiendas       ->  muy pronto, la mayoria muere aqui
5-15 y subiendo   ->  la ventana, aqui se gana dinero
40+ tiendas       ->  saturado, guerra de precios, no entrar
```

La senal se calcula cruzando las fechas de publicacion (`published_at`) de un producto a lo largo de la red de tiendas colombianas rastreadas. No requiere estimar ventas.

## Que entrega

Una lista corta y fechada, cada semana:

```
Esta semana: 7 productos entrando en ventana.

Botin militar mujer
4 -> 13 tiendas en 12 dias . precio estable
Origen AliExpress USD 6,80 . margen estimado 62%
```

No es un dashboard de filtros. Es una decision.

---

## Stack

| Capa | Tecnologia |
|---|---|
| Frontend | HTML/CSS/JS vanilla, sin frameworks ni build step |
| Hosting | GitHub Pages |
| Base de datos | Cloud Firestore |
| Autenticacion | Firebase Auth (Google) |
| Ingesta | Python sobre GitHub Actions (cron) |
| Matching de productos | imagehash (pHash/dHash) |
| Pagos | Wompi |

Firestore, no Realtime Database. La razon esta en `docs/arquitectura.md`, DA-1.

## Fuentes de datos

Toda fuente se clasifica antes de usarse:

| Fuente | Clasificacion |
|---|---|
| Mercado Libre API | oficial |
| Shopify `products.json` | publica |
| AliExpress afiliados | oficial |

El MVP no scrapea Dropi. La tabla completa, con las fuentes descartadas y por que, esta en `docs/arquitectura.md`.

---

## Estructura

```
dropanalytics/
├── README.md
├── REGLAS_IA.md            <- reglas de trabajo, leer antes de tocar codigo
├── index.html
├── css/
├── js/
├── ingesta/                <- Python
├── sw.js
├── manifest.json
├── .github/workflows/
└── docs/
    ├── arquitectura.md     <- decisiones DA-###
    ├── producto.md         <- roadmap, planes, DT y BUG
    └── bitacora.md         <- historial de sesiones
```

## Documentacion

- **`docs/arquitectura.md`** - decisiones de arquitectura numeradas y sus razones
- **`docs/producto.md`** - vision, planes, roadmap, deuda tecnica
- **`docs/bitacora.md`** - historial de sesiones y aprendizajes
- **`REGLAS_IA.md`** - reglas de trabajo obligatorias

Buscar en un solo documento no es buscar. Las decisiones viven en `arquitectura.md` y los tickets en `producto.md`.

---

## Aviso de repositorio publico

Este repositorio es publico porque GitHub Pages lo requiere en el plan gratuito.

- Ninguna credencial, token o clave de servicio va al repo. Nunca
- Las llaves de Firebase del cliente son publicas por diseno; la proteccion real son las reglas de seguridad de Firestore, no la ocultacion de la config
- Los secretos de la ingesta van en GitHub Secrets, jamas en el codigo
- Sacar un archivo del arbol no lo saca del historial de git. Si se filtra una credencial, lo unico que elimina el riesgo es rotarla en el proveedor

## Licencia

Sin definir.
