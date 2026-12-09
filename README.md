# Tracking de mangueras · Bolter DS311

Página web (GitHub Pages) para el seguimiento de mangueras hidráulicas por posición, al estilo del Parker Tracking System.

- Cada manguera es una **posición fija** del equipo con su ID (`B005-SBH-675` = equipo-juego-línea del esquema Sandvik). Su etiqueta y su QR no cambian cuando se reemplaza la manguera.
- **Plano**: el plano hidráulico Sandvik con cada número de línea como botón, coloreado por estado (en servicio, por vencer, vencida, sin datos, con fallas). Las líneas sin número de parte en el catálogo se pueden agregar tocándolas.
- **Ficha** por manguera: especificación, vida consumida según el horómetro del equipo, historial de inspecciones, fallas y reemplazos.
- **Tablero**: vencidas, por vencer, fallas por modo y por equipo, posiciones repetitivas.
- **Etiquetas TSC TTP-345**: impresión directa con el driver de Windows (tamaño exacto de la etiqueta), archivo `.prn` en TSPL y CSV para BarTender.
- Carga del catálogo DS311: 91 posiciones por bolter, del bloque THC560 hacia la viga (Equipos → Cargar mangueras).

Los datos quedan en `data/mangueras.json` dentro del repositorio. Cada guardado es un commit con el nombre de quien hizo el cambio.

---

## Instalación (una sola vez)

### 1. Crear el repositorio
1. En <https://github.com>, **+ → New repository**.
2. Nombre: `mangueras-tracking`. Visibilidad: **Public** (lo exige GitHub Pages gratuito).
3. **Create repository**.

### 2. Subir los archivos
1. Descomprime `mangueras-tracking.zip`.
2. En el repositorio vacío: **uploading an existing file**. Abre la carpeta `mangueras-tracking`, selecciona todo su contenido (Ctrl+A) y arrástralo. **Commit changes**.
3. En la página del repositorio deben verse `index.html`, `configurar.html` y las carpetas `data` y `js`.

### 3. Publicar con GitHub Pages
1. **Settings → Pages**. En *Source*: **Deploy from a branch**, rama **main**, carpeta **/ (root)**. **Save**.
2. Espera 1 o 2 minutos. La dirección queda: `https://SU-USUARIO.github.io/mangueras-tracking/`

### 4. Activar el guardado
1. Crea un token: foto de perfil → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
   - Token name: `mangueras-tracking`. Expiration: hasta 1 año (anota la fecha).
   - Repository access: *Only select repositories* → `mangueras-tracking`.
   - Permissions → Repository permissions → **Contents: Read and write**.
2. Abre `https://SU-USUARIO.github.io/mangueras-tracking/configurar.html`.
3. Revisa usuario y repositorio, pega el token y escribe la contraseña de edición. La inicial es **`MANGUERAS2026`**; si escribes una distinta, te pide la actual y la cambia.
4. **Probar y guardar**.

### 5. Cargar los bolter
1. En la app, **Equipos → Cargar mangueras DS311** con `B005, B006, B007` → **Cargar posiciones**.
2. Al primer guardado la app pide la contraseña y tu nombre (una vez por sesión del navegador).

---

## Imprimir etiquetas en la TSC TTP-345
1. En Windows, en la TSC: **Preferencias de impresión → Page Setup**, crea el papel del tamaño del rollo (por defecto 50 × 25 mm) y déjalo como predeterminado.
2. En la app, **Etiquetas TSC**: pon el mismo tamaño en "Formato de la etiqueta", selecciona las posiciones y pulsa **Imprimir**. En el cuadro de impresión elige la TSC, márgenes *Ninguno*, escala 100 % y sin encabezados.
3. Para imprimir con un clic, sin cuadro: pon la TSC como impresora predeterminada y abre la página con un acceso directo así:
   `"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --kiosk-printing https://SU-USUARIO.github.io/mangueras-tracking/#etiquetas`
   (cierra antes todas las ventanas del navegador).

También se puede descargar el `.prn` (TSPL nativo de la impresora) o el CSV para BarTender.

---

## Notas
- El repositorio es público: cualquiera con la dirección puede ver las posiciones y su historial. El token está cifrado con la contraseña, así que nadie puede guardar cambios sin ella.
- Los cambios tardan 1 a 2 minutos en verse para quien solo consulta (caché de GitHub Pages). Quien entró con contraseña lee directo del repositorio.
- Si el token vence, repite el paso 4.
