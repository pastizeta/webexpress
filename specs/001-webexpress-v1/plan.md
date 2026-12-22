# Implementation Plan: WebExpress v1

**Branch**: `main` (rama Git real; `setup-plan` identifica la función como `001-webexpress-v1`) | **Date**: 2026-12-21 | **Spec**: [spec.md](./spec.md)

## Summary

Una aplicación React con Vite en Netlify sirve el panel y seis diseños públicos. Supabase proporciona Auth, PostgreSQL, Storage, Edge Functions y Cron. El administrador controla altas, perfiles, módulos, autorización y publicación; el dueño guarda contenido, apariencia, catálogo y agenda con efecto inmediato. PostgreSQL garantiza cupo transaccional: uno por cita o número de personas por reservación, únicamente al confirmar. Avisos WhatsApp mediante Meta Cloud API desde Supabase, con tres reintentos; datos personales de solicitudes vencen después de 90 días.

Este documento termina en diseño de fase 1. No crea aplicación, migraciones, despliegues ni tareas. La referencia de función procede de `.specify/feature.json`; no se crea ni cambia rama Git. La nota histórica de ausencia de Git en la spec no describe el estado actual, cuya rama comprobada es `main`.

## Technical Context

**Language/Version**: TypeScript en frontend y Edge Functions; SQL/PLpgSQL en PostgreSQL. React 19 y Vite 8; Node 22.12+ de la línea 22 para herramientas. PostgreSQL administrado del proyecto Supabase, sin imponer actualización mayor. Parches y dependencias quedan fijados en lockfiles al implementar.

**Primary Dependencies**: React/React DOM, React Router, `@supabase/supabase-js`, SheetJS CE para importación. CSS propio; sin ORM, librería de estado global, UI kit, servidor Express, Redis ni plataforma adicional. Meta Cloud API es la integración funcional de WhatsApp solicitada, no reemplaza el stack base.

**Storage**: PostgreSQL Supabase con RLS y RPC transaccionales; Storage privado para imágenes. Cron + tabla de avisos para procesos diferidos; Vault/secretos de Edge para credenciales. Sin archivos CSV/XLSX persistidos.

**Testing**: Vitest, pruebas SQL/RLS mediante Supabase CLI, Playwright y recorridos manuales de SC-001–SC-011. Verificar aislamiento, concurrencia, importaciones, retención y reintentos; no pruebas triviales que repliquen componentes.

**Target Platform**: navegadores actuales en móvil y computadora, SPA por HTTPS. Entorno local Supabase CLI con contenedores solo para desarrollo; producción exclusivamente Supabase y Netlify.

**Project Type**: aplicación web multiempresa, un repositorio y un despliegue frontend. Funciones backend dentro de Supabase.

**Performance Goals**: metas de la spec: configuración ≤20 min, edición ≤10 min, solicitud ≤2 min y aviso recibido ≤2 min cuando el proveedor está disponible. Objetivo técnico inicial: p95 ≤2 s para consultar sitio/disponibilidad y guardar una solicitud con 50 sesiones activas de prueba, excluyendo carga inicial de fotos. Objetivos técnicos son presupuestos a medir, no resultados garantizados ni funcionalidades nuevas.

**Constraints**: español de México, MXN, ninguna clave secreta en frontend; datos personales mínimos y vencimiento de 90 días. Suspensión comprobada en servidor aunque haya una sesión abierta. Publicación y datos públicos sin caché persistente que oculte cambios; sin necesidad de reconstruir el sitio. No se agregan pagos, inventario, CRM ni gestión de mesas/empleados.

**Scale/Scope**: seis perfiles y seis diseños distintos; un dueño por negocio. Base de validación propuesta: 100 negocios, hasta 1,000 artículos por negocio y 50 sesiones activas; no son restricciones comerciales nuevas. Importación inicial acotada a 1,000 filas/5 MiB; imágenes JPEG/PNG/WebP de hasta 5 MiB, sin SVG ejecutable. Paginación de catálogo a 50 y agenda a 31 días por consulta; puede navegarse a otro intervalo. Confirmar presupuesto y cuotas del proyecto antes de producción; no asumir que el plan gratuito satisface la operación.

## Constitution Check

*Evaluación previa a fase 0 y posterior a fase 1.*

| Principio | Antes | Después | Evidencia |
| --- | --- | --- | --- |
| Simplicidad | Cumple | Cumple | Una SPA y servicios nativos Supabase; tabla de salida en lugar de otro sistema de colas. |
| Español de México y MXN | Cumple | Cumple | Mensajes, plantillas, validación e importación en español; precios decimales y `Intl` es-MX. |
| Cero alcance fantasma | Cumple | Cumple | RF01–RF35 trazados; sin funcionalidades fuera de spec. Límites y controles son decisiones técnicas del servicio definido. |
| Verificable sin código | Cumple | Cumple | Quickstart incluye recorridos observables para SC-001–SC-011. Pruebas internas complementan esas verificaciones. |
| Respeto a datos y secretos | Cumple | Cumple | Auth, RLS, separación de PII, purga, secretos fuera del código y sin PII en logs. |
| Stack obligatorio | Cumple | Cumple | React/Vite, Netlify, Supabase Auth/PostgreSQL/Storage/Edge/Cron. Meta solo cubre WhatsApp exigido. |

No hay excepciones constitucionales ni sustituciones de tecnología. La configuración del canal WhatsApp debe completarse antes de aprobar SC-008; una prueba simulada no reemplaza la prueba real de entrega.

## Project Structure

### Documentation (this feature)

```text
specs/001-webexpress-v1/
├── spec.md
├── plan.md
├── research.md
├── ui-ux.md             # complemento visual e interacción
├── data-model.md
├── quickstart.md
├── contracts/
│   ├── application.md
│   └── operations.md
└── checklists/requirements.md
```

`tasks.md` corresponde a `$speckit-tasks` y todavía no se genera.

### Source Code (repository root)

Estructura propuesta; los archivos de aplicación todavía no existen:

```text
src/
├── app/                # rutas, sesión, mensajes generales
├── features/
│   ├── businesses/     # alta, autorización, módulos, publicación
│   ├── site-editor/    # identidad, contenido y vista previa
│   ├── catalog/        # categorías, artículos, importación
│   └── bookings/       # configuración, disponibilidad, solicitudes
├── public-site/        # lectura del sitio y contacto
├── templates/          # seis composiciones, componentes compartidos
├── lib/                # cliente Supabase, formatos y errores
└── styles/
supabase/
├── migrations/
├── seed.sql            # datos de prueba sin personas reales
├── functions/
│   ├── manage-owner/   # alta/invitación/recuperación administrativa
│   ├── public-site/    # proyección pública, disponibilidad y medios
│   ├── submit-request/
│   └── dispatch-whatsapp/
└── tests/              # permisos, invariantes y concurrencia
tests/
├── unit/
└── e2e/
netlify.toml
package.json
package-lock.json
.env.example            # nombres de configuración; sin secretos
```

**Structure Decision**: sin carpeta de backend independiente: SQL y Edge Functions son el backend Supabase. Rutas `/admin`, `/panel` y `/n/:slug` comparten componentes con permisos de servidor. Seis diseños se componen con componentes compartidos, pero difieren en disposición visual y prioridad de contenido.

## Fase 0: decisiones cerradas

[research.md](./research.md) documenta decisiones, motivos, alternativas y fuentes oficiales: identidad, RLS, transacciones, WhatsApp, imágenes privadas, importación y retención. No hay preguntas técnicas pendientes que impidan el diseño. Proveedores no se aprovisionan en esta fase.

## Fase 1: diseño y trazabilidad

| Requisitos | Diseño | Validación |
| --- | --- | --- |
| RF01–RF06, RF13–RF14 | negocios, roles y RPC administrativas; publicación separada de edición | historias 1–2, SC-001/006/009 |
| RF07–RF12, RF28–RF34 | contenido editable separado, seis plantillas, proyección pública y medios privados | historias 1–2, SC-002/003/007 |
| RF15–RF19, RF31 | catálogo por negocio, validación e importación por lotes | historia 3, SC-004 |
| RF20–RF25 | horarios, intervalos, solicitudes y consumo transaccional | historia 4, SC-005 |
| RF26–RF27 | tabla de avisos, Cron y Edge Function hacia Meta | historia 4, SC-008/011 |
| RF35 | datos personales separados, vencimiento en lectura y purga | historia 4.10, SC-010 |

[data-model.md](./data-model.md) define entidades, estados e invariantes. [contracts/application.md](./contracts/application.md) fija rutas, operaciones y errores. [contracts/operations.md](./contracts/operations.md) fija trabajos, importación, medios y despliegue. [quickstart.md](./quickstart.md) describe la validación posterior a implementación.

## Complemento de diseño UI/UX

La propuesta de [ui-ux.md](./ui-ux.md) amplía este plan sin reiniciarlo. Se conserva íntegro el contexto técnico, arquitectura, modelo, contratos y restricciones existentes. No se ejecuta nuevamente el generador de plantilla porque sobrescribiría el plan que debe conservarse.

- **Identidad WebExpress:** marca tipográfica, fondos claros, texto oscuro y azul de acción; tono directo para pequeños comerciantes.
- **Sistema visual:** fuentes del sistema, escala de espaciado, colores semánticos y componentes reutilizables con CSS propio. Sin fuentes remotas, biblioteca de componentes ni dependencias adicionales.
- **Móvil primero:** composición base de una columna; adaptación a 640 y 1024 px; controles táctiles de 44 px, navegación por teclado, contraste y reflujo definidos en la guía.
- **Administración:** lista de negocios y controles administrativos separados de la edición diaria del dueño; guardado explícito y cambios visibles inmediatamente, con permisos existentes.
- **Sitios públicos:** seis composiciones diferenciadas para boutique, tienda, comerciante independiente, barbería, restaurante y antro. Usan únicamente contenido, opciones de plantilla y módulos ya definidos.
- **Validación:** la matriz visual añadida a quickstart complementa SC-001–SC-011; no sustituye aceptación funcional ni afirma que las pantallas estén implementadas.

Reevaluación constitucional: cumple los cinco principios y el stack obligatorio. Las diferencias visuales se resuelven con las plantillas y componentes previstos; no requieren modificar tablas, campos, endpoints, permisos, estados ni servicios. Las decisiones y alternativas de UI se documentan en la propia guía visual; la investigación técnica previa permanece vigente.

## Riesgos operativos y controles

- WhatsApp necesita remitente y credenciales habilitados. Enviado no garantiza leído; no se promete entrega exactamente una vez ante respuestas de red ambiguas. Las solicitudes sí son únicas.
- La suspensión invalida nuevas lecturas y operaciones, no archivos ya descargados por visitantes. Medios se sirven sin URLs públicas permanentes.
- La purga cubre datos activos y copias auxiliares; los respaldos siguen la retención del proveedor. Al restaurar se purga antes de exponer el servicio.
- Un límite por negocio serializa escrituras relacionadas con agenda. Es suficiente para la escala inicial; medir antes de introducir mayor complejidad.
- La SPA requiere JavaScript; no se promete SEO avanzado ni previsualización dinámica en redes que la spec no exige.
- La recuperación de dueño se realiza asistida por el administrador con Supabase Auth; no se agrega servicio de correo automático en v1.

## Complexity Tracking

No hay violaciones que justificar. La integración Meta, el parser de archivos y las herramientas de pruebas responden a requisitos existentes; no agregan plataformas base.
