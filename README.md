# Inventario Forestal Vial · Hoja de campo digital

PWA para llenar en campo el **Formato de Hoja de Campo — Inventario Forestal al 100%** del *Manual Práctico de Marcación en Campo e Inventario Forestal en Proyectos Carreteros (ICF / SIT)*.

Funciona sin señal una vez abierta, toma el punto GPS del teléfono y lo convierte a **UTM WGS84 Zona 16N**, calcula área basal y volumen (factor 0.5), resume por especie con dominancia, calcula la compensación 3:1 y hace el control de calidad de la Sección 6. Exporta la hoja en formato del Anexo (HTML imprimible / PDF), el Anexo 1 en CSV y respaldos JSON.

Los datos se guardan en el navegador del teléfono (localStorage). **Descarga el respaldo JSON al terminar cada jornada.**

## Estructura

```
index.html      App completa (HTML + CSS + JS)
manifest.json   Datos para instalarla como app
sw.js           Service worker (uso sin señal)
icons/          Íconos 192, 512 y Apple
render.yaml     Configuración de Render (sitio estático)
```

## Publicar en GitHub

1. Crea un repositorio nuevo (por ejemplo `inventario-forestal-vial`).
2. Sube el contenido de esta carpeta a la raíz del repo (*Add file → Upload files*, arrastra todo y confirma con *Commit changes*).

## Publicar en Render

1. En Render: **New → Static Site** y conecta el repositorio.
2. Build command: *(vacío)* · Publish directory: `.`
3. *Create Static Site*. Render da una dirección `https://….onrender.com`.

   (También puedes usar **New → Blueprint**: Render lee `render.yaml` y lo configura solo.)

## Instalar en el teléfono

Abre la dirección de Render en Chrome (Android) → menú ⋮ → **Agregar a pantalla principal / Instalar app**. En iPhone: Safari → Compartir → **Agregar a inicio**. Ábrela una vez con señal para que quede guardada para uso sin conexión.

> El GPS requiere HTTPS (Render lo da por defecto) y aceptar el permiso de ubicación.

## Actualizar

Edita `index.html`, sube el cambio a GitHub y Render vuelve a publicar solo. Si cambias archivos además de `index.html`, sube la versión en `sw.js` (`inv-forestal-v2`) para que los teléfonos reciban lo nuevo.
