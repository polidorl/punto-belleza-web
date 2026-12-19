# Guía Rápida: Control de Inventario Punto Belleza con Google Sheets

Esta guía te permite llevar todo tu inventario (30 → 120 productos) en **un solo archivo de Google Sheets** separado en dos pestañas: una **pública** (que alimenta la página web) y una **privada** (donde controlas unidades, tonos, costos y vencimientos).

---

## Paso 1 · Crea tu archivo maestro en Google Sheets (2 pestañas)

1. Abre Google Sheets y crea una hoja nueva llamada **`Punto Belleza - Inventario Maestro`**.
2. **Pestaña 1 — `Catalogo_Web` (datos públicos para la web):**
   - Ve a **Archivo → Importar → Subir** y carga `assets/data/plantilla-catalogo.csv`.
   - Elige **Reemplazar hoja actual** y renombra la pestaña como `Catalogo_Web`.
   - Aquí solo están los datos visibles al público (`id`, `name`, `zone`, `subcategory`, `ratio`, `active`, `price`, `inStock`, `variants`, `img`). **Nunca pongas costos ni márgenes en esta pestaña.**
3. **Pestaña 2 — `Inventario_Interno` (privada · solo tu equipo):**
   - Crea una segunda pestaña (`+`) llamada `Inventario_Interno`.
   - Ve a **Archivo → Importar → Subir** y carga `assets/data/inventario-interno-google-sheets.csv` eligiendo **Reemplazar hoja actual**.
   - Incluye las 41 referencias físicas (separadas por tono/variante), con fórmulas automáticas de:
     - `margen_usd` y `margen_pct` (ajusta tus costos reales en `costo_usd`).
     - `alerta_stock`: cambia automáticamente entre **`OK`**, **`REPONER`** (cuando `stock_actual <= stock_minimo`) y **`AGOTADO`** (cuando `stock_actual = 0`).
   - *Tip visual:* Selecciona la columna `alerta_stock` → **Formato → Formato condicional** para pintar `AGOTADO` en rojo, `REPONER` en amarillo y `OK` en verde.

---

## Paso 2 · Publica SOLO la pestaña `Catalogo_Web` como CSV

1. En Google Sheets ve a **Archivo → Compartir → Publicar en la web**.
2. En el primer menú desplegable cambia *Todo el documento* por **`Catalogo_Web`** (así `Inventario_Interno` permanece **100% privada**).
3. En el segundo menú elige **Valores separados por comas (.csv)**.
4. Haz clic en **Publicar** y copia el enlace que genera Google Sheets.

> **Importante sobre privacidad:** No publiques *Todo el documento*. Publicar únicamente `Catalogo_Web` garantiza que nadie externo pueda ver tus costos, márgenes ni unidades exactas.

---

## Paso 3 · Conecta el enlace a tu página web

1. Una vez activada la sincronización en `index.html`, pega ese enlace dentro de la constante `GOOGLE_SHEETS_CSV_URL` al inicio del bloque `<script>`.
2. Cada vez que cambies un **precio**, agregues un **producto nuevo**, ajustes **tonos disponibles** (`variants`, separados por `|`) o cambies `inStock` a `false` en `Catalogo_Web`, tu página web se actualizará automáticamente en pocos minutos.
3. Si en algún momento no hay conexión a Google Sheets, la web seguirá funcionando al instante usando `assets/data/catalogo.js` como respaldo local.

---

## Rutina operativa recomendada (Taquilla Chacaíto + WhatsApp)

- **Al cerrar cada venta por WhatsApp o Taquilla:** Descuenta el número en `stock_actual` en `Inventario_Interno` apenas se confirme el pago.
- **Si un producto o tono llega a `0`:**
  - Si es producto único → cambia `inStock` a `false` en `Catalogo_Web`.
  - Si es maquillaje con varios tonos → quita solo el tono agotado en la columna `variants` de `Catalogo_Web` (o pon `inStock = false` si se agotaron todos los tonos).
- **Conteo semanal rápido (10 min):** Lunes Skincare · Miércoles Capilar · Viernes Maquillaje.
- **Rotación FEFO:** Ordena `Inventario_Interno` por `vencimiento_lote` una vez al mes para impulsar con promos cualquier lote a menos de 4 meses de vencer.
