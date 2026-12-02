# MeritorIA

**Memoria de aportaciones para el sexenio de investigación (CNEAI-ANECA), con bibliometría narrativa.**
Aplicación web de un único fichero HTML, sin servidor: todo ocurre en el navegador. La IA es opcional y funciona con la clave de cada persona (OpenAI, Google Gemini o Anthropic Claude).

👉 https://fborrasumh.github.io/meritoria/ · Idiomas: español (por defecto), inglés y portugués (`?lang=en`, `?lang=pt`).

## Qué hace

| Paso | Función |
|---|---|
| **Convocatoria** | Solicitante, ORCID, campo de evaluación (15 campos y subcampos), tramo, supuesto de conciliación (4 aportaciones, 24 puntos), idioma de los textos de la solicitud y criterios de la convocatoria vigente. |
| **Aportaciones** | Alta por DOI (OpenAlex + Crossref), importación de los trabajos del tramo desde ORCID o alta manual. Recupera citas, FWCI, percentil normalizado y acceso abierto, y **cuenta las autocitas** cruzando hasta 400 trabajos citantes con tu identificador de autor. |
| **Selección** | Estimación orientativa 0–10 por las cinco dimensiones del baremo (progreso 10 %, impacto científico 60 %, social 10 %, ciencia abierta 10 %, preferente 10 %), suma frente al umbral de 30 (o 24) y propuesta de principales y sustitutorias respetando el tope de extraordinarias del campo. |
| **Indicios** | Formulario por bloques y composición en vivo del **breve resumen** y de los **indicios de calidad e impacto** (máx. 4.000 caracteres cada uno) en el orden exigido: 1 progreso, 2 impacto científico, 3 impacto social, 4 ciencia abierta. Fuente única de citación con fecha de consulta. Revisión automática de lo que un comité podría objetar. Opcional: «Pulir con IA» y «Leer como la comisión». |
| **Revisión** | Requisitos formales (número de aportaciones, tramo, identificador persistente, depósito, CRediT, extraordinarias, longitud) y circunstancias reductoras (reiteración en un medio, autoría sin justificar). |
| **Memoria** | Exportación a Word (sin red), Markdown, CSV y portapapeles; proyecto en JSON. |
| **Guía e Indicadores** | Bibliometría narrativa: las cinco narrativas, qué indicador usar según la edad de la aportación, cómo elegir la fuente única, el baremo y los errores frecuentes; catálogo de 24 indicadores con qué miden, cómo leerlos y sus cautelas. |

## La IA propone, el código comprueba

- Los textos se **componen sin IA** a partir de lo que escribe la persona; la IA solo los pule si se le pide.
- Cuando la IA redacta, el código monta los cuatro bloques en orden, **detecta cifras que no están en los datos**, menciones a bases distintas de la fuente única, índice h, comparaciones con colegas, el impacto de revista como argumento principal y normalizados en obras de dos años o menos.
- La estimación 0–10 mide **cuánta evidencia se ha documentado** en cada dimensión. Es una heurística propia para comparar candidatas, no la puntuación del comité.

## Privacidad

Todo se guarda en el navegador (IndexedDB). OpenAlex y Crossref reciben solo el DOI o el ORCID consultado. El proveedor de IA recibe los datos de una aportación solo cuando se pide una redacción o una revisión, con correos y el nombre de la persona enmascarados, y antes del primer envío se muestra lo que sale. Los proyectos de la versión 1 se recuperan automáticamente.

## Límites

- Sin valor oficial. Los criterios cambian en cada convocatoria: contrasta siempre la resolución vigente (la app trae la Resolución de la CNEAI de 10 de diciembre de 2025, la convocatoria BOE-A-2025-26119 y el baremo de ANECA de diciembre de 2025).
- OpenAlex subestima citas frente a Web of Science y Scopus y clasifica peor los tipos documentales: revisa cada registro.
- La revisión automática detecta patrones; no anticipa el juicio del comité. La narrativa la firma la persona solicitante.
- En el campo 10, el tope de extraordinarias de Artes (hasta cinco) no se distingue del de Historia (dos).

## Autoría y crédito

Fernando Borrás Rocher (Universidad Miguel Hernández de Elche) · ORCID [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573).

La guía, el catálogo de indicadores, la orientación por antigüedad, la elección de fuente única, las circunstancias reductoras, los errores frecuentes y parte de la revisión automática **adaptan y traducen** contenidos de [«Bibliometría narrativa para sexenios de investigación»](https://adelvaz.github.io/bibliometria-narrativa/), de Ángel M. Delgado-Vázquez ([ORCID 0000-0003-2461-8553](https://orcid.org/0000-0003-2461-8553)), con licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es). Cambios: selección y reescritura, traducción al inglés y al portugués, integración en la revisión automática y en la estimación por dimensiones, y expediente de ejemplo propio con datos ficticios inspirado en sus casos comentados.

Fuentes: Torres-Salinas, D.; Orduña-Malea, E.; Delgado-Vázquez, Á.; Arroyo-Machado, W. (2024). *Fundamentos de Bibliometría Narrativa*. https://doi.org/10.5281/zenodo.10512837 · Hicks, D. et al. (2015). The Leiden Manifesto for research metrics. *Nature*, 520, 429–431. https://doi.org/10.1038/520429a

## Cómo citar

Borrás Rocher, F. (2026). *MeritorIA* (v2.0.0) [Software]. Zenodo. https://doi.org/10.5281/zenodo.22169735

## Licencia

Código: MIT (véase [LICENSE](LICENSE)). Los contenidos adaptados de Delgado-Vázquez conservan su licencia CC BY 4.0.
