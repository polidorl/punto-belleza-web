# Checklist QA de 5 Minutos · Punto Belleza

Guía práctica para validar **catálogo, precios en divisas, pagos locales, checkout por WhatsApp y legibilidad** en [index.html](./index.html) antes de publicar o compartir la página.

---

## 0. Preparación rápida (30 segundos)
- [ ] Abrir la página en **Brave / Chrome** y pulsar **`Ctrl + 0`** para asegurar el zoom al **`100%`**.
- [ ] Abrir la consola del navegador (`F12` → pestaña **Console**) y confirmar que **no haya errores en rojo**.
- [ ] Probar en **Escritorio (`1280px`)** y en **Móvil (`375px` o tu celular real)**.

---

## 1. Módulo de Catálogo, Filtros y Ficha Rápida
- [ ] Se muestran los **10 productos** con su foto real (y la píldora marca `10 productos`).
- [ ] Al tocar **Zona 01 (Skincare)**, **Zona 02 (Capilar)** o **Zona 03 (Maquillaje)** filtra correctamente y muestra el nombre de la zona junto al contador.
- [ ] En **móvil (`375px`)**, al tocar una Zona o un chip de activo, la pantalla **desplaza suavemente hacia los productos filtrados**.
- [ ] Al hacer clic en el gráfico **Donut 80/20** (`80%` / `20%` / `Mostrar todo`), los productos y el contador se actualizan.
- [ ] Probar al menos 2 **chips de activos populares** (`Niacinamida`, `SPF 50+`, `Romero`) y el buscador manual; pulsar **"Ver todas las zonas"** restaura los `10 productos`.
- [ ] Tocar **"Ver activo y uso →"** (o la foto/título) en un producto abre el modal con *Ideal para*, *Uso AM/PM*, *Cómo usarlo* y *Combina mejor con*.
- [ ] El modal cierra correctamente con la **`X`**, haciendo clic fuera y con la tecla **`Escape`**.

---

## 2. Precios en Divisas (`$`) y Cálculos del Carrito
- [ ] Agregar **1 producto físico** (ej. *Serum Niacinamida* `$11`) + **1 info-producto PRIMER Digital** (ej. *Manual* `$5`): el contador del navbar marca **`2`** y el total estimado marca **`$16.00`**.
- [ ] Pulsar **`+`** en un ítem actualiza al instante su subtotal, el contador y el total estimado (sin `NaN`).
- [ ] Pulsar **`−`** hasta llegar a `0` elimina ese ítem del carrito.
- [ ] Pulsar **"Vaciar pedido"** deja el carrito en `$0.00`, oculta el formulario de entrega/pago y deshabilita el botón de WhatsApp.

---

## 3. Pagos Locales, Entrega y Persistencia (`localStorage`)
- [ ] Confirmar coherencia de métodos de pago (**Pago Móvil, Transferencia, Zelle, Binance Pay, Divisas en efectivo** + aviso **Pronto con Cashea**) en:
  - [ ] Franja de Confianza (debajo del Hero)
  - [ ] Preguntas Frecuentes (`#faq`) y Footer
  - [ ] Selector dentro del Carrito (confirmando que *Cashea* aparece solo como aviso **PRONTO**)
- [ ] Agregar 2 productos, elegir **`Delivery en Caracas`**, seleccionar **`Transferencia`** y escribir una referencia (ej. `María · Chacaíto`).
- [ ] **Recargar la página (`F5`)** y volver a abrir el carrito: los productos, cantidades, entrega, pago y referencia deben seguir guardados.

---

## 4. Checkout y Puntos de Salida por WhatsApp (`+58 412-7889545`)
- [ ] Desde el carrito con productos, pulsar **"Finalizar Pedido por WhatsApp"**:
  - [ ] Abre el chat de **`+58 412-7889545`** (`wa.me/584127889545`).
  - [ ] El mensaje llega completo con: productos, cantidades, subtotales, **Total estimado**, modalidad de entrega, método de pago y referencia (con acentos y saltos de línea limpios).
- [ ] Verificar apertura correcta hacia `+58 412-7889545` desde:
  - [ ] Botón flotante verde (**Asesoría WhatsApp**)
  - [ ] Modal de producto (**Consultar por WhatsApp**)
  - [ ] Diagnóstico **Consulta Rápida PRIMER** (tras completar los 3 pasos)
  - [ ] Sección **Visítanos** (**Agendar / Retirar** y **Abrir Google Maps**)
  - [ ] Sección **FAQ** (**Consultar por WhatsApp**) y enlace del **Footer**

---

## 5. Visítanos, FAQ y Legibilidad Visual (`375px` y `1280px`)
- [ ] En **Visítanos**, alternar entre **Taquilla Express**, **Tienda Experiencia** y **Asesoría & Equipo** (incluyendo las 4 miniaturas de uniformes): todas las fotos cargan sin errores.
- [ ] En **Preguntas Frecuentes (`#faq`)**, abrir y cerrar al menos 2 preguntas del acordeón.
- [ ] En **móvil (`375px`)**, comprobar que no haya scroll horizontal, que todos los textos sean nítidos y que el botón flotante de WhatsApp no tape el texto del footer ni el botón de finalizar pedido cuando el carrito está abierto.

---

## Nota opcional antes de subir a producción (Hosting / Vercel / Netlify)
- En la auditoría técnica se verificó que las **16 imágenes locales existen**, pero las fotos de espacios y uniformes (`taquilla-kiosko.jpeg`, `tienda-principal.jpeg` y uniformes) pesan entre **1.7 MB y 2.6 MB** cada una. Comprimirlas (o exportar copias optimizadas en el mismo nombre) antes de publicar reducirá notablemente el tiempo de carga en datos móviles.
