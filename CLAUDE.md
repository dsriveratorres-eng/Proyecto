# Puerta Abierta: instrucciones para Claude Code

Sitio estático de Puerta Abierta (páginas para negocios chicos en Chile) y sus demos. Sin servidor, sin build, sin dependencias en producción. Todo el texto visible está en español de Chile.

## Estructura

```
index.html          Página de venta (marcado). Carga assets/sitio.css y assets/sitio.js.
assets/sitio.css    Estilos de la página.
assets/sitio.js     Packs, extras, cotizador, demos, términos y letrero animado.
demos/dulce.html    Demo Pack Emprende (pastelería por encargo).
demos/cocina.html   Demo Pack Pedidos (sanguchería). Solo se muestra la carta: el administrador y la caja
                    que siguen en el archivo son del Pack Restaurante (oculto) y no son alcanzables.
demos/silla.html    Demo Pack Agenda (barbería).
demos/oficio.html   Demo Pack Abre (taller). Su pack está oculto, así que la demo no aparece.
demos/caja.html     Pack Caja: el POS completo. Un solo archivo, funciona con doble clic y sin servidor.
tests/prueba.mjs    Prueba automática en Chrome (escritorio y celular).
docs/               Fuentes de cifras tributarias y comerciales, y pendientes.
```

## Reglas del negocio (no cambiarlas sin que Derek lo pida)

- Packs visibles y precios (pago único): Página Base $69.000, Pack Emprende $99.000 (40 productos, 1 ronda), Pack Pedidos $129.000 (60 productos), Pack Agenda $149.000 (15 servicios, 6 profesionales), Pack Caja $149.000.
- Packs ocultos (`estado: 'oculto'` en `PACKS` de `assets/sitio.js`): Abre $109.000, Reservas $149.000, Restaurante $199.000, Reservas Pro $249.000 + $39.000/mes. Para mostrarlos, cambiar a `'activo'` (aparece y se cotiza) o `'espera'`.
- Extras: carga de productos $19.000 por 20, correo con dominio $25.000, redacción $35.000, entrega exprés $39.000 (24 horas hábiles).
- Mantención opcional: Básica $15.000/mes (2 cambios), Crecimiento $25.000/mes (6 cambios y reporte).
- Cambios después de publicar: $9.900 cada uno o cinco por $39.000.
- Pago: 100% por transferencia antes de publicar. Plazo: 48 horas hábiles desde el pago y el material completo.
- Dominio .cl: $9.990 al año, pagado a NIC Chile, a nombre del cliente.
- No se promete: soporte permanente, garantía de ventas, reembolso, retracto, boleta o factura, ficha de Google, WhatsApp Business ni asesoría legal o tributaria.
- No mencionar IVA, SpA ni RUT en la página de venta.
- La comparativa usa precios publicados por cada proveedor, con su fuente y fecha. Si se actualiza, buscar la fuente de nuevo.

## Reglas técnicas

- Los datos que escribe el usuario se muestran con `textContent` o con la función `esc()`. Nunca con `innerHTML` sin escapar.
- No agregar librerías ni CDN nuevos. Los gráficos del POS son SVG propios y el Excel se arma sin librerías.
- El POS (`demos/caja.html`) es un solo archivo a propósito: se entrega e instala copiándolo. No separarlo.
- La impresión del POS (bloque `@media print`, `paint()`, `escpos()`, `sendUsb/sendSerial/sendBle`) está probada en una impresora térmica real. No cambiarla sin volver a probar en impresora.
- Las ventas del POS se guardan en `localStorage` con la clave `abierto-pos-v1`. No cambiar la clave: se perderían las ventas guardadas.

## POS: configuración por cliente

Al inicio del `<script>` de `demos/caja.html` hay un bloque "CONFIGURACIÓN POR CLIENTE":
- `DEMO`: `true` en el sitio (pedido y ventas de ejemplo); `false` para entregar a un cliente.
- `NEGOCIO`: encabezado del ticket por defecto (el dueño lo cambia en la pestaña Impresora).
- `PRODS`: productos con precio con IVA incluido. Cada `id` debe ser único.

Pestañas: Venta, Caja, Ventas del día, Calendario, Indicadores, Negocio, Impresora.

## Datos que vencen

- UF y UTM: tablas `UF_FIN` y `UTM_T` en `demos/caja.html`, valores del SII hasta diciembre de 2026. Agregar cada año desde sii.cl (Valores y fechas). Actualizar también `TABLA_HASTA` y el valor de respaldo en `ufHoy()`.
- Tasas de referencia en la pestaña Negocio (PPM Pro Pyme 0,125% / 0,25%, Transbank 1,49% / 2,29% + IVA): revisarlas cada año. Ver `docs/fuentes.md`.
- Precios de la comparativa en `index.html`: revisarlos antes de cada temporada.

## Pendientes antes de publicar en un dominio

Ver `docs/pendientes.md`. Lo principal: número de WhatsApp (`WA` en `assets/sitio.js`), quitar `noindex`, revisión legal de los Términos y de los descargos del POS.

## Cómo probar

```
npm install
npm test
```

La prueba abre la página y el POS en Chrome, recorre las demos, el cotizador, la venta, la caja, los indicadores y las descargas, y falla si hay errores de JavaScript o desbordes en celular.
