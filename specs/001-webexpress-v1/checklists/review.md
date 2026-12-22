# Checklist de revisión integral: WebExpress v1

**Propósito**: Evaluar integridad, claridad, consistencia y cobertura de los requisitos antes de generar tareas.
**Creación**: 2026-12-21
**Función**: [WebExpress v1](../spec.md)
**Enfoque**: Integral, incluida UI/UX; opción A elegida por el usuario.
**Profundidad**: Estándar, priorizada por impacto.
**Responsable y momento**: Responsable del producto o revisor documental, antes de `$speckit-tasks`.

**Nota**: Checklist personalizado generado mediante `$speckit-checklist`; no contiene pruebas de implementación.
**Propiedad de revisión**: Las casillas pertenecen al revisor. Solo se marca `[x]` cuando determina que el criterio de calidad del requisito está satisfecho.
**Significado**: `[x]` acredita revisión de requisitos, no desarrollo terminado. Todos los puntos nuevos se dejan pendientes de evaluación.

Referencias: Spec = [spec.md](../spec.md); Plan = [plan.md](../plan.md); UI = [ui-ux.md](../ui-ux.md); Modelo = [data-model.md](../data-model.md); Contrato = [application.md](../contracts/application.md); Operación = [operations.md](../contracts/operations.md); Guía = [quickstart.md](../quickstart.md); Checklist base = [requirements.md](./requirements.md).

Los marcadores Gap, Ambiguity, Conflict y Assumption indican asuntos que el revisor debe examinar; no son conclusiones de incumplimiento. No se evalúan ni corrigen los documentos fuente en esta ejecución.

## Integridad de los requisitos

- [ ] CHK001 ¿Están documentados los objetivos, responsabilidades y límites de administrador, dueño y visitante para todos los recorridos principales? [Completeness, Spec §User Scenarios & Testing, RF01–RF35]
- [ ] CHK002 ¿Se distinguen explícitamente las funcionalidades de v1, las exclusiones y los detalles operativos propuestos sin convertirlos en alcance comercial nuevo? [Completeness, Spec §Fuera de alcance; Plan §Technical Context]
- [ ] CHK003 ¿Están definidos los datos mínimos de publicación y los campos obligatorios u opcionales de catálogo y solicitudes? [Completeness, Spec §RN06, RF17, RF23]
- [ ] CHK004 ¿La documentación visual cubre identidad, tipografía, componentes, interfaces administrativas y las seis composiciones públicas? [Completeness, UI §1–6; Spec §RF05, RF08, RF32]

## Claridad de los requisitos

- [ ] CHK005 ¿Están diferenciados autorización del negocio, publicación del sitio, visibilidad de artículos y guardado inmediato sin aprobación editorial? [Clarity, Spec §RF03, RF11, RF13, RF19; UI §5]
- [ ] CHK006 ¿Se define inequívocamente el cupo como citas individuales o personas por reservación, y el efecto de pendientes, confirmaciones y cancelaciones? [Clarity, Spec §RF21, RF25, SC-005]
- [ ] CHK007 ¿El plazo de 90 días especifica fecha inicial, zona horaria y momento exacto de vencimiento de forma consistente con el inicio del día 91? [Clarity, Spec §RF35; Modelo §Avisos y retención]
- [ ] CHK008 ¿La expresión diseños diferentes tiene criterios de composición y jerarquía que permitan distinguir los seis giros sin depender solo de colores? [Clarity, Spec §RF05, SC-001; UI §6]

## Consistencia entre documentos

- [ ] CHK009 ¿Son consistentes los permisos del dueño y administrador en la especificación, los contratos y los lineamientos de interfaz? [Consistency, Spec §RF06, RF11, RF13, RF33; Contrato §Rutas y experiencia; UI §5]
- [ ] CHK010 ¿Los estados de solicitud y sus transiciones conservan el mismo significado en reglas, modelo e interfaz, separados del estado del aviso? [Consistency, Spec §RF25–RF27; Modelo §Estados y transacciones; UI §5]
- [ ] CHK011 ¿Los requisitos de vista previa, cambios sin guardar y persistencia inmediata son compatibles entre la spec y la guía visual? [Consistency, Spec §RF12, Assumptions; UI §5]
- [ ] CHK012 ¿Los requisitos de suspensión, despublicación y medios cubren de forma coherente las lecturas nuevas y el límite del contenido previamente descargado? [Consistency, Spec §RN05, SC-009; Plan §Riesgos operativos y controles]
- [ ] CHK013 ¿Se mantiene la misma definición de duplicado, normalización y omisión sin sobrescritura entre catálogo e importación? [Consistency, Spec §Assumptions; Modelo §Importación y concurrencia editorial]

## Calidad de criterios de aceptación

- [ ] CHK014 ¿Los criterios SC-001–SC-011 expresan resultados observables por una persona no técnica y condiciones suficientes para juzgar su cumplimiento? [Measurability, Spec §Success Criteria]
- [ ] CHK015 ¿Las metas de tiempo distinguen contenido preparado, conectividad, disponibilidad del proveedor y población de evaluación? [Measurability, Spec §SC-001–SC-003, SC-008, Assumptions]
- [ ] CHK016 ¿Los objetivos de contraste, tamaños, reflujo y espaciado están cuantificados y tienen correspondencia con los criterios visuales documentados? [Measurability, UI §2–4; Guía §Validación visual y de uso]
- [ ] CHK017 ¿La aceptación distingue un aviso aceptado por el proveedor de uno realmente recibido, sin tratar una simulación como evidencia de entrega real? [Measurability, Spec §SC-008, SC-011; Operación §WhatsApp]

## Cobertura de escenarios

- [ ] CHK018 ¿Se especifican los recorridos de alta, autorización, publicación, suspensión y reactivación, incluyendo efectos sobre acceso del dueño? [Coverage, Spec §Historia 1, RF03, RF13]
- [ ] CHK019 ¿Están definidos los recorridos alternativos de negocio sin catálogo, sin agenda o sin número receptor de avisos? [Coverage, Spec §Edge Cases; UI §7]
- [ ] CHK020 ¿Los requisitos cubren solicitudes simultáneas y modificaciones de horarios, duración o cupo con solicitudes confirmadas existentes? [Coverage, Spec §Edge Cases, SC-005; Modelo §Solicitud y ocupación]
- [ ] CHK021 ¿Se documenta la recuperación de una importación interrumpida y el significado de sus resultados parciales sin duplicar registros o conteos? [Coverage, Operación §Importación CSV/XLSX]
- [ ] CHK022 ¿Los requisitos de alta y recuperación de acceso contemplan enlaces vencidos, inválidos o ya utilizados y el camino de atención administrativa? [Coverage, Gap, Contrato §Rutas y experiencia, Operaciones autenticadas]

## Cobertura de casos límite

- [ ] CHK023 ¿Se especifica el tratamiento de números de personas inválidos, grupos mayores al cupo y horarios pasados o que exceden la atención? [Coverage, Spec §RF23, Edge Cases; Modelo §Horarios]
- [ ] CHK024 ¿Se define qué ocurre al cambiar plantilla o deshabilitar módulos que contienen datos y solicitudes activas? [Coverage, Spec §Historia 1.7, Edge Cases; Modelo §Solicitud y ocupación]
- [ ] CHK025 ¿Están documentadas las diferencias entre contenido ausente, imagen que falla y error parcial de lectura, sin presentar un fallo como un estado vacío? [Coverage, Gap, UI §7; Spec §Edge Cases]
- [ ] CHK026 ¿Los requisitos de conflicto editorial y abandono de formularios aclaran el destino de cambios sin guardar y evitan mensajes ambiguos sobre pérdida de información? [Coverage, Gap, UI §5, §7; Modelo §Importación y concurrencia editorial]

## Requisitos no funcionales

- [ ] CHK027 ¿Se documenta la separación de información entre negocios, los límites de datos públicos y el efecto de suspensión sobre sesiones existentes? [Completeness, Spec §RN04, RN12, RF33; Modelo §Permisos]
- [ ] CHK028 ¿Los requisitos de privacidad cubren datos auxiliares, registros de operación, respaldos y mensajes externos, además de los contactos de solicitudes? [Completeness, Spec §RF35; Operación §Retención]
- [ ] CHK029 ¿Se especifican navegación por teclado, foco, etiquetas, errores accesibles y alternativas a señales basadas solo en color o movimiento? [Completeness, UI §3–4; Spec §RF32]
- [ ] CHK030 ¿Están documentados escala de referencia, tiempos de respuesta y límites operativos, distinguiéndolos de garantías de disponibilidad o cuotas comerciales? [Clarity, Plan §Technical Context; Contrato §Convenciones]
- [ ] CHK031 ¿Los requisitos de recuperación del servicio indican condiciones para restaurar datos y volver a exponerlos sin recuperar información personal vencida? [Coverage, Operación §Retención, Operación mínima]

## Dependencias y supuestos

- [ ] CHK032 ¿Están documentados los prerrequisitos del canal WhatsApp, la responsabilidad de habilitarlo y el efecto de su indisponibilidad sobre la aceptación? [Completeness, Spec §RF27, Assumptions; Plan §Riesgos operativos y controles]
- [ ] CHK033 ¿Las decisiones visuales se apoyan en contenido y opciones existentes, sin exigir nuevos datos, módulos o dependencias no autorizados? [Consistency, UI §8; Spec §Fuera de alcance; Plan §Complemento de diseño UI/UX]
- [ ] CHK034 ¿Se distinguen claramente decisiones confirmadas del usuario y supuestos pendientes de ratificación, como un negocio por dueño y límites iniciales? [Clarity, Assumption, Spec §Clarifications, Assumptions; Plan §Technical Context]

## Ambigüedades y conflictos documentales

- [ ] CHK035 ¿Las notas históricas del checklist de calidad están conciliadas con las aclaraciones posteriores sobre cupo por persona y guardado inmediato? [Consistency, Conflict, Spec §Clarifications; Checklist base §Notes]
- [ ] CHK036 ¿La declaración de conservación del contacto por 90 días está reconciliada con los requisitos de eliminación física y de inaccesibilidad cuando se retrasa la purga? [Clarity, Ambiguity, Spec §RF35; Modelo §Avisos y retención; Operación §Retención]
- [ ] CHK037 ¿Los requisitos de reintento delimitan fallos conocidos y respuestas ambiguas, diferenciando ausencia de solicitudes duplicadas de posibles avisos duplicados? [Clarity, Spec §RF27, SC-011; Plan §Riesgos operativos y controles]

## Notas

- Dejar sin marcar los puntos pendientes de evaluación, aclaración o corrección; registrar evidencia y hallazgos junto al identificador correspondiente.
- `$speckit-implement` consulta estas casillas como condición de entrada y no debe modificarlas.
- `requirements.md` tiene un ciclo independiente mantenido por `$speckit-specify` y `$speckit-clarify`; se conserva sin cambios.
- Las preguntas sobre vacíos no autorizan ampliar el alcance. Las propuestas nuevas requieren decisión explícita del responsable del producto.
