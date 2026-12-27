# Decisión propuesta: datos parlamentarios y asistencia

**Estado:** propuesta, sin decisión. No modifica [SCOPE](SCOPE.md) ni ningún contrato mientras no sea aprobada por una persona legitimada (ver [GOVERNANCE](GOVERNANCE.md)). Formato según GOVERNANCE: problema, alternativas, razones, alcance, autoridad, condiciones y revisión.

## Problema

Plaza contempla modelar leyes. Este PR contempla modelar la actividad legislativa que las produce: proyectos, trámites, sesiones, votaciones y asistencia.

## Qué se propone decidir

1. **Alcance.** Admitir en el alcance de Plaza la actividad legislativa (proyectos, trámites, mociones, dictámenes, sesiones, intervenciones, votaciones y asistencia) y las sesiones de cualquier órgano colegiado (concejos municipales, instituciones como el AyA o la UCR), con las exclusiones de SCOPE vigentes (sin perfilado privado, sin publicación no autorizada).
2. **Estándares.** Adoptar ELI-DL, FOAF, CSVW, W3C Web Annotation (solo selectores de posición) y los vocabularios del Parlamento Europeo (roles, métodos y resultados de decisión, tipos de actividad) que ELI-EP usa con ELI-DL; activar W3C ORG solo para órganos, membresías y cargos; usar PROV-O, SKOS y DCAT como ya están adoptados; admitir Popolo únicamente como formato de salida opcional.
3. **Extensión.** Aprobar la extensión mínima de asistencia descrita en [DATA_MODEL](DATA_MODEL.md#asistencia-la-extensión-mínima): una clase, tres propiedades y un esquema SKOS de cuatro estados (presente; ausente con licencia o permiso; ausente, justificado; ausente, motivo no consta).
4. **Vocabularios.** Aprobar los vocabularios SKOS mínimos de [DATA_MODEL](DATA_MODEL.md#vocabularios-mínimos-skos) (etapa del trámite, tipo de moción, tipo de dictamen, resultado y método de votación, tipos de actividad y roles). Cada valor propio tiene su fuente en la Constitución o en el Reglamento de la Asamblea; donde un estándar tiene el concepto, se reutiliza y no se define otro.

## Alternativas consideradas

| Alternativa | Razón por la que no se elige |
|---|---|
| Un perfil propio completo de «parlamento» (modelo paralelo) | Contradice el Principio 6 y REPOSITORY_MAP; duplica ELI-DL. |
| Popolo como base | Se traslapa con ELI-DL, ORG y FOAF en personas, organizaciones, membresías y votos; Plaza ya es ELI-first. Aporta clases de moción e intervención que ELI-DL no tiene: se retoman si esos datos se necesitan. |
| Solo ELI-DL, sin extensión | No puede expresar «ausente sin motivo registrado», ni la cita por persona y sesión, ni la sustitución. Sin eso, la falta de un dato se leería como ausencia o como presencia. |
| Reusar `eli-dl:Participation` para el registro de asistencia | Afirma que la persona participó. Una persona ausente no participó; el estándar quedaría con un significado falso. |
| Registrar el motivo de la ausencia | Expone motivos de salud y otros datos sensibles (Ley 8968, Principio 8). Se descarta: el registro solo apunta al documento. |
| No hacer nada | Deja el trabajo en un proyecto sin hogar canónico y pierde la compatibilidad con ELI-EP y con otros perfiles ELI-DL. |

## Razones

- Compatibilidad: el Parlamento Europeo ya usa el mismo patrón (ELI-EP sobre ELI, ELI-DL, ORG, FOAF, PROV y DCAT). En el nivel de sesión, OParl lista a los presentes y ORI-A registra también a las personas ausentes, sin motivo.
- Mínimo: la extensión cubre solo lo que falta, siguiendo las reglas 1 a 4 de DATA_MODEL; la ausencia sin motivo solo existe en el registro, y presencia y excusa se publican además con ELI-DL.
- Verificable: cada afirmación lleva el documento y el lugar que la respalda; el motivo nunca se copia.

## Límites de privacidad

Lo que se registra son actos públicos de un cargo público. Entra solo el nombre, el cargo y el órgano de quien integra el órgano, su asistencia y su voto.

Queda fuera, siempre:
- el motivo de una ausencia (solo se dice que hay justificación, no cuál);
- datos de contacto y de identidad (cédula, domicilio, teléfono, correo);
- el personal de apoyo y los funcionarios que asisten sin integrar el órgano (alcaldía, secretaría, asesores);
- los particulares que aparecen en un acta (invitados, vecinos, quienes exponen);
- cualquier perfil, puntaje o ranking de una persona.

La publicación de asistencias con nombre propio requiere además la revisión especializada de GOVERNANCE y la evaluación de finalidad del Principio 8.

## Qué se buscó antes de definir algo propio

Fuentes revisadas: ELI-DL y ELI-EP (incluidos sus vocabularios `ep-roles`, `ep-activities`, `ep-decision-methods` y `ep-statuses`), tablas de autoridad de la Oficina de Publicaciones de la UE (`role`, `event`, `procedure-phase`), W3C ORG, Akoma Ntoso 3.0 (OASIS), Popolo, Open Civic Data, OParl, ORI-A, ParlaMint (TEI), W3C Web Annotation la ontología del Senado italiano (OSR, de un solo país), la clasificación de acciones de Open States (Estados Unidos) y la Procedure ontology del Parlamento británico. «Estándar» significa organismo internacional o de varios países; «un país» significa una ontología de un parlamento.

| Término de Plaza | Lo más cercano (fuente, tipo) | Veredicto |
|---|---|---|
| `plaza:AttendanceRecord`, `attendance_of`, `attendee`, `attendance_status` | Ninguno. ELI-DL: `had_participant_person` y `had_excused_person` («a person that was excused from a meeting or another kind of activity») cubren presente y excusado, sin cita por persona ni «ausente sin motivo». Popolo y Open Civic Data: «absent» y «excused» son opciones de voto, no asistencia a una sesión; Popolo `Event.attendee` y OParl `participant` no llevan estado. ORI-A (un país, XML): `persoonBuitenVergadering`, una persona con relación con la reunión que no estuvo presente (incluye al concejal ausente, al proponente y al titular de una cartera), sin estado ni cita. ParlaMint: sin ausencia. | Propio: no hallamos estándar internacional con IRI; el neerlandés es XML, de un país y no distingue estado. |
| Estados «ausente, con licencia o permiso» y «ausente, justificado» | `eli-dl:had_excused_person` (estándar): ya se publica junto con el registro. La distinción entre licencia concedida y justificación declarada viene del Código Municipal (art. 32). | Se reutiliza ELI-DL para «excusado»; la distinción la hace el Código Municipal (art. 32) y no hallamos lista internacional que la tenga: propia. |
| «Ausente, motivo no consta» | Ninguno. | Propio: no hallamos lista internacional que la tenga. |
| Sustitución (quien asiste en lugar de otra persona) | `eli-dl:Participation` + `participation_in_name_of` (estándar) con rol `ep-roles:MEMBER_SUBSTITUTE` («substitute member alternates with another member»). | Reutilizado; no se define propiedad propia. |
| Posición de la cita dentro del documento | W3C Web Annotation: `oa:SpecificResource`, `oa:FragmentSelector` con `rdf:value` y `dcterms:conformsTo` (Recomendación 2017). | Reutilizado; no se define propiedad propia. |
| Roles: presidencia, integrante, suplente, orador | `ep-roles:PRESIDENT`, `MEMBER`, `MEMBER_SUBSTITUTE`, `SPEAKER` (vocabulario de un órgano que ELI-EP indica para `participation_role`). ParlaMint: `#chair`, `member`, `replacement`. | Reutilizados. |
| Rol: secretaría de la sesión | `ep-roles:SECRETARY_BUREAU` (solo del Buró del Parlamento Europeo); ParlaMint `secretary` (anotación de corpus). | Propio: no hallamos rol genérico. |
| Tipos de actividad: sesión (ordinaria, extraordinaria), intervención, votación | `ep-activities:PLENARY_SITTING`, `COMMITTEE_MEETING`, `PLENARY_DEBATE_SPEECH`, `PLENARY_VOTE`, `COMMITTEE_VOTE` (definidos para el Pleno y las comisiones del Parlamento Europeo); Akoma Ntoso `speech`; Popolo `Speech`; OSR `Intervento` (un país). Ninguna lista distingue sesión ordinaria de extraordinaria. | Propios, para que sirvan a concejos, AyA o UCR; enlazados con `skos:closeMatch` a los de `ep-activities`. |
| Resultado: aprobada, rechazada | `ep-statuses:ADOPTED` («agreed, voted, successfully concluded»), `REJECTED` («being refused»). | Reutilizados. |
| Resultado: empatada | Ninguno; los totales de `number_of_votes_*` lo expresan. | No se define. |
| Método de votación | `ep-decision-methods:VOTE`, `VOTE_HAND`, `VOTE_*_ROLLCALL`, `VOTE_*_SECRET`; OSR `tipoVotazione` (un país). «Conteo» y «unanimidad» no son métodos. | Reutilizados; no se definen valores propios. |
| Etapa: presentación | `procedure-phase/PROP` («a proposal is submitted to the institution adopting the act»). | `skos:closeMatch`. |
| Etapas: comisión, consulta de constitucionalidad, debates, redacción, sanción, veto, publicación, archivo | Internacional: `procedure-phase` describe el procedimiento ordinario de la UE (lecturas, conciliación, firma de los presidentes). De un solo país: Open States (Estados Unidos; códigos de texto sin IRI): `referral-committee`, `committee-passage*`, `reading-1`, `reading-2`, `executive-signature`, `executive-veto`, `veto-override-*`; Procedure ontology del Parlamento británico (modela pasos y rutas, no es una lista); OSR `FaseIter` (Italia, genérica). | Propias, con fuente en la Constitución o el Reglamento. Las referencias de un país se citan como nota o `rdfs:seeAlso`, sin `closeMatch`. Sin par en ninguna: comisión de redacción, consulta de constitucionalidad, publicación y archivo. |
| Moción de fondo y de forma | `eli-dl:AmendmentToDraftLegislationWork`; Akoma Ntoso `amendment`; `ep-activities:PLENARY_AMEND`. | Reutilizado el concepto; el subtipo (fondo, forma) es del Reglamento. |
| Mociones de orden, alteración, posposición, revisión, apelación, reiteración, delegatoria | Akoma Ntoso `proceduralMotions` (contenedor XML); Popolo `Motion.classification` (texto libre: adjournment, closure…). | Propias: el Reglamento las define y no hallamos lista internacional reutilizable. |
| Dictamen afirmativo / negativo | Ninguno. | Propio: lo define el Reglamento (art. 81 bis); no hallamos lista internacional. |
| Dictamen de mayoría / de minoría | OSR `diMinoranza` («1 se un relatore è di minoranza»; un país; describe al relator, no al dictamen). El RAL art. 81 bis nombra el dictamen unánime, de mayoría y afirmativo de minoría. | Propio, mínimo: `dictamen de mayoría` y `dictamen de minoría`, solo si el documento lo dice; `rdfs:seeAlso` a `osr:diMinoranza` (no es equivalente: aquel describe al relator). |
| Presente que no vota | OSR `presenteNonVotante` («pur essendo presente non partecipa alla votazione»; un país; dominio `osr:Votazione`, rango `osr:Senatore`); Popolo y Open Civic Data «not voting» (valor de texto). | Propio, mínimo: `plaza:had_present_not_voting` (dominio `eli-dl:Vote`, rango `eli:Person`), solo si el acta lo registra; `rdfs:seeAlso` a `osr:presenteNonVotante`. No se declara equivalencia porque los dominios y rangos son otros. |
| Tipo de intervención | Akoma Ntoso `pointOfOrder`, `declarationOfVote`, `questions`, `personalStatements`, etc. (estándar OASIS, contenedores XML sin IRI). | Fuera por ahora: las actas no traen el tipo. Pendiente, con Akoma Ntoso como referencia. |

**Plaza no define** propiedad de sustitución ni de localizador, métodos «conteo» y «unanimidad», resultado «empatada» ni roles que ya existen en `ep-roles`. **Define:** un registro de asistencia (3 propiedades y 4 estados), un presente-que-no-vota, las etapas, los tipos de moción y dictamen (con mayoría y minoría), los tipos de actividad y la secretaría de la sesión. El motivo de cada término propio es el mismo: no hallamos una lista internacional reutilizable que lo cubra; no se afirma que sea una figura exclusiva de Costa Rica.

## Alcance de esta decisión

Incluye: la tabla de estándares, la tabla de los doce tipos de datos, los vocabularios mínimos y la extensión de asistencia en DATA_MODEL, y las referencias en [REFERENCES](REFERENCES.md).

No incluye: código, esquemas SHACL ni JSON Schema, ontología OWL, grafo, API ni MCP; publicación de datos; política de URI para personas, órganos y sesiones; horas de entrada y salida; valores de «tipo de intervención» (las Reglas y el Reglamento no los traen), la distinción mayoría/minoría de un dictamen y el término para el «presente sin votar».

## Autoridad

Decide quien legitima GOVERNANCE para cambios de alcance y arquitectura. La publicación de datos con nombre propio (asistencias de personas identificadas) requiere además revisión especializada. Quien propone no aprueba.

## Condiciones previas y pendientes

1. [LICENSING_TRANSITION](LICENSING_TRANSITION.md) indica no aceptar aportes sustantivos hasta cumplir las condiciones de entrada en vigor: el mantenedor decide si esta propuesta espera.
2. Si se aprueba: actualizar SCOPE con una línea de alcance; ampliar URI_POLICY (ARCHITECTURE ya anticipa que la capa institucional lo requiere).
3. Confirmar la regla de quién cuenta como ausente en un concejo: regidores propietarios y suplentes sí (Código Municipal, arts. 26 a y 28); síndicos, no establecido en los artículos revisados, así que solo se publica su presencia. Confirmar el texto en SINALEVI.
4. Confirmar que una justificación declarada (incluida una de salud) se publica solo como «ausente, justificado», sin motivo, y que cuando no se sabe a quién aplica no se asigna.
5. Decidir la tabla de equivalencia entre la legislatura anual y el periodo constitucional, que `eli-dl:ParliamentaryTerm` no distingue.
6. Verificar con el ELI Registry que la versión de ELI-DL citada es la vigente (el archivo Turtle consultado no declara versión). Esto incluye la etapa del trámite: el Turtle de ELI-DL usa `occured_at_stage` y ELI-EP la reemplazó por `eli-dl:reading`.
7. Confirmar los dos términos mínimos propios (`plaza:had_present_not_voting` y los dictámenes de mayoría y de minoría): ninguna lista internacional con IRI los cubre; las ontologías del Senado italiano que se les parecen son de un solo país y describen otra cosa.
8. Tipo de intervención (punto de orden, explicación de voto, etc.): queda fuera hasta que las actas lo traigan; la referencia es Akoma Ntoso.

## Prueba de que alcanza

Se recorrió, desde la presentación hasta el segundo debate (sin datos de sanción, veto ni publicación), un expediente real de la legislatura 2026-2027 (el 25206: presentación, comisión dictaminadora, votación en la Comisión de Redacción, primer y segundo debate en el Plenario), con las tablas de DATA_MODEL y sin datos de personas más allá de la asistencia y el voto. Resultado: el Turtle generado es válido (642 triples) y usa los diez tipos que el caso tiene; no aparecen partidos ni convocatorias. Tres cosas no calzaron: el acta no dice el sentido del dictamen, así que no se afirma; el tipo de 5 de las 23 mociones ligadas al expediente por cercanía no consta; y los presentes que no figuran en la tabla de votación (3 diputados en cada debate) se publican con `plaza:had_present_not_voting`. Las fuentes con las que se probó no forman parte del PR.

## Revisión

Reconsiderar cuando exista el primer conjunto publicado, o si ELI-DL cambia el perfil de asistencia, o si la revisión especializada rechaza la publicación de asistencias nominales.
