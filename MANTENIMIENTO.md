# Manual de mantenimiento · Oasis Kafe

La web publicada vive en la carpeta `docs/`:

- `docs/index.html`: estructura, estilos, textos en cuatro idiomas (`#dataI18n`), carta con precios (`#dataMenu`), rutas de fotos (`#dataPhotos`), horario (`#dataHours`) y teléfono/WhatsApp (`#dataSite`).
- `docs/assets/fotos/` y `docs/assets/productos/`: fotografías en formato WebP, cacheadas aparte por el navegador.
- `docs/assets/fonts/`: tipografías variables autoalojadas (`Fraunces` y `Karla`) y su licencia `OFL.txt`.
- `docs/_headers`: cabeceras de seguridad (CSP) y reglas de caché para Cloudflare Pages.

## Cómo cambiar un precio o un producto

1. Abre `docs/index.html` en cualquier editor de texto (por ejemplo, Visual Studio Code).
2. Busca `id="dataMenu"`: dentro está el bloque JSON con las 8 categorías y todos los precios.
3. Cambia el número o el texto respetando las comillas del JSON y guarda en UTF-8.

## Cómo cambiar el horario o el teléfono

- Horario semanal: edita el bloque JSON `id="dataHours"` (`d: 1` es lunes … `d: 0` es domingo; `[]` significa cerrado).
- WhatsApp de pedidos y teléfono: edita `id="dataSite"` y los enlaces `tel:` / `wa.me` del pie si cambiaran.

## Cómo cambiar una fotografía

1. Exporta la nueva foto en `.webp` (recomendado `800×800` o `1200×900`, menos de `250 KB`) y guárdala en `docs/assets/fotos/` o `docs/assets/productos/`.
2. Si el nombre de archivo cambia, actualiza su ruta relativa (`assets/...`) dentro de `id="dataPhotos"`.

## Cómo probar en local antes de subir

Desde la carpeta `docs/`:

```bash
python -m http.server 8080
```

Abre `http://localhost:8080` en el navegador y comprueba que los precios, las fotos y el carrito de WhatsApp funcionan.
