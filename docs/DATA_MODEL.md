# Plaza — Modelo de Datos

Este documento especifica la estructura del **grafo canónico** de Plaza: qué clases lo componen, qué propiedades las relacionan, a qué estándares internacionales se alinea, y qué extensiones costarricenses definimos.

El modelo de datos es la implementación concreta del Principio 6 (Estándares internacionales como columna). Toda decisión de modelado se resuelve primero consultando los estándares establecidos. Plaza define vocabulario propio únicamente cuando ningún estándar cubre un caso específico del derecho costarricense — y lo hace como extensión documentada, no como sistema paralelo.

Este documento describe el **contrato semántico** del grafo canónico, no su implementación de almacenamiento. La forma en que los datos se guardan (triple store, archivos versionados, base relacional materializada) es decisión de la arquitectura operacional, descrita en `ARCHITECTURE.md`.

---

## Estándares adoptados por capa

Plaza adopta estándares internacionales con responsabilidades separadas. No todos forman parte del grafo canónico de la misma manera: algunos definen clases y propiedades RDF, otros validan el grafo, otros describen superficies de publicación, y otros serializan documentos legales.

El grafo canónico de Plaza es **ELI-first**: ELI gobierna identidad, metadata legal, versionado FRBR y relaciones entre recursos normativos. Los demás estándares se incorporan según su capa específica.

| Estándar | Prefijo / formato | Capa | Rol en Plaza |
|---|---|---|---|
| [ELI](https://data.europa.eu/eli/ontology) | `eli` | Grafo canónico | Identidad de legislación, modelo FRBR, metadata legal, relaciones entre normas y versiones |
| [schema.org/Legislation](https://schema.org/Legislation) | `schema` | Grafo canónico / web | Tipo adicional para interoperabilidad con motores de búsqueda y herramientas web generales |
| [PROV-O](https://www.w3.org/TR/prov-o/) | `prov` | Grafo canónico | Procedencia de entidades, afirmaciones, actividades de procesamiento y artefactos fuente |
| [SKOS](https://www.w3.org/TR/skos-reference/) | `skos` | Grafo canónico | Vocabularios controlados: tipos de norma, emisores, estados de vigencia y tipos de subdivisión |
| [Dublin Core Terms](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/) | `dcterms` | Grafo canónico auxiliar | Metadata bibliográfica genérica cuando ELI no cubre suficientemente el caso |
| [W3C ORG](https://www.w3.org/TR/vocab-org/) | `org` | Futuro (propuesta de activación parcial) | Reservada para capa institucional futura. La propuesta de [datos parlamentarios](#datos-parlamentarios-propuesta-pendiente-de-decisión) la activa solo para órganos, membresías y cargos, si [DECISION_DATOS_PARLAMENTARIOS](DECISION_DATOS_PARLAMENTARIOS.md) se aprueba |
| [ELI-DL](https://data.europa.eu/eli/eli-draft-legislation-ontology) | `eli-dl` | Propuesto (datos parlamentarios) | Actividades, participaciones, decisiones y votos del proceso legislativo. Extiende ELI; no reemplaza a ELI en el grafo normativo |
| [FOAF](http://xmlns.com/foaf/spec/) | `foaf` | Propuesto (datos parlamentarios) | Nombre de personas (`foaf:name`, `foaf:givenName`, `foaf:familyName`); el resto del perfil de persona se toma de ELI/ELI-DL |
| [CSVW](https://www.w3.org/TR/tabular-data-model/) | JSON-LD de metadatos | Propuesto (salida) | Describe columnas, tipos y la propiedad RDF de cada columna de un CSV publicado |
| [Popolo](https://www.popoloproject.com/specs/) | JSON | Propuesto como salida opcional | Formato de intercambio para personas, mociones y votos; no es base del grafo (se traslapa con ELI-DL, ORG y FOAF) |
| [W3C Web Annotation](https://www.w3.org/TR/annotation-model/) | `oa` | Propuesto (datos parlamentarios) | Posición exacta dentro de un artefacto (`oa:SpecificResource`, `oa:FragmentSelector`); sustituye a un localizador propio |
| [Vocabularios del Parlamento Europeo](https://data.europarl.europa.eu/def/ep-roles) | SKOS | Propuesto (datos parlamentarios) | Roles, métodos de decisión, resultados y tipos de actividad que ELI-EP usa con ELI-DL; se reutilizan sus IRI donde la definición coincide |
| Plaza extensions | `plaza` | Grafo canónico | Extensiones costarricenses mínimas, documentadas explícitamente |
| [Akoma Ntoso](http://docs.oasis-open.org/legaldocml/akn-core/v1.0/) | `application/akoma-ntoso+xml` | Serialización documental | Export XML derivado para representar la estructura interna de textos legales; no gobierna la identidad canónica |
| [SHACL](https://www.w3.org/TR/shacl/) | `.ttl` shapes | Validación | Shapes versionadas que validan el grafo RDF antes de publicación |
| [DCAT](https://www.w3.org/TR/vocab-dcat-3/) | `dcat` | Catálogo | Descripción de snapshots, distribuciones, servicios y metadata de publicación |

El prefijo `plaza:` corresponde al namespace `https://plaza.cr/ontology#`. Las extensiones bajo este prefijo están documentadas en la sección correspondiente de este documento.

## Relación entre ELI y Akoma Ntoso

ELI y Akoma Ntoso se traslapan en que ambos pueden representar recursos legislativos, versiones y subdivisiones. Plaza resuelve ese traslape asignándoles responsabilidades distintas.

**ELI gobierna la identidad pública.** Toda norma, versión, artículo, transitorio o anexo que Plaza publique recibe una URI canónica definida por `URI_POLICY.md` y expresada en el grafo como recurso ELI.

**Akoma Ntoso gobierna la representación documental XML.** Cuando Plaza exporta una norma como Akoma Ntoso, el XML preserva la estructura interna del texto legal — títulos, capítulos, artículos, incisos, transitorios, anexos — pero no introduce identidades públicas alternativas. Los identificadores internos de Akoma, cuando existan, deben enlazar o corresponder a las URIs canónicas ELI/Plaza.

La regla operativa es simple: **ELI identifica; Akoma serializa.**

Por tanto, Akoma Ntoso no es requisito para canonicalizar una entidad. Una norma puede entrar al grafo canónico si satisface las reglas ELI, PROV-O, SKOS y SHACL aplicables. La representación Akoma Ntoso puede generarse después como superficie derivada de publicación.

---

## Modelo FRBR: las tres capas de identidad

ELI adopta la tri-jerarquía FRBR (Functional Requirements for Bibliographic Records). Plaza la adopta también, sin modificación. Entenderla es prerequisito para entender cualquier cosa en el grafo.

```
┌────────────────────────────────────────────────────────────────┐
│ eli:LegalResource — la obra intelectual abstracta              │
│ "La Ley del Impuesto sobre la Renta de Costa Rica"             │
│                                                                │
│ Tiene:                                                         │
│   - identidad permanente                                       │
│   - número oficial, emisor, jurisdicción                       │
│   - relaciones con otras obras (deroga, modifica, cita)        │
│                                                                │
│ NO tiene:                                                      │
│   - texto literal (eso vive en Expression)                     │
│   - formato de archivo (eso vive en Format)                    │
└────────────────────────────────────────────────────────────────┘
                              │ eli:is_realized_by
                              ▼
┌────────────────────────────────────────────────────────────────┐
│ eli:LegalExpression — realización concreta en tiempo/idioma    │
│ "La versión vigente al 2023-01-15 en español"                  │
│                                                                │
│ Tiene:                                                         │
│   - texto literal                                              │
│   - fecha de vigencia                                          │
│   - idioma                                                     │
│   - referencias a artículos y sus versiones                    │
│                                                                │
│ Múltiples por LegalResource (una por versión histórica)        │
└────────────────────────────────────────────────────────────────┘
                              │ eli:is_embodied_by
                              ▼
┌────────────────────────────────────────────────────────────────┐
│ eli:Format — manifestación en un formato específico            │
│ "Esta LegalExpression serializada en Akoma Ntoso XML"          │
│                                                                │
│ Plaza maneja Formats como resultado de content negotiation     │
│ sobre la URI de la Expression. Las Formats son efímeras        │
│ en el grafo canónico; se generan bajo demanda.                 │
└────────────────────────────────────────────────────────────────┘
```

**Por qué esto importa:** colapsar Resource y Expression en una sola entidad ("la Ley 7092" como si fuera una cosa con texto) parece conveniente pero oscurece la pregunta "¿qué decía esta ley el 15 de marzo de 2019?" — que requiere distinguir entre la obra (permanente) y sus realizaciones temporales. FRBR da vocabulario preciso para esa distinción, y Plaza lo adopta sin compromiso.

En Plaza:

- **Un LegalResource por norma.** La Ley 7092 tiene un único LegalResource, con URI permanente. Esta entidad representa "la Ley 7092 como obra intelectual" y nunca cambia de URI.
- **Un LegalExpression por cada versión histórica.** Cada vez que la Ley 7092 cambia su texto material, se crea un nuevo LegalExpression con URI propia que incluye la fecha de vigencia. Las Expressions históricas se preservan.
- **Format no se materializa en el grafo.** Se genera por content negotiation cuando un consumidor solicita una URI de Expression con un Accept header específico.

Esta decisión fija la relación con Akoma Ntoso: una exportación Akoma corresponde al nivel de `eli:Format` o a una representación serializada derivada de una `eli:LegalExpression`. No reemplaza la `LegalExpression`, no define la URI pública y no es la fuente de verdad del grafo canónico.

---

## Clases principales

### eli:LegalResource (plus schema:Legislation)

**Rol**: la norma como obra intelectual. Permanente, única por norma.

**URI**: la URI canónica sin componente de versión. Ejemplo: `https://plaza.cr/eli/cr/asamblea/1988/ley/7092`.

**Propiedades típicas**:

| Propiedad | Significado | Rango |
|---|---|---|
| `eli:id_local` | Identificador interno operacional (ej. `ley_7092`) | Literal |
| `eli:type_document` | Tipo normativo | SKOS concept (ver vocabulario controlado) |
| `eli:jurisdiction` | Jurisdicción de aplicación | SKOS concept |
| `eli:passed_by` | Órgano emisor | URI de organización (futuro) o literal |
| `eli:date_document` | Fecha de emisión | xsd:date |
| `eli:number` | Número oficial | Literal |
| `eli:first_date_entry_in_force` | Primera fecha de entrada en vigencia | xsd:date |
| `eli:date_no_longer_in_force` | Fecha de derogación total, si aplica | xsd:date |
| `eli:in_force` | Estado de vigencia actual | SKOS concept |
| `eli:is_realized_by` | Enlaces a sus LegalExpressions | URI(s) |
| `eli:amends`, `eli:amended_by` | Relaciones de modificación con otras LegalResources | URI(s) |
| `eli:repeals`, `eli:repealed_by` | Relaciones de derogación | URI(s) |
| `eli:cites`, `eli:cited_by` | Relaciones de cita | URI(s) |
| `prov:wasDerivedFrom` | Artefactos fuente de los que deriva esta entidad | URI(s) |

**También es** `schema:Legislation` por equivalencia declarada en la ontología ELI, lo cual facilita que motores de búsqueda y herramientas web genéricas entiendan el recurso sin necesidad de conocer ELI.

---

### eli:LegalExpression

**Rol**: una versión específica de la norma, con texto material en un idioma y vigente en un período.

**URI**: la URI canónica con componente de versión. Ejemplo: `https://plaza.cr/eli/cr/asamblea/1988/ley/7092/version/2023-01-15`.

**Propiedades típicas**:

| Propiedad | Significado | Rango |
|---|---|---|
| `eli:realizes` | La LegalResource que esta Expression realiza | URI |
| `eli:language` | Idioma de la expresión | SKOS concept (ISO 639-2) |
| `eli:version` | Identificador de versión | Literal |
| `eli:version_date` | Fecha de vigencia inicio de esta versión | xsd:date |
| `eli:title` | Título oficial | Literal con tag de idioma |
| `eli:title_short` | Título corto | Literal con tag de idioma |
| `eli:has_member` | Enlaces a subdivisiones (artículos) | URI(s) |
| `dcterms:description` | Descripción | Literal |
| `prov:wasDerivedFrom` | Artefactos fuente | URI(s) |

---

### eli:LegalResourceSubdivision

**Rol**: una subdivisión estructural de una LegalResource — típicamente un artículo, un transitorio, un anexo, o eventualmente un capítulo/título si la norma lo justifica.

**URI**: construida según URI_POLICY. Ejemplos:

- `https://plaza.cr/eli/cr/asamblea/1988/ley/7092/articulo/42`
- `https://plaza.cr/eli/cr/asamblea/1988/ley/7092/transitorio/i`

Como LegalResource, una Subdivision es una obra intelectual abstracta. Tiene sus propias Expressions (versiones históricas del artículo a través del tiempo).

**Propiedades típicas**:

| Propiedad | Significado | Rango |
|---|---|---|
| `eli:is_member_of` | LegalResource a la que pertenece | URI |
| `plaza:subdivision_type` | Tipo de subdivisión (articulo, transitorio, anexo) | SKOS concept |
| `plaza:subdivision_number` | Identificador natural de la subdivisión | Literal |
| `eli:is_realized_by` | Expressions históricas de esta subdivisión | URI(s) |
| `eli:amends`, `eli:repeals` | Relaciones con otras subdivisiones | URI(s) |

Nota: `plaza:subdivision_type` y `plaza:subdivision_number` son extensiones costarricenses. ELI no distingue formalmente entre artículos y transitorios porque los sistemas jurídicos europeos no siempre tienen esa figura. El derecho costarricense sí, y Plaza lo codifica explícitamente.

Estas propiedades no intentan replicar todo el modelo estructural de Akoma Ntoso dentro del grafo RDF. Representan únicamente la estructura mínima necesaria para identidad, versionado, navegación y citación. La estructura documental completa puede expresarse en exportaciones Akoma Ntoso cuando exista suficiente estructura refinada para generarlas.

---

### Subdivisiones y Expressions de subdivisiones

Así como una LegalResource tiene LegalExpressions, una LegalResourceSubdivision tiene Expressions propias. Esto permite preguntas como "¿qué decía el artículo 42 de la Ley 7092 el 15 de marzo de 2019?"

La Expression de un artículo es también una LegalExpression en términos de ELI, pero referencia a la subdivisión correspondiente:

- URI: `https://plaza.cr/eli/cr/asamblea/1988/ley/7092/articulo/42/version/2023-01-15`
- `eli:realizes`: la URI del artículo como Subdivision
- Tiene texto literal, fecha de vigencia, y procedencia propia

**Relación entre versiones de norma y versiones de artículos**: las versiones no están atadas. Una nueva versión de la norma puede resultar de cambios en uno o varios artículos; un artículo puede mantener la misma Expression a través de varias versiones de la norma si su texto no cambió. El grafo modela esto explícitamente vía `eli:has_member` en cada Expression de norma apuntando a las Expressions de artículos vigentes en esa versión.

---

## Estructura textual mínima vs estructura documental completa

El grafo canónico de Plaza modela únicamente la estructura textual necesaria para cumplir sus contratos públicos: identidad, citación, versionado, navegación y trazabilidad.

En el alcance actual, las unidades estructurales canónicas mínimas son:

- norma;
- versión de norma;
- artículo;
- versión de artículo;
- transitorio;
- anexo cuando sea necesario.

Plaza no está obligado a canonicalizar toda la microestructura documental de una norma — capítulos, títulos, secciones, párrafos, incisos, numerales — salvo cuando esa estructura sea necesaria para una URI pública, una relación jurídica, una cita verificable o una validación de integridad.

Akoma Ntoso es el formato preferente para representar esa estructura documental completa cuando Plaza la exporte como XML. El grafo RDF conserva las entidades jurídicas citables; Akoma conserva la forma documental.

---

## Relaciones entre normas

ELI provee un vocabulario rico para modelar relaciones. Plaza lo adopta tal cual, sin reinvención.

### Relaciones de modificación

| Propiedad ELI | Significado | Inverso |
|---|---|---|
| `eli:amends` | Modifica a | `eli:amended_by` |
| `eli:repeals` | Deroga a | `eli:repealed_by` |
| `eli:corrects` | Corrige (sin cambio legal) a | `eli:corrected_by` |
| `eli:changes` | Cambia (genérico; amends/repeals son subpropiedades) | `eli:changed_by` |

**Mapeo desde SCIJ**: las "afectaciones" de SCIJ se mapean a estas propiedades según el tipo de operación:

- "Deroga" → `eli:repeals`
- "Deroga parcialmente", "Reforma" → `eli:amends`
- "Corrige errata" → `eli:corrects`
- Tipos ambiguos o sin clasificación clara → `eli:changes` (propiedad genérica)

El tipo específico capturado por SCIJ se preserva como propiedad adicional cuando agrega información:

```
plaza:scij_affectation_type  "Reforma parcial"  (literal, si la clasificación de SCIJ es más específica de lo que ELI captura)
```

### Relaciones de cita

| Propiedad ELI | Significado |
|---|---|
| `eli:cites` | Esta norma cita textualmente o por referencia a otra |
| `eli:cited_by` | Esta norma es citada por otra (inverso) |

Las "concordancias" de SCIJ típicamente se mapean a `eli:cites` cuando son referencias directas entre normas, o a `plaza:concordancia_tematica` cuando son vínculos temáticos que no alcanzan la calidad de cita directa.

### Relaciones de fundamento reglamentario

| Propiedad ELI | Significado |
|---|---|
| `eli:based_on` | Esta norma se funda en otra |
| `eli:basis_for` | Esta norma es fundamento de otra (inverso) |
| `eli:applies` | Esta norma aplica a otra en sentido informativo/de conformidad, cuando la evidencia lo justifica |

Las "reglamentaciones" de SCIJ (donde un reglamento se funda en una ley) se mapean por defecto a `eli:based_on` del reglamento hacia la ley y, cuando se emite inverso, a `eli:basis_for` de la ley hacia el reglamento. `eli:applies` queda reservado para relaciones informativas/de conformidad cuando la fuente y el caso lo justifiquen; no es la relación primaria de reglamentación de la Demo.

### Relaciones de vigencia

| Propiedad ELI | Significado |
|---|---|
| `eli:commences` | Esta norma pone en vigencia a otra |
| `eli:commenced_by` | Esta norma entra en vigencia por otra (inverso) |

---

## Procedencia: PROV-O

Cada entidad en el grafo canónico carga su cadena de procedencia. La implementación sigue el patrón estándar PROV-O.

### Entidades PROV-O en Plaza

| Clase PROV | Rol en Plaza |
|---|---|
| `prov:Entity` | Toda entidad del grafo canónico (LegalResource, Expression, etc.) es también una prov:Entity |
| `prov:Activity` | Las ejecuciones de los parsers, canonicalizadores, y reconciliadores |
| `prov:Agent` | Plaza misma, cada parser identificado por versión, y las fuentes oficiales |

### Propiedades típicas de procedencia

Para cada entidad del grafo:

```turtle
<https://plaza.cr/eli/cr/asamblea/1988/ley/7092> 
    prov:wasDerivedFrom <https://plaza.cr/artifact/scij/abc123def456> ;
    prov:wasGeneratedBy <https://plaza.cr/activity/canonicalize/2026-04-20T10:15:00Z> ;
    prov:wasAttributedTo <https://plaza.cr/agent/plaza-canonicalizer-v0.1.0> .

<https://plaza.cr/activity/canonicalize/2026-04-20T10:15:00Z>
    a prov:Activity ;
    prov:startedAtTime "2026-04-20T10:15:00Z"^^xsd:dateTime ;
    prov:used <https://plaza.cr/artifact/scij/abc123def456> ;
    prov:wasAssociatedWith <https://plaza.cr/agent/plaza-canonicalizer-v0.1.0> .

<https://plaza.cr/artifact/scij/abc123def456>
    a prov:Entity ;
    prov:wasAttributedTo <https://plaza.cr/agent/source/scij-pgr> ;
    plaza:source_url "https://pgrweb.go.cr/scij/..." ;
    plaza:captured_at "2026-04-15T03:22:00Z"^^xsd:dateTime ;
    plaza:content_hash "sha256:..." .
```

Esto permite responder, para cualquier afirmación en el grafo: de qué artefacto viene, cuándo fue capturado, qué parser lo interpretó, qué versión del parser, cuándo se canonicalizó. Operacionaliza el Principio 4 (Procedencia explícita y completa).

---

## Vocabularios controlados (SKOS)

Donde ELI define tablas de valores controlados, Plaza define el equivalente costarricense como SKOS concept scheme.

### plaza:TipoNorma

Concept scheme para tipos normativos costarricenses. Concepto raíz: `plaza:TipoNorma`.

Conceptos principales (no exhaustivo; ver URI_POLICY para la lista canónica):

- `plaza:tipo-ley` (con label "Ley ordinaria" en español)
- `plaza:tipo-ley-organica`
- `plaza:tipo-decreto-ejecutivo`
- `plaza:tipo-decreto-legislativo`
- `plaza:tipo-reglamento`
- `plaza:tipo-directriz`
- `plaza:tipo-resolucion`
- `plaza:tipo-acuerdo`
- `plaza:tipo-codigo`
- `plaza:tipo-constitucion`

Cada concepto tiene equivalencia `skos:exactMatch` o `skos:closeMatch` con conceptos ELI donde existan equivalentes razonables.

### plaza:EmisorNorma

Concept scheme para órganos emisores. Concepto raíz: `plaza:EmisorNorma`.

- `plaza:emisor-asamblea`
- `plaza:emisor-poder-ejecutivo`
- `plaza:emisor-poder-judicial`
- `plaza:emisor-tse`
- `plaza:emisor-cgr`
- etc.

Esta capa está mínimamente poblada en la versión actual y se extenderá cuando la capa institucional se incorpore formalmente.

### plaza:EstadoVigencia

Concept scheme para el estado de vigencia de una norma.

- `plaza:vigente`
- `plaza:derogada`
- `plaza:suspendida`
- `plaza:anulada`
- `plaza:en-revision` (para casos donde Plaza no pudo determinar con certeza)

### plaza:TipoSubdivision

Concept scheme para tipos de subdivisiones estructurales.

- `plaza:subdivision-articulo`
- `plaza:subdivision-transitorio`
- `plaza:subdivision-anexo`
- `plaza:subdivision-capitulo` (si se modela en el futuro)
- `plaza:subdivision-titulo` (si se modela en el futuro)

---

## Extensiones costarricenses

Estas son las clases y propiedades que Plaza define bajo el prefijo `plaza:` porque ningún estándar internacional las cubre adecuadamente. Cada una está documentada con su rationale.

### plaza:subdivision_type

**Rationale**: ELI no distingue formalmente entre artículos, transitorios, anexos. El derecho costarricense sí, y esa distinción tiene consecuencias legales (un transitorio tiene régimen de vigencia diferente a un artículo permanente).

### plaza:subdivision_number

**Rationale**: el identificador natural de la subdivisión como aparece en el texto oficial (ej. "42 bis", "primero", "III").

### plaza:scij_affectation_type

**Rationale**: cuando SCIJ clasifica una afectación con un tipo más específico que lo que ELI captura (ej. "Reforma parcial con vigencia diferida"), preservamos la clasificación original para no perder información.

### plaza:concordancia_tematica

**Rationale**: las "concordancias" de SCIJ no siempre son citas directas; a veces son vínculos temáticos curados por el cuerpo editorial de SCIJ. ELI no tiene una propiedad equivalente clara, por lo que Plaza define esta propiedad explícitamente.

### plaza:content_hash

**Rationale**: hash criptográfico del contenido de una entidad, útil para verificación de integridad y detección de cambios. No hay equivalente directo en PROV-O (que maneja procedencia pero no integridad criptográfica).

### plaza:source_url, plaza:captured_at

**Rationale**: metadata básica de captura que excede lo que PROV-O modela directamente. Se usan en artefactos crudos.

### plaza:reconciliation_issue

**Rationale**: cuando Plaza detecta un conflicto entre fuentes que no puede resolver automáticamente, lo registra como `plaza:reconciliation_issue` enlazado a las entidades en conflicto. Esto operacionaliza el Principio 1 (evidencia antes que inferencia) — los conflictos quedan visibles en el grafo canónico hasta que se resuelvan.

### plaza:provisional

**Rationale**: marca una entidad como provisional, cuando se publicó con datos suficientes para ser útil pero con alguna dimensión conocida como incompleta. Permite consumidores cautelosos filtrar por entidades no-provisionales.

### plaza:AttendanceRecord, plaza:attendance_of, plaza:attendee, plaza:attendance_status

*Estado: propuesta, pendiente de decisión. Detalle y razones en [Datos parlamentarios](#asistencia-la-extensión-mínima).*

**Rationale**: ELI-DL puede decir quién participó (`eli-dl:had_participant_person`) y quién fue excusado (`eli-dl:had_excused_person`), pero no puede decir quién estaba ausente sin motivo registrado ni citar el documento que respalda cada afirmación persona-sesión. Eso es todo lo que falta; la sustitución se expresa con `eli-dl:participation_in_name_of`, la posición en el documento con W3C Web Annotation, y el resto con ELI-DL, ORG, FOAF y PROV-O.

### plaza:had_present_not_voting

*Estado: propuesta, pendiente de decisión. Detalle en [Vocabularios mínimos](#vocabularios-mínimos-skos).*

**Rationale**: persona presente en una votación que no figura a favor, en contra ni abstenida. ELI-DL solo tiene `had_voter_favor`, `had_voter_against` y `had_voter_abstention`. Lo más cercano, `osr:presenteNonVotante` del Senado italiano, es de un solo país y tiene otro dominio y rango; se enlaza con `rdfs:seeAlso`. Dominio `eli-dl:Vote`, rango `eli:Person`. Solo si el acta lo registra.

Toda extensión `plaza:` está formalizada en una ontología OWL publicada junto con el proyecto, con definiciones precisas de domain, range, y relaciones a vocabularios estándar.

---

## Datos parlamentarios (propuesta, pendiente de decisión)

**Estado.** Propuesta de un PR de documentación. No forma parte del contrato vigente hasta que se apruebe [DECISION_DATOS_PARLAMENTARIOS](DECISION_DATOS_PARLAMENTARIOS.md); [SCOPE](SCOPE.md) no cambia en este PR. Todo lo que sigue conserva la regla 1 de este documento: se agotan los estándares antes de definir algo propio.

**Qué cubre.** Datos de órganos colegiados: la Asamblea Legislativa, sus comisiones, los concejos municipales y otras instituciones con sesiones y actas. Cubre la actividad legislativa que produce las leyes: proyectos, trámites, mociones, dictámenes, sesiones, intervenciones, votaciones y asistencias; y los órganos, las personas, las membresías y las convocatorias que las rodean. Cada afirmación lleva el documento que la respalda. No cubre perfilamiento de personas ni juicios sobre desempeño.

### Estándares por responsabilidad

| Responsabilidad | Estándar | Términos principales |
|---|---|---|
| Sesión o actividad | ELI-DL | `eli-dl:Activity`, `activity_date`, `had_activity_type`, `forms_part_of`, `parliamentary_term` |
| Convocatoria | ELI-DL | `eli-dl:ForeseenActivity` (actividad prevista) |
| Participación y roles | ELI-DL | `eli-dl:Participation`, `participation_role`, `participation_in_name_of` |
| Presentes y excusados | ELI-DL | `eli-dl:had_participant_person`, `eli-dl:had_excused_person` |
| Votaciones | ELI-DL | `eli-dl:Vote`, `had_voter_favor`, `had_voter_against`, `had_voter_abstention`, `number_of_votes_*`, `decision_outcome`, `decision_method` |
| Proyectos y enmiendas | ELI-DL | `eli-dl:LegislativeProcess`, `process_number`, `process_title`, `was_submitted_by`, `AmendmentToDraftLegislationWork` |
| Órganos, membresías y cargos | W3C ORG | `org:Organization`, `org:OrganizationalUnit`, `org:Membership`, `org:Post`, `org:memberDuring` |
| Nombres de personas | FOAF | `foaf:name`, `foaf:givenName`, `foaf:familyName` |
| Procedencia y citas | PROV-O | `prov:wasDerivedFrom` (ya adoptado) |
| Tipos de sesión y estados | SKOS | conceptos de Plaza (ya adoptado) |
| Descripción de cada CSV | CSVW | metadatos JSON-LD con `propertyUrl` por columna |
| Catálogo y paquete | DCAT | ya adoptado |
| Intercambio opcional | Popolo | solo como formato de salida; no es base |

**Precedente.** El Parlamento Europeo publica [ELI-EP](https://europarl.github.io/eli-ep/), un perfil de aplicación sobre ELI y ELI-DL que usa también DCAT, W3C ORG, FOAF y PROV. Plaza sigue el mismo patrón: un perfil, no un modelo paralelo. OParl lista las personas realmente presentes en cada sesión; ORI-A agrega el rol y las horas de entrada y salida, y tiene un elemento para personas relacionadas con la reunión que no estuvieron presentes (por ejemplo, un concejal ausente), sin campo de motivo ni distinción entre ausencia con permiso y sin él.

**Popolo.** Se mantiene fuera de la base: sus personas, organizaciones y membresías repiten FOAF y ORG, y sus votos repiten ELI-DL. Sí aporta dos cosas que ELI-DL no tiene: una clase para mociones y una clase para intervenciones (`Speech`). Si se necesitan, se decide entonces; mientras tanto Popolo se genera, si alguien lo pide, desde el grafo.

### Los doce tipos de datos

Cada tipo del modelo legislativo, con lo que lo cubre. «Estándar» = ELI-DL, ORG o FOAF alcanzan tal cual. «Lista propia» = el estándar da la estructura y los valores (tipos, etapas, resultados) son conceptos SKOS de Plaza, con su fuente. «Extensión» = hizo falta definir un término `plaza:`.

| Tipo | Se modela con | Estado | Lo que falta o queda abierto |
|---|---|---|---|
| Partidos | `org:Organization` con tipo SKOS; `org:Membership` + `org:memberDuring` | Lista propia (tipo de organización) | Los datos actuales no traen un identificador oficial. |
| Diputados | `eli:Person` + `foaf:name`; `org:Membership` + `org:Post` | Estándar | `org` no tiene circunscripción: se resuelve con un `org:Post` etiquetado. |
| Intervenciones | `eli-dl:Activity` (tipo «intervención») dentro de la sesión; `had_participation` → `eli-dl:Participation` con `participation_role`; `recorded_in_a_realization_of` el acta + selector de Web Annotation | Lista propia (tipo de actividad, enlazado a `ep-activities`); rol `SPEAKER` del Parlamento Europeo | «Tipo de intervención» (punto de orden, explicación de voto, etc.): fuera por ahora, porque las actas no lo traen; la referencia es Akoma Ntoso (contenedores XML, sin vocabulario RDF). |
| Proyectos | `eli-dl:LegislativeProcess` (`process_number`, `process_title`, `was_submitted_by`) + `eli-dl:DraftLegislationWork` | Estándar | — |
| Votaciones | `eli-dl:Vote`: `had_voter_favor/against/abstention`, `number_of_votes_*`, `decision_method`, `decision_outcome` | Estándar (método y resultado, vocabularios del Parlamento Europeo) | «Presente que no vota»: `plaza:had_present_not_voting`, propio y mínimo; la ontología del Senado italiano (`osr:presenteNonVotante`, de un país) y Popolo y Open Civic Data («not voting», texto) son lo más cercano; ningún estándar internacional con IRI. |
| Trámites | `eli-dl:LegislativeProcess` `consists_of` `eli-dl:LegislativeActivity`, cada una con `occured_at_stage` → `eli-dl:ProcessStage` | Lista propia (etapas) | ELI-EP sustituyó `occured_at_stage` por `eli-dl:reading`; Plaza sigue el Turtle de ELI-DL (ver «Qué falta decidir»). |
| Mociones | De fondo, de forma y de reiteración: `eli-dl:AmendmentToDraftLegislationWork` (`amends_draft`) con tipo. De orden, revisión y apelación: `eli-dl:Activity` con `Vote` | Lista propia (tipo de moción) | En la gran mayoría de las mociones el acta no dice el tipo: sin tipo, no se afirma uno. |
| Dictámenes | `eli-dl:LegislativeProcessWork` con `legislative_process_work_type`; su votación en comisión es un `eli-dl:Vote` (`was_motivated_by`) | Lista propia (sentido, mayoría y minoría: Reglamento, art. 81 bis) | Solo se afirma lo que el documento dice. `osr:diMinoranza` (Senado italiano, de un país) describe al relator, no al dictamen: `rdfs:seeAlso`, no equivalencia. |
| Sesiones | `eli-dl:Activity`: `activity_date`, `had_responsible_organization`, `had_activity_type`, `parliamentary_term` | Lista propia (tipo de actividad: ordinaria, extraordinaria), enlazada con `skos:closeMatch` a `ep-activities` | `eli-dl:ParliamentaryTerm` no distingue periodo constitucional de legislatura anual. |
| Órganos | `org:Organization` / `org:OrganizationalUnit`, `org:subOrganizationOf` | Estándar | La integración formal rara vez consta en las actas de concejos. |
| Asistencias | `eli-dl:had_participant_person`, `had_excused_person` + `plaza:AttendanceRecord` | Extensión (la única) | Ver la sección siguiente. |
| Convocatorias | `eli-dl:ForeseenActivity`, `eli-dl:executed` | Estándar | Los datos actuales no traen convocatorias. |

En síntesis: una extensión de clase (asistencia), listas SKOS propias donde no hallamos una lista internacional reutilizable (etapas: hay listas de un solo país que cubren parte; mociones, dictamen, tipos de actividad, estado de asistencia), una propiedad mínima (presente que no vota) y el resto cubierto por ELI-DL, ORG, FOAF y los roles, resultados y métodos genéricos del Parlamento Europeo. Un vacío queda fuera por ahora: el tipo de intervención. La búsqueda previa, término por término, está en [DECISION_DATOS_PARLAMENTARIOS](DECISION_DATOS_PARLAMENTARIOS.md#qué-se-buscó-antes-de-definir-algo-propio).

### Vocabularios mínimos (SKOS)

Cada valor tiene una fuente; no se agrega ninguno sin ella. Las citas son de la Constitución Política (CP) y del Reglamento de la Asamblea Legislativa (RAL, versión actualizada de marzo de 2025). Los IRI se definen al aprobar la política de URI.

**`plaza:EtapaTramite`** (`eli-dl:ProcessStage`). La tabla `procedure-phase` del Parlamento Europeo es la fuente que ELI-EP indica para las etapas, pero describe el procedimiento legislativo ordinario de la Unión (lecturas del Parlamento y del Consejo): solo «propuesta» coincide. Hay listas de un solo país que cubren parte de las etapas, y ninguna cubre todas las de Plaza (detalle abajo); por eso las etapas son propias y cada valor cita la Constitución o el Reglamento.

| Valor | Fuente |
|---|---|
| presentación (`skos:closeMatch` `procedure-phase/PROP`, «a phase in the law-making procedure, during which a proposal is submitted to the institution adopting the legislative or non-legislative act») | CP art. 123; RAL art. 113 |
| comisión dictaminadora | RAL arts. 123 a 129 y 81 |
| consulta de constitucionalidad | RAL arts. 144 (preceptiva) y 145 (no preceptiva) |
| primer debate | CP art. 124; RAL arts. 131 a 142 |
| comisión de redacción | RAL arts. 141 y 152 |
| segundo debate | CP art. 124; RAL arts. 147 a 151 |
| sanción | CP arts. 124 y 126 |
| veto | CP arts. 125 a 128; RAL arts. 207 y 208 |
| publicación | CP arts. 124 y 129 |
| archivo | RAL arts. 81 bis, 119 y 151 |

**Referencias de un solo país** (no son estándares internacionales; se citan como nota, sin `closeMatch`). La clasificación de acciones de [Open States](https://docs.openstates.org/data/categorization/) (legislaturas de los estados de Estados Unidos) usa códigos de texto, sin IRI: `introduction` (presentación), `referral-committee` y `committee-passage*` (comisión), `reading-1` y `reading-2` (primer y segundo debate), `executive-signature` (sanción), `executive-veto` y `veto-override-*` (veto). La [Procedure ontology](http://parliament.uk/ontologies/procedure/) del Parlamento británico (`rdfs:seeAlso`) modela un procedimiento como pasos y rutas; no es una lista de etapas. **Sin par en ninguna:** comisión de redacción, consulta de constitucionalidad, publicación y archivo del proyecto (Open States tiene `became-law`, que no es la publicación, y `failure`/`withdrawal`, que no son el archivo del art. 81 bis).

**`plaza:TipoMocion`** (de fondo y de forma son enmiendas: `eli-dl:AmendmentToDraftLegislationWork`, en Akoma Ntoso `amendment`; de orden se parece a `proceduralMotions` de Akoma Ntoso, que es un contenedor XML y no un tipo; el resto las define el Reglamento y no hallamos lista internacional reutilizable. Valor de `legislative_process_work_type` si enmienda; de `had_activity_type` si no)

| Valor | Fuente |
|---|---|
| de fondo | RAL arts. 124 y 137 |
| de forma | RAL art. 152 |
| de reiteración | RAL art. 138 |
| de orden | RAL art. 153 |
| de alteración del orden del día (más estrecho que «de orden») | RAL art. 38 |
| de posposición (más estrecho que «de orden») | RAL art. 39 bis |
| de revisión | RAL art. 155 |
| de apelación | RAL art. 156 |
| delegatoria | RAL art. 161 |

**`plaza:TipoDictamen`** (valor de `legislative_process_work_type`): `dictamen`, y más estrechos `dictamen afirmativo`, `dictamen negativo`, `dictamen de mayoría` y `dictamen de minoría` (RAL art. 81 bis nombra el dictamen negativo unánime o de mayoría y el afirmativo de minoría). Se usa un estrecho solo si el documento lo dice; el sentido derivado del resultado de la votación no se publica. Un dictamen puede llevar dos valores (por ejemplo, negativo y de mayoría). `osr:diMinoranza` (Senado italiano, de un país) describe al relator, no al dictamen: se enlaza con `rdfs:seeAlso`, no como equivalente.

**Resultado de una votación** (`decision_outcome`): `ep-statuses:ADOPTED` y `ep-statuses:REJECTED`, de la tabla de estados del Parlamento Europeo que ELI-EP usa para este campo. Solo cuando el acta lo declara (Reglas v1.6, regla 5). El empate no tiene valor: los totales ya lo expresan.

**Método de votación** (`decision_method`): `ep-decision-methods:VOTE` («formal indication of a choice between two or more options»); si el acta dice que fue por mano, nominal o electrónica, el valor más estrecho de la misma tabla (`VOTE_HAND`, `VOTE_NON_ELECTRONIC_ROLLCALL`, `VOTE_ELECTRONIC_ROLLCALL`). «Unanimidad» no es un método: es un resultado que ya expresan `number_of_votes_*`.

**Tipos de actividad** (`had_activity_type`), propios para que sirvan a la Asamblea, a los concejos, a AyA o a la UCR: sesión ordinaria, sesión extraordinaria, etapa del trámite, intervención y votación. Los de `ep-activities` (`PLENARY_SITTING`, `COMMITTEE_MEETING`, `PLENARY_DEBATE_SPEECH`, `PLENARY_VOTE`, `COMMITTEE_VOTE`) están definidos para el Pleno y las comisiones del Parlamento Europeo: se enlazan con `skos:closeMatch`, no se usan como valor. Ninguna lista distingue sesión ordinaria de extraordinaria.

**Presente que no vota** (propiedad `plaza:had_present_not_voting`, dominio `eli-dl:Vote`, rango `eli:Person`): quien el acta registra como presente en la votación y que no figura a favor, en contra ni abstenido. Solo si el acta lo registra. Lo más cercano es `osr:presenteNonVotante` (ontología del Senado italiano, de un solo país; dominio `osr:Votazione`, rango `osr:Senatore`): se enlaza con `rdfs:seeAlso` y no se declara equivalencia, porque dominio y rango son otros. Popolo y Open Civic Data traen «not voting» solo como valor de texto.

**Roles** (`participation_role`, tabla `ep-roles`, genérica): `PRESIDENT` («a person who presides over a meeting, assembly or a group»), `MEMBER` («appointed member of an entity»), `MEMBER_SUBSTITUTE` («substitute member alternates with another member»), `SPEAKER` («a person who speaks»). Propio: secretaría de la sesión, porque `SECRETARY_BUREAU` es la del Buró del Parlamento Europeo y no existe uno genérico. Quien habla sin integrar el órgano no se registra (límites de privacidad).

**Fuera por ahora:** tipo de intervención (punto de orden, explicación de voto, etc.). Las actas no lo traen; la referencia futura es `speechSection` de Akoma Ntoso.

### Asistencia: la extensión mínima

ELI-DL afirma presencia (`had_participant_person`) y excusa (`had_excused_person`), pero:

1. no tiene término para «ausente sin motivo registrado». En RDF la falta de una afirmación no equivale a una ausencia. Se buscó en ELI-DL, ELI-EP, OParl, ORI-A, Popolo, Open Civic Data y la ontología del Senado italiano: ninguno tiene una propiedad RDF de ausencia sin motivo sobre una sesión (Popolo y Open Civic Data tienen «absent» y «excused» solo como opción de voto de una votación; ORI-A, esquema XML neerlandés, tiene `persoonBuitenVergadering`, «a person who has a relation with the meeting but was not present themselves», que incluye al concejal ausente pero también al proponente o al titular de una cartera, sin estado ni cita);
2. una afirmación sobre un conjunto de personas no puede llevar su propia cita. Sin una cita por persona y sesión no se puede verificar quién respalda qué.

Lo demás ya existe y se reutiliza: quien asistió **en lugar de otra persona** (por ejemplo, un regidor suplente) es una `eli-dl:Participation` de esa persona con `eli-dl:participation_in_name_of` hacia quien sustituye y el rol `MEMBER_SUBSTITUTE` del Parlamento Europeo; y la posición dentro del documento se expresa con W3C Web Annotation (`oa:hasSelector`), no con una propiedad propia.

Para cubrir solo lo que falta, Plaza define un registro por persona y sesión. Todo lo demás (sesión, órgano, rol, sustitución, persona, procedencia, posición en el documento) se expresa con ELI-DL, ORG, FOAF, PROV-O y Web Annotation.

| Término | Tipo | Uso |
|---|---|---|
| `plaza:AttendanceRecord` | clase | Una persona en una sesión: estado y cita. Es una `prov:Entity`. |
| `plaza:attendance_of` | propiedad | Sesión (`eli-dl:Activity`) a la que se refiere el registro. |
| `plaza:attendee` | propiedad | Persona (`eli:Person`). |
| `plaza:attendance_status` | propiedad | Uno de cuatro conceptos del esquema `plaza:EstadoAsistencia`. |

**Esquema `plaza:EstadoAsistencia`** (SKOS):

| Concepto | Significa | Regla con ELI-DL |
|---|---|---|
| `plaza:asistencia-presente` | El documento de la sesión la lista como presente. | Se publica también `eli-dl:had_participant_person`. |
| `plaza:asistencia-ausente-con-licencia-o-permiso` | Un documento dice que un órgano concedió licencia o permiso **para esa sesión**. | Se publica también `eli-dl:had_excused_person`. |
| `plaza:asistencia-ausente-justificado` | Un documento declara una justificación de la ausencia de esa persona, sin que conste que se concedió licencia o permiso. | Se publica también `eli-dl:had_excused_person`. |
| `plaza:asistencia-ausente-motivo-no-consta` | La persona era integrante del órgano, no figura como presente y ningún documento consultado la justifica ni la excusa. | Nada en ELI-DL: solo existe en el registro. |

**Reglas.**

- **Nunca el motivo.** No hay propiedad para el motivo ni para el texto citado. El registro apunta al documento y al lugar; quien quiera el contenido lo lee en la fuente. Así un motivo de salud no puede entrar por accidente. El estado «justificado» dice que hay justificación, no cuál.
- **Cita obligatoria.** Cada registro lleva al menos un `prov:wasDerivedFrom` a un `oa:SpecificResource` cuyo `oa:hasSource` es el artefacto (con hash) y cuyo `oa:hasSelector` es un `oa:FragmentSelector` (`rdf:value` con el fragmento y `dcterms:conformsTo` la especificación del fragmento, que define la captura; el modelo admite otras IRI además de las de su tabla). Un permiso puede citar otro documento, incluso de otro órgano: el oficio que lo pide y el acuerdo que lo respalda son dos localizadores, no uno.
- **La licencia no se extiende.** Vale solo para la sesión que el documento cubre. No se infiere continuidad.
- **«Motivo no consta» es relativo al corpus consultado.** Dice «no encontramos documento», no «no existe motivo». Se publica con la lista de documentos consultados cuando el catálogo lo permita.
- **Límites de privacidad.** Solo se registran el nombre, el cargo y el órgano de quien integra el órgano, su asistencia y su voto. No entran el motivo de una ausencia, datos de contacto o identidad, personal de apoyo ni funcionarios que asisten sin integrar el órgano, particulares que aparezcan en un acta, ni perfiles o puntajes de personas.
- **Quién cuenta como esperado.** La norma del órgano decide quién está obligado a asistir; no se presume. Solo quienes tienen la obligación establecida pueden recibir un estado de ausencia; los demás no llevan registro (ver Límites de privacidad en [DECISION_DATOS_PARLAMENTARIOS](DECISION_DATOS_PARLAMENTARIOS.md)). Ejemplo, concejos municipales (Código Municipal, Ley 7794): los regidores propietarios deben concurrir a las sesiones (art. 26 a) y los suplentes «deberán asistir a todas las sesiones del Concejo» (art. 28), así que un regidor suplente listado como ausente cuenta como ausente. Para los síndicos, propietarios y suplentes, los artículos revisados (Constitución art. 172; Código arts. 30, 32, 55 y 58) no establecen expresamente esa obligación: de ellos solo se publica `presente`. La obligación citada se verificó en una copia no oficial del texto vigente; confirmar en SINALEVI.
- **Justificación sin dueño claro.** Si el documento no deja claro a quién se aplica una justificación (por ejemplo, una sola tras una lista de varios nombres), no se asigna a nadie: esas personas no reciben estado y se marca `plaza:reconciliation_issue`. Asignarles «motivo no consta» sería falso.
- **Licencia no es justificación.** «Con licencia o permiso» exige que el documento diga que un órgano lo concedió. Una justificación declarada (incluida una incapacidad) es «justificado», aunque el Código Municipal prevea licencias por ese motivo (art. 32).

**Ejemplo** (identificadores `urn:plaza:borrador:` provisionales; la política de URI para personas y sesiones no está definida):

```turtle
@prefix eli-dl: <http://data.europa.eu/eli/eli-draft-legislation-ontology#> .
@prefix prov:   <http://www.w3.org/ns/prov#> .
@prefix oa:     <http://www.w3.org/ns/oa#> .
@prefix rdf:    <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix eprole: <https://data.europarl.europa.eu/def/ep-roles/> .
@prefix plaza:  <https://plaza.cr/ontology#> .

<urn:plaza:borrador:sesion/S1> a eli-dl:Activity ;
    eli-dl:had_participant_person <urn:plaza:borrador:persona/A> ;      # presente
    eli-dl:had_excused_person     <urn:plaza:borrador:persona/B> ;      # con permiso
    eli-dl:had_participation [ a eli-dl:Participation ;                 # suplente: asistió en nombre de B
        eli-dl:had_participant_person <urn:plaza:borrador:persona/D> ;
        eli-dl:participation_in_name_of <urn:plaza:borrador:persona/B> ;
        eli-dl:participation_role eprole:MEMBER_SUBSTITUTE ] .

<urn:plaza:borrador:asistencia/1> a plaza:AttendanceRecord ;
    plaza:attendance_of <urn:plaza:borrador:sesion/S1> ;
    plaza:attendee <urn:plaza:borrador:persona/A> ;
    plaza:attendance_status plaza:asistencia-presente ;
    prov:wasDerivedFrom [ a oa:SpecificResource ;
        oa:hasSource <urn:plaza:borrador:artefacto/sha256-ACTA-S1> ;
        oa:hasSelector [ a oa:FragmentSelector ; rdf:value "#/tables/0" ;
            dcterms:conformsTo <http://tools.ietf.org/rfc/rfc6901> ] ] .

<urn:plaza:borrador:asistencia/2> a plaza:AttendanceRecord ;
    plaza:attendance_of <urn:plaza:borrador:sesion/S1> ;
    plaza:attendee <urn:plaza:borrador:persona/B> ;
    plaza:attendance_status plaza:asistencia-ausente-con-licencia-o-permiso ;
    prov:wasDerivedFrom                                   # otro documento, dos localizadores
      [ a oa:SpecificResource ; oa:hasSource <urn:plaza:borrador:artefacto/sha256-ACTA-DIRECTORIO> ;
        oa:hasSelector [ a oa:FragmentSelector ; rdf:value "#/texts/820" ; dcterms:conformsTo <http://tools.ietf.org/rfc/rfc6901> ] ] ,
      [ a oa:SpecificResource ; oa:hasSource <urn:plaza:borrador:artefacto/sha256-ACTA-DIRECTORIO> ;
        oa:hasSelector [ a oa:FragmentSelector ; rdf:value "#/texts/574" ; dcterms:conformsTo <http://tools.ietf.org/rfc/rfc6901> ] ] .

<urn:plaza:borrador:asistencia/3> a plaza:AttendanceRecord ;
    plaza:attendance_of <urn:plaza:borrador:sesion/S1> ;
    plaza:attendee <urn:plaza:borrador:persona/C> ;
    plaza:attendance_status plaza:asistencia-ausente-motivo-no-consta ;   # no aparece en ninguna propiedad de ELI-DL
    prov:wasDerivedFrom [ a oa:SpecificResource ;
        oa:hasSource <urn:plaza:borrador:artefacto/sha256-ACTA-S1> ;
        oa:hasSelector [ a oa:FragmentSelector ; rdf:value "#/tables/0" ;
            dcterms:conformsTo <http://tools.ietf.org/rfc/rfc6901> ] ] .
```

Los identificadores y los fragmentos son ilustrativos. El fragmento se analizó con `rapper` sin errores de sintaxis. Con el mismo patrón se generó Turtle a partir de dos sesiones reales (un Plenario y un concejo municipal); los resultados y lo que no calzó están en la descripción del PR.

**Publicación.** Cada tabla se publica como CSV con metadatos CSVW (cada columna con su `propertyUrl`) y el conjunto se describe con DCAT. Las asistencias por persona identificada son datos personales de funcionarios públicos: su publicación requiere la revisión especializada que exige [GOVERNANCE](GOVERNANCE.md) y la evaluación de finalidad del Principio 8.

**Límites de esta propuesta.** No define URIs para personas, órganos ni sesiones (extensión pendiente de URI_POLICY, como anticipa [ARCHITECTURE](ARCHITECTURE.md)). No define horas de entrada y salida (ORI-A sí las tiene). No cubre los vacíos de la tabla de tipos. No es un cambio de código ni de esquemas.

---

## Ejemplo completo: la Ley 7092

Para ilustrar cómo el modelo opera en conjunto, este es un fragmento del grafo canónico para la Ley del Impuesto sobre la Renta (Ley 7092 de 1988):

```turtle
@prefix eli: <http://data.europa.eu/eli/ontology#> .
@prefix schema: <https://schema.org/> .
@prefix prov: <http://www.w3.org/ns/prov#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix plaza: <https://plaza.cr/ontology#> .

# LegalResource (la obra intelectual)
<https://plaza.cr/eli/cr/asamblea/1988/ley/7092>
    a eli:LegalResource, schema:Legislation ;
    eli:id_local "ley_7092" ;
    eli:type_document plaza:tipo-ley ;
    eli:jurisdiction "CRI" ;
    eli:passed_by plaza:emisor-asamblea ;
    eli:date_document "1988-04-21"^^xsd:date ;
    eli:number "7092" ;
    eli:first_date_entry_in_force "1988-05-24"^^xsd:date ;
    eli:in_force plaza:vigente ;
    eli:is_realized_by <https://plaza.cr/eli/cr/asamblea/1988/ley/7092/version/original>,
                       <https://plaza.cr/eli/cr/asamblea/1988/ley/7092/version/2023-01-15> ;
    eli:amended_by <https://plaza.cr/eli/cr/asamblea/2018/ley/9635> ;
    prov:wasDerivedFrom <https://plaza.cr/artifact/scij/norm_7092_metadata_abc123> .

# LegalExpression vigente (la realización actual)
<https://plaza.cr/eli/cr/asamblea/1988/ley/7092/version/2023-01-15>
    a eli:LegalExpression ;
    eli:realizes <https://plaza.cr/eli/cr/asamblea/1988/ley/7092> ;
    eli:language "spa" ;
    eli:version_date "2023-01-15"^^xsd:date ;
    eli:title "Ley del Impuesto sobre la Renta"@es ;
    eli:has_member <https://plaza.cr/eli/cr/asamblea/1988/ley/7092/articulo/1/version/2023-01-15>,
                   <https://plaza.cr/eli/cr/asamblea/1988/ley/7092/articulo/42/version/2023-01-15> ;
    prov:wasDerivedFrom <https://plaza.cr/artifact/scij/norm_7092_text_def456> .

# Una subdivisión (el artículo 42)
<https://plaza.cr/eli/cr/asamblea/1988/ley/7092/articulo/42>
    a eli:LegalResourceSubdivision ;
    eli:is_member_of <https://plaza.cr/eli/cr/asamblea/1988/ley/7092> ;
    plaza:subdivision_type plaza:subdivision-articulo ;
    plaza:subdivision_number "42" ;
    eli:is_realized_by <https://plaza.cr/eli/cr/asamblea/1988/ley/7092/articulo/42/version/2023-01-15> .
```

Este fragmento es semánticamente autocontenido: un consumidor que entiende ELI + PROV-O + SKOS puede procesar este grafo sin conocer nada específico de Plaza, excepto las extensiones documentadas explícitamente.

La representación Akoma Ntoso de esta misma norma sería una serialización XML derivada de estas entidades y del texto refinado. No se muestra aquí porque no forma parte del grafo canónico RDF. Sus identificadores internos deben corresponder a las URIs ELI/Plaza cuando representen recursos canónicos.

---

## Reglas de modelado

Cuando se agrega una nueva clase de información al grafo, estas reglas aplican:

**1. Agotar estándares RDF primero.** Antes de crear una propiedad `plaza:`, agotar ELI, schema.org/Legislation, Dublin Core, PROV-O y SKOS. La mayoría de necesidades del grafo canónico están cubiertas por ellos.

**2. No convertir serializaciones en modelo canónico.** Akoma Ntoso se consulta para exportaciones XML y estructura documental, pero no desplaza la identidad ELI ni obliga a duplicar en RDF toda la microestructura documental.

**3. Extensiones `plaza:` requieren documentación.** Toda propiedad nueva bajo el prefijo `plaza:` se documenta en este documento con su rationale. No hay extensiones silenciosas.

**4. Las extensiones preservan compatibilidad.** Un consumidor que conoce solo los estándares debe poder procesar el grafo ignorando las propiedades `plaza:` sin perder las relaciones fundamentales. Nunca una extensión `plaza:` reemplaza una propiedad ELI equivalente — la acompaña.

**5. Los concept schemes SKOS se mapean a estándares cuando sea posible.** Cada concepto `plaza:` que tenga equivalente razonable en un vocabulario estándar (ej. tabla de tipos ELI) se vincula con `skos:exactMatch` o `skos:closeMatch`.

**6. Versionado del modelo.** El modelo de datos se versiona junto con la ontología Plaza. Cambios compatibles (agregar clases, agregar propiedades opcionales, agregar conceptos SKOS) incrementan minor. Cambios incompatibles (retirar clases, cambiar domain/range, redefinir semántica) requieren major y convivencia con la versión anterior.

---

## Relación con otras políticas

- [`PRINCIPLES.md`](PRINCIPLES.md) — Principio 6 (estándares como columna) y Principio 4 (procedencia explícita) gobiernan este documento.
- [`URI_POLICY.md`](URI_POLICY.md) — define las URIs que las entidades de este modelo llevan.
- [`ARCHITECTURE.md`](ARCHITECTURE.md) — describe cómo el grafo canónico se produce y se almacena.
- [`QUALITY_AND_VALIDATION.md`](QUALITY_AND_VALIDATION.md) — define SHACL shapes que validan conformidad de instancias concretas a este modelo.
- [`VERSIONING.md`](VERSIONING.md) — define cómo se versiona la ontología Plaza misma.
- [`DECISION_DATOS_PARLAMENTARIOS.md`](DECISION_DATOS_PARLAMENTARIOS.md) — propuesta de alcance que habilita (o no) la sección de datos parlamentarios.
