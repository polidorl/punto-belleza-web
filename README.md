# PUNTO BELLEZA · Landing & Catálogo Web

> **“Conectando la Ciencia con tu Piel y tu Bolsillo.”**

Sitio web estático, rápido y *mobile-first* para **Punto Belleza** (Caracas, Venezuela): cosmética accesible curada por concentración real de ingredientes activos bajo la **Regla 80/20** (80% esenciales de alta rotación · 20% innovación y tendencia), con diagnóstico educativo **PRIMER** y cierre de ventas directo por **WhatsApp**.

---

## Qué incluye

- **Hero Editorial y Franja de Confianza:** propuesta de valor, pagos locales (*Pago Móvil, Transferencia, Zelle, Binance Pay, divisas* + aviso *Pronto con Cashea*), entregas en Caracas y envíos nacionales.
- **El Concepto:** pilares *QUÉ* (Skincare, Capilar, Maquillaje) y *CÓMO* (educación + curaduría por activos + experiencia híbrida).
- **Catálogo Inteligente (Regla 80/20):** 30 productos iniciales (`10 Skincare · 10 Capilar · 10 Maquillaje`) con gráfico donut 80/20 interactivo, zonas, subcategorías, búsqueda por activo, chips rápidos, ordenamiento, paginación progresiva y modal de ficha detallada con selector de tonos/variantes.
- **PRIMER Digital:** lead magnet con descarga/impresión inmediata de la *Guía Express de Etiquetas* (`assets/guias/guia-express-etiquetas-punto-belleza.html`), 3 info-productos low-ticket y cápsulas educativas.
- **Consulta Rápida PRIMER:** diagnóstico guiado de 3 pasos con recomendación de activos, productos sugeridos y envío directo a WhatsApp.
- **Visítanos (Taquilla & Tienda):** visor interactivo de *Taquilla Express (Chacaíto)*, *Tienda Experiencia* y *Asesoría & Equipo* (galería de uniformes), con respaldo SVG automático y vista previa de fotos locales.
- **Identidad & Empaque:** comparador de 4 opciones de bolsas (S/M/L + Tote Bag) y descargas listas para imprenta (troqueles vectoriales 1:1 y sticker sello de seguridad QR).
- **Preguntas Frecuentes & Carrito Deslizable:** carrito persistente en `localStorage` con modalidad de entrega, método de pago y resumen formateado para cerrar el pedido vía `wa.me`.

---

## Stack e Identidad Visual

- **Tecnología:** HTML5 semántico + Tailwind CSS (vía CDN) + JavaScript ES6+ puro. Sin frameworks ni proceso de compilación (*zero-build*).
- **Tipografías:** `Playfair Display` (títulos) y `Plus Jakarta Sans` (interfaz y cuerpo).
- **Paleta oficial (contraste WCAG AA):**

| Rol | Nombre | Hex |
| --- | --- | --- |
| Acentos y etiquetas 80% | Primary Yellow | `#E6F500` |
| Botones CTA y estados activos | Primary Magenta Fuchsia | `#DE0085` |
| Fondos oscuros, headers y footer | Deep Wine Burgundy | `#9E005F` |
| Títulos sobre fondo vino | Champagne Gold | `#E5C185` |
| Fondo base editorial | Cream | `#FDFBF7` |

---

## Estructura del Proyecto

```text
punto-belleza-web/
├── index.html                        # Aplicación principal (landing, catálogo, PRIMER y carrito)
├── QA-CHECKLIST.md                   # Checklist de verificación rápida (5 min) antes de publicar
├── GEMINI.md                         # Reglas de marca y arquitectura del proyecto
└── assets/
    ├── data/
    │   ├── catalogo.js               # Base de datos del catálogo (30 productos, escalable a 120+)
    │   ├── plantilla-catalogo.csv    # Plantilla pública para Google Sheets (Catalogo_Web)
    │   └── inventario-interno-google-sheets.csv  # Control interno (costos/márgenes: mantener privado)
    ├── guias/
    │   └── guia-express-etiquetas-punto-belleza.html  # Lead magnet gratuito (PDF desde navegador)
    ├── imagenes/
    │   ├── marca/                    # Favicon, isotipos e imagotipos SVG
    │   ├── productos/                # Fotos de productos (sk-*.jpg, cap-*.jpg, maq-*.jpg)
    │   ├── taquilla-kiosko.jpeg      # Proyección Taquilla Express Chacaíto
    │   ├── tienda-principal.jpeg     # Proyección Tienda Experiencia
    │   ├── uniformes-*.jpeg          # Línea de uniformes del equipo (opciones 1, 2 y 3)
    │   └── bolsa*.jpg                # Lookbook y opciones de empaques
    ├── imprenta/                     # Troqueles Bolsa M (1:1 en SVG/PDF) y Sticker Sello QR A4
    └── docs/                         # Guías operativas y PDFs de proyección de marca
```

---

## Guía Rápida de Edición

- **Agregar o editar productos, precios, stock o tonos:** edita [`assets/data/catalogo.js`](./assets/data/catalogo.js). Cambia `inStock: false` para marcar un producto como agotado sin eliminarlo.
- **Actualizar fotos de productos:** guarda la imagen en `./assets/imagenes/productos/` respetando el `id` del producto (ej. `sk-1.jpg`, `cap-1.jpg`, `maq-1.jpg`). Si falta alguna foto, la web muestra un respaldo SVG de marca automáticamente.
- **Cambiar número de WhatsApp o enlace de Google Maps:** edita las constantes `WHATSAPP_NUMBER` y `GOOGLE_MAPS_URL` al inicio del bloque `<script>` en [`index.html`](./index.html).
- **Activar, desactivar o cambiar la contraseña de acceso:** edita `window.PB_ACCESS_CONFIG` dentro de `<head>` en [`index.html`](./index.html). Cambia `enabled: false` para abrir la web al público sin contraseña, o actualiza `passwordHash` con el SHA-256 de una nueva clave.
- **Gestión de inventario en Google Sheets:** sigue los pasos de [`assets/docs/GUIA-INVENTARIO-SHEETS.md`](./assets/docs/GUIA-INVENTARIO-SHEETS.md).

---

## Vista Previa Local

No requiere instalar dependencias. Puedes abrir `index.html` directamente en tu navegador o levantar un servidor local para probar rutas relativas y descargas tal como en producción:

```bash
python3 -m http.server 8000
```

Luego abre `http://localhost:8000` y valida en `375px` (móvil) y `1280px` (escritorio) usando [`QA-CHECKLIST.md`](./QA-CHECKLIST.md).

---

## Publicación (GitHub Pages o Vercel)

> **Aviso antes de subir a un repositorio público:** el archivo `assets/data/inventario-interno-google-sheets.csv` contiene columnas de costos, márgenes y lotes internos. Si tu repositorio en GitHub será **público**, exclúyelo con `.gitignore` (o muévelo fuera del repositorio) antes de hacer `git push`.

### GitHub Pages
1. Sube el repositorio a GitHub.
2. Ve a **Settings → Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
4. Guarda y espera 1–2 minutos a que GitHub genere la URL pública.

### Vercel
1. En Vercel, haz clic en **Add New → Project** e importa el repositorio de GitHub.
2. En configuración del proyecto deja **Framework Preset: `Other`**, sin *Build Command* y **Output Directory** vacío (raíz).
3. Haz clic en **Deploy**. Cada `git push` a `main` actualizará el sitio automáticamente.
