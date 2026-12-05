# 01 — Separación de responsabilidades y desarrollo autónomo de capacidades

Fecha: 2026-12-05. Estado: directriz de alcance de la fase actual. Complementa el [dossier fundacional](00-DOSSIER-FUNDACIONAL-AGNTIA-CODER.md), que se conserva íntegro. En caso de ambigüedad sobre qué desarrollar ahora y dónde, prevalece este documento. No invalida la visión comercial futura.

## 0. Decisión explícita del fundador

> recuerda que aqui solo vamos a desarrollar las capacidades y por ahora el vm del llm coder vive en mi repo padre agente asi que muchas capacidades las tenenmos en el repo padre, aqui por ahora inventamos todas las cqpacidades que hemos dicho, tu como propones separarlo en este caso concreto?

`agntia-coder` no debe ser otra aplicación de coding ni otro harness. Debe ser una biblioteca especializada de capacidades de fabricación de software, preparada para instalarse sobre `agente`. Por ahora desarrollaremos esas capacidades de manera independiente, sin acoplarlas prematuramente al runtime del padre. El término inventar capacidades comprende diseñarlas, especificarlas, implementarlas como recursos reales y probarlas; no implica que ya estén instaladas ni operativas en producción.

## 1. Separación de responsabilidades

### 1.1. agente — infraestructura agéntica general y PMV de Agntia Code

- VM y sandbox.
- Motores LLM coding.
- Terminal.
- GitHub Gateway.
- Playwright y Chromium.
- Runtime.
- Kernel.
- Cognición.
- Grafo.
- RAG Engine.
- Observer.
- Gestión de permisos.
- Orquestador general.
- Selector de modelos.
- Gestión de recursos.
- Interfaz conversacional.

### 1.2. agntia-coder — biblioteca especializada de fabricación de software

- Plantillas de repositorios.
- Sistemas de diseño UX.
- Componentes reutilizables.
- Skills de ingeniería.
- System prompts.
- Tarjetas RAG.
- Campañas de fabricación.
- SOPs especializados.
- Scripts de ingeniería.
- Protocolos de auditoría.
- Tests de productos.
- Reglas de selección.
- Reglas de composición.
- Protocolos de reparación.
- Benchmarks.
- Contratos de capacidades.

### 1.3. Tenant Agntia Coder — empresa operadora, fase posterior

Identidad, agentes, servicios, precios, suscripciones, clientes, operaciones comerciales y dogfooding.

La distinción es importante: por ejemplo, el motor RAG vive en el padre, pero las tarjetas RAG de ingeniería de software viven en el hijo. Aplicar ese mismo principio a absolutamente todos los órganos.

## 2. Qué desarrolla cada repositorio

| Repositorio padre `agente` | Repositorio hijo `agntia-coder` |
|---|---|
| Motor de ejecución | Procesos especializados de ejecución |
| Orquestador de campañas | Campañas de fabricación |
| Motor RAG | Biblioteca de tarjetas RAG |
| Motor de grafo | Ontología de ingeniería de software |
| Motor de cognición | Protocolos cognitivos especializados |
| Motor de skills | Skills de coding |
| Ejecutor de scripts | Scripts especializados |
| Motor de auditoría | Protocolos y scripts de auditoría |
| Motor de testing | Suites de certificación de software |
| Selector de modelos | Perfiles de modelos por tarea |
| Gestión de identidad | Perfiles de agentes especializados |
| Compilador de contexto | Recetas de composición contextual |
| Sandbox y VM | Requisitos de entornos de ejecución |
| Sistema de permisos | Declaración de permisos requeridos |
| Motor de memoria | Esquemas de memoria de proyectos |
| Motor de eventos | Eventos especializados de coding |
| UI de Agntia Code | Recursos UX del producto especializado |

Esta es una distribución objetivo de responsabilidades. Habrá que comprobar cuáles de esos motores existen actualmente y cuáles están todavía en desarrollo en el padre. No asumir que una capacidad declarada del padre ya está certificada o implementada. No suplir carencias del padre desarrollando un motor paralelo en el hijo.

## 3. Estructura propuesta para agntia-coder

```text
agntia-coder/
│
├── docs/
├── manifests/
├── contracts/
├── ontology/
├── registry/
│
├── library/
│   ├── architectures/
│   ├── repositories/
│   ├── ux/
│   ├── components/
│   ├── functional-modules/
│   ├── integrations/
│   └── reference-projects/
│
├── intelligence/
│   ├── system-prompts/
│   ├── rag-cards/
│   ├── context-recipes/
│   ├── agent-profiles/
│   ├── classification/
│   ├── selection/
│   ├── composition/
│   └── decision-trees/
│
├── engineering/
│   ├── skills/
│   ├── sops/
│   ├── campaigns/
│   ├── pipelines/
│   ├── scripts/
│   ├── preflight/
│   ├── repair/
│   └── migrations/
│
├── quality/
│   ├── audits/
│   ├── invariants/
│   ├── acceptance/
│   ├── security/
│   ├── visual/
│   ├── functional/
│   ├── regression/
│   ├── certification/
│   └── benchmarks/
│
├── adapter/
│   ├── specifications/
│   └── fixtures/
│
└── tests/
```

No crear carpetas vacías por crearlas. Ir desarrollando recursos reales, tipados, documentados y testeables dentro de esta taxonomía. Esta estructura organiza la fase actual y precisa la estructura preliminar del capítulo 9 del dossier. Los recursos compartidos deben tener una ubicación canónica; los paquetes de capacidades pueden referenciarlos por identificadores y versiones, evitando duplicación innecesaria. La carpeta adapter en esta fase contiene especificaciones y fixtures, no integración operativa prematura.

## 4. Las doce grandes campañas de desarrollo

Organizar el trabajo de este repositorio en doce campañas independientes.

| Campaña | Objetivo |
|---|---|
| C00 — Fundamentos | Taxonomía, contratos y manifiestos |
| C01 — Arquitecturas | Plantillas completas de repositorios |
| C02 — UX | Sistemas de diseño y componentes |
| C03 — Funcionalidades | Módulos de software reutilizables |
| C04 — Skills | Capacidades tipadas de ingeniería |
| C05 — Inteligencia | System prompts y tarjetas RAG |
| C06 — Selección | Clasificación y composición de recursos |
| C07 — Metodología | SOPs, pipelines y campañas |
| C08 — Ejecución | Scripts, preflight y reparación |
| C09 — Calidad | Auditorías y certificación |
| C10 — Laboratorio | Benchmarks y proyectos de referencia |
| C11 — Adaptación | Especificación de instalación en el padre |

Cada campaña podrá desarrollarse mediante macroturnos, con sus propios documentos de continuidad y criterios de aceptación. Esta tabla define el mapa de campañas, no autoriza a ejecutarlas todavía ni significa que estén completadas. C11 en esta etapa se limita a especificar la instalación; la integración real queda para la fase posterior.

## 5. Cada capacidad debería ser una unidad instalable

Por ejemplo, una capacidad de fabricación de SaaS multitenant podría contener:

```text
saas-multitenant/
├── manifest.json
├── schema.ts
├── README.md
├── template/
├── system-prompt.md
├── skills/
├── rag/
├── campaigns/
├── scripts/
├── preflight/
├── audits/
├── tests/
├── acceptance.json
└── compatibility.json
```

La capacidad tendría suficiente información para que un futuro adaptador del runtime pudiera descubrirla, interpretarla, seleccionarla, utilizarla y verificar sus resultados. Pero no tendría su propio runtime. Este ejemplo representa un paquete lógico: sus recursos reutilizables podrán residir en la taxonomía canónica del apartado 3 y ser referenciados por su manifiesto.

## 6. Ejemplo de lo que construiríamos aquí

Imaginemos que queremos desarrollar la capacidad de crear una plataforma de reservas.

**Capability: booking-platform — ejemplo conceptual**

| Elemento | Contenido |
|---|---|
| Arquitectura | Webapp full-stack |
| Módulos | Usuarios, agenda, reservas, notificaciones |
| UX compatible | Profesional, minimalista, comercial |
| Skills | Auth, calendario, booking, email |
| System prompts | Arquitecto, frontend, backend, auditor |
| RAG | Patrones de reservas, horarios y concurrencia |
| Campañas | Construcción, personalización y certificación |
| Scripts | Instalación, seed, build y testing |
| Auditorías | Dobles reservas, permisos y seguridad |
| Certificación | Tests funcionales y visuales |

Podemos desarrollar y perfeccionar todo esto en `agntia-coder` sin esperar a que el runtime del padre esté completamente terminado.

## 7. Cuándo realizar la integración

### 01 — Ahora: desarrollo autónomo de capacidades

Plantillas reales, conocimiento, skills, campañas, scripts, auditorías y tests.

### 02 — Certificación independiente

Comprobar que los recursos funcionan en entornos de referencia sin necesitar todavía toda la infraestructura de AgntiaPro. Las pruebas autónomas no son certificación de integración con el padre.

### 03 — Adaptación al padre

Auditar sus contratos reales y construir el middleware de instalación correspondiente.

### 04 — Dogfooding empresarial

Crear el tenant de Agntia Coder y operar servicios reales utilizando las capacidades instaladas.

### 05 — Productización

Publicar el SaaS en coder.agntiapro.com y habilitarlo para los owners autorizados de AgntiaPro.

## 8. Qué no desarrollar ahora en este repositorio

- Otra VM o sandbox.
- Otro harness de coding.
- Otro runtime.
- Otro kernel.
- Otro motor RAG.
- Otro sistema de usuarios.
- Otro orquestador general.
- Otro sistema de facturación.
- Otra infraestructura de despliegue.
- Otra implementación de Agntia Code.

Tampoco desarrollar todavía el tenant comercial ni la landing funcional. No interferir con el PMV del LLM coder en el padre. No modificar el repositorio `agente` desde esta campaña.

## 9. El objetivo real de esta campaña

Dedicar este repositorio a construir una biblioteca de ingeniería de software extraordinariamente extensa, con miles de recursos especializados, sin interferir en absoluto con el desarrollo que está haciendo Codex en `agente`.

| Recursos | Objetivo de catálogo a largo plazo |
|---|---:|
| Arquitecturas base | 30 |
| Sistemas de diseño UX | 50 |
| Componentes UX | 500 |
| Módulos funcionales | 100 |
| Skills de ingeniería | 200 |
| System prompts especializados | 100 |
| Tarjetas RAG | 1.000 |
| Campañas de trabajo | 100 |
| Scripts especializados | 300 |
| Protocolos de auditoría | 150 |
| Escenarios de certificación | 500 |

Son dimensiones orientativas del catálogo, no cuotas que debamos alcanzar artificialmente. Priorizar calidad y reutilización demostrable. Estas cifras corresponden al horizonte ampliado del catálogo, no al PMV ni a una sustitución de sus objetivos iniciales.

**Mientras en el repositorio padre se construye la máquina que fabrica software, en este repositorio construiremos todo el conocimiento, las piezas, los planos, los procedimientos y los instrumentos de control de calidad que necesita esa máquina.**

Cuando ambos trabajos converjan, la integración debería consistir principalmente en instalar, registrar, conectar y certificar capacidades, en lugar de volver a desarrollar toda su lógica.

## 10. Aplicación de esta directriz y continuidad documental

La visión completa, incluidas las capacidades de selección por intención, paquetes contextuales, testing previo, ejecución por campañas, auditoría independiente, reparación escalonada, memoria, laboratorio, suscripciones, multitenancy, activación por owner y dogfooding, permanece en el dossier 00. Este documento no la reemplaza: asigna responsabilidades y ordena las fases. Leer ambos antes de trabajar. Mantener una única fuente canónica por tema y referenciarla en vez de dispersar variantes contradictorias. Registrar futuras decisiones en documentos numerados y actualizar el índice. No confundir propuesta, implementación, test autónomo, integración y certificación real.
