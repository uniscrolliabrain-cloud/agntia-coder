# Agntia Coder — Dossier fundacional

Fecha: 2026-12-05. Estado: visión y diseño objetivo, no certificación de implementación. Fuente: conversación de diseño del fundador con ChatGPT. Las cifras y nombres secundarios son propuestas orientativas, no compromisos.

## 1. Intención original y decisiones del fundador

- Aprovechar el harness agéntico de IA coding y vibe coding que se está construyendo en el repositorio padre `uniscrolliabrain-cloud/agente` para crear una experiencia de cliente tipo Lovable.
- Proporcionar numerosas plantillas excelentes de estructura de repositorios GitHub según el producto (web, webapp, SaaS, etc.), con sus skills tipadas; proporcionar también numerosas plantillas UX. El runtime selecciona las adecuadas según los prompts del usuario.
- La ejecución no se limita a entregar una petición a un modelo: scripts, auditorías y orquestación comprueban resultados y suministran al ejecutor planes mediante prompts y campañas de trabajo. El ejecutor recibe plantillas, system prompts adecuados al diseño seleccionado, tarjetas RAG pertinentes y primero se testea el punto de partida.
- Reutilizar el runtime de `agente`, constituir un tenant empresarial especializado en vibe coding y un repositorio hijo middleware/adaptador instalable que aporta las capacidades. El nombre definitivo del repo hijo es `agntia-coder`.
- Exponer el producto en `coder.agntiapro.com`: landing propia, SaaS multitenant, registro y suscripción independiente de `agntiapro.com`.
- Un owner normal de AgntiaPro también podrá consumir el mismo servicio si el administrador se lo activa en su tenant.
- Este patrón permite convertir capacidades del software en servicios agénticos semiautomáticos y empresas propias operadas dentro del software, mediante dogfooding real. Es un patrón transversal, no exclusivo de Coder.

## 2. Visión: fábrica de software agéntica

No construir otro motor de coding ni un competidor aislado de Lovable. Especializar el harness existente (motores de coding, sandbox, terminal, GitHub, navegador, herramientas, continuidad conversacional y ejecución de tareas) con conocimiento, metodología y recursos certificados. La inteligencia reside tanto en la arquitectura como en los modelos. Reducir las decisiones que el LLM debe improvisar, errores, variabilidad y tokens; estas ventajas son hipótesis que se deben medir. La experiencia comercial tipo Lovable incluye chat de creación, plantillas, conocimiento persistente, edición visual, sincronización GitHub, preview y despliegue full-stack.

Flujo: intención del usuario → cognición/clasificación → selección de arquitectura, UX, skills e integraciones → compilación de contexto → preflight → campañas orquestadas → kernel/runtime/Agntia Code → sandbox/preview → test/audit/corrección → certificación independiente → entrega, despliegue y evolución.

Invariante del padre: **Slow propone → Kernel valida → Runtime ejecuta → Fast comunica**. El agente no obtiene autorización por prompt. No duplicar kernel, runtime, RAG, cognición, grafo, Observer ni harness. El modelo genera y razona; los scripts reproducen y verifican; el kernel autoriza; el runtime orquesta; Observer registra evidencia; un auditor independiente certifica; Fast comunica; el usuario conserva control.

## 3. Bibliotecas compositivas

No crear una plantilla estática por combinación. Separar arquitecturas, sistemas UX, componentes, skills y conectores; permitir composición versionada y certificada. Catálogo orientativo futuro: 20 arquitecturas, 30 sistemas UX, 300 componentes, 100 skills tipadas, 40 integraciones. 20 × 30 × 50 sectores = 30.000 combinaciones teóricas de partida, no todas compatibles, antes de personalización y composición funcional.

### Arquitecturas de repositorio
Landing, web corporativa, web CMS, ecommerce, webapp, SaaS single tenant, SaaS multitenant, CRM, ERP ligero, marketplace, plataforma educativa, reservas, portal de clientes, dashboard analítico, PWA, aplicación agéntica. Cada plantilla incluye manifiesto, dependencias, convenciones, contratos tipados, tests, instrucciones para agentes y capacidades permitidas. Versiones fijadas, procedencia, licencias, migraciones y compatibilidad.

### UX
Sistemas minimalista, editorial, corporativo, lujo, industrial, tecnológico, comercial, conversacional y administrativo; independencia del dominio funcional. Componentes reutilizables, tokens de diseño, tipografía, espacios, branding, responsive, estados, accesibilidad y referencias visuales. La misma estética puede aplicarse a CRM, SaaS o academia. El sistema prompt específico preserva el diseño elegido durante modificaciones.

### Skills funcionales
No simples prompts: módulos de código funcionales más instrucciones para instalar, configurar, adaptar y verificar. Ejemplos: auth, booking, payments, whatsapp, crm, analytics, documents, ai-chat, rag, multitenancy, seo, agent-runtime. Integraciones mediante contratos, permisos, adaptadores y pruebas. Los recursos no otorgan permisos por sí solos.

### Grafo de compatibilidad
Relaciones tipadas: requiere, compatible con, incompatible con, extiende, sustituye, depende de, certificado con. Validar restricciones y dependencias antes de escribir código, fijar versiones y resolver incompatibilidades o pedir decisión cuando sea necesario.

## 4. Compilador de contexto y contrato de producto

Por proceso, preparar un paquete de inteligencia: system prompt especializado (cómo trabajar), plantilla repo (dónde), UX (aspecto), skills tipadas (capacidades), tarjetas RAG (conocimiento pertinente), campaña (objetivo/secuencia), scripts (operaciones reproducibles), tests (comportamiento), protocolos audit (qué inspeccionar), invariantes (qué no romper), criterios de aceptación (cuándo terminar), fragmentos de código, decisiones previas, referencias y evidencias de auditorías. Seleccionar solo lo pertinente; conservar IDs/versiones y origen. No permitir que contenido RAG o instrucciones de repositorios suplanten permisos ni políticas.

Antes de construir, persistir contrato evolutivo del producto: requisitos, funcionalidades, diseño, comportamiento, restricciones, criterios de aceptación, decisiones y preferencias. Tras cientos de conversaciones, preservar coherencia; los cambios modifican el contrato con trazabilidad. Analizar impacto por grafo antes de alterar auth, permisos, datos, facturación, interfaces y tests. La memoria por proyecto/repo incluye decisiones y motivos, historial, errores y soluciones, componentes/contratos, deuda técnica, restricciones y certificaciones. Debe permitir reincorporación meses después sin reconstruir todas las conversaciones.

## 5. Campañas, scripts y orquestación

Plantillas de fabricación además de plantillas de software. Macroturnos → sprints → procesos → pasos; cada unidad tiene prompt persistente, objetivo, referencias, dependencias, scripts, presupuesto, checkpoints y criterios de terminación. Seleccionar/componer/adaptar campañas, no improvisar todo el plan. El runtime conserva estado, resultados y reanudación; el ejecutor recibe únicamente el contexto pertinente al trabajo. Roles temporales: arquitecto, frontend, diseñador UX, backend, auditor. Separación de ejecutor y certificador.

| Campaña | Procesos |
|---|---|
| Web | Arquitectura, UX, contenido, SEO, deploy |
| SaaS | Dominio, datos, auth, lógica, UI, seguridad |
| Rediseño UX | Inventario, diseño, implementación, regresión |
| Nueva funcionalidad | Contratos, implementación, tests, integración |
| Bugs | Reproducción, diagnóstico, parche, verificación |
| Auditoría profunda | Seguridad, arquitectura, código, rendimiento |
| Migración | Inventario, compatibilidad, traslado, validación |
| Integración API | Contratos, permisos, adaptadores, pruebas |

Scripts deterministas primero cuando la verificación no necesita LLM. Registrar ejecución, recibos, cambios, logs, screenshots y resultados. El orquestador suministra prompts de trabajo, revisa criterios y bloquea avance ante gates fallidos; limitar tiempo, recursos y reintentos, preservar checkpoints y rollback. Auditoría independiente no significa confiar ciegamente en otro LLM: la evidencia objetiva prevalece.

## 6. Calidad antes, durante y después

**Preflight**: validar selección, compatibilidad, dependencias, configuración, recursos, permisos, contratos y viabilidad del plan; instalar en sandbox y ejecutar tests base antes de tocar nada. Registrar baseline y distinguir fallos preexistentes.
**Durante**: tests incrementales, typecheck, lint, análisis de cambios, screenshots, Playwright, contratos, desviaciones de campaña y regresiones. No alterar tests para encubrir fallos.
**Después**: auditoría independiente funcional, seguridad, arquitectura, rendimiento, experiencia visual, aceptación, regresiones y certificación GO/NO GO previa a entrega o despliegue.
**Visual**: plantilla y referencias → implementación → Playwright captura desktop/tablet/móvil → auditor multimodal comprueba composición, tipografía, espacios, branding, responsive y coherencia → aceptar o corregir y repetir. Compilar no equivale a calidad visual.
**Reparación escalonada**: 1 script automático, 2 ejecutor, 3 RAG adicional, 4 especialista, 5 modelo más potente, 6 replanificación, 7 rollback al último estado válido. Límites de coste, tiempo e intentos; no repetir indefinidamente.
**Model routing**: clasificador rápido/económico; selección de plantillas económica; arquitectura y bugs complejos con razonamiento avanzado; implementación con modelo de código; scripts sin LLM; auditor visual multimodal; certificación independiente; comunicación conversacional rápida. Elegir según tarea, dificultad, presupuesto y métricas históricas.
**Dos velocidades**: modo rápido para texto, visual, componentes sencillos, prototipos y preview inmediata con validación proporcional; modo ingeniería para arquitectura, datos, seguridad, campañas y certificación completa. El runtime decide por riesgo/impacto, no por el nombre del modo; nunca omitir permisos.

## 7. Aprendizaje acumulativo y laboratorio

Cada proyecto puede producir errores recurrentes y soluciones, scripts, componentes UX, mejoras de plantillas, RAG, tests de regresión, prompts, skills, campañas y métricas comparativas. Revisar, generalizar y certificar antes de promover a biblioteca compartida. No transferir datos, secretos, código propietario ni información privada entre clientes sin base legítima y autorización.

Laboratorio propuesto: 30 escenarios de cada categoría (web, webapp, SaaS, cambios funcionales, rediseño, integraciones, reparación), 210 en total. Medir calidad funcional y visual, fallos, tiempo, tokens/coste y éxito. Comparar cambios de modelos, prompts, skills y plantillas; evitar regresiones. Hipótesis: mejoras de plantillas y auditorías benefician miles de futuros proyectos aunque no cambie el modelo. El activo acumulativo es el conocimiento de ingeniería certificado.

## 8. Ejemplo empresarial

Una clínica solicita web y reservas: clasificar sector, producto, complejidad; combinar web, UX, booking y conectores; validar, ejecutar campaña, comprobar citas reales en entorno autorizado, publicar. Otro cliente pide a LAIA una aplicación para comerciales con visitas, catálogo, presupuestos y seguimiento por WhatsApp. Si está autorizado, utilizar conocimiento de productos, empleados, clientes, marca, procesos, documentos, permisos e integraciones de su tenant. LAIA puede proponer nuevas herramientas cuando detecta necesidades, sujetas a aprobación. Incorporarlas al ecosistema empresarial. No es solo configurar una empresa: fabricar software específico conforme evoluciona.

## 9. Arquitectura de repositorios

- Padre `agente`: infraestructura común: kernel, runtime, cognición, grafo, RAG, Observer, Agntia Code, sandbox, identidades, orquestación, autorización, multitenancy.
- Hijo `agntia-coder`: biblioteca taxonomizada, middleware y contratos para registrar capacidades; no runtime paralelo.
- Tenant empresarial propio de Coder: identidad comercial, agentes, clientes, catálogo, políticas, presupuesto, workspaces y configuración.
- Tenant consumidor: aislamiento efectivo por organización/cliente, incluso dentro del producto Coder. No confundir empresa operadora con único tenant que contiene a todos los clientes.
- Repos privados de proyectos/clientes: software generado y memoria evolutiva; relación explícita con tenant y proyecto.

Estructura propuesta (no obliga a crear carpetas vacías):
```text
agntia-coder/
  manifest/
  adapter/{runtime,cognition,kernel,graph,observer,code}/
  contracts/
  registry/
  library/{architectures,ux,components,skills,system-prompts,rag-cards,integrations}/
  campaigns/
  pipelines/
  sops/
  scripts/
  audits/
  certifications/
  benchmarks/
  tests/
  workspaces/
  docs/
```

Instalación: manifiesto tipado de capacidades/dependencias, compatibilidad versionada con padre, aislamiento sandbox/repos/datos/credenciales, instalar/actualizar/desactivar/desinstalar, certificación de integración antes de habilitar. Verificar contratos reales del padre antes de implementar. El middleware aporta conocimiento de fabricación; padre aporta cómo opera la inteligencia; tenant configura y comercializa; repo del proyecto contiene software producido. La misma capacidad se instala en empresas de vibe coding, agencias, gestorías, inmobiliarias, academias e industria; permisos, recursos y límites distintos.

## 10. Producto comercial y subdominio

`coder.agntiapro.com` es un producto SaaS independiente con landing, branding, registro/login, planes/precios, suscripción, chat de creación, preview interactiva, gestión de proyectos, GitHub, deploy, créditos e historial. Un cliente no necesita contratar ni ver toda la suite AgntiaPro. Reutiliza infraestructura compartida con aislamiento, no un backend duplicado. DNS, TLS, routing por host y suscripción son tareas de implementación pendientes; el host no concede autorización.

Entidades propuestas:
- Product: producto comercial.
- Tenant: organización/cliente aislado.
- User: identidad común, distinta de permisos.
- Subscription: suscripción a producto.
- Entitlement: capacidades autorizadas.
- Project: proyecto del cliente.
- Installation: middleware instalado.
- Workspace: superficie de trabajo.

Un usuario puede tener Coder y Motion sin comprar suite completa; suscripciones, cuotas y permisos independientes. Posibles superficies: coder, studio (webs), motion (audiovisual), security, branding, social, marketing, crm, academy, automation bajo agntiapro.com; dominio raíz para plataforma empresarial integral. Nombres de los otros productos ilustrativos. SEO, campañas, público, pricing y posicionamiento propios. Mejoras transversales benefician productos compatibles. Compartir infraestructura jamás implica compartir datos/permisos.

## 11. Activación para owners y agentes

Coder también es add-on activable por administrador global para un owner normal del padre, y herramienta de agentes autorizados. Misma implementación técnica para SaaS independiente, complemento mensual, plan premium incluido y créditos/consumo puntual. El entitlement efectivo combina instalación, tenant, identidad, rol, política, cuota y estado de suscripción/activación; fail closed. El panel de metadministración puede mostrar matriz por empresa: Coder, Motion, Ciberseguridad, Branding, Marketing, WebStudio, Redes sociales, Automatizaciones. Activar habilita workspaces, agentes, skills, RAG, campañas, herramientas y cuotas que correspondan; desactivar revoca ejecución y sesiones según política. Ocultar botón no es control de acceso. Los owners no adquieren acceso a otros tenants ni al repositorio padre por activar el servicio. LAIA puede iniciar campaña desde AgntiaPro con contexto autorizado.

## 12. Patrón empresarial transversal y dogfooding

Una capacidad del software puede ser servicio agéntico semiautomático, SaaS independiente, add-on o empresa propia operada dentro de AgntiaPro. Distinguir capacidad (qué sabe hacer), servicio (cómo se entrega), producto (cómo se empaqueta/comercializa), empresa (quién opera y explota). Una empresa puede comercializar varios productos, un producto combinar servicios, un servicio utilizar capacidades. Representar relaciones en grafo. Empresa/tenant operativo no implica automáticamente persona jurídica separada.

Seis modalidades de una capacidad (ejemplo Motion): uso interno para publicidad propia; servicio profesional para clientes; producción semiautomática supervisada; SaaS autoservicio; complemento habilitado al owner; herramienta que LAIA encarga automáticamente. No seis implementaciones técnicas.

Ciclo: 1 construir repositorio especializado; 2 instalar en runtime general; 3 crear empresa propia con identidad, tenant, agentes, servicios, precios, procesos; 4 dogfooding real propio y con clientes; 5 convertir experiencia en SOPs, skills, scripts, conocimiento; 6 semiautomatizar bajo supervisión; 7 productizar mediante suscripción o consumo; 8 replicar capacidades certificadas en otras empresas. Correspondencia con DOGFOODING: Conectar → Construir → Lanzar → Operar → Replicar.

Ecosistema propio propuesto: Coder, Motion, Security, WebStudio, Branding, Marketing. Coder construye apps para Marketing; Branding desarrolla marca de Coder; Motion produce anuncios; Security audita apps; Marketing consigue clientes; AgntiaPro coordina operaciones, proyectos, recursos y relaciones con autorizaciones y contabilidad separadas cuando corresponda. Cada empresa puede generar facturación, datos operativos reales, conocimiento empresarial, procesos certificados, nuevas capacidades, experiencia comercial, casos de éxito, métricas de productividad y oportunidades de automatización. Retornar únicamente aprendizaje reutilizable revisado, no información privada de clientes.

Principio: **Infraestructura agéntica → capacidades instalables → servicios agénticos → productos comerciales → empresas semiautomatizadas.** AgntiaPro es a la vez producto, infraestructura tecnológica, fábrica de software y sistema operativo del grupo empresarial; las empresas pueden financiar y mejorar la infraestructura que permite construir las siguientes. No crear infraestructura nueva antes de comprobar qué existe.

## 13. PMV y prioridades (propuestas, no estimación contractual)

Una vez operativo el harness, estimación conceptual: arquitectura 5–8 macroturnos, UX 5–8, clasificación/selección 3–5, composición de skills 5–10, preview/experiencia 5–10, deploy/certificación 5–10: total 28–51. No se han auditado commits del padre para estimarlo. Registro, clasificación, selectores y generación repo: dificultad baja relativa; preview, edición conversacional/visual, deploy y rollback: media; composición y reparación: media-alta; aislamiento seguro y costes/recursos: alta. Lo difícil es mantener miles de apps evolutivas sin roturas, con operaciones reproducibles.

Empezar con 3 arquitecturas, 5 UX, 10 skills y 3 campañas certificadas. Probar circuito completo antes de multiplicar bibliotecas; validar con diez aplicaciones reales. Esencial: compilador de contexto, compatibilidad, contrato producto, auditoría visual, reparación escalonada, dos velocidades. Alta prioridad: selector de modelos, impacto, memoria, laboratorio. Medir en vez de asumir beneficios.

## 14. Criterios de aceptación del patrón

- Un cliente independiente se registra, contrata Coder, crea proyecto aislado y obtiene software validado.
- Un owner del padre autorizado usa exactamente la misma capacidad desde su entorno; un owner no autorizado es rechazado incluso llamando a la API directamente.
- Plantillas, UX, skills, prompts y RAG seleccionados por intención, con versiones y evidencias; preflight previo a modificación.
- Campañas persistentes, scripts reproducibles, gates, reparación acotada y certificación independiente; NO GO impide publicación.
- Sandbox, datos, repositorios, credenciales, cuotas y facturación aislados; no acceso transversal accidental.
- Preview visual responsive, GitHub, historial y rollback verificables.
- Instalar/actualizar/desactivar middleware sin duplicar padre; rechazar versiones incompatibles.
- Dogfooding medido, aprendizaje generalizado y certificado; sin fuga de información.
- Todo estado real debe verificarse contra código y pruebas, no inferirse de esta documentación.

## 15. Registro de cuestiones abiertas

Contratos existentes del padre, protocolo de instalación, catálogo mínimo exacto, despliegue, dominio/TLS, proveedor de billing, límites de consumo, políticas de repos de cliente, modelo de propiedad/exportación de código, seguridad de ejecución y criterios cuantitativos de certificación requieren validación. No se ha modificado el padre ni desplegado producto. Este documento es la especificación de visión inicial y debe evolucionar sin perder las decisiones originales.
