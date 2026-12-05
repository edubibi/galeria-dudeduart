# Guía para la Gestión de Obras en la Galería DudeDuart

## 1. Estructura exacta de carpetas y archivos principales
- **Raíz del proyecto**: `C:\Users\Usuario\.gemini\antigravity-ide\scratch\01_APLICACIONES_Y_WEB\01_GALERIA_DUDEDUART`
  - **Archivos principales**:
    - `index.html`: Página principal (homepage) con estructura de navegación y contadores de obras.
    - `galeria.html`: Página dedicada a la exposición de obras (genera la cuadrícula de obras).
    - `main.css`: Hoja de estilos global (definye layout, colores y tipografía).
    - `metadata.json`: Archivo de datos estructurados con información de todas las obras (ej: título, imagen, precio, sala, estilo, técnica, medidas).
    - `scripts/`: Carpeta con scripts JavaScript para funcionalidades dinámicas (ej: filtrado de obras por sala/estilo).
    - `assets/`: 
      - `assets/`: Carpeta general para imágenes y recursos (ej: `assets/obras/` para imágenes de obras).
      - `assets_poster/`: Carpeta específica para imágenes promocionales o posters.
  - **Carpetas clave dentro de `assets`**:
    - `assets/obras/`: Almacena imágenes de las obras (formato recomendado: `.jpg` o `.png`).
    - `assets/poster/`: Imágenes para posters o promociones especiales.

## 2. Paso a paso para añadir una obra nueva
Cada vez que se añade una obra, siga estos pasos **exactos** (usar como referencia real la serie 61 RUPESSE / 62 MINIUMX).

### Paso 1: Preparar la imagen
- **Ubicación real**: guardar la imagen en la carpeta de su serie dentro de ssets/ (ej: ssets/62MINIUMX/01Until the Morning Light.jpg). *No usar ssets/obras/ salvo que la obra pertenezca a esa convención concreta.*
- **Formato recomendado**: .jpg (calidad alta) o .png (transparencia).
- **Verificación**: la ruta en los datos debe coincidir EXACTAMENTE con el archivo real (nombre, espacios, mayúsculas, extensión).

### Paso 2: Registrar la obra en los datos (esquema REAL del proyecto)
Hay que dar de alta la obra en **metadata.json** y en **js/data.js** (la cuadroteca carga js/data.js). Usar el mismo esquema que 61 RUPESSE:

`json
"miniumx_002": {
    "id": "miniumx_002",
    "title": "Mar de Nubes, Mil Montañas",
    "category": "62 MINIUMX",
    "src": "assets/62MINIUMX/02Sea of Clouds, A Thousand Mountains.jpg",
    "description": "Descripción artística rica (atmósfera + técnica + intención).",
    "size": "Consultar",
    "price": "4.200,00",
    "tech_info": "Técnica mixta ... Serie 62 MINIUMX (obra original creada por Eduardo Ramírez de Cartagena).",
    "sold": false,
    "date": "12/2026"
}
`

**Campos obligatorios (esquema real):** id, 	itle, category (etiqueta de serie, ej. 62 MINIUMX), src (ruta relativa real), description (rica/detallada), size, price (alto formato B2B), 	ech_info (técnica + atmósfera/materialidad + autor/serie), sold, date (MM/AAAA).
- Mantener coherencia con la serie anterior (títulos, tono de descripción, formato de precio/medidas/técnica).
- Este esquema es el que hace funcionar la ficha/visor y los botones **Comprar**, **Probador Virtual** y **Cerrar Ficha**.

### Paso 3: Ubicar la serie/categoría (sala y navegación)
- **js/salas_data.js**: añadir la nueva categoría en categories de la sala correspondiente, **justo a continuación** de la serie anterior (ej. 62 MINIUMX inmediatamente después de 61 RUPESSE en sala_1). Actualizar los textos de contadores globales si los hay.
- **cuadroteca/ (Salto Rápido + Índice Memorándum)**: se construyen dinámicamente desde los datos (cuadroteca/script.js lee categorías). No hace falta hardcodear la serie, pero sí revisar que el placeholder/etiqueta del rango (ej. “00 al 62”) quede actualizado si aplica.
- **index.html menú de salas**: solo tocar si se crea una sala nueva; si la serie va en una sala existente, no hace falta.

### Paso 4: Portada (index.html) — contadores y tarjetas de novedades (REGLA DE DESPLAZAMIENTO)
- **Contador total** (hero de portada): actualizar “X obras maestras y Y estilos propios…” (obras totales y nº de series/estilos).
- **Tarjetas de novedades (desplazamiento automático izquierda → derecha):**
  - **Izquierda = ÚLTIMO EN LLEGAR** (#featured-latest-*): la obra recién dada de alta.
  - **Derecha = LANZAMIENTO ANTERIOR** (#featured-previous-*): la que antes estaba en ÚLTIMO EN LLEGAR.
  - La obra que antes estaba en LANZAMIENTO ANTERIOR sale de la portada.
- **Dónde se actualiza (IMPORTANTE, hay 2 sitios):**
  1. **Markup HTML** de las tarjetas en index.html (bloque #featured-latest / #featured-previous: imagen, título, categoría, alt y href del visor).
  2. **Script dinámico de portada** en index.html (“Script para cargar novedades dinámicamente”, al final del archivo): actualiza las mismas tarjetas desde js/data.js al cargar la página. **Siempre actualizar también los IDs aquí**:
     - poner el id de la obra nueva en latest = artworkData.find(a => a.id === 'ID_NUEVO')
     - mover el id que antes era latest a previous = artworkData.find(a => a.id === 'ID_ANTERIOR_ULTIMO')
  - Si solo se cambia el markup pero no el script, la portada seguirá mostrando los valores antiguos al cargar (el script los sobreescribe).

### Paso 5: Verificación final (regla obligatoria)
**Antes de dar la tarea por terminada, valide**:
1. ✅ **Ruta de imagen**: el archivo existe en ssets/<SERIE>/ y la ruta src en metadata.json y js/data.js coincide exactamente.
2. ✅ **Campos obligatorios completos** (esquema real): id,title,category,src,description,size,price,tech_info,sold,date presentes y no vacíos.
3. ✅ **Serie ubicada**: categoría añadida justo después de la anterior en js/salas_data.js (sala correcta) y visible en Salto Rápido/Índice.
4. ✅ **Portada**: contador actualizado + tarjetas desplazadas (markup + script dinámico) con la nueva obra en ÚLTIMO EN LLEGAR y la anterior en LANZAMIENTO ANTERIOR.
5. ✅ **Ficha funcional**: abre en visor/cuadroteca y funcionan Comprar, Probador Virtual y Cerrar Ficha.
6. ✅ **Sin publicar**: no hacer commit/push a GitHub salvo petición expresa; avisar para revisión local.

## 3. Reglas adicionales
- **Nombres de archivos**: 
  - Use el formato `obra_XXX.ext` (ej: `obra_001.jpg`) para evitar colisiones.
- **Actualización de scripts**:
  - Si `scripts/filtrar_obras.js` filtra por `room` o `style`, asegúrese de que los nuevos valores estén incluidos en las listas de filtro.
- **Validación de HTML**:
  - Use herramientas como [W3C Validator](https://validator.w3.org/) para verificar que `index.html` y `galeria.html` no tengan errores de sintaxis.

---

**Nota**: Si modifica `metadata.json`, recargue `galeria.html` en el navegador para ver los cambios reflejados.  
**¡Nunca omita la verificación de ruta de imagen y campos obligatorios!**