---
name: ficha-tecnica
description: Crea fichas técnicas Pull&Bear completas de forma autónoma (assets en Pixia + montaje en la herramienta HTML + medidas + PDF + biblioteca). Úsala cuando te pidan generar, rellenar, corregir o entregar una ficha técnica de prenda (camiseta, sudadera, bikini top/bottom, pantalón…). No sirve para modificar el código de la herramienta.
---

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
