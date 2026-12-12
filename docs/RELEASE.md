# Plaza 1.0 — puerta de aceptación propuesta

Alcance inicial delimitado y autorizado, no cobertura nacional presumida. Todos los criterios requieren evidencia y revisión; ninguno se considera cumplido por este documento.

| Criterio | Evidencia requerida | Trabajo responsable |
|---|---|---|
| Acceso y derechos | Fuentes habilitadas, licencia y revisión | OBS-01, LAB-01, INF-02-05 |
| Identidad permanente | Registro, casos de colisión y estabilidad | INF-03 |
| Grafo ELI-first | Mapeo, vocabularios SKOS y relaciones | INF-04 |
| Temporalidad | Consultas a fecha y casos frontera | INF-05 |
| Procedencia y calidad | PROV-O, SHACL, cotejo y puerta de publicación | INF-06 |
| Distribución | RDF, JSON-LD, AKN, DCAT, manifiesto | INF-07 |
| Acceso AI-facing | URI, REST, MCP, citas y errores | INF-08 |
| Reutilización | Prueba externa independiente | INF-02-04, COM-01 |
| Integración | Versión, documentación, operación y autorización | INF-02-05 |

Antes de activar servicios: comprobar dominio, titularidad, capacidad de mantenimiento, seguridad, recuperación y responsable operativo. No confundir ensayo con producción. Si un criterio falla, mantener estado pre-lanzamiento; cualquier reducción del alcance contractual requiere decisión explícita.

## Cobertura contractual pendiente de ratificación

ACCESS_SURFACES también contempla feed Atom y representación HTML auxiliar con negociación de contenido. INF-08 debe contemplarlos en su revisión de contrato; no se eliminan por omisión. INF-07 debe comprobar manifiesto, métricas y retención conforme a VERSIONING y QUALITY_AND_VALIDATION. No se añaden identificadores de tareas sin revisar su alcance y esfuerzo. SPARQL, análisis temporal avanzado y webhooks siguen siendo superficies futuras según el contrato histórico.
