# Benchmarks de BloodPDF vs PDF arena

Medidas propias de la versión **0.2.0**, del 24 de diciembre de 2026, en un **Apple M3 Pro, 18 GB**, con el adaptador oficial,
semilla `524751867`, lado `1008` y límite de `90 s`; cada tiempo es la mediana de tres rondas. Como referencia van los últimos tiempos oficiales de
[KriptaPDF](https://pdf-arena.com/), uno de los más rápidos, que son de un **Apple M1 Pro, 32 GB** y con
otra semilla: sirven para ver el orden de magnitud, no para comparar al milímetro.

## 1. Peso

- **Binario:** `bloodpdf` = **2,2 MB**; solo enlaza `/usr/lib/libSystem.B.dylib`.
- **RSS en monstruos (16 sesiones):** mediana **~316 MB**, máximo **~2,7 GB** (`gigapixel`, un PDF de 2,3 GB).

## 2. Conformidad

**68/68** con las pruebas de la arena en el commit `3edd24f`, y también con otras tres semillas.

**Páginas corrientes: 176 de 224** (semilla `402452097`; la 0.1.0 acertaba 78 de las 200 que había entonces).
Fallan sobre todo las líneas de puntos redondos, los degradados que usan un tramo de su función, las mallas
recortadas y los escaneos enormes.

## 3. Estabilidad

- **PDFs hostiles:** 74/74.
- **Fuzzing de la arena:** 150/150 sin cierres, cuelgues, fallos de memoria ni avisos del sanitizer.
- **Fuzzing propio:** 7.500 PDFs con bytes cambiados al azar, 24.000 funciones PostScript aleatorias y 600
  fuentes corruptas, sin cierres ni cuelgues.
- **Límite conocido:** una función PostScript enorme (del tamaño de `enigma`) y dañada se evalúa por el camino
  general y puede tardar minutos. Tampoco es rápido un contenido de varios MB que, por un byte dañado, se lee
  entero como texto.

## 4. Monstruos (portada, lado 1008, límite oficial 90 s)

| Prueba | 0.1.0 | BloodPDF (local, M3 Pro) | KriptaPDF (oficial, M1 Pro) |
|---|---:|---:|---:|
| `gigapixel` | 17,64 s | **2,14 s** | 1,22 s |
| `malla` | 0,68 s | **0,27 s** | 0,11 s |
| `infinito` portada | 0,16 s | **0,11 s** | 0,13 s |
| `infinito` aleatoria | 1,16 s | **0,28 s** | 0,13 s |
| `infinito` honda | 0,94 s | **0,24 s** | 0,12 s |
| `babel` portada | 0,02 s | **0,04 s** | 0,01 s |
| `babel` zoom (p2) | 0,53 s | **0,35 s** | 0,05 s |
| `guiones` | 0,04 s | **0,04 s** | 0,01 s |
| `abismo` | 2,83 s | **0,83 s** | 0,28 s |
| `ovillo` | 0,27 s | **1,63 s** | 0,17 s |
| `fractal` | 0,32 s | **0,17 s** | 0,03 s |
| `oraculo` | 0,50 s | **0,09 s** | 0,04 s |
| `firmamento` | 1,21 s | **0,04 s** | 0,02 s |
| `enigma` | 2,75 s | **1,05 s** | 0,26 s |
| `cebolla` | 0,28 s | **0,28 s** | 0,12 s |
| `helipuerto` | 2,90 s | **0,67 s** | 0,21 s |

Las 16 sesiones terminan (`ok`), con una mediana de **0,27 s** por sesión (en la 0.1.0, 0,61 s). KriptaPDF sigue
por delante en casi todas.

Dos tiempos de la 0.1.0 no son comparables, porque el dibujo estaba mal: `babel` salía a otra escala y el
`ovillo` perdía figuras y tonos. Diferencia media con la respuesta exacta de la arena, de 0 a 255: `babel`
57,7 → 5,1 (portada) y 63,7 → 3,7 (zoom); `ovillo` (el de la arena en `5d8455e`), 22,4 → 1,0.

## 5. Progresión de optimización

- **Pase 1:** lista activa de aristas, clip con bbox + píxeles activos, guiones reales con fast path
  subpíxel, caché de patrones teselados, mallas Type 5 sin clones y fast path RGB.
  - `babel` portada/zoom y `guiones`: a **ok**; `malla` 7,2 s → 2,6–2,7 s.
- **Pase 2:** límites ampliados y árbol de páginas iterativo (`infinito`), formularios transparentes
  recortados a bbox, caché de fuentes, inflado/predictor in-place de imágenes grandes, rasterizador
  paralelo por bandas y buckets por columna. `abismo` y `ovillo` → **ok**; `gigapixel` ~19 s.
- **Pase 3:** `helipuerto` → **ok** con límites de contenido ampliados, trazos de longitud cero
  saltados, parser numérico directo y despacho de operadores de un carácter.
- **Pase 4:** `cebolla` → **ok**: clips por runs por fila, pintado diferido, cobertura parcial exacta,
  píxeles interiores directos y salto de operadores neutros. **12/16 ok**.
- **Pase 5:**
  - **`fractal` → ok 0,30 s**: caché de texturas de Form XObject aislado (mínimo 64 px), muestreo
    bilineal premultiplicado y modos de fusión ISO 32000 completos (`Difference`, `Luminosity`,
    `SetLum`/`ClipColor`); corrección de `sin`/`cos` PostScript en grados y de la entrada de sombreado
    tipo 1. Testigo y diff medio 1,81.
  - **`oraculo` / `firmamento` → ok 0,83 s / 1,94 s**: clasificación y verificación de la función
    PostScript (mapa cuadrático con variantes `abs` y trampas), bucle nativo especializado, atajo de
    punto fijo y seno rápido en grados; diffs 0,36 / 0,00.
  - **`enigma` → ok 4,54 s**: clasificación verificada de rondas Feistel, prefijo `cvi`/`roll`
    generalizado, SIMD `i32x8` con dos cadenas intercaladas para la parte modular prima y `i16x16` para
    la mitad binaria (`& 4095`), con recíproco sesgado para eliminar una corrección; diff 0,00.
  - **Rasterizador:** buckets por fila sin ordenación global (adiós al `sort` de 1 M de aristas),
    muestreo vertical adaptativo, fast paths exactos para rectángulos rellenos/trazados alineados,
    discos subpíxel y texto diminuto por caja de tinta; recorte circular analítico y reducción de
    muestras tras cadenas largas de clips (`cebolla` diff 1,39).
  - **Parser y memoria:** `next_node_end` de una pasada con comentarios `%`, helpers inline, fast path
    de imágenes grandes con `/Filter` y `/DecodeParms` en arrays (`gigapixel` ~13–16 s).
  - **Resultado:** **16/16 monstruos `ok`**, 0 errores, mediana de página **1,19 s**; conformidad
    56/56, estabilidad 37/37 + fuzz 150/150, hostiles 187/187 limpios.

- **Pase 6:** imágenes Flate gigantes en streaming con predictor PNG/TIFF fila a fila y búfer de
  salida reducido; árbol de páginas perezoso con salto por `/Count` (`infinito`); paleta precomputada
  y evaluador SIMD `f64x4` para mapas iterados; `enigma` a 32 píxeles por bloque (cuatro cadenas
  `i32x8` y dos `i16x16`); fast paths de polígonos pequeños y clips poligonales; caché de contornos de
  glifos; tokenizador numérico y de operadores comunes sin doble pasada; métricas AFM de las 14
  fuentes estándar y modos de fusión ISO 32000 restantes (`Darken`, `Lighten`, `ColorDodge`,
  `ColorBurn`, `Exclusion`, `SoftLight`, `Hue`, `Saturation`, `Color`).

- **Pase 7:** intérpretes Type1 y CFF/Type2 reales (INDEX/DICT, charset, Encoding, Private/Subrs,
  FDArray/FDSelect, `hsbw`, curvas, flex y subrutinas), con caché de contornos y soporte en fuentes
  simples y Type0; codificaciones estándar y tablas de glifos. Tests de ambos intérpretes.

- **Pase 8:** decodificador JBIG2 completo en Blood (T.88): aritmética MQ, regiones genéricas y de
  refinamiento, plantillas, píxeles adaptativos, TPGD, MMR, franjas y operadores de composición,
  diccionarios de símbolos, regiones de texto con tablas Huffman estándar/propias y refinamiento
  Huffman, semitonos, colocación de patrones y glifos con las cuatro esquinas/transposición. Verificado
  contra los 111 flujos de las pruebas de SerenityOS (111/111 idénticos) y corregido el relleno de fila
  de imágenes de bits en el renderizador.

- **Pase 9:** decodificador JPEG 2000 (JPX/JP2) en Blood: cajas JP2 y codestream, SIZ/COD/QCD/QCC,
  cuantización escalar, descompresión por paquetes LRCP, árboles de inclusión/zero-bitplanes, MQ
  tier-1 con BitModel, escaneo de bandas, transformadas inversas 5/3 y 9/7, MCT reversible e
  irreversible y composición a 8 bits. Validado con PDFs reales de pdf.js (`jpx_subsampling`,
  `jpx_numcomps`, `jp2k-resetprob`, `perf_codecs_jpx`).

- **Pase 10:** robustez. Un elemento dañado se salta y el resto de la página se dibuja (`omitidos`); los
  streams Flate cortados se aprovechan hasta donde llegan; JBIG2 comprueba tamaños y recuentos antes de
  reservar memoria (antes, un fichero corrupto podía dejarlo colgado). El recorte de un formulario ya no
  sigue activo después de él. Fuentes sin incrustar, también las asiáticas, con las del sistema.

- **Pase 11:** paralelismo donde todo iba en un solo hilo. Salvo en `gigapixel`, el dibujo es el mismo
  píxel a píxel que antes; en `abismo` cambian además unos rótulos que antes eran cajas grises.
  - **`parflate`:** inflado Deflate en paralelo por zonas, para contenidos, mallas e imágenes grandes.
  - **`bigimage` (`gigapixel`):** reduce promediando en vez de tomar el vecino más próximo; la diferencia media
    con la referencia exacta pasa de 5,95 a 0,25.
  - **`vecrun` (`helipuerto`, `abismo`):** lee a trozos el contenido vectorial largo y lo pinta por bandas.
  - **`dots`, `fastfunc` (`firmamento`, `oraculo`, `enigma`):** puntos por lotes y mapas iterados en paralelo.
  - **`pageindex` (`infinito`), patrones (`babel`) y sombreados (`fractal`):** índice compacto de árboles de
    páginas profundos, patrones anidados limitados a lo que se ve y colores de sombreado en paralelo.
  - **Fallos corregidos de paso:** un exponente enorme (`1e9999999999`) colgaba el lector, `1 100 bitshift` en una
    función lo cerraba, la pila PostScript crecía sin límite y el texto con tamaño negativo salía como una caja.

- **Pase 12 (0.2.0, actual):** lo que anotó la revisión de la arena sobre la 0.1.0.
  - **Mosaicos:** la matriz parte de la página o del formulario, no del `cm` del momento; los huecos dejan ver el
    fondo; hay mosaicos sin color propio, celdas que se solapan y celdas menores que un píxel, con su color medio.
  - **Sin recursión infinita:** los mosaicos, máscaras y letras Type3 que se usan a sí mismos se cortan.
  - **Atajos que no comprobaban todo:** los recortes seguidos (`q … W n … Q`) ya no se anidan, y un path de más de
    200.000 segmentos solo va por la ruta de agujas si todo son agujas; antes podía perder figuras o pedir 185 GB.
  - **Mallas** con 0 bits por vértice: ya no se quedan en un bucle.

## 6. Siguientes pasos para el #1

1. **Páginas corrientes:** los 48 fallos que quedan; pesan más que cualquier tiempo.
2. **`gigapixel`:** solapar las fases de inflado y de filtros PNG, que hoy se esperan entre sí.
3. **`enigma`:** más grupos de píxeles por bloque; es puro cálculo en todos los núcleos.
4. **`abismo` / `helipuerto`:** repartir mejor las bandas y bajar la memoria.
5. **`babel` zoom / `fractal`:** capas del tamaño de lo visible, no de la página entera.
6. **Evaluador PostScript general:** compilar los programas a una forma compacta, sin pila por elementos.
