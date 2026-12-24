# Código de terceros

Lo que en BloodPDF no es original, con su origen y su licencia.

| Origen | Licencia | Qué viene de ahí |
|---|---|---|
| [`pkg/pdf`](https://github.com/anomalyco/blood), © 2026 Anomaly | MIT | `pdfsrc/`, con el cifrado y los límites añadidos |
| [pdf.js](https://github.com/mozilla/pdf.js), © Mozilla y colaboradores | [Apache-2.0](licencias/Apache-2.0.txt) | El decodificador JPEG 2000 (`jpx.blood`), gran parte de JBIG2 (`jbig2.blood`), las métricas de las 14 fuentes estándar (`metrics.blood`) y las tablas de codificación (`fontenc.blood`) |
| Anacleto, de [vgb95](https://github.com/vgb95), en [PDF arena](https://github.com/devruso-php-caca/pdf-arena), © 2026 devruso and contributors | MIT | El decodificador CCITT (`ccitt.blood`) y los parches Coons y tensor (`interp.blood`, `paint_type67`) |

Las partes de pdf.js y de Anacleto están reescritas en Blood y modificadas. `pkg/image`, de Anomaly
(MIT), es una dependencia: no hay copia en este repositorio.

La licencia MIT de `pkg/pdf` y de Anacleto es el mismo texto que [LICENSE](LICENSE), con sus autores:

- Copyright (c) 2026 Anomaly
- Copyright (c) 2026 devruso and contributors
