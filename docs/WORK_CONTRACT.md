# Contrato de trabajo

## Autoridades
Issues: trabajo y estado. PR: entrega y revisión. main: conocimiento integrado. Git: historia. Projects: vista opcional derivada. No mantener un log manual paralelo.

## Estados
`proposed` → `ready` → `claimed` → `in-progress` → `review` → `done` (issue cerrado). Una sola etiqueta de estado en issues abiertos. `blocked` es transversal: excluye del trabajo disponible aunque conserve estado. Mantenedor confirma reclamación, aceptación y reapertura; colaborador comunica avance y puede devolver tarea a ready con handoff. No hay expiración automática. PR rechazado devuelve a in-progress o proposed según causa; cierre sin aceptación se registra como cancelación, no done.

## Ready gate
Pregunta y resultado, iniciativa u operación, insumos accesibles, alcance y exclusiones, entregable, criterio observable, dependencias, riesgo, esfuerzo S/M/L orientativo y revisión requerida. Verificar acceso desde un colaborador nuevo, no desde la máquina del autor. No marcar ready con autorización o evidencia pendiente.

## Entrega y conocimiento
Entrega por issue o PR vinculado: base Git cuando corresponda, alcance, archivos, evidencia, método, pins, pruebas y resultados reales, límites, pendientes, próxima acción. Hallazgo persistente: pregunta, fuente (URL, fecha, versión, localizador, condiciones), observación, inferencia separada, verificación y referencias. Hash si se preserva copia; no demuestra autenticidad. Referenciar en lugar de duplicar. No imponer esquema global antes del piloto.

El mantenedor puede trasladar una entrega textual a un PR con atribución y confirmación del participante, sin firmar declaraciones en su nombre.

## Revisión
Mecánica: cambios menores inequívocos. Independiente: afirmaciones sustantivas, métodos y datos. Humana especializada: interpretación jurídica, publicación, comunicaciones oficiales. No autoaprobar resultados sustantivos; sin revisor, mantener review. Merge no certifica verdad jurídica. Resultados negativos reproducibles son válidos. Correcciones conservan motivo y procedencia cuando sea legítimo.

## Correspondencia editorial de estados

Los identificadores internos de estado no son etiquetas adicionales. En GitHub se representan como `propuesto` (proposed), `disponible` (ready), `asignado` (claimed), `en-curso` (in-progress), `revisión` (review), `aceptado` (done) y `cancelado` (cierre sin aceptación). `bloqueado` corresponde a blocked. Las vistas de Projects derivan de estos estados; no mantienen una segunda autoridad.
