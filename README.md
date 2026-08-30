# MeritorIA

**Memoria de aportaciones para el sexenio de investigación (CNEAI-ANECA).**
Aplicación web de un único fichero HTML. Sin servidor, sin instalación, sin backend:
todo ocurre en el navegador con la clave de OpenAI de la propia persona usuaria.

👉 https://fborrasumh.github.io/meritoria/

## Qué resuelve

Preparar un sexenio no consiste en elegir cinco publicaciones y pegar sus indicadores.
Desde la convocatoria de 2024, la CNEAI evalúa a partir de la **narrativa de indicios de
relevancia e impacto** que redacta la persona solicitante, exige **uso responsable de
indicadores** (normalizados, con las citas contextualizadas y excluyendo autocitas),
**identificador persistente y depósito en repositorio** para cada aportación, y la
concreción de la **aportación propia según la taxonomía CRediT**. MeritorIA reúne ese
trabajo en un solo sitio.

## Qué hace

| Pestaña | Función |
|---|---|
| **Ajustes** | Clave de OpenAI, campo de evaluación (los 15, con subcampos 6.1/6.2/6.3 y 7.1/7.2), tramo de seis años y cuadro para pegar el texto de la convocatoria vigente. |
| **Aportaciones** | Alta por DOI (OpenAlex + Crossref) o importación de los trabajos del tramo desde ORCID. Recupera citas, FWCI, percentil de citación normalizado, estado de acceso abierto y **cuenta las autocitas** cruzando los trabajos citantes con el identificador de autor. |
| **Selección** | Puntuación orientativa 0–100 con desglose visible y propuesta automática de 5 principales + 2 sustitutorias, respetando el tope de extraordinarias del campo. |
| **Narrativa** | Redacción de los indicios de relevancia e impacto anclada a los datos verificados: lo que falta queda como `[completar]` en vez de inventarse. Pase crítico que relee el texto como lo haría la comisión. |
| **Auditoría** | Identificador persistente, depósito, año dentro del tramo, roles CRediT en coautorías, declaración de uso de IA generativa, límite de extraordinarias y concentración en un mismo medio. |
| **Memoria** | Exportación a `.docx`, `.md` o portapapeles. |

## Cómo se usa

1. Abre la app y pega tu clave de OpenAI en **Ajustes**. Se guarda solo en tu navegador
   (`localStorage`) y viaja únicamente a la API de OpenAI.
2. Indica tu ORCID, el campo de evaluación y los años del tramo.
3. Pega el texto de la resolución vigente para tu campo. Es opcional, pero recomendable:
   los criterios cambian cada año y así la redacción se ajusta a ellos.
4. Carga las aportaciones candidatas, asigna las cinco principales y redacta.
5. Revisa. **La narrativa la firmas tú.**

## Criterios de referencia

La aplicación trae de serie los criterios generales de la
*Resolución de 10 de diciembre de 2025, de la Comisión Nacional Evaluadora de la Actividad
Investigadora* ([BOE-A-2025-26118](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2025-26118)),
junto con los criterios específicos y el máximo de aportaciones extraordinarias de cada
campo. Se usan como respaldo cuando no se pega el texto de la convocatoria.

## Aviso

Herramienta de apoyo **sin valor oficial**. La puntuación es una heurística propia para
ordenar candidatas entre sí, no el baremo de la comisión evaluadora. Los criterios
aplicables son siempre los de la resolución vigente publicada en el BOE.

## Fuentes de datos

- [OpenAlex](https://openalex.org) — metadatos, citas, FWCI, percentil normalizado, acceso abierto.
- [Crossref](https://www.crossref.org) — metadatos de respaldo.
- [OpenAI API](https://platform.openai.com) — redacción y revisión crítica.

## Licencia

MIT — Fernando Borrás Rocher, Universidad Miguel Hernández de Elche.
