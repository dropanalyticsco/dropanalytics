# REGLAS_IA - DropAnalytics CO

Reglas de trabajo obligatorias para cualquier sesion de IA o desarrollo sobre este repositorio. Se leen antes de tocar codigo o documentacion.

Este documento define **como se trabaja**. El contexto de que es el proyecto vive en el Skill; las decisiones vivas en `docs/arquitectura.md`.

---

## 1. Regla de Oro

La documentacion es fotografia estatica. **El arbitro real es el codigo en GitHub.**

Antes de editar o afirmar el estado de cualquier archivo, traer la version viva desde `raw.githubusercontent.com/dropanalyticsco/dropanalytics/main/[path]` con `?cb=$(date +%s)` para evitar cache de CDN.

Ante cualquier "ya quedo hecho", verificar contra el codigo, no contra el resumen de la sesion anterior.

Repo local: `C:\Projects\dropanalyticsco\dropanalytics`

### Como se ejecuta

Con `curl` desde el contenedor Linux contra `raw.githubusercontent.com`, **no** con la herramienta de fetch web (esa solo abre URLs que ya aparecieron en la conversacion y rechaza las construidas).

```
curl -sS "https://raw.githubusercontent.com/dropanalyticsco/dropanalytics/main/[path]?cb=$(date +%s)"
```

- El `?cb=` es obligatorio: el CDN cachea unos minutos y puede devolver una version vieja. Ya paso una vez - un `SKILL.md` corregido y subido seguia apareciendo sin corregir
- Es **solo lectura**. No hay credenciales ni sesion: no puedo hacer commit ni push. El flujo es que yo entrego archivos y comandos, tu subes, y despues verifico
- Solo funciona porque el repo es **publico**. Si pasara a privado, la Regla de Oro deja de ser aplicable asi y habria que pegar los archivos
- `api.github.com` tiene limite de peticiones sin autenticar; `raw` no lo tiene. Para listar commits o ramas se agota rapido - preferir `raw`
- La red del contenedor esta en lista blanca: alcanza `raw.githubusercontent.com`, `github.com`, `api.github.com`, npm y PyPI. Dominios fuera de esa lista (APIs de terceros, Mercado Libre, Shopify) NO se alcanzan desde aqui - esas consultas hay que correrlas en la maquina local

**Antes de afirmar que algo no se puede hacer, verificar la herramienta, no razonar desde el resumen.** La Regla de Oro aplica tambien a las propias capacidades.

## 2. Regla de Oro de datos

Ninguna fuente de datos entra al producto sin estar clasificada en la tabla de `docs/arquitectura.md` como:

- **oficial** - API documentada, con registro
- **publica** - endpoint disenado para ser publico
- **scraping** - acceso no previsto por la plataforma, con riesgo de ToS y bloqueo

Antes de disenar cualquier feature sobre una API, **verificar su cobertura geografica para Colombia**. Ya paso una vez: el brief original clasifico el espia de anuncios como "oficial, sin riesgo legal" y la API de Meta no cubre anuncios comerciales fuera de UE/UK.

"Tiene API" no es lo mismo que "tiene la API que necesito".

## 3. Seguridad - el dato es el producto

- Todo filtrado por plan es **server-side**. Filtrar en el cliente equivale a regalar la suscripcion
- `usuarios/{uid}.plan` se escribe **solo** desde el webhook de Wompi con Admin SDK. Nunca desde el cliente
- Las reglas de Firestore validan `request.query.limit` contra el plan
- Ninguna credencial en el repo. Los secretos de la ingesta van en GitHub Secrets
- Si se filtra una credencial: **rotarla en el proveedor**. Reescribir el historial de git no deshace la exposicion y los forks conservan copia
- Antes de activar Blaze: alertas de presupuesto en Google Cloud Billing, reglas cerradas, limite de escrituras por corrida. Firebase no tiene tope duro de gasto

## 4. Costo antes de consultar

Firestore cobra por documento leido. **Ninguna consulta nueva sin estimar su costo en lecturas.**

- El dashboard lee rankings denormalizados: 1 lectura, no 25 (DA-4)
- El historial vive en documentos mensuales: 4 lecturas para 90 dias, no 90 (DA-3)

Si una pantalla nueva necesita mas de 10 lecturas por carga, se rediseña el modelo antes de codificarla.

## 5. Disciplina de datos

- Toda cifra se etiqueta como **reportada por la fuente**, **estimada por nosotros** o **inferida de senales indirectas**. Nunca presentar una inferencia como dato duro al usuario final
- Guardar siempre las senales crudas ademas del estimado. La formula va a cambiar y los insumos no se recuperan despues
- El historico se comprime, **nunca se borra** (DA-2)
- Toda clave de fecha se calcula en `America/Bogota`, jamas en UTC (DA-11)
- Antes de construir sobre una fuente nueva: spike de 2 dias verificando que campos existen realmente y que tan estables son

## 6. Sesiones

- **Una decision a la vez.** Opciones presentadas como A/B/C con recomendacion y razonamiento; el usuario ratifica antes de implementar
- **Cero codigo** durante sesiones marcadas como diseno o definicion
- **Mockup interactivo aprobado** antes de implementar cualquier cambio de UI/UX
- **Cambios quirurgicos.** Leer el archivo actual antes de modificarlo. Nunca reescribir un archivo desde cero si ya existe
- La documentacion se actualiza en la misma sesion que el codigo, nunca de forma especulativa
- Protocolo de cierre: commit -> actualizar `docs/` -> actualizar instrucciones de proyecto -> chat nuevo, en ese orden

## 7. Commits y entorno

- PowerShell en Windows: comandos separados, sin `&&` para encadenar
- Mensajes de commit **sin caracteres acentuados**
- Nunca escribir archivos de configuracion con redireccion `>` en PowerShell: los guarda en UTF-16 LE y git los lee como UTF-8, fallando en silencio. Usar `Set-Content -Encoding ascii`
- Commits de codigo y de documentacion **siempre separados**
- Tipos: `feat` `fix` `docs` `refactor`
- `sw.js` se commitea al final, por separado, con bump de `CACHE_NAME`. El bump va en el ultimo commit, despues de que los archivos corregidos ya esten commiteados - nunca antes
- El Skill se versiona dentro del repo, en `.claude/skills/dropanalytics/SKILL.md`. Esa copia es la fuente de verdad; si existe otra en la carpeta de skills de la cuenta, manda la del repo. Se actualiza en el mismo commit que la documentacion

## 8. Tickets

- `DA-###` decisiones de arquitectura, en `docs/arquitectura.md`
- `DT-###` deuda tecnica, en `docs/producto.md`
- `BUG-###` bugs, en `docs/producto.md`
- Las decisiones no se borran. Si una se revierte, se marca REVERTIDA con la DA que la reemplaza

## 9. La pregunta rectora

Toda propuesta de producto se evalua contra esto antes de darse por buena:

> **Esto reduce el numero de productos que el dropshipper tiene que evaluar, o lo aumenta?**

Si agrega opciones en vez de eliminarlas, no es feature: es ruido.

Corolario: si un mockup empieza a parecerse a un panel de BI con filtros, se descarto la vision central del producto.

## 10. Antinormas - errores ya cometidos, no repetir

- No copiar decisiones tecnicas de Organiza2 o Follower por familiaridad. Los patrones de acceso mandan sobre la comodidad con el stack
- No clasificar una API como segura sin verificar su cobertura para Colombia
- No borrar historico por parecer obsoleto. El valor esta en el patron, no en el producto viejo
- No construir la UI primero para "validar rapido". Valida lo que ya se sabe que funciona y difiere el riesgo real, que son los datos
- No usar formulas fijas para aranceles. El arancel va de 0% a 35% segun subpartida, se calcula sobre CIF y el IVA sobre CIF+arancel
- No presentar la muestra de tiendas Shopify como "el mercado". Es una fraccion, la mas profesional
