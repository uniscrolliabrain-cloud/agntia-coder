# 02 — Stack, infraestructura e instalación técnica del middleware Agntia Coder

Fecha: 2026-12-05. Estado: especificación de instalación, no implementación ni certificación. Prevalece sobre las propuestas anteriores relativas a la primera instalación. Complementa [00 — Dossier fundacional](00-DOSSIER-FUNDACIONAL-AGNTIA-CODER.md) y [01 — Alcance](01-ALCANCE-Y-SEPARACION-DE-CAPACIDADES.md), que se conservan.

## 1. Mandato y frontera de la fase

El fundador ha precisado que el objetivo inmediato es instalar técnicamente el repositorio hijo, sin inventar una vertical de fabricación ni simular propagación. La VM del LLM coder, el harness y el chat existentes pertenecen a agente. Solo el componente de chat es referencia de superficie; no se construye software alrededor de él ni se rediseña. El logo actual fue retrabajado y aprobado expresamente por el fundador; no modificarlo ni aplicar observaciones históricas que lo califican de provisional.

**Primero instalabilidad; después desarrollo de capacidades; finalmente integración funcional y propagación real.**

La instalación puede preceder a las capacidades. No requiere crear una landing de prueba, una skill falsa, una tarjeta RAG de relleno, un SOP artificial, un evento simulado ni una vertical de prueba. Los procesos de procesamiento y fabricación todavía deben inventarse y desarrollarse, y su infraestructura receptora, SOPs, boilerplates, skills, runtime, domains, policies y features especializados no están definidos de manera suficiente para integrarlos. La existencia de motores generales en el padre no prueba que exista el contrato especializado de Coder.

Éxito de esta fase: dependencia compilada, importable, versionada, verificable, reconocible y reversible; el padre sigue funcionando sin habilitar operaciones ni introducir cambios funcionales. No equivale a integración, publicación de dominio, conexión, ejecución, certificación del producto ni autorización.

## 2. Investigación del ecosistema

Inspección estática mediante GitHub API de los 22 repositorios accesibles de la organización uniscrolliabrain-cloud: inventario, árboles de main y lectura focal de contratos, manifiestos, adaptadores y documentos. No se han ejecutado builds ni tests de repos hermanos. No se ha certificado su instalación, ni auditado exhaustivamente cada archivo o rama. Las referencias siguientes identifican evidencia observada, no un mandato de copiar su arquitectura.

| Repositorio | Evidencia y utilidad |
|---|---|
| agente | Monorepo padre, contracts, registry, provisionador, VM, código de chat y dependencia vendorizada de ciberseguridad |
| agntia-video | TypeScript y Python, SDK/Hono y pruebas agent_integration.mjs; patrón cliente tipado para procesos pesados |
| agntia-gestoria | Python, typescript, integraciones Odoo y contratos; referencia de separación de proceso especializado |
| agntia-ciberseguridad | host_bridge.py, install.py, adapters, pruebas; paquete .tgz referenciado por padre |
| agntia-formacion | Documentación de campañas SDK/Hono y bridge; no inferir implementación por documentación |
| agntia-redes | install/parent/redes-host.ts, scripts/install-into-parent.mjs, verify-install.mjs; paquete ESM y montaje host |
| agntia-clientes | src/bridge/host.ts, http-host.ts, scripts de comprobación, SDK; HostPort y separación de autoridad |
| agntia-marketing | packages/adapters, scripts/verify-pack-install.mjs, SDK y worker; empaquetado sin duplicar API |
| agntia-ventas | packages/sales/src/bridge.ts y adapters; patrón de dominio y bridge |
| agntia-branding | packages/adapters, scripts/verify-parent-install.mjs, docs/integration/PARENT-REPO-INSTALL.md; artefactos y consumidor limpio |
| agntia-finanzas | Monorepo pnpm, docs/integration/AGENTE-BRIDGE.md y DOPPLER.md |
| agntia-legal | src/bridge/events.ts, src/sdk, adapters y docs/integration/PARENT-BRIDGE.md |
| agntia-seguros | packages/integrations y monorepo; documentación puede ir por detrás del código |
| agntia-dise-o | Biblioteca documental y campaña de instalación; no confundir con paquete operativo |
| agntia-comunicacion | Biblioteca documental y campaña de instalación; no confundir con paquete operativo |
| agntia-iadev | Python, typescript, knowledge, schemas, integraciones embeddings/LLM/MCP/vectorstores; referencia de conocimiento |
| agntiapro-acme | Documentación middleware/MCP y campañas; inventariado sin afirmar continuidad comercial |
| agntia-iamotion | src/integration/host.ts, local-api.ts, SDK capability registry; autorización host y estados independientes |
| agnte-sandbox | src, tests, package.json; no duplicar sandbox desde Coder |
| agntia-webstudio | docs/08-parent-integration.md, library; síntesis comparativa de empaquetado de hermanos |
| agntiapro-tenant | instalacion/05-CONSTRUIR-Y-PROPAGAR.md, documentos DOGFOODING; distinguir tenant de middleware |
| agntia-coder | Dossier y directriz de alcance; todavía sin paquete operativo |

Fuentes principales de diseño:
- [Branding: instalación del padre](https://github.com/uniscrolliabrain-cloud/agntia-branding/blob/main/docs/integration/PARENT-REPO-INSTALL.md), blob 2b018add2722f222fa9a2b18f39eab8ea0d27957. Declara pruebas locales de build, tarballs, consumidor TS limpio, smoke y SHA256; integración real NOT_VERIFIED. Adoptar la metodología, no sus nombres genéricos de paquetes, Zod 3 ni identidad propia.
- [Redes: adaptador host](https://github.com/uniscrolliabrain-cloud/agntia-redes/blob/main/install/parent/redes-host.ts), blob 5f8245ea4c13d04176c609e0c8fb274604ed13c4. Reutiliza contexto Hono verificado, declara allowlist y deniega sin contexto. No copiar su mecanismo de montaje por entorno ni interpretar una allowlist global como membresía efectiva por tenant.
- [Clientes: HostPort](https://github.com/uniscrolliabrain-cloud/agntia-clientes/blob/main/src/bridge/host.ts), blob 87756a4254fb6712984676573904ab2f0f8f878c. Separa verificación de principal, aprobación y registro de tarea; fake explícito, estado HOST_BRIDGE_NOT_VERIFIED. No implementar estos puertos en Coder ahora.
- [IAMotion: autoridad host](https://github.com/uniscrolliabrain-cloud/agntia-iamotion/blob/main/src/integration/host.ts), blob f2b5ca1f5d6e6fe36967ea52b6e6bd6c73e4f4a3. Distingue installed, connected, productionEnabled, providerConfigured y renderEnabled; autoridad obligatoria. Adoptar separación de estados, sin copiar el dominio.
- [WebStudio: guía de integración](https://github.com/uniscrolliabrain-cloud/agntia-webstudio/blob/main/docs/08-parent-integration.md), blob 258a5d3af128c4be2561485dc9bf0ea4c8ba12ac. Propone TypeScript ESM, pnpm, Zod, nombres exclusivos, tarballs con digest, consumidor limpio y futura integración autorizada. Es propuesta, no prueba ejecutada.
- Campañas AGENTE-INSTALL-HANDOFF-2026-12-03.md de Redes, Clientes, Marketing, Branding, Seguros, IAMotion, WebStudio e IADev: inventario primero, reutilización antes de crear, dry-run, empaquetado, consumidor limpio, evidencias, no efectos reales. No importar en esta fase sus pasos de publicación de dominios, conectores o certificación funcional.

## 3. Stack real del padre y elección del stack del hijo

Fuente: [package.json](https://github.com/uniscrolliabrain-cloud/agente/blob/main/package.json), [pnpm-workspace.yaml](https://github.com/uniscrolliabrain-cloud/agente/blob/main/pnpm-workspace.yaml), [apps/web/package.json](https://github.com/uniscrolliabrain-cloud/agente/blob/main/apps/web/package.json), blob 4d14be6da927228021811c9c873f98def969165a para el último; árbol main observado a2c43e1954c855fc597876d7064d533bda40239f. Revalidar HEAD y versiones antes de ejecutar.

| Capa | Padre observado | Decisión propuesta para hijo ahora |
|---|---|---|
| Lenguaje | TypeScript ~5.9.2, ESM | TypeScript ESM estricto, alineado a consumidor |
| Node | engines >=22.6.0 | Node 22, misma restricción mínima; fijar versión CI tras verificar compatibilidad |
| Gestor | pnpm 11.19.0 | pnpm 11.19.0, lockfile propio, frozen-lockfile |
| Validación | Zod ^4.1.0 | Zod 4 únicamente si necesario para manifiesto; compatible con padre, sin Zod 3 |
| HTTP | Hono ^4.11.4 / @hono/node-server | No servidor ni router ahora; Hono solo si futura interfaz real lo exige |
| Pruebas | tsx, node:test, c8 | node:test/tsx, pruebas de empaquetado/import y contrato técnico; cobertura según necesidad |
| Lint | Biome ^2.4.0 | Biome compatible |
| Persistencia | pg ^8.16.3, PGlite ^0.3.14 | Ninguna base propia ni migraciones ahora |
| React/UI | React 18.3, Vite 5.4, Tailwind 3.4, lucide-react | Sin frontend propio ni dependencia React en paquete mínimo |
| Eventos/reactividad | rxjs 7.8.1 y bus del padre | No bus paralelo, ni dependencia rxjs sin necesidad |
| Distribución | workspace apps/*, packages/*, workspaces/*; file:vendor/agntia-ciberseguridad-0.1.0-alpha.2.tgz | Tarball compilado, versionado y fijado por digest, consumible mediante file: en padre |
| Motores LLM y Computer | apps/server/src/code, apps/computer | Ningún motor, VM, worker, Dockerfile o cliente LLM nuevo |

Elegir el mínimo: TypeScript + Node + pnpm + pruebas + empaquetado; Zod solo para validación técnica justificada. Las versiones exactas de dependencias deben verificarse y quedar en el lockfile. No actualizar dependencias transversales del padre para acomodar al hijo. No elegir todavía stacks para aplicaciones generadas: pertenecen a C01 y a las futuras capacidades, no al stack de distribución.

## 4. Infraestructura que se reutiliza, no se crea

El padre contiene apps/server, apps/web, apps/worker, apps/computer, packages/domain e integraciones. El documento [CODE-PMV-CODEX-HANDOFF.md](https://github.com/uniscrolliabrain-cloud/agente/blob/main/CODE-PMV-CODEX-HANDOFF.md) describe históricamente Computer Fly, servicio privado, motores Pi/OpenCode/OpenHands, OpenRouter/Muse, bridge, sesiones y aislamiento. Es evidencia histórica de diseño y pruebas parciales, no comprobación del estado vivo. No aprovisionar infraestructura, consultar secretos ni desplegar.

El hijo no necesita servicio HTTP independiente, almacenamiento remoto, cuentas, facturación, DNS, OAuth, contenedores, Fly/Vercel, Postgres, vector store, orquestador o infraestructura de inferencia. GitHub almacena fuentes; CI verifica y construye artefactos; el padre consumirá el paquete localmente. Un runner de CI o consumidor temporal es entorno de build/test, no runtime alternativo.

## 5. Estructura mínima de instalación

Propuesta de archivos para la próxima campaña, no archivos ya creados:

```text
agntia-coder/
  docs/                         # documentos existentes
  package.json                  # @agntia/coder, private, ESM
  pnpm-lock.yaml
  tsconfig.json
  tsconfig.build.json           # emitir JS y .d.ts a dist/
  biome.json                    # reglas compatibles
  manifests/
    package.json                # manifiesto técnico de distribución, no npm anidado
  src/
    index.ts                    # export público mínimo sin efectos
    manifest.ts                 # leer/validar metadatos técnicos
    adapter.ts                  # frontera mínima de consumo; sin runtime funcional
  scripts/
    pack-parent.mjs
    verify-parent.mjs
  tests/
    package.test.ts
    adapter.test.ts
  .github/workflows/ci.yml
  .gitignore
```

El nombre del manifiesto técnico puede fijarse a manifests/distribution.json para evitar interpretación accidental como package.json de workspace; preferir ese nombre al implementar. Un solo paquete privado @agntia/coder, sin monorepo interno innecesario. Usar exports explícitos y archivos publicados acotados, sin imports a rutas internas del padre ni imports TypeScript irresolubles desde dist. No crear carpetas vacías de las bibliotecas futuras. El mapa de taxonomía del documento 01 permanece vigente para cuando se desarrollen capacidades reales.

El adaptador mínimo solo permite reconocer/leer la distribución y verificar compatibilidad técnica de su contrato; no registra tools, no acepta comandos, no despacha operaciones, no lee datos de tenant, no modifica la UI ni se comunica con la VM. Importarlo no debe iniciar procesos, abrir sockets, modificar archivos, acceder a credenciales o escribir en DB. Si no hace falta más que una exportación de metadatos, no añadir abstracciones artificiales.

## 6. Manifiesto de distribución y estados

Especificación propuesta, no esquema nativo del padre ni nuevo lenguaje de capacidades. Campos mínimos: schemaVersion, repository, packageName, version, hostCompatibility (referencia a baseline/rango a comprobar), entrypoints, artifacts (rutas, hashes), build provenance (commit fuente y versión de herramientas, fijados en evidencia de release). Sin secretos, IDs reales de cliente, permisos concedidos, dependencias funcionales inventadas ni catálogo falso. No autorreferenciar el SHA del propio commit dentro de su fuente; el manifiesto generado de release puede incorporar el commit fuente y el digest del tarball como evidencia externa. No introducir el digest del tarball dentro del mismo tarball.

La instalación técnica se describe con evidencias distinguibles: fuente declarada, build verificado, artefacto empaquetado, consumidor limpio verificado, dependencia instalada en padre verificada. Estados de conexión, publicación, habilitación y ejecución quedan fuera de alcance y no deben deducirse de estos resultados. Si se usan los términos históricos DECLARED / INSTALLED / CONNECTED / VERIFIED / ENABLED, indicar qué objeto se verifica (paquete frente a capacidad) y no afirmar CONNECTED o ENABLED ahora.

## 7. Contratos reales del padre: evidencia y bloqueo

### 7.1. Inventario y selección

[packages/domain/src/child-inventory.ts](https://github.com/uniscrolliabrain-cloud/agente/blob/main/packages/domain/src/child-inventory.ts), blob 8c756fbcf0f1b4e7068f7344aee5957d8e567669: enum cerrado de 16 repositorios (Clientes, Ventas, Marketing, Redes, Gestoría, Finanzas, Ciberseguridad, Legal, Seguros, Formación, Branding, Diseño, Comunicación, Video, IADev, IAMotion). Coder no aparece. compileChildInventory exige una fila por repo, distingue unverified, manifest-observed y parent-dependency-observed; devuelve authority:none, installable:false, operationsVerified:0.

[packages/domain/src/child-selection.ts](https://github.com/uniscrolliabrain-cloud/agente/blob/main/packages/domain/src/child-selection.ts), blob 7a21ae0e3dd5457a971910b6064bde5d21ace3da: selección por tenant, revisión, prioridad, commit y versión; exige manifest-observed coincidente; límites de 16, authority:none, installable:false. Es selección editorial/propuesta, no instalador.

[apps/server/src/engine/capabilities/child-bindings.ts](https://github.com/uniscrolliabrain-cloud/agente/blob/main/apps/server/src/engine/capabilities/child-bindings.ts), blob 7deb8b5455600e5536695f817c520a6e5eaa841c: reconciliación de solo lectura de selección, bindings, contrato y publicación. Devuelve installable:false e implementationVerified:false.

La ausencia de Coder en el inventario no impide necesariamente instalar una dependencia npm aislada. Sí impide admitirlo hoy por el contrato de selección de hijos existente. No cambiar enum, límites, bindings ni compilador para forzar una integración en esta fase. Registrar la futura modificación como cuestión de convergencia autorizada cuando corresponda. Si el padre requiere esa selección incluso para admitir una dependencia, marcar bloqueo y no falsear instalación.

### 7.2. Infraestructura receptora identificada, no integrada

- [CapabilityContract](https://github.com/uniscrolliabrain-cloud/agente/blob/main/packages/domain/src/capability.ts), blob 238e8416f26d55483eb42e9a0133f198c26f5145: kind tool/skill/sop/composite, inputs/outputs, permisos, riesgo, efectos, coste, idempotencia, reintentos, compensación y aprobación. No crear contratos funcionales Coder hasta conocer las capacidades.
- [registry.ts](https://github.com/uniscrolliabrain-cloud/agente/blob/main/apps/server/src/engine/capabilities/registry.ts): modos published/tenant/legacy, bundle por tenant, cache e invalidación. No registrar nada ahora.
- [domain-publication.ts](https://github.com/uniscrolliabrain-cloud/agente/blob/main/apps/server/src/engine/capabilities/domain-publication.ts), blob 22bc764d276a3a80370309fc6919177425a4d345: ontología, relaciones, léxico, bundle y digests coherentes. No publicar dominio Coder.
- [pattern-compiler.ts](https://github.com/uniscrolliabrain-cloud/agente/blob/main/apps/server/src/engine/execution/pattern-compiler.ts), blob bc7841e151fd902d93838c87ca19dac49489fed0: composición SOP secuencial, referencias versionadas, límites, draft inactive y authority:none. No inventar SOPs ni DAGs.
- [vertical-slice-bundle.ts](https://github.com/uniscrolliabrain-cloud/agente/blob/main/scripts/lib/vertical-slice-bundle.ts), blob 3c4ac96a74daa4166523e7734e0ef89ab4ffa7da, y [provision-vertical-slice.ts](https://github.com/uniscrolliabrain-cloud/agente/blob/main/scripts/provision-vertical-slice.ts), blob b5d0a3a3596854e5a6d70cc7ec372e41dc951162: plan/apply/check, reservas, pasos reanudables y referencias de conexión sin secretos. No usar para instalar este paquete: provisionar empresa es otra operación.
- [campaign.ts](https://github.com/uniscrolliabrain-cloud/agente/blob/main/apps/server/src/code/campaign.ts), blob 864b36639593604d11bec3fa3ae54a5bc46396c6: lee siete archivos fijos en .agntia/campaign, limita tamaño y trata contenido como evidencia no confiable, nunca autoridad. No modificarlo ni introducir campañas ficticias.
- EventBus, schema-registry, graph, cognition/v2/projector, rag, memory, runtime-outcome, views/workspace-adapter, Observer y Kernel son puntos de futura investigación. No mapear campos, emitir eventos, indexar tarjetas ni definir flujos de propagación ahora.
- [CONECTORES-01-PROPAGACION-ARQUITECTONICA.md](https://github.com/uniscrolliabrain-cloud/agente/blob/main/docs/campaigns/runtime-cognitivo-dogfooding/V2/Conectar%20nuestra%20empresa/CONECTORES-01-PROPAGACION-ARQUITECTONICA.md), blob 228756824c593ebd7719aec928dd22a0a311f675, documenta patrones de conectores, no especificación de propagación de Coder. No extrapolar automáticamente.

## 8. Única superficie UX de referencia

[apps/web/src/workspaces/code-v1/CodeApp.tsx](https://github.com/uniscrolliabrain-cloud/agente/blob/main/apps/web/src/workspaces/code-v1/CodeApp.tsx) delega a CodeChatShell. [CodeChatShell.tsx](https://github.com/uniscrolliabrain-cloud/agente/blob/main/apps/web/src/workspaces/code-v1/components/CodeChatShell.tsx), blob 8f3eede095175673796c4512d482b6f26ea651a9, contiene chat, composer, modelos/motores, preview/live y permisos. Es la única referencia UX admitida para la futura integración. No modificarlo ahora, no introducir import del SDK servidor en navegador, no crear pantallas, botones, indicadores de propagación, fixtures de conversación, ni proyectos de rediseño. No tocar CodeBrand, estilos, workspaces secundarios, hooks ni transporte existente. La instalación no necesita demostrar nada visualmente; el chat debe seguir intacto.

## 9. Procedimiento técnico de instalación propuesto

### P0 — Baseline
Releer package.json y lockfile de ambos repos, HEAD, rama, políticas CI y cambios concurrentes. Determinar dónde consume el padre el paquete (raíz servidor u otro workspace real). No tocar ramas de CODE PMV ni trabajo concurrente. Documentar SHA y rutas. Si faltan permisos o tooling, marcar BLOCKED.

### P1 — Paquete mínimo en el hijo
Crear los archivos técnicos del apartado 5. Exportar solo metadatos y frontera de consumo sin efectos. Declarar private:true, type:module, engines compatibles, packageManager, exports tipados, files allowlist y scripts build/typecheck/test/pack:parent/verify:parent. No usar lifecycle que ejecute instalaciones externas o código no necesario. No añadir capabilities de prueba.

### P2 — Build y distribución
En entorno Node/pnpm fijado, ejecutar pnpm install --frozen-lockfile (tras generar inicialmente el lockfile), pnpm typecheck, pnpm lint, pnpm test, pnpm build. Verificar dist JS y declaraciones, exports, ausencia de imports de fuentes locales y secretos. Generar tarball con pnpm pack mediante script propio, checksum SHA256 y evidencia del commit fuente, versión, herramientas y dependencias. Inspeccionar contenido del tarball y excluir caches, env, tests privados, credenciales y artefactos innecesarios. No publicar a npm. Estos comandos son objetivos de implementación, no resultados ejecutados.

### P3 — Consumidor limpio
Crear proyecto temporal externo con Node/pnpm y configuración TS compatible, strict y skipLibCheck:false. Instalar exclusivamente el tarball, importar entrypoints y typecheck; comprobar metadatos, versión, compatibilidad y ausencia de side effects de importación. Probar actualización y retirada; evitar dependencias accidentales del monorepo. Registrar comandos, salida y evidencia. No utilizar un mock que represente falsamente integración con agente.

### P4 — Ensayo en copia desechable del padre
Solo después de P3. Usar revisión del padre fijada, comparar baseline previo; añadir tarball en vendor con nombre exclusivo, referencia file: al artefacto desde el consumidor servidor real y actualizar lockfile reproduciblemente. El precedente ciberseguridad acredita el patrón file:, no autoriza copiar versiones o su implementación. No modificar configuración de permisos, inventario, dominio, runtime, endpoints, UI, VM ni features. Verificar instalación y resolución de módulo, typecheck/build focal y pruebas de regresión aplicables; comparar con baseline. No reparar fallos preexistentes ni esconderlos. Probar reinstalación idempotente y rollback mediante retirada de la dependencia, artefacto y cambios de lockfile propios.

### P5 — Instalación efectiva en agente
Solo con autorización de escritura explícita sobre el padre y con gates P0–P4 evidenciados. Integrar exclusivamente los cambios mínimos de dependencia/artefacto/lockfile y, si realmente necesario, un punto técnico de importación sin efectos; revisar hunks antes de aplicar. No modificar los órganos receptores, ni crear un endpoint health ficticio. No auto-mergear cambios incompatibles o ajenos. Verificar que la versión instalada coincide con artefacto y que el padre no se rompe. No desplegar ni activar servicios. Una ejecución desde API GitHub sin entorno de build no prueba P2–P5.

### P6 — Actualización y retirada
Usar versión y digest nuevos, comprobar compatibilidad y repetir gates. No actualizar desde main flotante ni ejecutar hooks remotos arbitrarios. Mantener evidencia de versión anterior. Retirar solo cambios propios y preservar cambios concurrentes. No borrar datos o trabajo de clientes; esta fase no los crea.

## 10. Criterios de aceptación y evidencia

| Gate | Condición verificable |
|---|---|
| G0 | Baseline y alcance registrados; sin cambios ajenos |
| G1 | Paquete ESM compilado con declaraciones, lint/typecheck/tests técnicos |
| G2 | Tarball reproducible o diferencias de empaquetado explicadas, SHA256 y procedencia, contenido limpio |
| G3 | Consumidor temporal instala/importa/typecheck; sin efectos de importación |
| G4 | Copia desechable de agente resuelve paquete y conserva baseline; lockfile coherente |
| G5 | Si autorizado, dependencia efectiva en padre y regresión técnica verificada |
| G6 | Reinstalación/actualización/retirada comprobadas sin romper consumidor |

Estados PASS / FAIL / BLOCKED / NOT_RUN / NOT_VERIFIED por gate. GO técnico solo para el alcance realmente probado. Si únicamente G1–G3 pasan, decir paquete consumible, no instalado en agente. Si G5 no se ejecuta, no afirmar instalación efectiva. Si no existe infraestructura especializada de Coder, no afirmar conexión, propagación o habilitación. Evidencias: SHA fuente, versión Node/pnpm, comandos exactos, exit codes, hashes, diff, resultados y fallos preexistentes. No publicar secretos.

## 11. Trabajo expresamente aplazado

No desarrollar aún las arquitecturas funcionales, boilerplates, skills, RAG, SOPs, campañas de fabricación, ontología, domains, policies, features, selección inteligente, compilación contextual, ejecución, auditorías de producto, memoria ni propagación. Se desarrollarán en las campañas del documento 01, con sus contratos reales. La especificación de instalación no predetermina su forma. Después se estudiará, caso por caso, cómo los recursos reales se admiten y propagan por el padre sin inventar semántica. No desarrollar empresa operadora, suscripciones, SaaS, landing ni subdominio ahora.

## 12. Estado al publicar este documento

Inspección estática realizada. Stack y procedimiento propuestos; no scaffold, build, tarball, tests, cambios en agente, instalación, despliegue ni propagación ejecutados. No confundir la investigación de hermanos con certificación propia. Próximo trabajo: campaña técnica mínima P0–P3 en agntia-coder; después ensayo y decisión sobre instalación efectiva en el padre. Mantener documentación canónica, sin duplicar el dossier ni crear informes fragmentarios.
