# Mapa del repositorio — candidato de transición

El árbol reserva hogares, no acredita implementación. Los proyectos organizan trabajo; las capas organizan producto. Issues es autoridad de estados; las fichas no duplican backlog. Los contratos históricos están recuperados; las tensiones pendientes se registran en CONTRACT_REVIEW.md.

## Fronteras

Adquisición → refinamiento → reconciliación → canonicalización → publicación. Las etapas consumen resultados de la anterior mediante contratos explícitos, no escriben en almacenes ajenos. Core y funciones transversales puras no importan etapas; CLI compone. Adaptadores por fuente viven dentro de adquisición/refinamiento. Identidad candidata no equivale a URI emitida. Validación inspecciona cohortes antes de promoción y snapshots antes de entrega; SHACL no prueba veracidad. Publicación solo lee estado canónico autorizado. No hay acceso externo a estado operacional.

## Autoridades

Artefacto crudo inmutable por hash; estado operacional mutable y no público; grafo canónico con URIs permanentes y correcciones auditadas; snapshots inmutables. Los formatos derivados no son autoridades independientes. Conflictos y ausencia no se convierten en hechos. Los registros de referencia no duplican vocabularios. Los archivos de prueba viven en tests/fixtures, no data/fixtures. No incluir bases, secretos, evidencia sin autorización ni rutas privadas en Git.

## Hogares

- `programs/`: Fichas de programas y proyectos; estados de tareas exclusivamente en Issues.
- `research/`: Resultados revisados, métodos y evidencia autorizada; no datos privados.
- `research/legal/`: Fichas normativas y jurisprudenciales con localizadores.
- `research/institutional/`: Investigación institucional y alternativas de acceso; no expedientes personales.
- `research/comparative/`: Estudios comparados y límites de transferencia.
- `research/corpus/`: Inventarios, cobertura y protocolos comparables.
- `research/audits/`: Resultados reproducibles y defectos documentados.
- `research/experiments/`: Experimentos aislados, sin autoridad canónica.
- `research/methods/`: Protocolos de investigación revisados.
- `research/publications/`: Informes autorizados y anexos reproducibles.
- `src/plaza/`: Código compartido; cinco capas funcionales y módulos transversales sin almacenes propios.
- `src/plaza/core/`: Tipos de frontera y contratos comunes; sin I/O ni dependencia de etapas.
- `src/plaza/acquisition/`: Ejecuta vías habilitadas y preserva artefactos inmutables; no interpreta.
- `src/plaza/acquisition/scij/`: Adaptador de adquisición SCIJ; sin parser ni identidad canónica.
- `src/plaza/acquisition/gaceta/`: Adaptador de adquisición de publicación oficial; sin interpretación.
- `src/plaza/refinement/`: Extracción determinista y normalización específica de fuente; no fusiona identidades.
- `src/plaza/refinement/scij/`: Parser SCIJ y localizadores de evidencia.
- `src/plaza/refinement/gaceta/`: Extracción documental de La Gaceta y localizadores.
- `src/plaza/reconciliation/`: Candidatos, conflictos, relaciones y estado operacional mutable; no emite URI pública.
- `src/plaza/canonicalization/`: Promoción de cohortes cualificadas a RDF; asignación de URI y registro de promoción.
- `src/plaza/publication/`: Presenta exclusivamente grafo canónico aprobado; no modifica hechos.
- `src/plaza/publication/export/`: Serializaciones y distribuciones derivadas.
- `src/plaza/publication/access/`: Resolución URI, REST, MCP y citación desde grafo aprobado.
- `src/plaza/identity/`: Reglas puras de identidad; candidatos en reconciliación, emisión solo en canonicalización.
- `src/plaza/temporal/`: Semántica temporal y consultas puras; no confunde fecha de captura con vigencia.
- `src/plaza/provenance/`: Tipos y funciones de procedencia compartidos; no inventa evidencia.
- `src/plaza/validation/`: Validación jurídica-operacional y estructural; no autoriza publicación por sí sola.
- `src/plaza/cli/`: Composición y ejecución explícita de etapas; no lógica de dominio.
- `ontology/`: Modelo RDF y vocabularios versionados; no segundo modelo canónico.
- `ontology/vocabularies/`: Conceptos SKOS y extensiones documentadas.
- `ontology/mappings/`: Mapeos ELI, PROV-O, schema.org y representaciones derivadas.
- `schemas/`: Contratos de intercambio y validación versionados.
- `schemas/shacl/`: Shapes del grafo; no certifican verdad jurídica.
- `schemas/jsonschema/`: Contratos de intercambio JSON cuando se aprueben.
- `schemas/xml/`: Validación de exportaciones XML derivadas.
- `registry/`: Registros de referencia; no duplicar conceptos SKOS ni estado operacional.
- `registry/sources/`: Habilitación, autoridad documental y restricciones de fuentes.
- `registry/identifiers/`: Política y registro de asignación; estado operativo fuera de Git salvo publicación aprobada.
- `data/`: Solo muestras, manifiestos y catálogo autorizados; no almacenes operacionales.
- `data/manifests/`: Manifiestos públicos de distribuciones aprobadas.
- `data/catalog/`: Catálogo DCAT y referencias de releases.
- `tests/`: Pruebas reales, sin placeholders que aparenten éxito.
- `tests/unit/`: Reglas puras y unidades.
- `tests/integration/`: Fronteras y composición.
- `tests/regression/`: Defectos reproducidos y corregidos.
- `tests/conformance/`: Contratos semánticos y formatos.
- `tests/e2e/`: Flujo completo con evidencia autorizada.
- `tests/fixtures/`: Único hogar de fixtures de prueba autorizados o sintéticos.
- `ops/`: Operación y entrega; sin lógica de dominio.
- `ops/release/`: Construcción, validación y publicación atómica.
- `ops/deployment/`: Configuración no secreta y despliegue autorizado.
- `ops/runbooks/`: Procedimientos de mantenimiento y recuperación.
- `ops/monitoring/`: Salud operacional sin exposición de datos internos.
- `examples/`: Ejemplos de reutilización; distinguir ilustrativo de operativo.
- `examples/queries/`: Consultas reproducibles.
- `examples/api/`: Consumo REST.
- `examples/mcp/`: Consumo MCP.
- `examples/reuse/`: Pruebas de reutilización independiente.
- `.github/workflows/`: CI real cuando existan verificaciones ejecutables; no checks ficticios.
- `src/plaza/publication/export/rdf/`: Serialización derivada rdf; no modifica el grafo.
- `src/plaza/publication/export/jsonld/`: Serialización derivada jsonld; no modifica el grafo.
- `src/plaza/publication/export/akn/`: Serialización derivada akn; no modifica el grafo.
- `src/plaza/publication/export/dcat/`: Serialización derivada dcat; no modifica el grafo.
- `src/plaza/publication/access/resolver/`: Superficie resolver sobre estado canónico publicado.
- `src/plaza/publication/access/api/`: Superficie api sobre estado canónico publicado.
- `src/plaza/publication/access/mcp/`: Superficie mcp sobre estado canónico publicado.
- `programs/observatorio/`: Programa permanente; proyectos abiertos sin asignación automática.
- `programs/laboratorio/`: Programa permanente; proyectos abiertos sin asignación automática.
- `programs/infraestructura/`: Programa permanente; proyectos abiertos sin asignación automática.
- `programs/comunidad/`: Programa permanente; proyectos abiertos sin asignación automática.
- `programs/observatorio/OBS-01/`: Acceso efectivo a información jurídica. Resultado: Solicitud autorizada y respuesta o cierre documentado. Referencia: docs/PORTFOLIO.md. Responsable no asignado.
- `programs/observatorio/OBS-02/`: ¿De quién es la ley?. Resultado: Informe revisado y publicado. Referencia: docs/PORTFOLIO.md. Responsable no asignado.
- `programs/observatorio/OBS-03/`: Modelos internacionales. Resultado: Estudio comparado con límites de transferencia. Referencia: docs/PORTFOLIO.md. Responsable no asignado.
- `programs/laboratorio/LAB-01/`: Cualificación del corpus. Resultado: Muestra auditada, defectos y límites reproducibles. Referencia: docs/PORTFOLIO.md. Responsable no asignado.
- `programs/laboratorio/LAB-02/`: Interoperabilidad. Resultado: Protocolo validado de comparación. Referencia: docs/PORTFOLIO.md. Responsable no asignado.
- `programs/laboratorio/LAB-03/`: Auditoría computacional. Resultado: Investigación reproducible con pregunta delimitada. Referencia: docs/PORTFOLIO.md. Responsable no asignado.
- `programs/infraestructura/INF-01/`: Recuperación tecnológica. Resultado: Inventario probado y decisiones de recuperación. Referencia: docs/PORTFOLIO.md. Responsable no asignado.
- `programs/infraestructura/INF-02/`: Primer producto de datos. Resultado: Muestra autorizada con procedencia y validación. Referencia: docs/PORTFOLIO.md. Responsable no asignado.
- `programs/comunidad/COM-01/`: Piloto de contribución. Resultado: Participante nuevo entrega una contribución revisada; aprendizaje registrado. Referencia: docs/PORTFOLIO.md. Responsable no asignado.
- `programs/infraestructura/INF-03/`: Identidad jurídica. Resultado: Identidades y URIs aprobadas y verificadas. Referencia: docs/PORTFOLIO.md. Responsable no asignado.
- `programs/infraestructura/INF-04/`: Grafo canónico. Resultado: Grafo ELI-first con vocabularios y relaciones verificadas. Referencia: docs/PORTFOLIO.md. Responsable no asignado.
- `programs/infraestructura/INF-05/`: Temporalidad jurídica. Resultado: Consultas por fecha con límites explícitos. Referencia: docs/PORTFOLIO.md. Responsable no asignado.
- `programs/infraestructura/INF-06/`: Procedencia y validación. Resultado: Trazabilidad y puertas de publicación comprobadas. Referencia: docs/PORTFOLIO.md. Responsable no asignado.
- `programs/infraestructura/INF-07/`: Distribución abierta. Resultado: Distribuciones estándar reproducibles. Referencia: docs/PORTFOLIO.md. Responsable no asignado.
- `programs/infraestructura/INF-08/`: Superficies de acceso. Resultado: URI, REST y MCP con citas verificables. Referencia: docs/PORTFOLIO.md. Responsable no asignado.

## Contratos pendientes

Los seis contratos técnicos están presentes y conservan autoridad. Resolver interfaces concretas, formatos, dependencias ejecutables, tratamiento de errores y correcciones de grafo antes de implementar. No inventar contratos a partir del árbol.
