# Ficha técnica Pull&Bear — guía completa

**Paquete de 3 archivos** (cada uno es suficiente por sí solo para su función):

| Archivo | Para qué |
|---|---|
| `Ficha-tecnica-PullBear.html` | La herramienta (un único archivo, sin servidor). Se abre en el navegador. Es también el código fuente completo. |
| `Guia-Ficha-Tecnica.md` | Esta guía: arquitectura, capacidades, API para agentes, **skill del agente**, reglas y el script de automatización. |
| `Guia-Ficha-Tecnica.pdf` | La misma guía en PDF. |

Build descrita: **22-dic-e**. La interfaz de las personas no cambia salvo lo indicado en «Novedades»; la API de agentes es aditiva.

---

# 0. Instrucciones para una IA que lea esto (ChatGPT, Claude…)

Hay dos trabajos distintos; identifica cuál te piden.

## A) Crear o rellenar fichas (lo habitual)
1. No modifiques el HTML. Sigue la **skill del apéndice E** (reglas de contenido, Pixia, montaje, medidas, verificación y checklist de entrega).
2. Escribe un `spec.json` (esquema: apéndice C; ejemplo: apéndice D) y ejecuta `python3 ficha_agent.py check spec.json` y luego `python3 ficha_agent.py run spec.json --out salida/ --profile .fichas --preview` (script: apéndice A).
3. Sin Python/Chrome: abre el HTML en un navegador, pulsa el botón **{ }** «Importar ficha desde JSON», pega el `spec.json`, añade las imágenes con el mismo nombre y pulsa «Crear ficha».
4. Si algo falla, el informe trae `error` y `hint` con las opciones válidas: corrige y repite. **No adivines nombres**.
5. **Los datos que no te den no se inventan**: «TO CONFIRM». Revisa **cada página** del PDF (previews) antes de entregar.
6. Si no puedes ejecutar nada: entrega el `spec.json` y las instrucciones; no finjas haber generado el PDF.

## B) Modificar la herramienta (código)
1. Lee la parte 2: el código son líneas larguísimas organizadas en **capas de parches**; una función puede estar envuelta decenas de veces. Antes de cambiar una función, busca **todas** sus asignaciones (`nombre=function`) y añade tu capa al final de su bloque.
2. Los comentarios `/* ===== título ===== */` delimitan cada capa (apéndice B).
3. **Sin cambios de interfaz** salvo petición expresa. Prueba después con el ejemplo del apéndice D y abre la ficha en ES y EN.
4. No añadas dependencias (solo pdf-lib, ya incluida).

---

# 1. Qué es y qué hace

Estado a la build **22-dic-b**. Probado con 31 pruebas de extremo a extremo en Chrome (no incluidas en este paquete).

## Pantalla de fichas (portal)
| Herramienta | Qué hace | Notas |
|---|---|---|
| Nueva ficha | Modelo/referencia (obligatorio), estilo, temporada, proveedor y plantilla | Una ficha = un desarrollo; el proveedor se edita en la cabecera |
| Departamento | 12 departamentos (SRA y CRO). Se elige al abrir por primera vez (`?dep=<id>` lo fija) y filtra las plantillas | Plantillas antiguas «sin asignar» se pueden adoptar |
| Plantillas | Estándar + integradas (Denim CRO, Complementos CRO, PANTALON DENIM SRA, 1º TRICOT, Ejemplo plantilla baño ACCS SRA) + propias | Editor: secciones, campos, orden, títulos, bloques, tipos de trim, cuadrículas; compartir/importar `.json` |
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

## Novedades 22-dic-d
| Herramienta | Qué hace |
|---|---|
| Añadir página | Siempre queda justo después de la página donde pulsas «+» (también tras Diseño y con plantillas con orden propio) |
| Eliminar página | Papelera en todas las hojas (menos Diseño); resuelve la página por su id, reintenta si no se aplicó y avisa (Cmd/Ctrl+Z la recupera) |
| Ordenar páginas | Flechas ◀ ▶ en la etiqueta de cada hoja y botón «Ordenar páginas» (cabecera): seleccionar (Mayús/Ctrl para varias), mover con flechas o arrastrar; «Orden original». El PDF sigue ese orden |
| Todos los colores | Al terminar la descarga se guarda la versión de CADA color exportado y todos pasan a la siguiente (V1 → V2); la hoja de cambios sale por color |

## Novedades 22-dic-b
| Herramienta | Qué hace |
|---|---|
| Tabla de medidas | Icono de regla en la cabecera: puntos de medida, tolerancia, talla base y gradación (tallas calculadas), plantillas por familia (camiseta, sudadera, top y braga de bikini, pantalón). Sale como página «Medidas» en el PDF |
| Importar ficha desde JSON | Botón { } en la pantalla de fichas: ficha completa (cabecera, colores, campos, medidas, imágenes) en un paso, con progreso |
| Restaurar copia → Fusionar | Añade las fichas que no tienes sin pisar las existentes (o «Sustituir todo») |
| Imágenes | Las grandes se guardan comprimidas (JPEG/WebP, máx. 3200 px); aviso «Procesando imagen…»; evento `pb:image-ready` |
| Colores | Por hex: sugiere el código Inditex más cercano y el nombre en inglés. Cada color tiene su mesa de imágenes; al añadir un color se copian campos e imágenes |
| Departamentos | Swimwear SRA/CRO, STWD SRA/CRO y Otro (también en el campo Departamento de la ficha) |
| Plantilla «Ficha completa» | Para todos los departamentos: Sketch «Descripción / medidas», Trims con Tipo/Referencia/Medida/Cantidad/Proveedor, Print con Rapport y Colores del estampado, Tejido con Composición y Peso |
| PDF | En PDF de varios colores todas las páginas llevan la misma versión y el idioma es consistente (el segundo color salía a medias en español: corregido) |

## API para agentes (22-dic-a)
`window.PBAgent` + `agent/ficha_agent.py`: crear fichas, rellenar campos, trims, colores, imágenes y exportar PDF sin usar la interfaz. Ver la parte 4.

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
| Guardado y pintado | `persist()`, `render()`, `pgLayerBuild(true)`, `saveColorState()` |
| Proyectos | `createPortalProject`, `openPortalProject`, `projObj()`, `savePortalProjects()` |
| Estructura | `structure()`, `structCreateSection`, `structHideSection`, `structRestore`, `structTitleOf`, `structHiddenGroup` |
| Bloques | `addBlock(gi, tipoTrim)`, `ghostBuild`, `ghostMaterialize` |
| Colores | `colorOptions`, `selectedColors`, `activateColor`, `colorVariantKey`, `scopeCreateColorSheet`, `openColorDialog`, `PG_INDITEX` (código → [nombre, hex]) |
| Imágenes y mesa | `boardAddImage(src,at)` (emite `pb:image-ready`), `boardAddSvgVector`, `boardAddFiles`, `BOARD`, `PG`, `pgCenter`; cada color tiene su propia mesa (`pgBoardKey`) |
| Plantillas y departamentos | `TPL_BUILTIN`, `tplLoad()`, `PB_DEPS`, `pbDepGet()`, `PB_HIDE_NOW` |
| Versiones | `captureVersionSnapshot`, `putVersionSnapshot`, `saveCurrentVersionSnapshot`, `compareSnapshotContent` |
| PDF | `buildExportPagePlan`, `startPdfExport(color, claves, alTerminar)`, `drawExportPdfPage`, `pbMeasureLayout`/`pbDrawMeasures` (hoja de medidas), `getPdfVersionChangeSet`, `drawVersionChangesPdfPages`, `pdfPageKey` |
| Medidas | `structure().measures`, `window.pbMeasures`, `pbMeasOpen()` |
| Copia de seguridad | `window.pbStorage` (exportAll/importAll/flush), `window.pbBackupMerge` |
| Agentes | `window.PBAgent`, `window.__pbCapture` (recoge los bytes del PDF), `pbJsonImportOpen()` |
| Idiomas | `I18N_EXACT`, `I18N_RX`, `I18N_PREFIX`, `I18N_INP`, `i18nTr` (el PDF pasa por `safePdfText`: «×» se convierte en «x», emoji/CJK en «?») |

## Almacenamiento: claves de localStorage
- `pb-backup-last`
- `pb-backup-meta`
- `pb-backup-msg`
- `pb-backup-status`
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

- Radiografía: HTML ≈ 8,9 MB (6,5 MB son imágenes base64; JS ≈ 1,2 MB; CSS ≈ 0,8 MB); ~1.200 funciones; **233 envolturas de parche sobre 132 funciones** (`pgLayerBuild` ×15, `boardDrawObject` ×8, `pbhRender` ×8, `boardRedraw` ×7, `pgLayerPos` ×7, `tplRender` ×7); CSS con ~7.800 `!important`.
- Código muerto casi nulo (4 funciones eliminadas; quedan 3 bloques `if(false)` en el PDF). La deuda real son las **capas**; plan: fusionarlas una función cada vez con una prueba que fije su salida antes y después.
- Los módulos nuevos (API de agentes, importación JSON, medidas) están en bloques propios, sin tocar capas antiguas salvo parches mínimos y localizados (captura de PDF, hoja de medidas, versión única en PDFs multicolor, fusión de copias).

---

# 4. API para agentes

Permite que un agente (p. ej. Claude) cree y rellene fichas sin manejar la interfaz. **No cambia nada de lo que ve o hace una persona**: son funciones nuevas que reutilizan las mismas internas que la interfaz.

## Dos formas de usarla
1. **CLI (recomendada)**: `python3 ficha_agent.py run spec.json --out salida/ --preview` → abre Chrome sin ventana, aplica el JSON, escribe los PDF y devuelve un informe JSON. Requiere Python 3 y Chrome.
2. **En el navegador / Playwright / CDP**: abre `Ficha-tecnica-PullBear.html` y llama `await PBAgent.<método>(…)`.

Todos los métodos son `async` y devuelven `{ok:true,…}` o `{ok:false,error,hint}`. El `hint` lista las opciones válidas (secciones, bloques, campos, plantillas…): **léelo y corrige**, no adivines.

## Orden recomendado
`setDepartment` → `createProject` → `addSection`/`hideSection` → `addBlock`(s) → `setFields` → `setMeasures` → `addImage` → **`addColor`(s) al final** (copian campos e imágenes) → `fillMissing` → `validate` → `exportPdf`. `apply` lo hace así.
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
| `addColor({code?, hex?, name?, mode?})` | `code` = código Inditex (`800`) **o** `hex` (elige el código más cercano y propone el nombre en inglés); `mode:"empty"` = color vacío (por defecto copia campos e imágenes del actual) | `{colors[], suggestion}` |
| `nearestColor({hex, n?})` | los n códigos Inditex más cercanos (con `nameEn`, `hex`, `distance`) | `{suggestions[]}` |
| `colors()` / `selectColor(id)` | | |
| `addImage({page, src, colors?})` | `page` = nombre de la hoja (`Diseño`, `Sketch`, `Fabric`…); `src` = data:URL de imagen o texto SVG (el CLI acepta rutas y URLs) | |
| `setMeasures({family?, unit?, sizes?, base?, points?, note?, clear?})` / `getMeasures()` / `measureTemplates()` | tabla de medidas; `family`: `tshirt|hoodie|bikinitop|bikinibottom|pants` (puntos con valor «TO CONFIRM»); cada punto `{name, tol, base, grade, values?}`: las tallas se calculan como base ± gradación por talla (`values` anula una talla) | `{measures}` |
| `fillMissing(texto?)` | rellena los campos obligatorios vacíos (por defecto «TO CONFIRM») | `{filled}` |
| `validate()` | — | `{complete, missing[]}` |
| `exportBackup()` / `mergeBackup(json)` | toda la biblioteca en un JSON / fusionar una copia sin pisar lo existente | `{filename,json,fichas}` / `{nuevas,yaExistian}` |
| `saveVersion()` | — | guarda la versión en el historial |
| `exportPdf({colors?, lang?, includeChanges?, merge?, pages?})` | `colors`: `"all"` (def.), `"first"` o `["pt-800"]`; `lang`: `es|en` (def. en); `merge:true` = un solo PDF con todos los colores | `{files:[{color,filename,bytes,base64}]}` |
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
- **Colores**: cada color tiene su propia hoja **y su propia mesa de imágenes**. `setField/setFields/addBlock/removeBlock/addImage` se aplican **a todos los colores** por defecto (`colors:["pt-800"]` o `"active"` para limitar). Al añadir un color nuevo se **copian** campos e imágenes del actual (por eso los colores van al final). Ids: `pt-<código>` salvo el primero (`base`); consúltalos con `colors()`.
- **Campos obligatorios**: Referencia, Departamento, Temporada y Fecha (Diseño) y «Referencia del tejido» (plantilla estándar) deben tener valor para exportar «completa»; `validate()` los lista. El PDF se genera igualmente, pero la interfaz avisaría.
- **Páginas vacías no salen** en el PDF.
- **Campos por bloque**: los trae la plantilla; `addBlock` devuelve su lista. En Trims: Botón (Tamaño, Acabado, Descripción, Color, Referencia), Cremallera (Carro, Teeth, Puller, Tape), Hilo (Código, Color, Acabado, Longitud de puntada), Otro (Descripción, Referencia, Color, Acabado, Medidas). Una plantilla puede cambiarlos.
- **Secciones estándar** (nombre interno → título en pantalla): Identificación→Diseño, Dibujo plano→Sketch, Tejido→Fabric, Forro→Lining, Hilos, Trims, Gráficos→Print / Embroidery, Confección→Interior. Se aceptan ambos nombres.
- **Idioma del PDF**: inglés por defecto; los textos que escribas se respetan tal cual.
- **Tiempo**: cada color añadido o cambiado cuesta ~1 s; un PDF de 2 colores ~5 s.

## Medidas (hoja «Medidas»)
Tabla de puntos de medida (ID, descripción, tolerancia, tallas, talla base resaltada) que sale como página del PDF tras las demás hojas. Editor en la herramienta: icono de regla de la cabecera. Cálculo: `talla = base + gradación × (posición − posición de la base)`; un valor escrito en una talla se respeta. Plantillas por familia (puntos sin valores).

## Importar desde la interfaz
Botón **{ }** en la pantalla de fichas: pega el JSON (o «Cargar .json»), añade las imágenes con el mismo nombre que usa el JSON (o usa URLs/data:URL) y «Crear ficha»; muestra el progreso paso a paso y ofrece el PDF. Enlace directo: `Ficha-tecnica-PullBear.html#spec=<JSON en base64url>&run=1`. Eventos para scripts: `pb:image-ready`, `pb:agent-progress`.

## Calidad y límites
- Imágenes: las de más de ~1,2 MB se guardan como JPEG/WebP (calidad .92, máx. 3200 px; los PNG con transparencia como WebP). Las subidas desde la interfaz admiten hasta 3200 px.
- Los textos del PDF solo admiten caracteres latinos (emoji y CJK salen como «?»).
- El PDF de varios colores usa el mismo número de versión en todas las páginas (la versión se guarda al terminar).
- `--preview` del CLI genera un PNG por página para revisarlas.

## Qué NO hace (todavía)
Anotaciones numeradas ligadas a bloques, dibujo de formas, edición de trazos SVG, cuadrículas de casillas, restaurar/compartir copias de seguridad. Para eso, usar la interfaz.

---

# 5. Novedades de la build 22-dic-e (respecto a la 22-dic-a)
Tabla de medidas · importación JSON · fusionar copias · imágenes comprimidas con evento «imagen lista» · colores por hex con código Inditex más cercano y nombre en inglés · mesa de imágenes por color (se copia al añadir color) · departamentos Swimwear/STWD/Otro · plantilla «Ficha completa» · versión única y PDF multicolor siempre en inglés (corregido un fallo: el segundo color salía a medias en español) · CLI: `check`, `--preview`, `backup`, `merge` · skill reescrita.

## Lo que ya existía y conviene saber
Pegar imágenes (Cmd+V) y arrastrar archivos sobre la mesa ya funcionan; el selector de archivos no es la única vía. Las hojas tienen identificador estable (`data-pgv`, p. ej. `sketch`, `denim`, `trims`) y la API las direcciona por nombre. Los diálogos de arranque recuerdan la respuesta (`?dep=<id>` fija el departamento). La hoja de cambios del PDF es opcional.

## Pendiente (propuesto, no hecho)
Modo «imagen grande» (una hoja de plano ocupando todo el ancho: hoy la imagen se limita a la zona izquierda de la hoja, ~65 % del ancho; hay que ampliar la casilla de la mesa) · Cotas dibujables sobre el sketch enlazadas a la tabla de medidas · vista de rejilla de todas las hojas y navegación con teclas · botón «Generar con Pixia» dentro de cada hoja · sketch con capas · rapport y posición con medidas HPS/CF como campos con lógica propia · un único almacén entre HTML distintos (limitación del navegador: usa siempre la misma URL/archivo y la copia de seguridad con «Fusionar»).

---

# Apéndice A — script `ficha_agent.py` (guardar junto al HTML)

Solo usa la biblioteca estándar de Python y Chrome/Chromium instalado.

```python
#!/usr/bin/env python3
"""Genera fichas técnicas Pull&Bear desde un JSON, sin tocar la interfaz.

  python3 ficha_agent.py describe                      # qué se puede hacer (JSON)
  python3 ficha_agent.py run spec.json --out salida/   # crea/edita la ficha y exporta los PDF
  python3 ficha_agent.py check spec.json               # valida el JSON sin abrir Chrome
  python3 ficha_agent.py backup --profile .fichas --out entrega/      # guarda TODA la biblioteca en un .json
  python3 ficha_agent.py merge copia.json --profile .fichas          # fusiona una copia (no pisa lo que ya hay)
  python3 ficha_agent.py eval "PBAgent.state()"        # una llamada suelta (JS)

Opciones: --preview (un PNG por página del PDF)  --html RUTA  (por defecto, el HTML que está junto a este script)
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
        try:
            self.cdp.js("window.pbStorage&&window.pbStorage.flush?window.pbStorage.flush().then(()=>1):1");time.sleep(1.2)
            self.cdp.call("Browser.close");self.p.wait(15)
        except Exception:pass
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


DEPS=["pacific-sra","prenda-exterior-sra","plana-sra","denim-sra","tricot-sra","circular-sra","complementos-sra","complementos-cro","denim-cro","circular-cro","plana-cro","tricot-cro","swimwear-sra","swimwear-cro","stwd-sra","stwd-cro","otro"]
KEYS={"department","project","open","colors","sections","blocks","fields","measures","images","requireComplete","saveVersion","fillMissing","export"}
def lint_spec(spec,base):
    """Errores que se pueden detectar sin abrir Chrome (para corregir rápido)."""
    e=[]
    for k in spec:
        if k not in KEYS:e.append("Clave desconocida «%s». Válidas: %s"%(k,", ".join(sorted(KEYS))))
    if spec.get("department") and spec["department"] not in DEPS:e.append("department «%s» no existe. Válidos: %s"%(spec["department"],", ".join(DEPS)))
    if not spec.get("open") and not (spec.get("project") or {}).get("model"):e.append("Falta project.model (referencia del producto) o «open».")
    for i,c in enumerate(spec.get("colors",[]) or []):
        if not (c.get("code") or c.get("hex")):e.append("colors[%d]: falta code (código Inditex) o hex"%i)
        if c.get("hex") and not re.match(r"^#[0-9a-fA-F]{6}$",c["hex"]):e.append("colors[%d].hex debe ser #RRGGBB"%i)
    for i,b in enumerate(spec.get("blocks",[]) or []):
        if not b.get("section"):e.append("blocks[%d]: falta section"%i)
        if b.get("trim") and b["trim"] not in ("Botón","Cremallera","Hilo","Otro"):e.append("blocks[%d].trim «%s»: usa Botón, Cremallera, Hilo u Otro"%(i,b["trim"]))
    for i,im in enumerate(spec.get("images",[]) or []):
        s=im.get("src","")
        if not im.get("page"):e.append("images[%d]: falta page (Diseño, Sketch, Fabric…)"%i)
        if not s:e.append("images[%d]: falta src"%i)
        elif not (s.startswith("data:") or s.lstrip().startswith("<svg") or re.match(r"https?://",s)):
            pth=s if os.path.isabs(s) else os.path.join(base,s)
            if not os.path.exists(pth):e.append("images[%d]: no existe el archivo %s"%(i,pth))
    m=spec.get("measures")
    if m and not (m.get("points") or m.get("family")):e.append("measures: pasa points[] o family (tshirt|hoodie|bikinitop|bikinibottom|pants)")
    ex=spec.get("export") or {}
    if ex.get("lang") and ex["lang"] not in ("es","en"):e.append("export.lang debe ser es o en")
    return e

def previews(b,files,outdir):
    """Convierte cada página de los PDF en PNG para revisarlas (a ojo o con visión)."""
    out=[];b.cdp.call("Emulation.setDeviceMetricsOverride",{"width":1300,"height":960,"deviceScaleFactor":1,"mobile":False})
    for f in files:
        n=int(b.cdp.js("(async()=>{var b=Uint8Array.from(atob(%s),c=>c.charCodeAt(0));return (await PDFLib.PDFDocument.load(b)).getPageCount()})()"%json.dumps(base64.b64encode(open(f["path"],"rb").read()).decode())))
        stem=os.path.splitext(os.path.basename(f["path"]))[0];f["pages"]=n;f["previews"]=[]
        for p in range(1,n+1):
            b.cdp.call("Page.navigate",{"url":"file://%s?p=%d#page=%d&zoom=page-fit&pagemode=none&toolbar=0"%(os.path.abspath(f["path"]),p,p)});time.sleep(2.2)
            png=b.cdp.call("Page.captureScreenshot",{"format":"png"})["result"]["data"]
            path=os.path.join(outdir,"%s-p%02d.png"%(stem,p));open(path,"wb").write(base64.b64decode(png));f["previews"].append(path)
    return out

def main():
    ap=argparse.ArgumentParser(description=__doc__,formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("cmd",choices=["describe","run","eval","check","backup","merge"]);ap.add_argument("arg",nargs="?")
    ap.add_argument("--html",default=os.path.join(HERE,"Ficha-tecnica-PullBear.html"))
    ap.add_argument("--out",default="salida");ap.add_argument("--profile");ap.add_argument("--show",action="store_true");ap.add_argument("--preview",action="store_true",help="guarda un PNG por página del PDF para revisarlas")
    a=ap.parse_args()
    if not os.path.exists(a.html):sys.exit("No existe la ficha: "+a.html+" (indica --html con la ruta de la ficha)")
    if a.cmd=="check":
        spec=json.load(open(a.arg,encoding="utf-8"));er=lint_spec(spec,os.path.dirname(os.path.abspath(a.arg)))
        print(json.dumps({"ok":not er,"errors":er},ensure_ascii=False,indent=1));sys.exit(1 if er else 0)
    b=Browser(a.html,a.profile,a.show)
    try:
        if a.cmd=="describe":
            print(b.cdp.js("JSON.stringify(PBAgent.describe(),null,1)"))
        elif a.cmd=="backup":
            r=json.loads(b.cdp.js("(async()=>JSON.stringify(await PBAgent.exportBackup()))()"))
            if not r.get("ok",True):sys.exit(r.get("error"))
            os.makedirs(a.out,exist_ok=True);path=os.path.join(a.out,r["filename"]);open(path,"w",encoding="utf-8").write(r["json"])
            print(json.dumps({"ok":True,"path":path,"fichas":r["fichas"],"bytes":r["bytes"]},ensure_ascii=False,indent=1))
        elif a.cmd=="merge":
            data=open(a.arg,encoding="utf-8").read()
            r=json.loads(b.cdp.js("(async()=>JSON.stringify(await PBAgent.mergeBackup(%s)))()"%json.dumps(data)));print(json.dumps(r,ensure_ascii=False,indent=1))
        elif a.cmd=="eval":
            print(b.cdp.js("(async()=>JSON.stringify(await (%s),null,1))()"%a.arg))
        else:
            spec=json.load(open(a.arg,encoding="utf-8"));er=lint_spec(spec,os.path.dirname(os.path.abspath(a.arg)))
            if er:print(json.dumps({"ok":False,"errors":er},ensure_ascii=False,indent=1));sys.exit(1)
            spec=inline_images(spec,os.path.dirname(os.path.abspath(a.arg)))
            r=json.loads(b.cdp.js("(async()=>JSON.stringify(await PBAgent.apply(%s)))()"%json.dumps(spec)))
            files=r.pop("files",None) or []
            os.makedirs(a.out,exist_ok=True)
            for f in files:
                path=os.path.join(a.out,f["filename"]);open(path,"wb").write(base64.b64decode(f["base64"]));f["path"]=path;f.pop("base64")
            r["files"]=files
            if a.preview and files:previews(b,files,a.out)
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
- importar una ficha completa desde JSON (portal): cabecera, colores, campos, medidas e imágenes en un paso
- hoja de medidas: tabla de puntos de medida con tallas, base y gradación (editor, PDF y API)

# Apéndice C — esquema del `spec.json`

```json
{
 "$schema": "http://json-schema.org/draft-07/schema#",
 "title": "Especificación de una ficha técnica Pull&Bear (agent/ficha_agent.py run / PBAgent.apply)",
 "type": "object",
 "properties": {
  "department": {
   "type": "string",
   "enum": [
    "pacific-sra",
    "prenda-exterior-sra",
    "plana-sra",
    "denim-sra",
    "tricot-sra",
    "circular-sra",
    "complementos-sra",
    "complementos-cro",
    "denim-cro",
    "circular-cro",
    "plana-cro",
    "tricot-cro",
    "swimwear-sra",
    "swimwear-cro",
    "stwd-sra",
    "stwd-cro",
    "otro"
   ],
   "description": "Filtra las plantillas disponibles"
  },
  "project": {
   "type": "object",
   "required": [
    "model"
   ],
   "properties": {
    "model": {
     "type": "string"
    },
    "style": {
     "type": "string"
    },
    "season": {
     "type": "string"
    },
    "supplier": {
     "type": "string"
    },
    "template": {
     "type": "string",
     "description": "Nombre o id de plantilla; vacío = Estándar"
    }
   }
  },
  "open": {
   "type": "string",
   "description": "Abre una ficha existente (id o nombre) en lugar de crearla (requiere --profile)"
  },
  "colors": {
   "type": "array",
   "items": {
    "type": "object",
    "required": [],
    "properties": {
     "code": {
      "type": "string",
      "description": "Código Inditex, p. ej. 800"
     },
     "name": {
      "type": "string"
     },
     "hex": {
      "type": "string",
      "pattern": "^#[0-9a-fA-F]{6}$"
     },
     "mode": {
      "enum": [
       "copy",
       "empty"
      ],
      "description": "copy (por defecto) copia campos e imágenes del color actual"
     }
    },
    "description": "Usa code (código Inditex) o hex (se elige el código más cercano y se propone el nombre en inglés)"
   }
  },
  "sections": {
   "type": "array",
   "items": {
    "type": "object",
    "required": [
     "name"
    ],
    "properties": {
     "name": {
      "type": "string"
     },
     "fields": {
      "type": "array",
      "items": {
       "type": "string"
      }
     },
     "hide": {
      "type": "boolean"
     },
     "show": {
      "type": "boolean"
     }
    }
   }
  },
  "blocks": {
   "type": "array",
   "items": {
    "type": "object",
    "required": [
     "section"
    ],
    "properties": {
     "section": {
      "type": "string"
     },
     "trim": {
      "enum": [
       "Botón",
       "Cremallera",
       "Hilo",
       "Otro"
      ]
     },
     "name": {
      "type": "string"
     },
     "fields": {
      "type": "object",
      "additionalProperties": {
       "$ref": "#/definitions/valor"
      }
     },
     "colors": {}
    }
   }
  },
  "fields": {
   "type": "object",
   "description": "{Sección:{Bloque:{Campo: valor}}}",
   "additionalProperties": {
    "type": "object",
    "additionalProperties": {
     "type": "object",
     "additionalProperties": {
      "$ref": "#/definitions/valor"
     }
    }
   }
  },
  "images": {
   "type": "array",
   "items": {
    "type": "object",
    "required": [
     "page",
     "src"
    ],
    "properties": {
     "page": {
      "type": "string",
      "description": "Hoja: Diseño, Sketch, Fabric, Lining, Trims…"
     },
     "src": {
      "type": "string",
      "description": "Ruta local, URL, data:URL o texto SVG"
     }
    }
   }
  },
  "requireComplete": {
   "type": "boolean",
   "description": "Falla si faltan campos obligatorios"
  },
  "saveVersion": {
   "type": "boolean"
  },
  "export": {
   "type": "object",
   "properties": {
    "colors": {
     "anyOf": [
      {
       "const": "all"
      },
      {
       "type": "array",
       "items": {
        "type": "string"
       }
      }
     ]
    },
    "lang": {
     "enum": [
      "es",
      "en"
     ]
    },
    "includeChanges": {
     "type": "boolean"
    },
    "merge": {
     "type": "boolean"
    },
    "pages": {
     "type": "array",
     "items": {
      "type": "string"
     }
    }
   }
  },
  "measures": {
   "type": "object",
   "description": "Tabla de medidas (sale como página «Medidas»)",
   "properties": {
    "family": {
     "enum": [
      "tshirt",
      "hoodie",
      "bikinitop",
      "bikinibottom",
      "pants"
     ],
     "description": "Carga los puntos de la familia con valores TO CONFIRM"
    },
    "unit": {
     "enum": [
      "cm",
      "in"
     ]
    },
    "sizes": {
     "type": "array",
     "items": {
      "type": "string"
     }
    },
    "base": {
     "type": "string",
     "description": "Talla base (debe estar en sizes)"
    },
    "note": {
     "type": "string"
    },
    "points": {
     "type": "array",
     "items": {
      "type": "object",
      "required": [
       "name"
      ],
      "properties": {
       "id": {
        "type": "string"
       },
       "name": {
        "type": "string"
       },
       "tol": {
        "type": "string"
       },
       "base": {
        "type": "string",
        "description": "Valor en la talla base (número o TO CONFIRM)"
       },
       "grade": {
        "type": "string",
        "description": "Lo que suma/resta cada talla"
       },
       "values": {
        "type": "object",
        "description": "Valores manuales por talla (anulan el cálculo)"
       }
      }
     }
    }
   }
  },
  "fillMissing": {
   "anyOf": [
    {
     "type": "boolean"
    },
    {
     "type": "string"
    }
   ],
   "description": "Rellena los campos obligatorios vacíos (por defecto con TO CONFIRM)"
  }
 },
 "definitions": {
  "valor": {
   "anyOf": [
    {
     "type": [
      "string",
      "number"
     ]
    },
    {
     "type": "object",
     "properties": {
      "value": {
       "type": [
        "string",
        "number"
       ]
      },
      "status": {
       "enum": [
        "pending",
        "approved",
        "rejected",
        "none"
       ]
      }
     }
    }
   ]
  }
 }
}
```

# Apéndice D — ejemplo completo

Necesita `imagen-ejemplo.png` (cualquier PNG) junto al JSON; si no tienes una, quita el bloque `images`.

```json
{
 "department": "swimwear-sra",
 "project": {
  "model": "TOP BIKINI EJEMPLO",
  "season": "TO CONFIRM",
  "supplier": "TO CONFIRM",
  "template": "Ficha completa"
 },
 "fields": {
  "Tejido": {
   "Fabric": {
    "Referencia del tejido": "TO CONFIRM",
    "Composición": "TO CONFIRM"
   }
  },
  "Gráficos": {
   "Print": {
    "Técnica": "Screen print",
    "Colores del estampado": "2 colors"
   }
  }
 },
 "blocks": [
  {
   "section": "Trims",
   "trim": "Cremallera",
   "name": "Zip",
   "fields": {
    "Cantidad": "1"
   }
  }
 ],
 "measures": {
  "family": "bikinitop",
  "unit": "cm",
  "sizes": [
   "XS",
   "S",
   "M",
   "L"
  ],
  "base": "S",
  "points": [
   {
    "name": "Triangle height (side)",
    "tol": "±1",
    "base": "16",
    "grade": "0.8"
   },
   {
    "name": "Neck tie length",
    "tol": "±1",
    "base": "TO CONFIRM"
   }
  ]
 },
 "images": [
  {
   "page": "Sketch",
   "src": "imagen-ejemplo.png"
  }
 ],
 "colors": [
  {
   "hex": "#1f3a5f"
  },
  {
   "code": "250"
  }
 ],
 "fillMissing": "TO CONFIRM",
 "export": {
  "colors": "all",
  "lang": "en",
  "merge": true
 }
}
```

# Apéndice E — skill del agente (Claude / ChatGPT)

# Ficha técnica Pull&Bear — skill del agente

Objetivo: una ficha **correcta en contenido** (nada inventado), **nítida** (imágenes a resolución alta, sin reducir) y **rápida** (un solo paso de montaje, sin simular clics). Una ficha = **una prenda**.

## 0. Antes de empezar (pide solo lo que falte)
Brief mínimo: **prenda y referencia/modelo**, **colores** (nombre/hex o código Inditex), **departamento** (si no lo dicen: `otro`), qué **hojas** llevan imagen (Diseño, Sketch, Fabric, Trims, Print…), si hay **medidas** (y si el usuario las autoriza).
- Conjunto (top + bottom): **una ficha por prenda**; encadena la biblioteca (ver §5).
- Plantilla por defecto: **«Ficha completa»** (Sketch «Descripción / medidas», Trims con Tipo/Referencia/Medida/Cantidad/Proveedor, Print con Rapport y Colores del estampado). Si el departamento tiene plantilla propia (p. ej. «1º TRICOT» en Tricot SRA), úsala solo si lo piden.
- Departamentos: pacific-sra, prenda-exterior-sra, plana-sra, denim-sra, tricot-sra, circular-sra, complementos-sra, complementos-cro, denim-cro, circular-cro, plana-cro, tricot-cro, **swimwear-sra/cro, stwd-sra/cro, otro**.

## 1. Pixia (generar las imágenes)
Ajustes **siempre**: **Resolution 4K** (el 1K sale borroso en el PDF), modelo **NANO BANANA 3**, aspecto **3:2**.
- **Lanza varios prompts seguidos sin esperar a cada imagen** (borrar con ×, escribir, Enter). Después descarga todas.
- Las descargas a 4K tardan **20–30 s** en aparecer en Descargas: **espera y lista la carpeta antes de repetir un clic** (si no, se duplican).
- No pidas permiso para descargar imágenes de Pixia si la petición ya lo implica.
- Con el navegador integrado **no se pueden subir fotos de referencia** a Pixia: genera desde una **descripción muy detallada** y pide al usuario una vía para adjuntar referencias si hacen falta.
- Prompts que funcionan:
  - **Plano**: «dibujo en plano», contorno negro sobre blanco, **delantero a la izquierda y espalda a la derecha**.
  - **Tejido**: foto de tejido con **una esquina doblada**.
  - **Trims**: **flat-lay** con fondo **#F1F2F7**.
  - **Gráficos**: arte plano de **2 colores**.
- **Recorta los planos al contenido** antes de acotar y **no los reduzcas** (mantén 2400–3200 px). Fotos y tejidos: **JPEG q88–90 a ~2400 px**.

## 2. Montaje (un solo paso)
Escribe un `spec.json` (formato en `agent/spec.schema.json`; ejemplo en `agent/examples/ejemplo-top-bikini.json`) y ejecútalo:
```
python3 agent/ficha_agent.py check  spec.json                       # valida sin abrir Chrome
python3 agent/ficha_agent.py run    spec.json --out salida/ --profile .fichas --preview
```
Alternativas equivalentes: botón **{ }** «Importar ficha desde JSON» de la pantalla de fichas (pega el JSON, añade las imágenes con el mismo nombre) o `Ficha-tecnica-PullBear.html#spec=<base64url>&run=1`.
- **Orden de la herramienta** (lo hace `apply` solo): contenido → imágenes → **colores al final** (cada color nuevo copia campos e imágenes del primero). No hagas lo contrario.
- La herramienta **espera a cada imagen** (evento `pb:image-ready`) y **comprime** (JPEG/WebP, máx. 3200 px). No hace falta que reduzcas nada.
- Colores: `{"hex":"#1f3a5f"}` elige el **código Inditex más cercano** y propone el **nombre en inglés**; o `{"code":"800"}`. Ficha **en inglés** (`export.lang:"en"`).
- Cabecera: temporada, proveedor, composición, Pantone y gramaje → **«TO CONFIRM»** (`"fillMissing":"TO CONFIRM"` rellena los obligatorios vacíos sin lanzar el aviso).
- PDF: por defecto exporta **el PDF del primer color** (`export.colors:"first"`); usa `"all"` + `"merge":true` solo si lo piden.

## 3. Contenido y criterio
- **Inventa solo lo que el usuario autorice** (p. ej. medidas) y márcalo **«TO CONFIRM»**. Todo lo demás (temporada, proveedor, composición, Pantone, gramaje, referencias) va **«TO CONFIRM»**.
- **Medidas**: `measures:{family:"tshirt|hoodie|bikinitop|bikinibottom|pants", unit:"cm", sizes:[…], base:"M", points:[{name,tol,base,grade}]}`. Sin autorización: deja los puntos de la familia con base «TO CONFIRM». Con autorización: valor de la talla base + gradación; las demás tallas se calculan.
- Solo caracteres latinos en los textos (el PDF sustituye emoji/CJK por «?»).
- Nada de datos de otra prenda ni «de ejemplo».

## 4. Verificación (obligatoria)
`--preview` guarda **un PNG por página** del PDF. **Mira cada página** (miniatura) antes de entregar y comprueba:
imagen nítida y completa · nada cortado · textos legibles en inglés · «TO CONFIRM» donde corresponde · página de Medidas con la tabla · número de páginas esperado (las hojas vacías no salen) · mismo número de versión en todas las páginas.
Si algo no cuadra: corrige el spec y repite (el informe trae `error` y `hint` con las opciones válidas; no adivines nombres).

## 5. Entrega
- **Biblioteca única**: usa siempre el **mismo `--profile`** para todas las fichas. Al terminar: `python3 agent/ficha_agent.py backup --profile .fichas --out entrega/` → **un único `Fichas-tecnicas-copia-AAAA-MM-DD.json`**. Recuerda al usuario **guardarlo sobre la copia anterior en la misma carpeta**.
- Para encadenar (p. ej. top → bottom): `python3 agent/ficha_agent.py merge copia.json --profile .fichas` (**fusiona**, no pisa).
- En el navegador del usuario: «Copia de seguridad → Restaurar copia → **Fusionar**» (no «Sustituir todo»).

## 6. Estado y límites
- Si pasa **un minuto sin novedades**, da un mensaje corto de estado.
- Si no puedes ejecutar Chrome/Python: entrega el `spec.json`, las imágenes y la orden exacta; **no finjas** haber generado el PDF.
- Fallos conocidos: ver `docs/AGENTE-API.md` (§Límites).

## Checklist de entrega
- [ ] Una ficha por prenda; referencia correcta.
- [ ] Pixia en 4K / NANO BANANA 3 / 3:2; planos recortados, sin reducir (2400–3200 px); fotos JPEG q88–90 ~2400 px.
- [ ] Descargas listadas (sin duplicados).
- [ ] `check` sin errores; `run` con `ok:true` y `validation.complete:true`.
- [ ] Ficha en inglés; colores por código Inditex más cercano con nombre en inglés; imágenes en todos los colores.
- [ ] Nada inventado salvo lo autorizado; todo lo demás «TO CONFIRM».
- [ ] Medidas: familia correcta, talla base, tolerancias; autorizadas o «TO CONFIRM».
- [ ] Revisadas **todas** las páginas del PDF (previews).
- [ ] Biblioteca única `.json` generada y recordado guardarla sobre la anterior.
- [ ] Mensaje final: qué se creó, qué queda «TO CONFIRM», qué se necesita del usuario.
