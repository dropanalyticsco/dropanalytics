# DropAnalytics CO - Producto

**PROYECTO CERRADO en sesion 2 (3 de septiembre de 2026).** Ver `arquitectura.md` DA-18 y `bitacora.md` para el porque. Este documento queda como registro de lo que se penso construir, no como plan vigente.

Documento vivo. Estado de implementacion: **nada construido.** Pre-codigo.

---

## El problema

El dropshipper colombiano no tiene visibilidad de que se esta vendiendo realmente. Pero el problema no es falta de informacion: Dropi solo tiene mas de 160.000 productos en catalogo. El problema es exceso. Encontrar el producto ganador dentro de ese repositorio es el cuello de botella real del negocio.

Los rankings de mas vendidos que ofrece la competencia empeoran el problema: cuando un producto llega al top ya esta saturado.

## La promesa

Una lista corta y fechada, cada semana, de los productos que estan entrando en ventana de oportunidad en Colombia - con su curva de adopcion, su precio de origen y su margen real despues de aranceles.

Formato del entregable:
```
Esta semana: 7 productos entrando en ventana.

Botin militar mujer
4 -> 13 tiendas en 12 dias . precio estable
Origen AliExpress USD 6,80 . margen estimado 62%
```

## Contra quien competimos

Dropdata.app. Plataforma regional en 11 paises; Colombia es uno mas. Analisis completo en `arquitectura.md`, DA-15.

Lo esencial: **todo su producto sale de un solo calculo** - snapshot del stock de Dropi (y, segun su propia landing page, tambien de Dropea y DropLatam) dos veces al dia, la diferencia son las ventas inferidas. No tienen acceso privilegiado a nada.

Precios reales: $14,99 / $24,99 / $34,99 USD (aprox $60.000 / $100.000 / $140.000 COP).

**Reposicionamiento (sesion 2, DA-17 en arquitectura.md).** Se intento diferenciar por velocidad de deteccion: nosotros veriamos al vendedor publicar, antes de que el stock de Dropi se mueva. Esa ruta se probo en Fase 0 y no dio poblacion suficiente de tiendas colombianas rastreables (ver `arquitectura.md`, A4 y DA-17). Se decidio construir sobre la misma tecnica de Dropdata (stock-diff de Dropi) en vez de intentar adelantarsele. El diferenciador deja de ser "lo vemos primero" y pasa a ser **profundidad local** (calculadora de importacion real, historico de largo plazo) - ver mas abajo.

**Nuestro foso no es el precio ni el momento de deteccion.** El precio se iguala en un dia y la UI se copia en un mes. El foso es el archivo historico (DA-2) y la calculadora de importacion (DA-12), la profundidad local que no les conviene construir porque no escala a sus 11 paises.

---

## Planes

| Plan | Precio/mes | Contenido |
|---|---|---|
| Free | $0 | Lista en ventana con retraso, sin historial |
| Starter | $9.900 COP | Lista con menos retraso, 30 dias de historial |
| Pro | $24.900 COP | Lista el dia que se calcula, historial completo, alertas, calculadora avanzada |

**DT-1 - Precio del plan Pro: EN REVISION, sin recomendacion.** Bloqueado por A7.

El razonamiento original decia: $24.900 COP contra los ~$62.000 de Dropdata comunica producto inferior, y obliga a ~1.000 suscriptores Pro para llegar a $25M COP/mes. Conclusion: evaluar $39.900.

**Ese razonamiento asume un usuario que ya factura.** Si el segmento es el principiante (ver A7), se invierte: alguien que todavia no gana con el negocio compara contra cero, no contra Dropdata. Puede que $9.900 sea el precio que importa y $24.900 ya sea caro.

No se toca el precio hasta resolver A7.

**La diferenciacion principal entre planes es tiempo, no cantidad (DA-14).**

---

## Funcionalidades

### MVP
1. Lista semanal de productos en ventana de adopcion (DA-9) - **el producto**. Mecanismo actualizado en sesion 2: la velocidad se mide sobre stock-diff de Dropi (DA-17), no sobre publicaciones en tiendas Shopify como se planteaba originalmente. El diferenciador ya no es el momento de deteccion, sino la profundidad del analisis (ver "Contra quien competimos")
2. Calculadora de margen con importacion real (DA-12) - **hueco confirmado**. La calculadora de Dropdata es 100% nacional: proveedor, envio, ads, despacho. Cero CIF, cero arancel, cero subpartida. Y no lo van a construir porque no escala a 11 paises
3. Trazado de origen a AliExpress con precio FOB
4. Curva de adopcion por producto (evolucion de ventas inferidas en el tiempo, via stock-diff de Dropi - ver DA-17). Reemplaza la version original basada en conteo de tiendas publicando, que no tuvo poblacion suficiente (ver A4)
5. Buscador de productos

**Etiquetado honesto de cifras** (regla transversal, no una feature). Dropdata escribe "ventas inferidas" en sus tooltips y titula la columna "VENTAS" en la interfaz. Marcar cada cifra como reportada, estimada o inferida deja de ser purismo y pasa a ser posicionamiento diferenciador.

### Fase 2
6. Alertas de saturacion
7. Mastershop integrado
8. Comparador vs Temu / Shein como techo de precio
9. Cruce de estacionalidad ano contra ano
10. Espia de anuncios - **bloqueado, ver DA-5**

### Descartado
- Ranking de mas vendidos como pantalla principal. Ordena por saturacion, no por oportunidad (DA-9). Puede existir como vista secundaria, nunca como el producto

---

## Roadmap

El brief original recomendaba "UI primero". **Se descarta.** La UI no valida nada: ya se sabe que se puede construir. Lo que puede matar el proyecto es descubrir en la semana 3 que los datos no se obtienen con calidad suficiente.

### Fase 0 - Spikes de datos (antes de cualquier codigo de producto)
- [ ] Spike Mercado Libre: registrar app, verificar que devuelve `sold_quantity` y en que rangos
- [x] Spike Shopify: hecho (sesion 2). 20 dominios probados con `spike_shopify.py`. Resultado: 0/20 confirmadas como conectadas a Dropi - insuficiente para sostener deteccion de adopcion por publicacion (ver `arquitectura.md`, A4 y DA-17). Sigue util para DA-7/DA-8 donde si haya tienda real detectada
- [ ] Spike de matching: hashear 100 imagenes de Dropi y 100 de AliExpress, medir tasa de acierto y calibrar umbral (A5)
- [x] Resolver A1: RESUELTA (sesion 2). `ventas_estimadas` sale de stock-diff sobre el catalogo publico de Dropi, la misma tecnica de Dropdata (ver DA-17)
- [x] Explorar A4: explorado (sesion 2). Resultado negativo para el proposito de deteccion de adopcion; sigue abierto para el proposito de conseguir contactos (DT-7)
- [x] ~~Resolver A8~~: SUPERADA (sesion 2). No se resuelve - la ruta que la iba a responder no tuvo poblacion suficiente. Ver DA-17
- [ ] Spike Dropi stock-diff hacia produccion: validar cadencia real de snapshots, cobertura del catalogo y estabilidad del acceso antes de depender de esto en serio (ver A9)

Sin Fase 0 cerrada no se disena el schema definitivo.

### Fase 1 - Base
- [ ] Repo, GitHub Pages, Firebase con Firestore
- [ ] Login Google
- [ ] Schema Firestore documentado
- [ ] Reglas de seguridad con validacion de plan
- [ ] PWA basica

### Fase 2 - Primer dato real
- [ ] Ingesta desde las fuentes validadas en Fase 0
- [ ] GitHub Actions con cron en horario Bogota (DA-11)
- [ ] Calculo de velocidad de adopcion
- [ ] Primera lista semanal generada

### Fase 3 - Producto
- [ ] Curva de adopcion por producto
- [ ] Calculadora de margen
- [ ] Buscador

### Fase 4 - Monetizacion
- [ ] Wompi + webhook de plan
- [ ] Landing publica

---

## Validacion con usuarios (pendiente, alta prioridad)

**DT-2 - Mostrar el concepto a 3-4 dropshippers colombianos antes de construir.** Cuesta una tarde y puede reordenar todo el roadmap. Preguntas concretas: pagarian $25.000 por esto? cual de las funcionalidades usarian primero? como buscan productos ganadores hoy?

---

## Deuda tecnica y riesgos

- **DT-1** - Precio del plan Pro EN REVISION, bloqueado por A7 (ver arriba)
- **DT-2** - Validacion con usuarios reales (ver arriba). Abierto pero NO bloqueante
- **DT-6** - Rotacion estructural: si el segmento es el principiante (A7), el usuario deja de necesitar el producto cuando aprende. Sin resolver
- **DT-3** - Sistema de diseno sin definir: paleta, tipografias, logo. Bloquea cualquier trabajo de UI
- **DT-4** - Compresion del historico (DA-2) sin implementar. No urge, pero debe existir antes del primer ano de datos
- **DT-7** - **Sin canal de distribucion.** Dropdata vende "comunidad de dropshippers compartiendo estrategias"; nosotros no tenemos audiencia ni acceso a usuarios. Es el mismo problema que impide hacer DT-2. Sin canal no hay validacion y tampoco hay venta. Riesgo de negocio, no tecnico
- **DT-8** - Dropdata monetiza creativos con IA (5/10/20 plantillas de ads al mes). Linea de producto no contemplada en el brief. Evaluar si entra al roadmap o se descarta explicitamente
- **DT-5** - Riesgo de concentracion (revisado sesion 2): la fuente principal ya no es Shopify `products.json`, es el stock publico de Dropi (DA-17). Si Dropi bloquea o cierra el acceso publico al stock, cae la senal completa - no hay fuente alterna identificada todavia. Diversificar hacia Dropea/DropLatam (igual que Dropdata) mitigaria esto; ver A9
- **DT-9** - Riesgo de produccion del stock-diff de Dropi (ver A9): rotacion de IP, limites de frecuencia de consulta, deteccion temprana de bloqueo, plan B si el acceso se cierra. Sin definir esto, no se debe depender del stock-diff como fuente unica en produccion real

## Bugs

Ninguno. No hay codigo.
