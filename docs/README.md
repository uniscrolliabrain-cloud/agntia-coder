# Documentación de Agntia Coder

## Lectura obligatoria y orden de prevalencia

[04 — Visión empresarial fundacional: academias agénticas, fabricación, distribución y cantera de talento](04-VISION-EMPRESARIAL-ACADEMIAS-AGENTICAS-Y-CANTERA-DE-TALENTO.md): lectura obligatoria para entender el negocio entero del fundador. Dos plataformas gemelas, unidad pedagógica de tres partes, suite de producción, distribución de AgntiaPro, trabajo remunerado y contratación de los mejores. Visión estratégica; no altera el alcance técnico ni autoriza nuevas integraciones.

[02 — Stack, infraestructura e instalación técnica](02-STACK-INFRAESTRUCTURA-E-INSTALACION.md): alcance vigente de la primera instalación. Prevalece sobre propuestas anteriores de integración, propagación y orden de instalación: paquete técnico primero, capacidades reales después, integración funcional al final. No modificar UX ni inventar capacidades de prueba.


[01 — Alcance y separación de capacidades](01-ALCANCE-Y-SEPARACION-DE-CAPACIDADES.md): directriz vigente de la fase actual; delimita padre, hijo y tenant, taxonomía, doce campañas, paquetes instalables y fases. Prevalece sobre cualquier ambigüedad de alcance del dossier 00. Leer ambos íntegramente.


[00 — Dossier fundacional Agntia Coder](00-DOSSIER-FUNDACIONAL-AGNTIA-CODER.md)

Fuente de visión y decisiones del fundador, 5 de diciembre de 2026. No sustituye la auditoría del runtime existente.

| Capítulo | Contenido |
|---|---|
| 1 | Intención original y decisiones |
| 2 | Fábrica de software agéntica |
| 3 | Bibliotecas compositivas |
| 4 | Contexto y contrato de producto |
| 5 | Campañas, scripts y orquestación |
| 6 | Calidad antes, durante y después |
| 7 | Aprendizaje y laboratorio |
| 8 | Ejemplos empresariales |
| 9 | Repositorios, adaptadores e instalación |
| 10 | SaaS, subdominio y multitenancy |
| 11 | Activación para owners y agentes |
| 12 | Empresas propias y dogfooding |
| 13 | PMV y prioridades orientativas |
| 14 | Criterios de aceptación |
| 15 | Cuestiones abiertas |

## Biblioteca de productos completos

[03 — Biblioteca de plantillas completas de productos digitales](03-BIBLIOTECA-DE-PLANTILLAS-COMPLETAS.md): taxonomía aprobada de 45 categorías, incluidos documentos, hojas de cálculo animadas, formularios y herramientas profesionales. Amplía la taxonomía del documento 01 sin alterar el alcance técnico del 02. Directorios reservados, no productos implementados.

## Reglas de continuidad

Desarrollar únicamente capacidades autónomas en agntia-coder. La VM y el harness LLM coder permanecen en agente. No construir otro runtime, ni integrar prematuramente, ni desarrollar aún tenant comercial o landing. Las carpetas taxonómicas vacías expresamente aprobadas se conservan con .gitkeep; no equivalen a implementación. La instalación técnica mínima puede preceder al desarrollo de capacidades; la adaptación funcional y propagación son posteriores a su desarrollo y certificación. Seguir los gates del documento 02; no afirmar instalación sin evidencia.


Leer el dossier antes de diseñar campañas o implementar. No duplicar el runtime del padre. Verificar los contratos efectivos de agente antes de decidir adaptadores. Conservar separación entre empresa operadora, producto, tenant consumidor y proyecto. El mismo middleware debe servir al SaaS independiente y al owner habilitado. Distinguir decisiones del fundador, hipótesis, propuestas y evidencia de implementación. No modificar el padre ni desplegar sin alcance autorizado. Registrar las decisiones posteriores sin borrar la visión original.

Este repositorio es público en el momento de la inicialización documental. No incorporar secretos, credenciales ni datos de clientes.

## Implementación inicial

El fundador autorizó posteriormente crear el árbol vacío de capacidades con marcadores .gitkeep y construir exclusivamente el código técnico de instalación. Esta decisión sustituye la restricción anterior de no crear carpetas vacías. Los marcadores no son recursos implementados. Véase [README raíz](../README.md). No se autoriza propagación ni modificación funcional del padre.
