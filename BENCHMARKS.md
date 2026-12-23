# Benchmarks de BloodPDF vs PDF arena

Datos oficiales de la última ronda publicada en <https://pdf-arena.com/> (34 lectores, 33 medidos en
conformidad/real/estabilidad; **Apple M1 Pro, 32 GB**, semilla `524751867`, lado `1008`, límite
`90 s`). Las medidas propias se repitieron con el mismo corpus y adaptador de la arena en esta
máquina **Apple M3 Pro, 18 GB** (los tiempos no son exactamente comparables; sí los estados y órdenes
de magnitud).

## 1. Peso

- **Binario:** `bloodpdf` = **1,34 MB**; solo enlaza `/usr/lib/libSystem.B.dylib`.
- **RSS en conformidad (56 pruebas):** mediana **13,6 MB**, máximo **18,5 MB**.
- **RSS en estabilidad (37 casos + fuzz):** mediana **~12 MB**, máximo **~0,7 GB**.
- **RSS en monstruos (16 sesiones):** mediana **~438 MB**, máximo **~5,8 GB** (`gigapixel`, imagen
  descomprimida de 6,4 GB + fichero en memoria; hasta ~7,2 GB según caché del sistema).

## 2. Conformidad (amplitud de features)

**BloodPDF: 56/56** (medido con `medir/conformidad.py`, 1,61 s en total, mediana 27 ms/prueba).

- **Empata en el puesto 1 con 10 lectores de 33** (BloodPDF, centollo, churro, ghostscript, legio,
  parrocha, reader-core, solstice, teseo, xpdf, zigzagpdf).
- Por delante de MuPDF/PDFium/Poppler/Sumatra (55/56), pdf.js/PDFKit/Quijote/Sioyek (54/56),
  Anacleto/goPDF (43/56), GoodhartPDF (36/56), etc.

## 3. Estabilidad (PDFs hostiles + 150 fuzz)

**BloodPDF: 37/37 `aguanta` + fuzz 150/150 sin cierres, cuelgues, memoria ni sanitizer.**
(mediana 18 ms, máximo 1,94 s; `medir/estabilidad.py`).

- **Uno de los 11 lectores de 33 con estabilidad perfecta**.

## 4. Monstruos (portada, lado 1008, límite oficial 90 s)

Tiempos locales medidos en esta máquina (**Apple M3 Pro, 18 GB**) con el adaptador oficial; la columna
"Mejor del resto" procede de la última ronda oficial (**Apple M1 Pro, 32 GB**, semilla `524751867`).

| Prueba | BloodPDF (local) | Mejor del resto (oficial) |
|---|---:|---:|
| `gigapixel` | **ok ~13,7–15,9 s** | 8,83 s (laminapdf) |
| `malla` | **ok 2,75 s** | 0,124 s (goodhartpdf) |
| `infinito` portada | **ok 1,21 s** (abrir 1,06 s) | 0,007 s (parrocha/kriptapdf) |
| `infinito` aleatoria | **ok 1,21 s** | — |
| `infinito` honda | **ok 1,15 s** | — |
| `babel` portada | **ok 0,03 s** | 0,004 s (galgo) |
| `babel` zoom (p2) | **ok 0,72 s** | 0,012 s (cotapdf) |
| `guiones` | **ok 0,35 s** | 0,002 s (quijote) |
| `abismo` | **ok 3,73 s** | 0,368 s (kriptapdf) |
| `ovillo` | **ok 1,57 s** | 0,196 s (kriptapdf) |
| `fractal` | **ok 0,30 s** (testigo bien, diff 1,81) | 0,012 s (kriptapdf) |
| `oraculo` | **ok 0,83 s** (diff 0,36) | 0,109 s (zigzagpdf) |
| `firmamento` | **ok 1,94 s** (diff 0,00) | 0,059 s (zigzagpdf) |
| `enigma` | **ok 4,54 s** (diff 0,00) | 5,143 s (kriptapdf) |
| `cebolla` | **ok 2,73 s** (diff 1,39) | 0,513 s (zigzagpdf) |
| `helipuerto` | **ok 4,18 s** (diff 1,26) | 0,996 s (galgo) |

Todos los testigos de la arena pasan (`fractal`, `gigapixel`, `abismo`, `babel`, `guiones`, `ovillo`,
`helipuerto`).

Resumen de las 16 sesiones de monstruos:

| | `ok` | `na` | `límite` | `error` | mediana página `ok` | RSS mediana | RSS máx |
|---|---|---|---|---|---|---|---|
| **BloodPDF** | **16** | 0 | 0 | 0 | **1,19 s** | ~438 MB | ~5,8 GB |
| Mejor lector (zigzagpdf, oficial) | 16 | 0 | 0 | 0 | 0,227 s | 57 MB | 1.998 MB |
| Mediana de los 33 (oficial) | 5 | 5 | 5 | 0 | ~16 s | 154 MB | 3.830 MB |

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
- **Pase 5 (actual):**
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

## 6. Siguientes pasos para el #1

1. **`gigapixel`:** inflado/zlib en streaming o acelerado (GPU/FFI) y reducción por bandas para bajar
   de ~14 s y ~6 GB; hoy el cuello es el inflado puro en Blood.
2. **`enigma` / `firmamento`:** más ILP/SIMD (4–8 grupos de píxeles) y reducción modular con tablas
   por bloque; objetivo ~2–3 s.
3. **`malla`:** rasterizar la malla por interpolación directa en pantalla en vez de 18 M de triángulos.
4. **`cebolla` / `abismo` / `helipuerto`:** fast paths geométricos por lotes y paralelismo de filas.
5. **PDFs reales:** contornos CFF/Type1 reales, métricas de las 14 fuentes estándar y ajustes finos de
   transparencias y filtros raros (JPX/JBIG2).
