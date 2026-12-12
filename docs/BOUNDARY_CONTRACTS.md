# Contratos de frontera — propuesta R18

Estado: propuesta para revisión; no API implementada ni sustitución de las políticas históricas. Base: ARCHITECTURE y QUALITY_AND_VALIDATION de la revisión pública 03d0f3cd23e5de0978c7b791db05ecd82630b3b7. Los nombres de registros siguientes son conceptuales, no nombres de clases obligatorios.

## Intercambio y autoridades

| Frontera | Entrada | Salida | Autoridad de escritura |
|---|---|---|---|
| Habilitación → adquisición | Decisión de fuente, finalidad, canal, restricciones y alcance | Captura o resultado de intento | Adquisición: artefactos inmutables y registro de intentos |
| Adquisición → refinamiento | Artefacto preservado, hash, tipo, fuente, identificador externo, fecha de captura | Observaciones específicas de fuente y localizadores | Refinamiento: resultados derivados versionados |
| Refinamiento → reconciliación | Observaciones, evidencia, versión de parser | Candidatos, relaciones, conflictos y decisiones | Reconciliación: estado operacional |
| Reconciliación → canonicalización | Cohorte congelada, evidencia, decisiones y evaluación de criterios | Grafo candidato, asignaciones URI, registro de promoción | Canonicalización: grafo y asignaciones |
| Canonicalización → publicación | Release canónico aprobado, versiones de contratos, manifiesto | Distribuciones, resolución y consultas | Publicación: artefactos derivados, nunca hechos canónicos |

Cada etapa consume una revisión identificable de sus entradas. La CLI coordina, no decide semántica. No se admite escritura directa en almacenes ajenos. Las interfaces concretas de persistencia y ejecución quedan sujetas a diseño y pruebas.

## Registros conceptuales mínimos

- Habilitación: identificador, revisión, autoridad documental, canal permitido, finalidad, base jurídica, condiciones de tratamiento y redistribución, decisión y responsable autorizado. Ausencia de decisión bloquea adquisición nueva; posesión histórica no equivale a habilitación.
- Captura: fuente, identificador externo, localizador original, instante de captura/recepción, hash y algoritmo, tipo de contenido, referencia a bytes, vía y revisión de habilitación. Intentos fallidos no se presentan como capturas válidas.
- Observación: referencia a captura, localizador dentro del artefacto, campo o relación observada, valor literal cuando proceda, interpretación, estado de evidencia, versión de parser/configuración. No emitir URI canónica.
- Candidato: identificador operacional, observaciones vinculadas, propuesta de identidad, afirmaciones y conflictos, decisiones justificadas, revisión del estado. Identificadores históricos no son automáticamente identidades jurídicas.
- Cohorte: revisión congelada de candidatos, alcance, versiones de políticas/modelo/vocabularios/shapes, resultados de criterios aplicables, decisiones de publicabilidad y autorización. No confundir aprobación estructural con autorización jurídica.
- Release: identificador de revisión, grafo aprobado, registro de promociones/correcciones, hashes de distribuciones, alcance y métricas, versiones de contratos y fecha de publicación. La revisión publicada es inmutable; la siguiente puede corregir hechos sin reutilizar identidades.

## Semántica de errores e incertidumbre

Distinguir ausencia observada, no consultado, fallo de adquisición, respuesta de error con HTTP exitoso, extracción fallida, interpretación incierta, conflicto y exclusión por política. No reducirlos a null ni a falso. Conservar evidencia de alternativas y motivo de decisión. No inventar fechas, texto o extremos de relaciones. Los cuatro niveles de verificación históricos son distintos del estado de revisión y de la autorización de publicación. Los issues operacionales no se exponen; publicar únicamente marcadores y agregados autorizados.

## Identidad y temporalidad

La reconciliación propone; canonicalización asigna. Separar identificador externo, candidato, obra, expresión, subdivisión y representación. No usar número de ley como clave global. Las reglas de URI se rigen por URI_POLICY; no fijar gramática nueva aquí. Separar fecha de emisión, publicación, vigencia jurídica, captura, procesamiento y publicación de Plaza. Una fecha de versión observada no demuestra por sí sola vigencia. Consulta temporal devuelve límites de evidencia, no rellena intervalos desconocidos. Corrección de identidad preserva resolución histórica y registra deprecación conforme a política; no reasigna una URI a otro recurso.

## Promoción y publicación

Aplicar criterios históricos C0–C0.6 y C1–C17 según clase, además de SHACL. Evaluar recursos y expresiones mutuamente dependientes como cohorte, sin publicar referencias huérfanas. La aprobación de una cohorte no implica aprobación de otra. La publicación lee una revisión aprobada y no consulta estado operacional para completar respuestas. RDF es contrato canónico; AKN y demás serializaciones son derivados. Validar XML por separado. Snapshots se construyen y validan antes de exposición; fallo conserva release anterior. La implementación de atomicidad, concurrencia y recuperación requiere diseño específico antes de producción.

## Pruebas de frontera exigibles

| Frontera | Caso positivo | Caso negativo |
|---|---|---|
| Adquisición | Hash reproducible de bytes preservados | Fuente no habilitada; error HTTP disfrazado |
| Refinamiento | Misma entrada y configuración, mismas observaciones | Campo ausente o ambiguo no inventado |
| Reconciliación | Evidencia compatible consolidada | Número compartido no fusiona normas distintas |
| Canonicalización | Cohorte con referencias completas y criterios satisfechos | SHACL válido pero publicabilidad desconocida; fecha ambigua |
| Publicación | Distribuciones y citas de una revisión identificada | Fallo de validación no cambia release activo |

Estos casos son obligaciones de diseño, no resultados de tests ejecutados. Las pruebas deberán usar fixtures autorizados o sintéticos claramente marcados.
