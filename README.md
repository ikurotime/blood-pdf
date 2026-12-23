# BloodPDF

Lector/rasterizador de PDF escrito en **Blood** (`0.0.19`), pensado como adaptador para
[PDF arena](https://pdf-arena.com/). Lee un PDF, interpreta su contenido y dibuja páginas a PPM
(`P6`) sin dependencias nativas obligatorias (usa `pkg/image` de Blood para JPEG).

## Estado

- **Conformidad de la arena: 56/56** pruebas del corpus `conforme.py`
  (filtros Flate/ASCIIHex/ASCII85/RunLength/LZW/CCITT G3 y G4/DCT, espacios de color
  Gray/RGB/CMYK/Indexed/Separation/DeviceN/Lab, sombreados 1–7, patrones teselados y de sombreado,
  transparencia alfa/multiplicar/grupos/knockout/SMask, imágenes, fuentes Type3/TrueType/Type0/CFF(bbox)/
  Type1(bbox)/estándar, CMaps embebidos, Identity-V, recorte de texto, capas OCG/OCMD, anotaciones /AP,
  CropBox, cifrado RC4 y AES-128).
- **Estabilidad:** 37/37 casos `aguanta` + fuzz 150/150; los 187 PDFs hostiles (incluido fuzz) terminan
  limpios: 67 dibujan y 120 devuelven error controlado, sin cierres, cuelgues ni picos de memoria.
- **Monstruos de la arena:** **16/16 sesiones `ok` y 0 errores** (fractal, gigapixel, abismo, malla,
  infinito ×3, babel ×2, oráculo, firmamento, enigma, guiones, ovillo, cebolla y helipuerto).
- **Monstruos reducidos:** variantes pequeñas de fractal, abismo, gigapixel, infinito, malla, babel,
  oráculo, firmamento, enigma, guiones y cebolla se abren y dibujan.

## Uso

```sh
blood build -o bloodpdf
./bloodpdf fichero.pdf LADO_PX PREFIJO PAGINA [PAGINA...]
```

Protocolo de adaptador de la arena (`medir/adaptadores/comun.h`):

- Abre el PDF una vez, dibuja cada página pedida con el lado mayor a `LADO_PX` en
  `PREFIJO_pN.ppm` (PPM binario `P6`).
- Escribe una línea JSON por paso en `stdout`:
  `motor`, `abrir`, `pagina` (con `n`, `s`, `pt`, `px`) o `pagina` con `error`.

Ejemplo:

```sh
./bloodpdf /tmp/conforme-out/base_devicergb.pdf 1000 /tmp/salida 1
# {"paso":"motor","nombre":"BloodPDF","version":"0.1.0"}
# {"paso":"abrir","s":0.0005,"paginas":1}
# {"paso":"pagina","n":1,"s":0.02,"pt":[200.000,200.000],"px":[1000,1000]}
```

### Añadirlo a PDF arena

En el repo de la arena, el binario compilado se copia a `lectores/bin/bloodpdf` y se añade
`medir/contrincantes/bloodpdf.json`:

```json
{
  "id": "bloodpdf",
  "orden": 99,
  "nota": "motor propio en Blood",
  "autor": "tu-usuario",
  "repo": "https://github.com/tu-usuario/blood-pdf",
  "comando": "estandar"
}
```

La receta de compilación en `medir/arena.py` (`compilar()`) puede ser simplemente:

```python
trabajos.append(('bloodpdf', ['sh', '-c',
    'cd lectores/blood-pdf && blood build -o ../../bin/bloodpdf']))
```

(Clonando antes este repo en `lectores/blood-pdf`, o usando una etiqueta fijada.)

## Arquitectura

| Fichero | Responsabilidad |
|---|---|
| `main.blood` | CLI/adapter: argumentos, eventos JSON, lectura/escritura, PPM |
| `pdfsrc/` | Copia vendorizada de `pkg/pdf` (MIT, Anomaly) con parser, xref, object streams y filtros; añade `security.blood` con handler estándar (RC4/AES-128) y descifrado de streams/strings |
| `pdfutil.blood` | Acceso a objetos, filtros de stream (Flate, AHx, A85, RLE, LZW, CCITT, DCT passthrough) y predictores PNG/TIFF |
| `ccitt.blood` | Decodificador CCITT G3 1-D y G4 (T.4/T.6) a bitmap 1-bit |
| `func.blood` | Funciones PDF tipo 0/2/3/4 (calculadora PostScript con seno/coseno en grados), espacios de color y sombreados |
| `fastfunc.blood` | Evaluadores rápidos verificados para funciones PostScript tipo 4: mapas iterados de Mandelbrot con/sin trampas (oráculo/firmamento) y redes de Feistel (enigma) con SIMD `i32x8`/`i16x16`, más fallback al intérprete general |
| `raster.blood` | Matrices, caminos, aplanado de Bézier, cobertura por scanline (4 muestras verticales adaptativas y cobertura horizontal analítica), buckets por fila, rasterizado en bandas paralelas, trazos con inglete/bisel/redondo, guiones, composición alfa/blend ISO (incluye Multiply/Screen/Difference/Luminosity), clips por runs de fila y caché de texturas de Form XObject |
| `interp.blood` | Intérprete de contenido: estado gráfico, `q/Q`, `cm`, colores, caminos, `Do` (Form/Image), `sh`, patrones, `gs`, texto/fuentes, marcado OCG/OCMD, anotaciones; tokenizador PDF rápido y cachés de fuentes/patrones/texturas |
| `util.blood` | Formateo y utilidades |

## Tests

```sh
blood check
blood test
blood lint main.blood util.blood raster.blood func.blood fastfunc.blood interp.blood pdfutil.blood ccitt.blood core_tests.blood pdfsrc/*.blood pdfsrc/parse/*.blood
```

`blood lint` sin argumentos incluye avisos de la dependencia `pkg/image`; los ficheros propios lintan a 0.

## Limitaciones y siguientes pasos

- **Rendimiento:** las 16 sesiones de monstruos ya terminan dentro del límite oficial (`ok`), con
  tiempos locales de ~0,03–15,9 s; `gigapixel` (inflado Flate de 6,4 GB), `enigma` (100 000 rondas
  Feistel por píxel) y `malla` (18 M de triángulos) siguen siendo los más costosos. `gigapixel` usa
  ~6 GB de RSS para mantener imagen + buffer inflado.
- **Límites defensivos:** el parser admite ficheros de hasta 4 GB, xref de 8 M, streams descomprimidos
  de hasta 1 GB (8 GB en imágenes grandes) y recorrido iterativo del árbol de páginas; la pila `q/Q`
  se limita a 64 copias con tope de anidamiento para PDFs hostiles.
- **Trazos:** guiones (`/D`, `d`) con fast path subpíxel, inglete/bisel/redondo; los trazos de longitud
  cero con remate redondo y los rectángulos alineados tienen fast paths verificados.
- **Fuentes:** TrueType embebido (simple y CID) se dibuja con contornos reales; CFF/Type1 y fuentes
  estándar 14 usan de momento cajas basadas en `FontBBox`/métricas aproximadas (suficiente para las
  pruebas de conformidad, no para tipografía fina). No hay extracción de texto.
- **Semántica fina:** grupos de transparencia no aislados con mezclas complejas, cifrado con contraseña
  de usuario, `/EncryptMetadata false` en todos los casos, shadings tipo 0 muestreados y algunos filtros
  raros (JPX/JBIG2) quedan como trabajo futuro.
