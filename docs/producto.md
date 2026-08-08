# DropAnalytics CO - Producto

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

Lo esencial: **todo su producto sale de un solo calculo** - snapshot del stock de Dropi dos veces al dia, la diferencia son las ventas inferidas. No tienen acceso privilegiado a nada.

Precios reales: $14,99 / $24,99 / $34,99 USD (aprox $60.000 / $100.000 / $140.000 COP).

**Ya tienen una senal de aceleracion** ("Radar de Aceleracion", plan Elite). El diferenciador no es que nosotros midamos la derivada y ellos no. Es en que capa de la cadena se dispara: ellos ven el stock bajar, nosotros veriamos al vendedor publicar. Ver el MATIZ en DA-9.

**Nuestro foso no es el precio.** El precio se iguala en un dia y la UI se copia en un mes. El foso es el archivo historico (DA-2), la profundidad local que no les conviene construir, y si se logra, la red de tiendas aportando datos.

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
1. Lista semanal de productos en ventana de adopcion (DA-9) - **el producto**. Diferenciador condicionado a A8
2. Calculadora de margen con importacion real (DA-12) - **hueco confirmado**. La calculadora de Dropdata es 100% nacional: proveedor, envio, ads, despacho. Cero CIF, cero arancel, cero subpartida. Y no lo van a construir porque no escala a 11 paises
3. Trazado de origen a AliExpress con precio FOB
4. Curva de adopcion por producto (tiendas en el tiempo)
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
- [ ] Spike Shopify: probar `products.json` en 20 tiendas colombianas, medir cuantas lo bloquean, confirmar que trae `created_at`
- [ ] Spike de matching: hashear 100 imagenes de Dropi y 100 de AliExpress, medir tasa de acierto y calibrar umbral (A5)
- [ ] Resolver A1: de donde sale realmente `ventas_estimadas`
- [ ] Resolver A4: como se descubre la lista de tiendas colombianas
- [ ] **Resolver A8: medir el desfase entre `published_at` y la aparicion del producto en rankings.** Es el spike que decide si la tesis se sostiene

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
- **DT-5** - Riesgo de concentracion: si Shopify `products.json` se cierra masivamente, cae la senal principal. Necesita fuente alterna identificada

## Bugs

Ninguno. No hay codigo.
