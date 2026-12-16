# DTF Generator — Guía de Ejecución y Bitácora de Cambios

Este documento contiene la guía definitiva para levantar, ejecutar y recompilar el proyecto de forma ágil y confiable en este entorno (Windows), así como el registro continuo de cambios clave en la arquitectura y funcionalidad.

---

## 1. Cómo Levantar el Proyecto Efectivamente

> [!NOTE]
> Este proyecto **no depende de Node.js ni de Python**. Cuenta con un ejecutable ligero y nativo en C# (`GeneradorDTF.exe`) que levanta un servidor HTTP local y abre la interfaz web en una ventana dedicada de la aplicación.

### Método 1: Inicializador con Auto-Actualización (Recomendado para todas las PC)

Ejecuta `IniciarDTF.exe` para verificar automáticamente si hay cambios nuevos en Git / GitHub, descargarlos si existen y luego iniciar `GeneradorDTF.exe`:

```powershell
# Desde PowerShell o doble clic en IniciarDTF.exe:
Start-Process ".\IniciarDTF.exe"
```

* **Con Git instalado (repo clonado)**: Ejecuta `git fetch` + `git pull --ff-only` (seguro frente a cambios locales sin guardar).
* **Sin Git instalado (PC de producción)**: Consulta la API de GitHub (`gosh19/dtf-generator`) y descarga/extrae el paquete actualizado automáticamente.
* **Sin conexión a internet**: Omite la descarga y abre la versión local instalada.

### Método 1B: Ejecutable Directo (Sin buscar actualizaciones)

Inicia directamente el servidor HTTP interno en el puerto fijo `41789` y abre la aplicación en modo ventana (Edge/Chrome `--app`):

```powershell
# Desde PowerShell o la terminal de Windows:
Start-Process ".\GeneradorDTF.exe"
```

* **URL de acceso directo**: [`http://127.0.0.1:41789/index.html`](http://127.0.0.1:41789/index.html)
* **Comportamiento Multi-instancia**: Si el proceso ya se encuentra en ejecución en segundo plano (icono en la bandeja del sistema / System Tray), volver a ejecutarlo simplemente abrirá una nueva pestaña/ventana en el navegador sin crear conflictos de puertos.

### Método 2: Abrir Navegador si el Servidor ya está Activo

Si `GeneradorDTF.exe` ya está corriendo en segundo plano:

```powershell
Start-Process "http://127.0.0.1:41789/index.html"
```

Para verificar si el proceso está corriendo:
```powershell
Get-Process GeneradorDTF -ErrorAction SilentlyContinue
```

### Método 3: Recompilar los Ejecutables (Solo si se modifica `Program.cs` o `Launcher.cs`)

Los ejecutables se compilan usando el compilador estándar de C# incluido de fábrica en Windows (`csc.exe` de .NET Framework), sin requerir herramientas externas:

```powershell
# Recompilar GeneradorDTF.exe (app de escritorio nativa con WebView2):
& "$env:SystemRoot\Microsoft.NET\Framework64\v4.0.30319\csc.exe" /target:winexe /win32icon:app.ico /reference:Microsoft.Web.WebView2.Core.dll /reference:Microsoft.Web.WebView2.WinForms.dll /out:GeneradorDTF.exe Program.cs

# Recompilar IniciarDTF.exe (pantalla de carga e inicializador con auto-actualización):
& "$env:SystemRoot\Microsoft.NET\Framework64\v4.0.30319\csc.exe" /target:winexe /win32icon:app.ico /reference:System.IO.Compression.FileSystem.dll /out:IniciarDTF.exe Launcher.cs
```

---

## 2. Puntos Técnicos Clave para Desarrollar con Eficiencia

1. **Evitar abrir directo con `file:///`**:
   Los navegadores bloquean o restringen ciertas APIs (Web Workers, lectura de blobs, perfiles ICC en `icc_data.js` o compresión de zstd) bajo el protocolo `file://`. Siempre acceder mediante `http://127.0.0.1:41789/index.html`.

2. **Refresco y Caché en Desarrollo**:
   Al modificar `app.js` o `styles.css`, refrescar el navegador con `Ctrl + F5` o `Ctrl + Shift + R` para forzar la recarga de scripts sin caché.

3. **Arquitectura del Front-end**:
   * `index.html`: Estructura principal y maquetado de controles.
   * `styles.css`: Estilos visuales en modo oscuro y layout responsivo del viewport.
   * `app.js`: Lógica principal del canvas, carga de imágenes, zoom, pan, generación de spot white y exportación a PDF.
   * `ai_parser.js`: Parser de capas y vectores de archivos Adobe Illustrator (`.ai`).
   * `icc_data.js`: Perfiles de color integrados para conversión precisa.
   * `Program.cs`: Servidor web local `HttpListener`, bandeja del sistema y lanzador de app para Windows.

---

## 3. Historial de Cambios Clave

Cada vez que se introduzcan mejoras, correcciones o cambios de arquitectura, se deben registrar a continuación para mantener el historial transparente y ejecutable:

| Fecha | Archivos Afectados | Resumen del Cambio | Impacto / Beneficio |
| :--- | :--- | :--- | :--- |
| **16/12/2026** | `ai_parser.js`, `app.js`, `RUNBOOK.md` | **Preservación del Orden de Pintado (Z-Order) entre Vectores y Rasters y Soporte Multi-Raster en Grupos `.AI`**:<br>- **Registro de orden real (`drawOrder`) y arreglo `rasters` en `ai_parser.js`**: Cada elemento/grupo ahora almacena sus trazados vectoriales y mapas de bits (`%AI5_BeginRaster`) en el orden exacto en que aparecen en el PostScript de Illustrator, además de permitir múltiples rasters dentro de un mismo grupo sin sobrescribirse.<br>- **Renderizado unificado (`drawElementOnCanvas`)**: Tanto la exportación/vista previa aislada (`renderDesignToBuffers`) como el Mapa de la Zona Gris (`app.js`) dibujan cada elemento respetando `drawOrder` y actualizan `hasVectorBgPlate` / `recalcElemBBox` / máscaras de corte (`W n`) de forma consistente. | Corrige la desaparición de imágenes incrustadas cuando un grupo `.AI` contiene formas vectoriales debajo del raster (ej. el círculo negro de fondo en "Estrella de Plata" que antes se dibujaba encima tapando el emblema de Mercedes) y evita la pérdida de rasters cuando conviven varios dentro de un mismo grupo. |
| **14/12/2026** | `index.html`, `styles.css`, `app.js`, `RUNBOOK.md` | **Popup Flotante Inferior Derecho de PDF Multi-Unidad (28 cm por defecto y Reset por Diseño)**:<br>- **Popup Flotante Inferior Derecho (`#multiUnitPopup`, `index.html`, `styles.css`)**: Al aislar/seleccionar cualquier diseño (`.AI`, `.SVG` o `.PNG`), se despliega automáticamente un panel flotante anclado abajo a la derecha con botón de cierre/reapertura (`#btnOpenMultiUnitPopup`), cantidad de unidades (`1..500`), ancho de rollo/hoja con valor por defecto de **`280 mm` (`28 cm`)** y presets rápidos (`28 cm`, `30 cm`, `58 cm`, `A4`, `A3`), espaciado horizontal y vertical en mm (`5 mm`), completado automático de filas incompletas, resumen en vivo y botón directo **`⬇ Descargar PDF`** (`#btnPopupExportPdf`).<br>- **Reinicio Automático al Cambiar de Diseño (`resetMultiUnitToDefaults`)**: Al cambiar de diseño en la lista `.AI` o cargar un nuevo archivo, todos los parámetros se restablecen automáticamente a sus valores por defecto (`cantidad: 1`, `ancho: 280 mm`, `espaciado: 5/5 mm`, `completar fila: activo`).<br>- **Motor de Grilla, Tiling y Vista Previa (`computeMultiUnitLayout`, `buildTiledSheetBuffers`, `renderPreviewCanvas`, `mapCanvasEventToUnitPixel`)**: Calcula columnas y filas exactas sin desbordar el ancho configurado, completa filas incompletas con copias adicionales, compone buffers CMYK/Alfa/Spot con fondo 0% tinta en los espacios (deduplicando canales Spot) y mantiene la vista previa, inspector de píxeles y gotero funcionales sobre cada unidad. | Permite configurar y descargar planchas DTF multi-unidad directamente desde un popup flotante ágil sobre el diseño aislado sin recargar la barra lateral, con ancho por defecto de `28 cm` y reinicio limpio al pasar de un diseño a otro. |
| **14/12/2026** | `ai_parser.js`, `RUNBOOK.md` | **Detección Geométrica de Placas de Fondo (`isRectangularBgPath`)**:<br>- Se agregó validación geométrica en la detección de `isBgRect` para exigir que el trazado sea realmente un rectángulo o rectángulo con esquinas redondeadas (1 subpath, entre 4 y 10 nodos, y área real ≥ 85% de su bounding box). | Evita que trazados vectoriales largos o letras estilizadas (como la "T" de Automas) sean marcados erróneamente como `Fondo / Hoja`, atenuados al 25% en gris y excluidos de la separación automática. |
| **07/12/2026** | `app.js`, `index.html`, `RUNBOOK.md` | **Margen extra por defecto a `2px`**:<br>- Se cambió `state.paddingPx` inicial en `app.js` y el `value` por defecto de `#paddingPxInput` en `index.html` de `0` a `2`. | Garantiza un margen de seguridad de `2px` por lado en todos los diseños para evitar cualquier recorte en bordes y dar espacio a la expansión `+1px` de Spot 3 y Spot 4. |
| **07/12/2026** | `ai_parser.js`, `RUNBOOK.md` | **Cálculo Exacto de Bounding Box para Curvas Bézier y Trazos (.AI)**:<br>- **Extremos analíticos de Bézier cúbicas (`getCubicBezierRange1D` / `getSubpathsBBox`)**: Se reemplazó el cálculo de caja delimitadora basado solo en puntos ancla por la evaluación matemática exacta de los extremos de cada segmento curvo (`C`), tanto en `recalcElemBBox`, `getShapeBBox` como en máscaras de corte (`W`/`W*`).<br>- **Inclusión de grosor y estilos de trazo (`w`, `j`, `J`, `M`)**: Se expande la caja delimitadora de las figuras con borde (`doStroke`) en `strokeWidth / 2` y se guardan/restauran `lineJoin`, `lineCap` y `miterLimit` en la pila `q`/`Q`.<br>- **Redondeo sin truncamiento en renderizado (`renderDesignToBuffers`)**: Se cambió `Math.round` por `Math.ceil` con centrado subpíxel del resto para evitar recortes en los 4 bordes.<br>- **Curvas en máscaras de corte**: Soporte de `bezierCurveTo` al aplicar `ctx.clip()` en vectores y rasters. | Elimina el recorte al límite de curvas pronunciadas y trazos en diseños `.ai` (ej. curvas externas que sobresalían de sus nodos ancla) y corrige dimensiones truncadas al milímetro exacto de Illustrator. |
| **25/11/2026** | `Program.cs`, `GeneradorDTF.exe`, `Launcher.cs`, `IniciarDTF.exe`, `Microsoft.Web.WebView2.*.dll`, `runtimes/**/WebView2Loader.dll`, `RUNBOOK.md` | **Conversión a Aplicación de Escritorio Nativa (WebView2) y Splash Screen Renovado**:<br>- **Ventana Nativa de Windows (`Program.cs`)**: Se reemplazó el lanzamiento externo de Edge `--app` por un control `WebView2` embebido dentro de `MainWindow` (WinForms), con barra de título oscura nativa vía DWM (`DWMWA_USE_IMMERSIVE_DARK_MODE`), sin menú de 3 puntos ni interfaz de navegador, y enfoque de instancia única vía `SetForegroundWindow`.<br>- **Pantalla de Carga Moderna (`Launcher.cs`)**: Splash Screen oscuro con sombra, logo `app_icon.png`, barra de progreso custom animada a 60 FPS, indicador de versión/commit y transición fluida hacia la app de escritorio.<br>- **Librerías WebView2 livianas (<1 MB)**: Incluidas localmente (`net462` + loaders `x64`/`x86`) sin requerir instalar Electron, Node.js ni .NET SDK en las PCs destino. | Experiencia 100% de programa de escritorio profesional, con pantalla de carga previa que verifica actualizaciones y abre directamente la ventana nativa sin elementos de navegador. |
| **25/11/2026** | `app.js`, `index.html` | **Ajuste de valor predeterminado de Spot 3 y Spot 4 a `+1px`**:<br>- Se cambió `offsetPx` inicial y del preset de 4 canales (`presetExample4`) de `+2` a `+1` para Spot 3 y Spot 4, actualizando también el tooltip en `index.html`. | Reduce la expansión por defecto de los canales Spot 3 y 4 a `1px` sin tener que ajustarlo manualmente en cada archivo. |
| **25/11/2026** | `Launcher.cs`, `IniciarDTF.exe`, `Program.cs`, `GeneradorDTF.exe`, `.gitignore`, `RUNBOOK.md` | **Inicializador con Auto-Actualización (`IniciarDTF.exe`) y Prevención de Caché**:<br>- Nuevo ejecutable `IniciarDTF.exe` (compilado desde `Launcher.cs` con `app.ico` y ventana de estado oscura) que verifica y descarga cambios nuevos antes de iniciar `GeneradorDTF.exe`.<br>- **Modo Git nativo**: En PCs con repo clonado y `git` instalado, ejecuta `git fetch` y `git pull --ff-only` (protegiendo cambios locales sin guardar y soportando auto-actualización del propio inicializador).<br>- **Modo GitHub directo (fallback sin Git)**: En PCs sin Git instalado, consulta la API de GitHub (`gosh19/dtf-generator`), compara el SHA en `.dtf_version` y descarga/extrae el paquete actualizado automáticamente.<br>- **Modo offline seguro**: Si no hay internet, omite la actualización sin bloquear y abre la versión local.<br>- **No-cache en `Program.cs`**: Se agregó `Cache-Control: no-cache, no-store, must-revalidate` para `.js` y `.css` en el servidor local. | Elimina la necesidad de actualizar manualmente con pendrive en múltiples PCs y asegura que tras cada actualización los scripts y estilos nuevos se carguen inmediatamente sin requerir `Ctrl + F5`. |
| **06/11/2026** | `ai_parser.js` | **Inclusión de Objetos Hermanos Fuera de la Máscara de Corte y Posicionamiento Fiel de Rasters**:<br>- **Cálculo de BBox Inclusivo (`recalcElemBBox`)**: Calcula la caja delimitadora real de un grupo o elemento como la unión íntegra de sus componentes visibles (la porción visible del raster con su clip + todos los trazados y textos vectoriales que no forman parte de la máscara).<br>- **Desacople de la Máscara de Corte a Nivel de Elemento**: Se eliminó el truncamiento forzado de la caja global del grupo a la máscara de recorte, garantizando que textos u objetos hermanos (como "I+D AGRO" junto a la ilustración de la mano con planta) no sean cortados ni excluidos.<br>- **Posicionamiento 1:1 de Rasters Recortados**: Se preservan las coordenadas físicas originales del raster (`origMinX..origMaxX`) en `drawRasterElementOnCanvas`, colocando la imagen en su escala y posición real bajo `ctx.clip()` sin comprimirla ni deformarla.<br>- **Enrutamiento Mixto en `renderDesignToBuffers`**: Solo utiliza el muestreo directo de bytes de raster cuando el diseño es un raster puro sin máscara y sin formas vectoriales; si incluye máscaras o trazados vectoriales asociados, pasa por el pipeline Canvas 2D asegurando que todos los elementos y textos se rendericen.<br>- **Asociación retroactiva de clip**: Vincula la máscara `W n` al raster o shapes precedentes dentro del mismo bloque `q..Q`. | Corrige la pérdida de textos o detalles ubicados fuera de la máscara de corte en archivos complejos (ej. "Prod LEDFISHCORP... (2).ai"), asegurando que logos completos como "I+D AGRO" se capturen, seleccionen y rendericen al 100%. |
| **06/11/2026** | `ai_parser.js`, `app.js` | **Soporte de Máscaras de Corte (.AI) y Selección con Mouse sin Deformación**:<br>- **Corrección de Máscaras de Corte en PostScript**: Limpieza de `curSubpaths` en operadores `n`/`N`, soporte de operadores de clip (`W`, `W*`), pila de estados gráficos `q`/`Q` y soporte de operadores de relleno `Bb`/`bb`.<br>- **Prevención de Contaminación Cruzada**: Evita que los trazados de recorte unan diseños adyacentes en megabloques.<br>- **Recorte Proporcional en Muestreo Raster**: Muestreo proporcional sub-rectangular que evita estirar/deformar imágenes al seleccionarlas con el mouse.<br>- **Auto-Snap Inteligente en Selección con Mouse**: Al arrastrar con el mouse para encerrar diseños, se ajusta a los límites geométricos reales de los elementos manteniendo 100% sus proporciones originales.<br>- **Selección Precisa por Clic**: Al hacer clic en el mapa de la zona gris, selecciona el diseño más específico (menor área) en vez de recuadros superpuestos gigantes.<br>- **Soporte de tecla Shift**: Mantiene relación de aspecto 1:1 al arrastrar con el mouse. | Resuelve la imposibilidad de seleccionar diseños con máscara de corte y elimina la deformación visual y dimensional al usar el mouse. |
| **05/11/2026** | `app.js`, `styles.css` | **Pan con botón central y Zoom centrado bajo cursor**:<br>- Navegación panorámica (`is-panning`) arrastrando con la rueda del mouse presionada (botón central).<br>- Zoom con `Ctrl + Scroll` enfocado de forma precisa en las coordenadas del cursor del mouse.<br>- Centrado de canvas flexible con `margin: auto` en wrapper. | Facilita la inspección de detalles finos y curvas en diseños grandes sin desorientar al usuario. |
| **04/11/2026** | `app.js`, `styles.css` | Mejoras en controles de nivelación de producción y modos de vista. | Visualización más fiel del canal de tinta blanca / spot plate. |
| **02/11/2026** | `Program.cs`, `app.ico`, `GeneradorDTF.exe` | **Icono oficial embebido y mejoras del launcher**:<br>- Embebido de `app.ico` en el binario WinExe.<br>- Soporte para bandeja del sistema (System Tray) y detección de instancia única vía Mutex. | Presentación profesional como app de escritorio independiente. |
| **02/11/2026** | `app.js`, `index.html` | Estado inicial limpio: controles deshabilitados e inputs vacíos hasta que se carga un archivo válido. | Previene errores por interactuar con herramientas sin documento activo. |
