# Hoja de campo · Inventario forestal

App para el celular que llena el formato del Anexo del manual.

- **Proyecto**: la información del proyecto se llena una sola vez y queda guardada.
- **Registrar**: N°, estación, lado, especie, DAP, H. El GPS del celular pone X/Y (UTM WGS84 16N) y la altitud.
  La foto sale con sello: N° de árbol, especie, DAP, UTM, altitud, fecha, hora, técnico y minimapa.
  Cada hoja lleva 20 árboles; al completarla, la app avisa que se sigue en la siguiente.
- **Árboles**: lista por hoja. Toca un árbol para ver su ficha con la foto y editarlo.
- **Descargar PDF (formato)**: un solo PDF con todas las hojas trabajadas, una página por hoja con el diseño y las columnas del Anexo, y al final el anexo fotográfico (4 fotos por página). "Ver foto" lleva a la foto y "↩ Hoja N" regresa a la hoja.
- **Exportar Excel**: .zip con el Excel ("Proyecto" + "Hoja 1", "Hoja 2"…) y la carpeta `fotos`. Descomprímelo y abre el Excel.

---

## Paso 1 · Poner la app en GitHub Pages

1. En GitHub crea un repositorio público, por ejemplo `hoja-campo`.
2. *Add file → Upload files*: sube `index.html`, `manifest.json`, `sw.js` y la carpeta `icons`. *Commit changes*.
3. *Settings → Pages* → *Deploy from a branch* → rama `main`, carpeta `/ (root)` → *Save*.
4. En un par de minutos queda en `https://TU-USUARIO.github.io/hoja-campo/`.
5. Ábrela en Chrome del celular → menú ⋮ → **Instalar app**. Acepta ubicación y cámara.

(La carpeta `google-apps-script` no se sube a GitHub.)

## Paso 2 · Respaldo en tu Google Drive (una sola vez, en la computadora)

1. Entra a **script.google.com** con tu cuenta de Google → **Nuevo proyecto**.
2. Borra lo que aparece y pega todo el contenido de `google-apps-script/Codigo.gs`.
3. En la línea `const CLAVE = 'CAMBIA-ESTA-CLAVE';` pon una clave tuya, por ejemplo `'forestal-2026-fh'`. Guarda (ícono de disco).
4. Arriba elige la función **prueba** y presiona **Ejecutar**. Google pide permisos: *Revisar permisos → tu cuenta → Configuración avanzada → Ir a (proyecto) → Permitir*.
   Esto crea en tu Drive la hoja "Inventario forestal (app)" y la carpeta "Inventario forestal - fotos".
5. **Implementar → Nueva implementación** → tipo **Aplicación web**:
   - Ejecutar como: **Yo**
   - Quién tiene acceso: **Cualquier usuario**
   → **Implementar** y copia la **URL de la aplicación web** (termina en `/exec`).
6. En la app: pestaña **Proyecto → Respaldo en Google Drive** → pega la URL y la clave → **Conectar**.

Arriba a la derecha verás el estado: *Nube: al día ✓*, *pendientes* (sin señal; se suben solos cuando vuelva) o *sin señal*.

## Paso 3 · Seguir en otro celular

1. En el celular que ya está conectado: **Proyecto → Enlace para otro celular** → mándatelo por WhatsApp.
2. En el otro celular abre ese enlace en Chrome → **Conectar y descargar**. Baja el proyecto, los árboles y las fotos.
3. Instálala como app (⋮ → Instalar app) y sigue trabajando: la numeración y la hoja continúan donde ibas.

Si el celular se apagó con árboles **pendientes** (guardados sin señal), esos se suben cuando lo vuelvas a encender con señal.

> Si cambias el código del script, usa *Implementar → Administrar implementaciones → Editar → Nueva versión* para que la URL siga siendo la misma.
