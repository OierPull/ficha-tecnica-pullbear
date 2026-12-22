# Ficha técnica Pull&Bear — guía completa

**Paquete de 3 archivos** (cada uno es suficiente por sí solo para su función):

| Archivo | Para qué |
|---|---|
| `Ficha-tecnica-PullBear.html` | La herramienta (un único archivo, sin servidor). Se abre en el navegador. Es también el código fuente completo. |
| `Guia-Ficha-Tecnica.md` | Esta guía: arquitectura, capacidades, API para agentes, reglas y el script de automatización. |
| `Guia-Ficha-Tecnica.pdf` | La misma guía en PDF (para quien no pueda leer `.md`). |

Build descrita: **22-dic-a**. La interfaz de las personas no cambia: la API de agentes es aditiva.

---

# 0. Instrucciones para una IA que lea esto (ChatGPT, Claude…)

Hay dos trabajos distintos; identifica cuál te piden.

## A) Crear o rellenar fichas (lo habitual)
1. No modifiques el HTML. Usa `window.PBAgent` (parte 4) o el script del apéndice A.
2. Escribe un `spec.json` (esquema: apéndice C, ejemplo: apéndice D) y ejecuta `python3 ficha_agent.py run spec.json --out salida/`.
3. Si algo falla, el informe trae `error` y `hint` con las opciones válidas: corrige y repite. **No adivines nombres**: `python3 ficha_agent.py eval "PBAgent.describe()"` o `"PBAgent.state()"`.
4. Antes de dar la ficha por buena: `validate()` sin faltantes y revisa el PDF (páginas y campos).
5. **Los datos que no te den no se inventan**: déjalos vacíos (el PDF pone «Sin especificar»). No reutilices datos de otra prenda. No cambies plantillas ni departamentos sin que te lo pidan.
6. Si no puedes ejecutar Chrome/Python: entrega el `spec.json` y las instrucciones de ejecución; no finjas haber generado el PDF.

## B) Modificar la herramienta (código)
1. Lee la parte 2 (arquitectura): el código son líneas larguísimas organizadas en **capas de parches**; una función puede estar envuelta decenas de veces. Antes de cambiar una función, busca **todas** sus asignaciones (`nombre=function`) y añade tu capa al final de su bloque.
2. Los comentarios `/* ===== título ===== */` delimitan cada capa (apéndice B).
3. **Sin cambios de interfaz** salvo petición expresa. Prueba siempre después (ver parte 6: no hay suite en este paquete; usa el script del apéndice A con el ejemplo del apéndice D como prueba mínima, y abre la ficha para revisar lo tocado).
4. No añadas dependencias (todo es JavaScript sin librerías, salvo pdf-lib ya incluida).

---

# 1. Qué es y qué hace

Estado a la build **22-dic-a** (= 21-dic-f + API de agentes). Probado con 29 pruebas de extremo a extremo en Chrome (no incluidas en este paquete).

## Pantalla de fichas (portal)
| Herramienta | Qué hace | Notas |
|---|---|---|
| Nueva ficha | Modelo/referencia (obligatorio), estilo, temporada, proveedor y plantilla | Una ficha = un desarrollo; el proveedor se edita en la cabecera |
| Departamento | 12 departamentos (SRA y CRO). Se elige al abrir por primera vez (`?dep=<id>` lo fija) y filtra las plantillas | Plantillas antiguas «sin asignar» se pueden adoptar |
| Plantillas | Estándar + integradas (Denim CRO, Complementos CRO, PANTALON DENIM SRA, 1º TRICOT) + propias | Editor: secciones, campos, orden, títulos, bloques, tipos de trim, cuadrículas; compartir/importar `.json` |
| Carpetas y duplicar | Arrastrar una ficha sobre otra crea carpeta; duplicar ficha | |
| Copia de seguridad | Guarda/restaura TODOS los datos del navegador en un archivo; avisa cada 7 días | Restaurar sustituye todo |
| Compartir ficha | Un archivo por desarrollo que otra persona importa en su navegador | Formato `pb-ficha-compartida` |

## Dentro de la ficha
| Herramienta | Qué hace | Notas |
|---|---|---|
| Hojas/páginas | Una hoja A4 por sección con contenido; mesa con zoom (Z), mano, selección (V), pincel/lápiz (P) | Las páginas vacías no salen en el PDF |
| Campos | Texto, listas (Departamento, Temporada…), estado por campo (gris/verde/rojo), campos obligatorios (Referencia, Departamento, Temporada, Fecha, Referencia del tejido) | Sin tipo de prenda |
| Bloques | Añadir/quitar bloques por sección; en Trims: Botón, Cremallera, Hilo, Otro (campos propios por tipo) | Una plantilla puede quitar tipos; si quita los 4 se ofrecen los 4 |
| Páginas propias | Crear una sección nueva con campos propios («+» al final) | |
| Colores | Añadir por código Inditex (nombre/hex opcionales); cada color con su hoja; ámbito de campos entre colores | Imágenes y dibujos de la mesa son comunes |
| Imágenes | Pegar, arrastrar, subir, biblioteca (carpetas, pegar con Cmd+V, abre al pasar el ratón), captura de zona (cuadrado/círculo), convertir en círculo, casillas/cuadrícula | |
| SVG | Pegado como vector editable (doble clic: editar trazos y puntos) | Líneas de anchura variable de Illustrator llegan como formas rellenas (prototipo aparte) |
| Dibujo | Texto, círculo, cuadrado, línea, flecha, medida, anotaciones numeradas vinculadas a un bloque | |
| Deshacer | Cmd+Z en mesa y en cambios de estructura | |
| Versiones | V1, V2… se guardan al exportar PDF; comparador de versiones en pantalla | |
| ES/EN | Interfaz en español o inglés (todo traducido) | |

## PDF
| Función | Qué hace |
|---|---|
| Exportar | Páginas seleccionables, por color, **o todos los colores en un solo PDF**; idioma del PDF (ES/EN) |
| Diseño | Cabecera con color y versión, estado de cada campo, «Sin especificar» en vacíos, numeración y enlaces |
| Hoja de cambios | Opcional: resumen minimalista V anterior › V actual (puntos de color, miniaturas antes→ahora, texto tachado, «p. N» con enlace; imágenes idénticas se agrupan ×N) |

## API para agentes (nuevo, 22-dic-a)
`window.PBAgent` + `ficha_agent.py`: crear fichas, rellenar campos, trims, colores, imágenes y exportar PDF sin usar la interfaz. Ver la parte 4.

## Limitaciones conocidas
- Los datos son locales a cada navegador; no hay sincronización.
- Líneas con perfil de anchura variable (Illustrator) llegan como formas, no como trazos (hay un prototipo: `Prototipo-lineas-variables.html`).
- Safari, Wacom y táctil sin verificar.
- «Todos los colores · un solo PDF» genera un único archivo (no uno por color); la API permite pedir uno por color.
- Construcción y costuras, Etiquetado y Packaging están ocultos en la ficha estándar por decisión de producto (solo aparecen si la plantilla los define).

---

# 2. Arquitectura

## 1. Qué es
Una aplicación de una sola página, 100 % en el navegador. No hay servidor ni base de datos: los datos de cada persona viven en **su navegador** (localStorage + IndexedDB). Los PDF se generan en el cliente con **pdf-lib** (incluida dentro del HTML).

## 2. Cómo está construido el HTML (de arriba abajo en el archivo)
1. Cabecera y cuerpo estático: portal de fichas (`#projectPortal`), ficha abierta (`#technicalSheetApp`), diálogos (`#pdfExportModal`, `#newProjectModal`, …).
2. ~40 bloques `<style>`; **el último (`ui-polish`, ~750 KB) sobrescribe a los anteriores** con `!important` y cadenas `html body …`. Si un estilo «no hace efecto», casi siempre lo pisa una capa posterior.
3. Scripts, en este orden: pdf-lib (minificada) → guardián de almacenamiento (IndexedDB) → **`window.__pbBoot = function(){ … }`**, que contiene TODA la aplicación en un único ámbito → piezas de copia de seguridad y de compartir fichas.
4. Imágenes de prenda en base64 (6,5 MB), dentro del script principal.

### Capas de parches (lo más importante para entender el código)
La app ha crecido por **capas**: cada mejora se añade al final y, si cambia una función existente, la envuelve:
```js
var _viejo = miFuncion;  miFuncion = function(){ var r = _viejo.apply(this, arguments); /* …añade… */ return r };
```
Hay ~230 envolturas (p. ej. `pgLayerBuild` está envuelta 15 veces). Consecuencias:
- La versión «real» de una función es la **última** que se le asigna; las anteriores siguen ejecutándose por debajo.
- Para cambiar un comportamiento hay que buscar **todas** las asignaciones (`grep -o 'miFuncion=function'`).
- Los comentarios `/* ===== título ===== */` (184) delimitan cada capa; el apéndice B los lista.
- Una función puede declararse en una pieza y reasignarse en otra posterior.

## 3. Modelo de datos (todo dentro del ámbito de `__pbBoot`)
- **Proyecto** (`projObj()`): `{id,title,style,season,supplier,model,structure,…}`; registro en `pb-tech-project-registry-v1`.
- **Hoja** `data[active]` = lista de **secciones**: `{name, items:[bloque…], customId?}`; **bloque** = `{name, uid, fields:[campo…]}`; **campo** = `{label, value, status, appliesTo}`.
  - `status`: `pending` (aro gris), `ok` (aprobado, check verde), `rejected` (cruz roja), `none`.
- **Secciones estándar**: Identificación («Diseño»), Dibujo plano («Sketch»), Tejido («Fabric»), Forro («Lining»), Hilos, Construcción y costuras, Trims, Gráficos («Print / Embroidery»), Confección («Interior»), Etiquetado, Packaging. `PB_HIDE_NOW` mantiene ocultas Construcción, Etiquetado y Packaging salvo que la plantilla las defina.
- **Colores**: `colorOptions` (id, name, hex, pantone=código Inditex). Cada color tiene **su propia hoja** (`colorSheets[colorVariantKey(active,id)]`); `selectedColors[active]` es el activo y `data[active]` apunta a su hoja. Un sistema de **ámbito** (`scope*`, `appliesTo`) decide qué campos se comparten entre colores.
- **Estructura de plantilla** (`projObj().structure`): `hidden`, `custom` (páginas propias), `fields` (etiquetas por sección), `titles`, `order`, `blocks`, `trimFields`, `trimLabels`, `trimHidden`, `grids`.
- **Mesa/páginas** (`BOARD`, `PG`): las páginas de la ficha son hojas A4 dispuestas sobre un lienzo (`PG.pages[]`, una por «vista» con `v.id`: `photo`, `sketch`, `denim`, `lining`, `trims`, …). Las imágenes y dibujos (`BOARD.objects`: image, rect, ellipse, line, arrow, measure, text) **son comunes a todos los colores**. Las casillas (`PG.grid`) colocan las imágenes en cuadrícula.
- **Versiones**: `captureVersionSnapshot` / `putVersionSnapshot` guardan V1, V2… (campos + miniaturas de imágenes + anotaciones); `compareSnapshotContent` calcula diferencias (comparador y hoja de cambios del PDF).

## 4. Almacenamiento
Claves principales (lista completa más abajo): `pb-tech-project-registry-v1`, `pb-tech-sheet-v6-comun-v2::project::<id>`, `pb-tech-color-sheets-v1::project::<id>`, `pb-tech-color-options-v1::…`, `pb-tech-visual-uploads-v2::…` (imágenes/mesas), `pb-tech-version-meta-v1::…`, `pb-ficha-templates-v1` (plantillas de usuario), `pb-department-v1`, `pb-pdf-lang`, `pb-tech-folders-v1`. El **guardián de almacenamiento** (`window.__pbStorageReady`) saca las imágenes pesadas (>3 KB) a IndexedDB (`pb-ficha-media-v1`, referencias `pbimg:`) para no llenar localStorage.
Los datos NO se comparten entre navegadores ni entre archivos HTML distintos (origen distinto). Para moverlos: **Copia de seguridad** (todo) o **Compartir ficha** (un desarrollo, `pb-ficha-compartida`).

## 5. Flujos clave
- **Crear ficha**: portal → «Nueva ficha» (`#newProjectForm`) → `createPortalProject` → `openPortalProject` → `render()` + `pgLayerBuild()`.
- **Editar**: campo → `field.value=…; persist()` (y `scope*` propaga a otros colores); `render()` repinta el panel; `pgLayerBuild(true)` repinta las hojas.
- **PDF**: `startPdfExport(colorId, pageKeys, onComplete)` → `buildExportPagePlan(color)` (qué páginas y qué contiene cada una) → `drawExportPdfPage` por página → hoja de cambios (`getPdfVersionChangeSet`, `layoutPdfChangePages`, `drawVersionChangesPdfPages`) → descarga. `window.__pbCapture` (solo agentes) recoge los bytes en lugar de descargar.
- **Departamentos y plantillas**: 12 departamentos (`PB_DEPS`); plantillas integradas en `TPL_BUILTIN` (Denim CRO, Complementos CRO, PANTALON DENIM SRA, 1º TRICOT); las de usuario en `pb-ficha-templates-v1`; `.json` `pb-plantilla` para compartirlas.
- **Idiomas**: interfaz ES/EN con diccionario `I18N_EXACT/I18N_RX/I18N_PREFIX/I18N_INP` (traducción en pantalla, el texto guardado sigue en español). El PDF tiene su propio idioma (`pb-pdf-lang`, inglés por defecto) y pasa los textos por `drawPdfText`/`i18nTr`.

## Mapa de funciones clave
| Área | Funciones |
|---|---|
| Guardado y pintado | `persist()`, `render()`, `pgLayerBuild(true)` (hojas), `saveColorState()` |
| Proyectos | `createPortalProject`, `openPortalProject`, `projObj()`, `savePortalProjects()` |
| Estructura | `structure()`, `structCreateSection(nombre, campos)`, `structHideSection(i)`, `structRestore(clave)`, `structTitleOf(g)`, `structHiddenGroup(g)` |
| Bloques | `addBlock(gi, tipoTrim)`, `ghostBuild`, `ghostMaterialize` |
| Colores | `colorOptions`, `selectedColors`, `activateColor(id,true)`, `colorVariantKey`, `scopeCreateColorSheet`, `openColorDialog` |
| Imágenes y mesa | `boardAddImage(src,at)`, `boardAddSvgVector`, `boardAddFiles`, `BOARD`, `PG`, `pgCenter(vista,true)` |
| Plantillas y departamentos | `TPL_BUILTIN`, `tplLoad()`, `PB_DEPS`, `pbDepGet()`, `PB_HIDE_NOW` |
| Versiones | `captureVersionSnapshot`, `putVersionSnapshot`, `saveCurrentVersionSnapshot`, `compareSnapshotContent` |
| PDF | `buildExportPagePlan(color)`, `startPdfExport(color, claves, alTerminar)`, `drawExportPdfPage`, `getPdfVersionChangeSet`, `layoutPdfChangePages`, `drawVersionChangesPdfPages`, `pdfPageKey` |
| Idiomas | `I18N_EXACT`, `I18N_RX`, `I18N_PREFIX`, `I18N_INP`, `i18nTr` |
| Agentes | `window.PBAgent` (marcador «API PARA AGENTES»), `window.__pbCapture` (recoge los bytes del PDF) |

## Almacenamiento: claves de localStorage
- `pb-backup-last`
- `pb-backup-meta`
- `pb-backup-msg`
- `pb-canvas`
- `pb-canvas-pref`
- `pb-cap-shape`
- `pb-cappop`
- `pb-cdot`
- `pb-cmode`
- `pb-cmode-cards`
- `pb-cmode-l`
- `pb-cmode-seg`
- `pb-coladd`
- `pb-colrow`
- `pb-copt`
- `pb-copt-i`
- `pb-copt-one`
- `pb-copt-sel`
- `pb-copt-t`
- `pb-cov`
- `pb-crumb`
- `pb-crumb-f`
- `pb-csrc`
- `pb-csrc-n`
- `pb-csrc-pop`
- `pb-dep-chip`
- `pb-dep-dot`
- `pb-dep-list`
- `pb-dep-more`
- `pb-dep-n`
- `pb-dep-none`
- `pb-dep-own`
- `pb-dep-sel`
- `pb-dep-sub`
- `pb-dep-top`
- `pb-dep-unas`
- `pb-dep-unchip`
- `pb-department-v1`
- `pb-dragging`
- `pb-drawing`
- `pb-example-seeded-v1`
- `pb-ficha-compartida`
- `pb-ficha-copia`
- `pb-ficha-media-v1`
- `pb-ficha-templates-removed-v1`
- `pb-ficha-templates-v1`
- `pb-folder`
- `pb-folder-card`
- `pb-folder-count`
- `pb-folder-empty`
- `pb-folder-info`
- `pb-folder-kicker`
- `pb-folder-n`
- `pb-folder-name`
- `pb-folder-sups`
- `pb-folder-ungroup`
- `pb-folder-view`
- `pb-lang`
- `pb-lang-board`
- `pb-last-style`
- `pb-last-sw`
- `pb-mini`
- `pb-nocolor`
- `pb-open-after-import`
- `pb-opt`
- `pb-opts`
- `pb-pdf-lang`
- `pb-plantilla`
- `pb-rec-steps`
- `pb-recover-asked-v1`
- `pb-rem-later`
- `pb-reminder`
- `pb-share-msg`
- `pb-share-name`
- `pb-share-size`
- `pb-space-snooze`
- `pb-sup-add`
- `pb-sup-colors`
- `pb-sup-dlg`
- `pb-sup-in`
- `pb-sup-l`
- `pb-sup-oi`
- `pb-sup-opt`
- `pb-sup-pop`
- `pb-sup-tabs`
- `pb-supbar`
- `pb-suppill`
- `pb-tab-ind`
- `pb-tabdrag`
- `pb-tb-chip`
- `pb-tb-l`
- `pb-tblocks`
- `pb-tech-`
- `pb-tech-annotations-v2`
- `pb-tech-color-options-v1`
- `pb-tech-color-selection-v1`
- `pb-tech-color-sheets-v1`
- `pb-tech-folders-v1`
- `pb-tech-library-folders-v1`
- `pb-tech-library-v1`
- `pb-tech-project-registry-v1`
- `pb-tech-sheet-v6-comun-v2`
- `pb-tech-sheet-versions`
- `pb-tech-visual-uploads-v2`
- `pb-test-emptycolors`
- `pb-test-legacy`
- `pb-test-noexample`
- `pb-toast`
- `pb-tpl-adopt-asked-v1`
- `pb-upd-`

---

# 3. Estado del código y limpieza

- Radiografía: HTML 8,7 MB (6,5 MB son imágenes base64; JS ≈ 1,1 MB; CSS ≈ 0,8 MB); ~1.200 funciones; **233 envolturas de parche sobre 132 funciones** (las más envueltas: `pgLayerBuild` ×15, `boardDrawObject` ×8, `pbhRender` ×8, `boardRedraw` ×7, `pgLayerPos` ×7, `tplRender` ×7); CSS con ~7.800 `!important` y ~3.300 selectores `html body …`.
- Código muerto casi nulo: se eliminaron las 4 únicas funciones sin uso (`pbA4BtnOld`, `pcfMakeColor`, `pbDepAddChip`, `pbDepCount`); quedan 3 bloques `if(false)` en el PDF.
- La deuda real son las **capas**. Plan seguro: fusionar envolturas **una función cada vez** (`pgLayerBuild`, `boardDrawObject`, `pbhRender`, `boardRedraw`, `pgLayerPos`, `tplRender`), con una prueba que fije su salida antes y después; después reducir el CSS pisado y quitar los `if(false)`.
- La 22-dic-a es idéntica a la 21-dic-f salvo el módulo `PBAgent` y una rama `else if(window.__pbCapture)` en la exportación a PDF.

---

# 4. API para agentes

Permite que un agente (p. ej. Claude) cree y rellene fichas sin manejar la interfaz. **No cambia nada de lo que ve o hace una persona**: son funciones nuevas que reutilizan las mismas internas que la interfaz.

## Dos formas de usarla
1. **CLI (recomendada)**: `python3 ficha_agent.py run spec.json --out salida/` (el script completo está en el apéndice A) → abre Chrome sin ventana, aplica el JSON, escribe los PDF y devuelve un informe JSON. Requiere Python 3 y Chrome.
2. **En el navegador / Playwright / CDP**: abre `Ficha-tecnica-PullBear.html` y llama `await PBAgent.<método>(…)`.

Todos los métodos son `async` y devuelven `{ok:true,…}` o `{ok:false,error,hint}`. El `hint` lista las opciones válidas (secciones, bloques, campos, plantillas…): **léelo y corrige**, no adivines.

## Orden recomendado
`setDepartment` → `createProject` → `addColor`(s) → `addSection`/`hideSection` → `addBlock`(s) → `setFields` → `addImage` → `validate` → `exportPdf`.
Mejor aún: describe todo en un `spec` y usa `apply`.

## Métodos
| Método | Parámetros | Devuelve |
|---|---|---|
| `describe()` | — | métodos, estados, tipos de trim y secciones de la ficha abierta |
| `templates()` | — | departamentos y plantillas disponibles (id, nombre) |
| `setDepartment(id)` | `pacific-sra`, `prenda-exterior-sra`, `plana-sra`, `denim-sra`, `tricot-sra`, `circular-sra`, `complementos-sra`, `complementos-cro`, `denim-cro`, `circular-cro`, `plana-cro`, `tricot-cro` | `{department}` |
| `projects()` / `openProject(id)` / `home()` | | lista / abre / vuelve a la pantalla de fichas |
| `createProject({model, style?, season?, supplier?, template?})` | `model` obligatorio; `template` = nombre o id (vacío = Estándar) | `{project:{id,…}}` |
| `state()` | — | proyecto, colores, secciones→bloques→campos (`label,value,status`), páginas, imágenes, campos obligatorios sin rellenar |
| `setField({section, block?, label, value, status?, colors?})` | `block` nombre o nº (vacío = primero); `status`: `pending|approved|rejected|none` | |
| `setFields({Sección:{Bloque:{Campo: valor \| {value,status}}}}, {colors?})` | | `{fieldsPerColor, colorsApplied}` |
| `setStatus({section,block,label,status})` | | |
| `addBlock({section, trim?, name?, fields?})` | `trim` (solo en Trims): `Botón|Cremallera|Hilo|Otro` | `{block,index,fields[]}` (los campos que trae ese bloque) |
| `removeBlock({section,block})` | | |
| `addSection({name, fields[]})` | crea una página propia | |
| `hideSection(name)` / `showSection(name)` | | |
| `addColor({code, name?, hex?})` | `code` = código Inditex (ej. `800`, `250`) | `{colors[]}` |
| `colors()` / `selectColor(id)` | | |
| `addImage({page, src})` | `page` = nombre de la hoja (`Diseño`, `Sketch`, `Fabric`…); `src` = data:URL de imagen o texto SVG (el CLI acepta rutas y URLs) | |
| `validate()` | — | `{complete, missing[]}` |
| `saveVersion()` | — | guarda la versión en el historial |
| `exportPdf({colors?, lang?, includeChanges?, merge?, pages?})` | `colors`: `"all"` (def.) o `["pt-800"]`; `lang`: `es|en` (def. en); `merge:true` = un solo PDF con todos los colores | `{files:[{color,filename,bytes,base64}]}` |
| `apply(spec)` | ver abajo | `{log[], validation, files?}` |

### `spec` para `apply` / CLI (esquema en el apéndice C)
```json
{
  "department": "tricot-sra",
  "project": {"model": "TOP BIKINI", "season": "SS27", "supplier": "ACME", "template": "1º TRICOT"},
  "open": "TOP BIKINI",                    // alternativa a "project": abre una ficha existente (por id o nombre)
  "colors": [{"code": "800"}, {"code": "250", "name": "ARENA"}],
  "sections": [{"name": "Medidas", "fields": ["Talla", "Cintura"]}, {"name": "Lining", "hide": true}],
  "blocks": [{"section": "Trims", "trim": "Botón", "name": "Botón nácar", "fields": {"Tamaño": "15 mm"}}],
  "fields": {"Tejido": {"Fabric": {"YARN": "PA 80% EA 20%", "KNIT STRUCTURE": {"value": "Jersey", "status": "approved"}}}},
  "images": [{"page": "Sketch", "src": "ruta/o/url/o/data:…"}],
  "requireComplete": true,
  "saveVersion": false,
  "export": {"colors": "all", "lang": "en", "merge": true}
}
```
Con la CLI: `--profile carpeta` conserva las fichas entre ejecuciones (sin él, cada ejecución empieza vacía).

## Cosas que conviene saber (el modelo no es obvio)
- **Colores**: cada color tiene su propia hoja. `setField/setFields/addBlock/removeBlock` se aplican **a todos los colores** por defecto (`colors:["pt-800"]` o `"active"` para limitar). Los ids de color son `pt-<código>` salvo el primero (`base`).
- **Imágenes**: la mesa es común a todos los colores; `addImage` se hace **una vez**.
- **Campos obligatorios**: Referencia, Departamento, Temporada y Fecha (Diseño) y «Referencia del tejido» (plantilla estándar) deben tener valor para exportar «completa»; `validate()` los lista. El PDF se genera igualmente, pero la interfaz avisaría.
- **Páginas vacías no salen** en el PDF.
- **Campos por bloque**: los trae la plantilla; `addBlock` devuelve su lista. En Trims: Botón (Tamaño, Acabado, Descripción, Color, Referencia), Cremallera (Carro, Teeth, Puller, Tape), Hilo (Código, Color, Acabado, Longitud de puntada), Otro (Descripción, Referencia, Color, Acabado, Medidas). Una plantilla puede cambiarlos.
- **Secciones estándar** (nombre interno → título en pantalla): Identificación→Diseño, Dibujo plano→Sketch, Tejido→Fabric, Forro→Lining, Hilos, Trims, Gráficos→Print / Embroidery, Confección→Interior. Se aceptan ambos nombres.
- **Idioma del PDF**: inglés por defecto; los textos que escribas se respetan tal cual.
- **Tiempo**: cada color añadido o cambiado cuesta ~1 s; un PDF de 2 colores ~5 s.

## Qué NO hace (todavía)
Anotaciones numeradas ligadas a bloques, dibujo de formas, edición de trazos SVG, cuadrículas de casillas, restaurar/compartir copias de seguridad. Para eso, usar la interfaz.

---

# 5. Reglas de uso con datos reales
- Referencia/modelo es obligatoria al crear. Departamento, Temporada y Fecha (Diseño) y «Referencia del tejido» son campos obligatorios para una ficha completa.
- Un color nuevo tarda ~1 s en prepararse; evita crear colores que no se van a usar.
- No guardes en la ficha datos de otras prendas ni «de ejemplo».
- Las fichas viven en el navegador: con la CLI usa `--profile carpeta` si quieres editarlas después; sin él cada ejecución empieza vacía.

# 6. Cómo comprobar que algo funciona
1. Ejecuta el ejemplo del apéndice D: debe terminar con `"ok": true`, `validation.complete: true` y un PDF de 10 páginas (5 por color: Design, Sketch, Fabric, Construcción, Trims).
2. Abre el PDF: cabecera con color y versión, campos con su estado (aro gris / check verde / cruz roja), imagen en Sketch.
3. Para cambios de código: repite 1 y 2, abre la ficha en el navegador y recorre lo tocado en ES y en EN.
(La suite completa de 29 pruebas en Chrome existe en el repositorio de trabajo, no en este paquete.)

---

# Apéndice A — script `ficha_agent.py` (guardar junto al HTML)

Solo usa la biblioteca estándar de Python y Chrome/Chromium instalado.

```python
#!/usr/bin/env python3
"""Genera fichas técnicas Pull&Bear desde un JSON, sin tocar la interfaz.

  python3 ficha_agent.py describe                      # qué se puede hacer (JSON)
  python3 ficha_agent.py run spec.json --out salida/   # crea/edita la ficha y exporta los PDF
  python3 ficha_agent.py eval "PBAgent.state()"        # una llamada suelta (JS)

Opciones: --html RUTA  (por defecto, el HTML que está junto a este script)
          --profile DIR (si se indica, las fichas se guardan ahí y persisten entre ejecuciones)
Solo usa la biblioteca estándar de Python y Chrome/Chromium instalado."""
import argparse,base64,json,mimetypes,os,shutil,socket,struct,subprocess,sys,tempfile,time,urllib.request,hashlib,re

HERE=os.path.dirname(os.path.abspath(__file__))
def find_chrome():
    for c in [os.environ.get("CHROME"),"google-chrome","google-chrome-stable","chromium","chromium-browser","chrome",
              "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome","/Applications/Chromium.app/Contents/MacOS/Chromium",
              r"C:\Program Files\Google\Chrome\Application\chrome.exe"]:
        if c and (shutil.which(c) or os.path.exists(c)):return shutil.which(c) or c
    sys.exit("No encuentro Chrome/Chromium. Instálalo o define la variable CHROME con su ruta.")

class CDP:
    def __init__(self,url):
        m=re.match(r"ws://([^:/]+):(\d+)(/.*)",url);host,port,path=m.group(1),int(m.group(2)),m.group(3)
        self.s=socket.create_connection((host,port),timeout=30);key=base64.b64encode(os.urandom(16)).decode()
        self.s.sendall(("GET %s HTTP/1.1\r\nHost: %s:%d\r\nUpgrade: websocket\r\nConnection: Upgrade\r\nSec-WebSocket-Key: %s\r\nSec-WebSocket-Version: 13\r\n\r\n"%(path,host,port,key)).encode())
        buf=b""
        while b"\r\n\r\n" not in buf:buf+=self.s.recv(4096)
        self.i=0;self.extra=buf.split(b"\r\n\r\n",1)[1]
    def _rd(self,n):
        while len(self.extra)<n:
            d=self.s.recv(1<<20)
            if not d:raise EOFError("Chrome cerró la conexión")
            self.extra+=d
        r,self.extra=self.extra[:n],self.extra[n:];return r
    def _send(self,obj):
        d=json.dumps(obj).encode();mask=os.urandom(4);n=len(d);h=b"\x81"
        h+=bytes([0x80|n]) if n<126 else (b"\xfe"+struct.pack(">H",n) if n<65536 else b"\xff"+struct.pack(">Q",n))
        self.s.sendall(h+mask+bytes(b^mask[i%4] for i,b in enumerate(d)))
    def _recv(self):
        data=b""
        while True:
            b1,b2=self._rd(2);fin=b1&0x80;l=b2&0x7f
            if l==126:l=struct.unpack(">H",self._rd(2))[0]
            elif l==127:l=struct.unpack(">Q",self._rd(8))[0]
            data+=self._rd(l)
            if fin:return json.loads(data)
    def call(self,method,params=None):
        self.i+=1;self._send({"id":self.i,"method":method,"params":params or {}})
        while True:
            m=self._recv()
            if m.get("id")==self.i:return m
    def js(self,expr):
        r=self.call("Runtime.evaluate",{"expression":expr,"awaitPromise":True,"returnByValue":True})
        res=r.get("result",{})
        if "exceptionDetails" in res:raise RuntimeError(res["exceptionDetails"].get("exception",{}).get("description") or "error de JavaScript")
        return res.get("result",{}).get("value")

class Browser:
    def __init__(self,html,profile=None,show=False):
        self.tmp=None
        if not profile:self.tmp=tempfile.mkdtemp(prefix="ficha-agent-");profile=self.tmp
        os.makedirs(profile,exist_ok=True);self.profile=profile
        port=os.path.join(profile,"DevToolsActivePort")
        if os.path.exists(port):os.remove(port)
        url="file://"+os.path.abspath(html)
        args=[find_chrome(),"--remote-debugging-port=0","--user-data-dir="+profile,"--no-first-run","--no-default-browser-check","--disable-gpu","--window-size=1400,900","--allow-file-access-from-files"]
        if not show:args+=["--headless=new","--no-sandbox"]
        self.p=subprocess.Popen(args+[url],stdout=subprocess.DEVNULL,stderr=subprocess.DEVNULL)
        t0=time.time()
        while not os.path.exists(port):
            if time.time()-t0>30:self.close();sys.exit("Chrome no arrancó.")
            time.sleep(.2)
        self.port=int(open(port).read().split()[0]);time.sleep(.5)
        while True:
            tabs=[t for t in json.load(urllib.request.urlopen("http://127.0.0.1:%d/json"%self.port)) if t.get("type")=="page" and "file://" in t.get("url","")]
            if tabs:break
            if time.time()-t0>40:self.close();sys.exit("No se abrió la ficha.")
            time.sleep(.3)
        self.cdp=CDP(tabs[0]["webSocketDebuggerUrl"])
        t0=time.time()
        while self.cdp.js("typeof PBAgent")!="object":
            if time.time()-t0>40:self.close();sys.exit("La ficha no expone PBAgent (¿es una versión anterior?).")
            time.sleep(.3)
        self.cdp.js("localStorage.setItem('pb-recover-asked-v1','1');localStorage.setItem('pb-tpl-adopt-asked-v1','1');1")
    def close(self):
        try:self.p.terminate();self.p.wait(10)
        except Exception:pass
        if self.tmp:shutil.rmtree(self.tmp,ignore_errors=True)

def inline_images(spec,base):
    """rutas y URLs de imágenes -> data URL (el navegador solo acepta data:)"""
    for im in spec.get("images",[]) or []:
        src=im.get("src","")
        if src.startswith("data:") or src.lstrip().startswith("<svg"):continue
        if re.match(r"https?://",src):
            data=urllib.request.urlopen(src,timeout=60).read();mime=mimetypes.guess_type(src.split("?")[0])[0] or "image/png"
        else:
            path=src if os.path.isabs(src) else os.path.join(base,src)
            if not os.path.exists(path):sys.exit("No existe la imagen: "+path)
            data=open(path,"rb").read();mime=mimetypes.guess_type(path)[0] or "image/png"
            if path.lower().endswith(".svg"):im["src"]=data.decode("utf-8","replace");continue
        im["src"]="data:%s;base64,%s"%(mime,base64.b64encode(data).decode())
    return spec

def main():
    ap=argparse.ArgumentParser(description=__doc__,formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("cmd",choices=["describe","run","eval"]);ap.add_argument("arg",nargs="?")
    ap.add_argument("--html",default=os.path.join(HERE,"Ficha-tecnica-PullBear.html"))
    ap.add_argument("--out",default="salida");ap.add_argument("--profile");ap.add_argument("--show",action="store_true")
    a=ap.parse_args()
    if not os.path.exists(a.html):sys.exit("No existe la ficha: "+a.html+" (indica --html con la ruta de la ficha)")
    b=Browser(a.html,a.profile,a.show)
    try:
        if a.cmd=="describe":
            print(b.cdp.js("JSON.stringify(PBAgent.describe(),null,1)"))
        elif a.cmd=="eval":
            print(b.cdp.js("(async()=>JSON.stringify(await (%s),null,1))()"%a.arg))
        else:
            spec=json.load(open(a.arg,encoding="utf-8"));spec=inline_images(spec,os.path.dirname(os.path.abspath(a.arg)))
            r=json.loads(b.cdp.js("(async()=>JSON.stringify(await PBAgent.apply(%s)))()"%json.dumps(spec)))
            files=r.pop("files",None) or []
            os.makedirs(a.out,exist_ok=True)
            for f in files:
                path=os.path.join(a.out,f["filename"]);open(path,"wb").write(base64.b64decode(f["base64"]));f["path"]=path;f.pop("base64")
            r["files"]=files
            print(json.dumps(r,ensure_ascii=False,indent=1))
            if not r.get("ok",True):sys.exit(1)
    finally:b.close()
if __name__=="__main__":main()
```

# Apéndice B — secciones del código (`/* ===== … ===== */`, por orden de aparición)

Para localizar una capa: `grep -n "título de la sección" Ficha-tecnica-PullBear.html`.

- «Nuevo proveedor»: todas las opciones
- «Añadir color» simplificado
- cabecera al instante al abrir una ficha (sin ver la anterior)
- cambiar de proveedor en una sola carga, ya en su primer color
- orden propio de los apartados de cada ficha (arrastrar pestañas)
- pulsar una carpeta abre directamente su primera ficha («Ver fichas» abre la carpeta)
- un solo botón «Versiones»: elegir, comparar y crear versiones
- tarjeta de carpeta: mismos apartados abajo que una ficha (datos de su primera ficha)
- ficha sin colores: no se muestra el color provisional, sino «+ Añadir color»
- «Datos del producto»: fila «Colores» con acceso directo a los colores de la ficha
- estado: solo «Aprobado» y «Pendiente» (lo rechazado pasa a pendiente)
- PRUEBA: vista lienzo (todas las mesas de trabajo como páginas en un mismo lienzo)
- descargas dentro de Claude: el permiso «downloads» sustituye a los enlaces de descarga
- guías inteligentes al mover (como en Figma/Illustrator) · Cmd/Ctrl para mover sin ajustar
- icono de la biblioteca: libros en una estantería
- «Nuevo color»: las mismas opciones que «Nuevo proveedor» (tarjetas) y elegir de qué color copiar
- cuadrícula de imágenes en cada página: «+» lateral añade columna, «+» inferior añade fila
- ajuste de la imagen en su casilla (barra de opciones) y casilla de destino al arrastrar
- las casillas son contenedores: la imagen se recorta a su casilla (en la mesa y en el PDF)
- una fila por color en la mesa del proveedor
- cada color tiene su propia mesa (independiente)
- filas por color: cada fila es una ficha completa (índice, estado, campos, dibujo)
- Plantillas: título y «Copiar de otra» en una sola línea
- cuadrícula ↔ apartados: cada casilla tiene su bloque numerado a la derecha
- página nueva: el primer bloque aparece ya desplegado (en Trims, el selector de tipo)
- Datos del producto: fecha con calendario; departamento y temporada con opciones
- bola de color: fija a la izquierda de la pantalla, siguiendo su fila con suavidad
- rendimiento: filas de otros colores en su propia capa, colocación sin medir y sin trabajo repetido
- PDF: bloques y casillas vinculados con su número
- diálogo de exportar: nombres nuevos de las páginas
- filas de otros colores: imagen en caché por hoja (sin redibujar vectores en cada fotograma)
- moverse a otra hoja con una transición suave (y sin pelear con la rueda o el arrastre)
- cambiar de color: cada fotograma se pinta ya en la posición final (sin saltos intermedios)
- capas: las pastillas de color siempre por encima de las hojas
- Exportar: el resumen de cambios va siempre
- sin cuadrícula añadida (una sola casilla) la mesa es libre: la imagen no se encaja ni se recorta
- casilla vacía: sin contenedor; el cuadrado se oscurece al pasar el ratón
- plantillas: apartados cerrados; se abren al pulsar su fila
- nombres de página definitivos desde la primera construcción (evita una segunda reconstrucción completa)
- páginas ocultas por ahora (no se borran) y «Confección» pasa a llamarse «Interior»
- lista de páginas estable: sin las ocultas y con sus nombres definitivos desde el primer momento
- «Añadir color»: sencillo y visual (sin biblioteca; el selector siempre a la vista)
- ligereza: las tareas periódicas de cabecera se pausan mientras navegas por la mesa o con la pestaña oculta
- barras «+» de la cuadrícula compactas (no ocupan todo el ancho)
- filas de otros colores: su cuadrícula y sus casillas vacías también se ven; al pulsar, se activa la fila y se hace la acción
- desplegables (Departamento, Temporada…): un solo clic; la mesa no se mueve y la lista sigue al campo
- al cambiar de color: las imágenes de la fila activa se preparan en segundo plano para que el cambio sea instantáneo
- hojas de continuación editables: lo que tocas en la hoja 2 (o 3…) se edita en el original y se ve en todas
- pulsar en cualquier punto de una página (columna de campos, cuadrícula, cabecera) la selecciona
- al pulsar una hoja de otro color se selecciona ESA hoja (no la que estaba seleccionada) y la mesa se carga ya en ella
- cambiar de proveedor: se conserva la vista (zoom, posición y página) en vez de reencuadrar
- cada hoja (también la 2, 3…) se selecciona por separado
- cambiar a otro color sin estados intermedios: el lienzo espera a las capas nuevas y se pinta todo junto
- añadir página a la izquierda o a la derecha de la hoja seleccionada (botones laterales)
- «Nueva página»: solo «Descripción» por defecto
- biblioteca abajo, junto a la barra, y se abre al pasar el ratón
- color de la barra: paleta minimalista que se abre al pasar el ratón, con «otro color»
- icono de guardado (marcador) en la biblioteca y en «Guardar en la biblioteca»
- las herramientas de forma se quedan activas para dibujar varias seguidas (Esc o «Seleccionar» para salir)
- «+» para añadir página en cada hueco entre hojas (tamaño fijo en pantalla)
- PDF: «Incluir hoja de cambios», activada por defecto en cada apertura
- eliminar una hoja: se mantiene la vista y las hojas de la derecha se cierran con animación
- atajos de Illustrator
- eliminar hoja (desde cualquier camino): se conserva la vista y se cierra el hueco con animación
- Z como en Illustrator: zoom mientras se mantiene pulsada
- página sin apartados: la zona de dibujo ocupa toda la hoja
- selección clara de los trazos dentro de un SVG
- pluma y pluma de curvatura (como en Illustrator)
- siempre la mesa de páginas (con títulos) para todos los usuarios
- nombres de los apartados unificados con los títulos de página
- páginas sin columna de campos
- grosor y tamaño libres en la barra de opciones
- desagrupar: icono claro
- SVG: doble clic en un trazo = editar sus puntos directamente (como la selección directa de Illustrator)
- estilo de línea para los trazos de pluma
- barra de opciones ordenada: propio del elemento · color · ajuste · edición · girar · biblioteca · capas · borrar
- Trims: la «×» del selector deja la página completamente vacía
- no crear apartados automáticos en Trims (se elige con el selector) ni en páginas sin columna
- páginas solo en algunos colores
- «Faltan campos obligatorios»: rellenarlos aquí mismo, por página, apartado y color
- ajuste en la casilla: selector propio que siempre muestra el modo actual
- color de los trazos de pluma
- al ganar o perder la columna de campos, las imágenes se recolocan en sus casillas
- eliminar un apartado desde la hoja aunque el panel clásico no lo tenga a la vista
- al elegir un ajuste, la casilla destella para confirmar que se ha aplicado
- clics que nunca se pierden: si el botón se repinta entre pulsar y soltar, el clic llega al nuevo
- pulsar la papelera de una página (o la «×» de un apartado) no mueve la vista: el clic llega siempre
- Fabric sin «Color» (el color ya se indica en Diseño)
- los cambios de proveedor nunca aparecen en el resumen ni en la hoja de cambios
- plantillas: título, plantillas guardadas con «×», Diseño y Sketch fijos, nombres actuales y trims ampliables
- Diseño: sin estados (pendiente / aprobado) y sin «Proveedor»
- eliminar un color (con confirmación)
- atajos: Cmd/Ctrl + D duplica siempre; Alt + arrastrar deja una copia; P vuelve a selección
- el nombre del proveedor se guarda en la ficha (ya no hay campo «Proveedor» en Diseño)
- colores Inditex (código → nombre y color de referencia)
- grosor y tamaño recordados por herramienta
- barra de opciones con una herramienta de dibujo activa: flecha encima y sus clics no dibujan
- mini ventana de colores al volver a pulsar el proveedor seleccionado
- plantillas: al guardar se cierra y se pasa a crear la ficha con esa plantilla
- Cmd/Ctrl + Z deshacer y Cmd/Ctrl + Mayús + Z (o Cmd/Ctrl + Y) rehacer, siempre
- títulos de apartados y campos: al pulsar se vacían (el actual queda de sugerencia); si no escribes nada, se mantiene
- eliminar proveedor (desde su ventana de colores)
- lupa: captura una zona en alta calidad y la convierte en imagen
- hojas con varias páginas de apartados: en el dibujo, solo destacan los marcadores de los apartados de esa página
- marcadores: más discretos, movibles alrededor de la forma y en verde al aprobar el apartado
- colores Inditex en el selector de color de la mesa
- vista A4: la ficha tal y como se imprime
- consistencia: si faltan títulos, hojas o casillas de imagen, la mesa se reconstruye sola
- la selección y sus herramientas se quedan en la hoja donde se hizo clic
- portada del PDF: sin «Datos del producto» (en la mesa se siguen rellenando)
- imágenes nuevas: con la hoja libre de anotaciones se ordenan solas en columnas; si hay cuadrados, textos o flechas, la hoja es una mesa libre
- actualización: si el navegador guarda una copia antigua, se carga la versión nueva
- últimos ajustes de cada herramienta: color, grosor, tamaño de texto, negrita y trazo se recuerdan para el siguiente elemento
- editor de SVG: selección al estilo Figma (contorno fino, esquinas y medida; las líneas solo muestran sus extremos)
- PDF: la portada centra su contenido (mismas posiciones relativas)
- Idioma: español / English (traducción en pantalla y en el PDF; los datos guardados no cambian)
- Zoom de la mesa: 100 % = hoja A4 real en pantalla (297 mm a 96 ppp), valor exacto editable
- Color: el código Inditex se calcula solo a partir del HEX / del selector
- PDF: resumen de cambios rediseñado (claro y limpio)
- PDF: los cambios en las hojas, más discretos
- PDF: los cuadrados de otras páginas del mismo apartado se ven atenuados, como en la mesa
- «Duplicar otro color»: selector propio con el color en un círculo
- Zoom: menú de valores habituales (sin calibración)
- pluma: al cambiar de herramienta se conserva el trazo empezado (como en Illustrator)
- «Nuevo proveedor»: tarjetas con icono y selección clara
- plantillas predeterminadas: «Denim CRO» (apartados del PDF de Menswear Denim que no estaban en la ficha estándar)
- aviso de campos obligatorios: un solo botón principal según el estado + contador
- menús de la cabecera: se abren al pasar el ratón
- listas desplegables de la mesa: la rueda las desplaza en vez de mover la mesa
- al pasar de un campo editado a otro, si la mesa se reconstruye se devuelve el foco al campo pulsado
- idioma del PDF (inglés por defecto)
- cuadrados sobre los campos de texto: pasar a ratón y poder seleccionar los ya creados
- número de los cuadrados editable (barra de opciones y bloque del panel)
- exportar: las hojas salen en el mismo orden que en la mesa (también las añadidas entre otras)
- Safari: el pellizco fuera de la mesa no hace zoom a toda la página
- PDF: un salto de línea dentro de un texto de una sola línea ya no rompe la exportación
- nuevo desarrollo: la referencia es obligatoria (si no, la ficha se llamaba como el tipo de prenda)
- tipo de prenda: solo se muestra si se elige a propósito (por defecto no aparece en tarjetas ni en el PDF)
- imágenes: subir sin perder calidad y ocupando lo mínimo
- aviso previo de poco espacio en el navegador (antes de que falle un guardado)
- biblioteca de imágenes: subir varias a la vez, desplazar con la rueda y eliminar (una o varias)
- deshacer / rehacer completo: además de las figuras, recupera la cuadrícula, los apartados y las páginas
- cuadrículas: si la casilla nueva no cabe (o se llega al máximo), nace una página a la derecha con ese grid
- nitidez: reescalado de alta calidad, vectores (SVG) sin rasterizar al subir y aviso de imágenes pequeñas
- informe de diagnóstico (sin imágenes): para localizar fallos de una ficha concreta
- lápiz (Wacom y similares)
- Z: el zoom solo funciona mientras se mantiene pulsada
- versiones: al descargar un PDF se pasa solo a la versión siguiente
- PDF: botón «Todos los colores · un solo PDF»
- navegación por la mesa: se limpian los estados «colgados» que hacían que el primer intento no respondiera
- listas desplegables (Departamento, Temporada…): al elegir una opción se cierra y no vuelve a abrirse
- «Circula» → «Circular» en fichas ya guardadas
- Mayús como en Illustrator: líneas a 0/45/90°, cuadrados y círculos perfectos, movimiento en ejes
- nueva página: copiar una que ya existe (por defecto, la de la izquierda del botón)
- campo de colores: varios colores de la paleta Inditex dentro de un apartado
- biblioteca: carpetas con etiquetas de color
- plantillas: la estructura incluye las cuadrículas de cada página
- columna derecha: arrastrar bloques y campos para ordenarlos
- plantilla con cuadrícula: cada casilla nace vinculada a su bloque numerado
- plantillas: al eliminar, se vuelve a la pantalla de plantillas
- tarjetas: los botones aparecen siempre bajo el cursor, aunque el navegador no actualice :hover
- plantillas: la estructura incluye los bloques de cada página (trims, bloques extra, nombres y campos)
- plantillas predeterminadas de complementos CRO
- proveedor en la cabecera: «Proveedor» por defecto y se escribe el nombre al pulsar
- plantilla predeterminada de Denim SRA
- plantilla predeterminada de Tricot SRA
- departamentos: cada persona ve solo las plantillas predefinidas de su departamento
- plantillas por departamento: cada plantilla pertenece a un departamento; vista con el recuento de cada uno
- plantillas: compartir como archivo e importar (la app funciona en local)
- versión nueva: recuperar fichas y plantillas de la versión anterior
- plantillas anteriores a los departamentos: preguntar a qué departamento pertenecen
- hoja de resumen: también refleja imágenes añadidas, quitadas o cambiadas (incl. SVG) y cambios en dibujos
- plantillas: quitar los bloques que la plantilla crea (p. ej. un bloque de cremallera en Trims)
- lupa: la captura puede ser cuadrada o circular
- biblioteca abierta: Cmd+V guarda en la biblioteca la imagen copiada
- plantillas: quitar un tipo de trim (botón, cremallera, hilo, otro)
- forma redonda: selector al pasar el ratón por la lupa y botón para convertir una imagen en círculo o cuadrado
- biblioteca: se abre al pasar el ratón (en cualquier idioma), se queda abierta si pulsas y acepta Cmd+V sin hacer clic
- PDF: resumen de cambios, visual y minimalista (miniaturas antes → ahora, un punto de color por tipo de cambio)
- con una herramienta de dibujo activa, las casillas «Añadir imagen» se ocultan y no abren el Finder
- resumen de cambios: página de cada cambio (también de lo eliminado, imágenes y anotaciones)
- resumen de cambios: la misma imagen repetida en la mesa cuenta como un solo cambio (con ×N)
- PDF: cambiar de proveedor sin cerrar el diálogo
- «Exportar a PDF» con pestañas de proveedor

# Apéndice C — esquema del `spec.json`

```json
{
 "$schema": "http://json-schema.org/draft-07/schema#",
 "title": "Especificación de una ficha técnica Pull&Bear (ficha_agent.py run / PBAgent.apply)",
 "type": "object",
 "properties": {
  "department": {"type": "string", "enum": ["pacific-sra","prenda-exterior-sra","plana-sra","denim-sra","tricot-sra","circular-sra","complementos-sra","complementos-cro","denim-cro","circular-cro","plana-cro","tricot-cro"], "description": "Filtra las plantillas disponibles"},
  "project": {"type": "object", "required": ["model"], "properties": {"model": {"type": "string"}, "style": {"type": "string"}, "season": {"type": "string"}, "supplier": {"type": "string"}, "template": {"type": "string", "description": "Nombre o id de plantilla; vacío = Estándar"}}},
  "open": {"type": "string", "description": "Abre una ficha existente (id o nombre) en lugar de crearla (requiere --profile)"},
  "colors": {"type": "array", "items": {"type": "object", "required": ["code"], "properties": {"code": {"type": "string", "description": "Código Inditex, p. ej. 800"}, "name": {"type": "string"}, "hex": {"type": "string", "pattern": "^#[0-9a-fA-F]{6}$"}}}},
  "sections": {"type": "array", "items": {"type": "object", "required": ["name"], "properties": {"name": {"type": "string"}, "fields": {"type": "array", "items": {"type": "string"}}, "hide": {"type": "boolean"}, "show": {"type": "boolean"}}}},
  "blocks": {"type": "array", "items": {"type": "object", "required": ["section"], "properties": {"section": {"type": "string"}, "trim": {"enum": ["Botón","Cremallera","Hilo","Otro"]}, "name": {"type": "string"}, "fields": {"type": "object", "additionalProperties": {"$ref": "#/definitions/valor"}}, "colors": {}}}},
  "fields": {"type": "object", "description": "{Sección:{Bloque:{Campo: valor}}}", "additionalProperties": {"type": "object", "additionalProperties": {"type": "object", "additionalProperties": {"$ref": "#/definitions/valor"}}}},
  "images": {"type": "array", "items": {"type": "object", "required": ["page", "src"], "properties": {"page": {"type": "string", "description": "Hoja: Diseño, Sketch, Fabric, Lining, Trims…"}, "src": {"type": "string", "description": "Ruta local, URL, data:URL o texto SVG"}}}},
  "requireComplete": {"type": "boolean", "description": "Falla si faltan campos obligatorios"},
  "saveVersion": {"type": "boolean"},
  "export": {"type": "object", "properties": {"colors": {"anyOf": [{"const": "all"}, {"type": "array", "items": {"type": "string"}}]}, "lang": {"enum": ["es","en"]}, "includeChanges": {"type": "boolean"}, "merge": {"type": "boolean"}, "pages": {"type": "array", "items": {"type": "string"}}}}
 },
 "definitions": {"valor": {"anyOf": [{"type": ["string","number"]}, {"type": "object", "properties": {"value": {"type": ["string","number"]}, "status": {"enum": ["pending","approved","rejected","none"]}}}]}}
}
```

# Apéndice D — ejemplo completo

Necesita una imagen `imagen-ejemplo.png` (cualquier PNG) junto al JSON; si no tienes una, quita el bloque `images`.

```json
{
 "department": "tricot-sra",
 "project": {
  "model": "TOP BIKINI EJEMPLO",
  "season": "SS27",
  "supplier": "ACME",
  "template": "1º TRICOT"
 },
 "colors": [
  {
   "code": "800"
  },
  {
   "code": "250"
  }
 ],
 "fields": {
  "Identificación": {
   "Datos del producto": {
    "Departamento": "Complementos SRA",
    "Patrón": "37-59DHS"
   }
  },
  "Tejido": {
   "Fabric": {
    "YARN": "Poliamida 80% Elastano 20%",
    "GG": "12",
    "KNIT STRUCTURE": {
     "value": "Jersey",
     "status": "approved"
    }
   }
  },
  "Construcción y costuras": {
   "Detalle de costura": {
    "TIPO LINKING": "Linking plano"
   }
  }
 },
 "blocks": [
  {
   "section": "Trims",
   "trim": "Botón",
   "name": "Botón nácar",
   "fields": {
    "Tamaño": "15 mm",
    "Acabado": "Mate"
   }
  }
 ],
 "images": [
  {
   "page": "Sketch",
   "src": "imagen-ejemplo.png"
  }
 ],
 "export": {
  "colors": "all",
  "lang": "en",
  "merge": true
 }
}
```
