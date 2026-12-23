# Changelog

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/). Versionado semántico desde 1.0.0.

## [Sin publicar]

### Cambiado
- `/tarifas/traductor` y `/tarifas/`: aranceles del CTPCBA vigentes desde el 1/1/2027 (alrededor de +10 %), con los ejemplos recalculados y el año de los títulos de la página de traductor en 2027.
- `/tarifas/`: valores del CPCIBA llevados de noviembre a diciembre de 2026 (+1,9 %), también en los ejemplos y los enlaces precargados.
- `/tarifas/`: tarifario de la FCEDU-UNER de diciembre de 2026 (antes, agosto) y vigencia de la AATI desde el 10/12/2026, sin cambio de valores.
- `sitemap.xml`: fechas de modificación reales y sin las páginas de privacidad.
- Código sin comentarios en JS, CSS y HTML (123 quitados); las explicaciones viven en el README y el CHANGELOG, y la procedencia de las escalas del monotributo pasó a los campos `fuente` y `vigencia`.

### Agregado
- `/contractor`: calculadora en las dos direcciones (oferta en USD → sueldo neto equivalente; sueldo → USD a pedir), con las fórmulas en `js/calc.js` y sus tests.
- `/tarifas/`: índice y páginas por oficio (programador, diseñador, community manager, traductor) con valores de referencia de CPCIBA, CTPCBA, AATI y FCEDU-UNER, cada uno con fecha y enlace. Fuentes y mantenimiento en `docs/fuentes-tarifas.md`.
- El presupuestador acepta `horas`, `tarifa`, `moneda`, `margen`, `gastos` y `adelanto` en la URL, para enlazarlo precargado.
- Preguntas frecuentes visibles y datos estructurados (`WebApplication` + `FAQPage`) en `/monotributo`, `/presupuesto` y `/empleado-vs-freelance`.
- La tabla del monotributo está escrita en el HTML de la calculadora (antes la armaba el JS), con un test que la compara contra `js/monotributo-data.js`.
- Enlazado interno: la home enlaza las seis guías, cada guía cierra con "Seguí con", y el índice de guías enlaza las herramientas.
- `twitter:card` en todas las páginas con Open Graph.
- Enlaces de afiliados de Wise y Binance en la guía de cobros del exterior, con `rel="sponsored"`, aviso de transparencia al pie y política en "Sobre este sitio".

## [1.0.0] — 2026-09-07

Primera versión etiquetada. El sitio está en producción desde agosto de 2026; esta versión marca el momento en que el repo pasó a ser público con licencia, tests y CI.

### Agregado
- Licencia MIT.
- Fórmulas extraídas a `js/calc.js` como funciones puras, con 9 tests (`node --test`).
- Escalas del monotributo en un único archivo, `js/monotributo-data.js`, compartido por las dos herramientas que las usan.
- Última cotización conocida guardada en `localStorage`: si DolarApi no responde, la calculadora sigue con ese valor y avisa su antigüedad.
- Tabs navegables con teclado (flechas, Home, End), enlace "Saltar al contenido" y `aria-pressed` en el botón de tema.
- Fallback de portapapeles cuando la Clipboard API no está disponible.
- CI en GitHub Actions: tests, ESLint, html-validate, chequeo de links internos y Lighthouse con umbrales.
- README con arquitectura y decisiones; CONTRIBUTING, SECURITY y plantillas de issues.

### Cambiado
- Todo el JavaScript en `js/`, sin scripts en línea; el CSP ya no necesita `unsafe-inline`.
- El select de rubros usa claves semánticas en vez de rangos como valor; los enlaces compartidos antiguos siguen funcionando.
- Un único `js/tema.js` para el modo claro/oscuro en todas las páginas (antes estaba copiado en once y faltaba en tres).
- Cajas de texto medidas en `em` en vez de `ch`, ticker con alto reservado y fuentes de respaldo con métricas ajustadas: CLS de 0,16 a 0,03 en la home y de 0,14 a 0,00 en las guías.

### Quitado
- Placeholder de AdSense, configuración de Render y otros restos de despliegues anteriores.
