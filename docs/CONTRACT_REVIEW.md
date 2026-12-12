# Revisión de integración contractual

Interpretaciones de diseño propuestas para ratificación; no modifican los ocho documentos históricos. Cada proyecto responsable debe resolver su punto antes de implementar la conducta afectada.

| ID | Cláusulas | Propuesta y prueba de aceptación | Responsable |
|---|---|---|---|
| CR-01 | ARCHITECTURE: sustratos; QUALITY: correcciones; VERSIONING: snapshots | Revisiones publicadas inmutables, corrección en revisión sucesora con PROV-O; verificar hash de snapshot anterior intacto. | INF-06/07 |
| CR-02 | QUALITY C4, C7, C11, C15 | Evaluar cohorte conjunta con cierre referencial; publicar atómicamente o rechazar sin efectos parciales. | INF-04/06 |
| CR-03 | URI_POLICY: reglas duras; QUALITY: errores de identidad | Deprecar URI errónea, mantener resolución y explicar sucesión; no reasignar. Probar URI anterior y nueva. | INF-03/08 |
| CR-04 | URI_POLICY: versión vigente y normas derogadas; DATA_MODEL: FRBR | Distinguir recurso y representación vigente; si no hay vigencia demostrada, declarar ausencia o incertidumbre, sin inventar una versión. Definir códigos y negociación antes de implementar. | INF-05/08 |
| CR-05 | QUALITY: exposición de issues, has_open_issue, C4 | Marcador público sin referencia operacional sensible; decidir representación compatible con modelo y SHACL. Probar que no filtra detalles. | INF-04/06 |
| CR-06 | ARCHITECTURE: cada triple rastreable; QUALITY C2 | Procedencia por afirmación material y vínculo a evidencia preservada; distinguir triples estructurales derivados y su transformación. Definir granularidad RDF y probar recorrido inverso. | INF-06 |
| CR-07 | ACCESS_SURFACES: superficies actuales; VERSIONING: pre-lanzamiento | Interpretar superficies como contratos previstos, no servicios disponibles. Verificar README y documentación de capacidades antes de publicar. | INF-08 |
| CR-08 | LICENSING: CLA, vía comercial; GOVERNANCE; ver LICENSING_PROPOSAL | Adoptar DCO ordinario condicionado a entrada en vigor; no ofrecer relicenciamiento comercial ni presumir titularidad. | Mantenedores autorizados |

No se declara cotejo exhaustivo de cada propiedad, estándar externo o condición jurídica. No reducir criterios C0–C17 ni garantías de identidad por conveniencia.
