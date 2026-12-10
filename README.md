# Gian Franco Baeza

**Frontend Developer** · Dirección de Informática, Ministerio de Desarrollo de la Comunidad (Provincia de Buenos Aires), desde enero de 2024
La Plata, Argentina · Estudiante de Analista Programador (UNLP)

[LinkedIn](https://www.linkedin.com/in/gianbaeza/) · [Portfolio](https://portafolios-2026.vercel.app)

## A qué me dedico

Desarrollo aplicaciones web de gestión para un organismo público: sistemas con roles, aprobaciones, padrones y liquidaciones, donde los datos de las personas tienen que ser correctos y el acceso tiene que estar bien controlado. Mi foco es el frontend (Next.js, React y TypeScript), con interfaces accesibles, mantenibles y seguras.

En paralelo trabajo con IA integrada al desarrollo diario (agentes, MCPs y flujos de especificación) y estoy aprendiendo a correr modelos de forma local.

## Stack

```
frontend   TypeScript · React · Next.js (App Router) · Tailwind CSS
infra      Docker · GitLab CI · Nexus
ia         Claude Code · OpenCode · MCP
ia local   LM Studio · vLLM (aprendiendo)
backend    Python · FastAPI · SQL (explorando)
```

## Experiencia

**Frontend Developer** · Ministerio de Desarrollo de la Comunidad (PBA) · enero de 2024 – actualidad

Trabajo en equipo con backend, en entornos dockerizados, con GitLab para control de versiones e integración continua. Sistemas en los que trabajo, descritos en general:

- **Gestión de beneficiarios y proyectos:** altas, bajas y reemplazos con aprobación en dos etapas, notificaciones en tiempo real y generación del padrón de liquidación. Permisos por rol y por estado, con autorización en capas.
- **Administración de usuarios y accesos:** usuarios externos, sistemas y roles sobre Keycloak. Reglas para no dar de alta personas inexistentes, duplicadas o fallecidas.
- **Becas y liquidaciones:** validaciones de CUIL y CBU, estados de cada becario y liquidaciones por período con sus PDFs. Incluyó una migración urgente a Next 16 y React 19 por una vulnerabilidad crítica en React Server Components.
- **Rendiciones de espacios comunitarios:** acceso según las capacidades que informa el backend, CSP y cabeceras de seguridad, y exportación a Excel y PDF.
- **Verificación de DNI en el navegador:** OCR, código PDF417 y zona MRZ con validación de dígitos verificadores y cruce entre frente y dorso, sin enviar imágenes a un servidor.
- **Relevamiento de un sistema de viáticos:** análisis por dominio y capas, modelo de datos propuesto y lista de brechas para su rediseño.

Prácticas transversales:

- **Design System compartido:** tokens en JSON que generan el CSS en cada build, componentes accesibles y tema claro y oscuro. Cambiar un color se propaga a todas las apps.
- **Nexus como registro privado:** el Design System se publica como paquete versionado (versiones estables y snapshots para probar cambios). En Docker y CI la autenticación viaja como secreto de build, para que no quede en las capas de la imagen.
- **Accesibilidad WCAG 2.2 AA:** HTML semántico, foco gestionado, teclado completo y tooltips en todo botón de solo ícono.
- **Entrega:** Docker multi-stage con salida standalone de Next.js y despliegue por rama con GitLab CI.

## Workflow de IA

La IA es parte de mi trabajo diario. Armé un entorno de desarrollo asistido por IA con dos ecosistemas, **Claude Code** y **OpenCode**, que combina orquestadores, agentes especializados, skills y MCPs, con memoria persistente entre sesiones.

**Orquestación y agentes**

- **`/feature` (Claude Code):** divide una tarea en slices pequeños. Un agente de desarrollo implementa cada slice y dos supervisores de solo lectura (UI, accesibilidad y arquitectura por un lado, seguridad por otro) revisan el diff en paralelo y en segundo plano mientras empieza el slice siguiente. Los hallazgos se registran con ID de regla y severidad (blocker, major, minor) y vuelven al desarrollador como cola de correcciones. El cierre exige typecheck y ningún blocker abierto.
- **Desarrollo guiado por especificaciones (OpenCode):** un orquestador coordina las fases explorar, proponer, especificar y diseñar, tareas, implementar, verificar y archivar. Cada fase la ejecuta un sub-agente, con un gate de tests antes de cerrar.
- **Agentes especialistas:** frontend, backend, infraestructura, auditoría de seguridad y testing.
- **Skills:** catálogo de reglas (React, Next.js, TypeScript, HTML, accesibilidad, UX, arquitectura, seguridad y logging) que se inyectan a cada agente según la tarea.

**MCPs**

| MCP | Para qué |
|---|---|
| Engram | Memoria persistente entre sesiones: decisiones, bugs y resúmenes |
| Context7 | Documentación actualizada de librerías |
| Codegraph | Grafo de código para analizar impacto y dependencias |
| Redmine (propio) | Consultar y crear épicas, tareas y subtareas desde la documentación funcional |
| GitLab (propio) | Estado de git, diff, commits, push y merge requests, enlazados a la tarea |
| Documentación (propio) | Leer y buscar en los repos de documentación y generar la configuración de agentes |

**De la documentación al merge request**

```
1  documentación funcional
2  épicas, tareas y subtareas       →  Redmine
3  /feature: slices                 →  agente de desarrollo
4  revisión en paralelo             →  UI y accesibilidad · seguridad
5  correcciones                     →  vuelven al paso 3
6  commit · push · merge request    →  GitLab, actualiza la tarea

   memoria persistente (Engram) durante todo el ciclo
```

Las escrituras en Redmine y GitLab pasan siempre por una vista previa antes de ejecutarse.

## IA local (en curso)

Estoy integrando IA local en mi flujo y aprendiendo cómo funcionan los motores de inferencia:

- **LM Studio:** motor con interfaz, para probar modelos locales rápido.
- **vLLM:** motor orientado a servir modelos, con mayor capacidad de cuantización.

El objetivo es entender cuantización, serving e integración con mis herramientas de desarrollo.

## Estudios

Analista Programador, Universidad Nacional de La Plata (UNLP), en curso. Además estudio por mi cuenta IA local, arquitectura de software y backend.
