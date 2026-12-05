# 03 — Biblioteca de plantillas completas de productos digitales

Fecha: 2026-12-05. Estado: taxonomía aprobada; directorios reservados, sin plantillas implementadas. Complementa los documentos [00](00-DOSSIER-FUNDACIONAL-AGNTIA-CODER.md), [01](01-ALCANCE-Y-SEPARACION-DE-CAPACIDADES.md) y [02](02-STACK-INFRAESTRUCTURA-E-INSTALACION.md). No modifica el alcance de la instalación técnica.

## 1. Intención y decisiones

El fundador propone disponer de plantillas completas, como concepto de partida similar al de Lovable, diferenciadas según lo que quiera fabricar el usuario: landing, documento interactivo, web completa, SaaS, webapp y otras categorías. Posteriormente amplía la propuesta a hojas de cálculo animadas e interactivas, formularios y herramientas profesionales. Se aprueba incorporar las 45 categorías de esta conversación al árbol vacío del repositorio y documentarlas.

No todo lo que fabrica Agntia Coder tiene que ser una aplicación completa con backend. El objetivo es una fábrica universal de instrumentos digitales: desde una calculadora profesional, una hoja de cálculo animada o un formulario inteligente hasta un ERP empresarial. Las herramientas interactivas que sustituyen documentos estáticos y procesos manuales son una posible línea comercial, no una rentabilidad demostrada.

Una plantilla completa es un boilerplate de producto utilizable que, cuando sea implementado y certificado, podrá seleccionarse, personalizarse y ampliarse en lugar de comenzar desde cero. El LLM concentrará su inteligencia en las necesidades específicas del usuario, no en reconstruir sistemáticamente las mismas bases. No se afirma que estas plantillas existan hoy ni que exista el proceso funcional de selección.

## 2. Taxonomía aprobada: 45 categorías

Ruta canónica: `library/product-templates/`. Los identificadores de esta tabla son ordinales documentales; no son contratos de ejecución ni permisos.

| ID | Directorio | Productos y ejemplos |
|---|---|---|
| 01 | `landing-pages` | Captación, lanzamiento, servicios |
| 02 | `websites` | Web corporativa, profesional, institucional |
| 03 | `interactive-documents` | Informes, propuestas, catálogos interactivos |
| 04 | `webapps` | Aplicaciones funcionales de navegador |
| 05 | `saas` | Software por suscripción |
| 06 | `mobile-apps` | Aplicaciones Android e iOS |
| 07 | `desktop-apps` | Aplicaciones de escritorio |
| 08 | `ecommerce` | Tiendas y comercio electrónico |
| 09 | `marketplaces` | Plataformas multilaterales |
| 10 | `dashboards` | Paneles de gestión y analítica |
| 11 | `customer-portals` | Áreas privadas de clientes |
| 12 | `internal-tools` | Herramientas empresariales internas |
| 13 | `communities` | Comunidades y redes sociales |
| 14 | `learning-platforms` | Academias y plataformas formativas |
| 15 | `booking-platforms` | Reservas, citas y agendas |
| 16 | `interactive-tools` | Calculadoras, simuladores, configuradores |
| 17 | `publishing-platforms` | Blogs, revistas y medios digitales |
| 18 | `ai-native-apps` | Aplicaciones conversacionales y agénticas |
| 19 | `browser-extensions` | Extensiones de navegador |
| 20 | `games` | Juegos y experiencias interactivas |
| 21 | `apis-services` | APIs, backends y microservicios |
| 22 | `automation-systems` | Sistemas de automatización |
| 23 | `widgets-embeds` | Aplicaciones insertables en otras webs |
| 24 | `digital-experiences` | Experiencias multimedia e inmersivas |
| 25 | `enterprise-platforms` | ERP, CRM y grandes aplicaciones de gestión |
| 26 | `interactive-spreadsheets` | Hojas de cálculo interactivas y animadas |
| 27 | `smart-forms` | Formularios con lógica condicional |
| 28 | `professional-tools` | Instrumentos especializados por profesión |
| 29 | `financial-models` | Presupuestos, rentabilidad, tesorería |
| 30 | `interactive-reports` | Informes dinámicos con datos |
| 31 | `interactive-presentations` | Presentaciones navegables |
| 32 | `digital-catalogs` | Catálogos comerciales interactivos |
| 33 | `quoting-tools` | Generadores de presupuestos |
| 34 | `product-configurators` | Configuradores de productos |
| 35 | `assessment-tools` | Evaluaciones y diagnósticos |
| 36 | `audit-tools` | Auditorías profesionales |
| 37 | `planning-tools` | Planificación y cronogramas |
| 38 | `data-explorers` | Exploradores de conjuntos de datos |
| 39 | `interactive-maps` | Mapas geográficos y operativos |
| 40 | `visual-editors` | Editores gráficos y diagramas |
| 41 | `document-generators` | Generadores de documentación |
| 42 | `decision-support-tools` | Herramientas de toma de decisiones |
| 43 | `scientific-tools` | Instrumentos científicos y técnicos |
| 44 | `engineering-tools` | Cálculos y simulaciones de ingeniería |
| 45 | `microapps` | Pequeñas aplicaciones monofuncionales |

Las categorías 01–25 corresponden a la primera propuesta de productos completos; las 26–45 amplían el catálogo a instrumentos digitales interactivos y profesionales. Se conservan las 45 categorías sin fusionarlas ni sustituir sus nombres.

## 3. Árbol de directorios

```text
library/
├── product-templates/
│   ├── landing-pages/
│   ├── websites/
│   ├── interactive-documents/
│   ├── webapps/
│   ├── saas/
│   ├── mobile-apps/
│   ├── desktop-apps/
│   ├── ecommerce/
│   ├── marketplaces/
│   ├── dashboards/
│   ├── customer-portals/
│   ├── internal-tools/
│   ├── communities/
│   ├── learning-platforms/
│   ├── booking-platforms/
│   ├── interactive-tools/
│   ├── publishing-platforms/
│   ├── ai-native-apps/
│   ├── browser-extensions/
│   ├── games/
│   ├── apis-services/
│   ├── automation-systems/
│   ├── widgets-embeds/
│   ├── digital-experiences/
│   ├── enterprise-platforms/
│   ├── interactive-spreadsheets/
│   ├── smart-forms/
│   ├── professional-tools/
│   ├── financial-models/
│   ├── interactive-reports/
│   ├── interactive-presentations/
│   ├── digital-catalogs/
│   ├── quoting-tools/
│   ├── product-configurators/
│   ├── assessment-tools/
│   ├── audit-tools/
│   ├── planning-tools/
│   ├── data-explorers/
│   ├── interactive-maps/
│   ├── visual-editors/
│   ├── document-generators/
│   ├── decision-support-tools/
│   ├── scientific-tools/
│   ├── engineering-tools/
│   └── microapps/
├── architectures/
├── repositories/
├── ux/
├── components/
├── functional-modules/
├── integrations/
└── reference-projects/
```

Cada categoría nueva contiene únicamente un marcador .gitkeep. No se crean boilerplates de ejemplo, aplicaciones demo, skills falsas ni capacidades de prueba. Las carpetas preexistentes y el mecanismo de instalación se mantienen intactos.

## 4. Separación de bibliotecas

| Biblioteca | Contenido previsto |
|---|---|
| product-templates | Productos completos que funcionan una vez implementados y certificados |
| architectures | Arquitecturas técnicas reutilizables |
| repositories | Estructuras base de repositorios |
| ux | Estilos y sistemas de diseño |
| components | Piezas individuales de interfaz |
| functional-modules | Autenticación, pagos, búsqueda, reservas y demás módulos funcionales |
| integrations | Conexiones con servicios externos |
| reference-projects | Proyectos reales de referencia |

Una plantilla completa podrá combinar recursos de todas las demás bibliotecas. Ejemplo conceptual: SaaS de gestión empresarial con arquitectura full-stack multitenant, repositorio monorepo TypeScript, UX minimalista empresarial, componentes sidebar/chat/tablas/formularios, módulos usuarios/proyectos/suscripciones, integraciones Stripe/Google/correo y tests y criterios de aceptación. No constituye una selección tecnológica universal ni un proyecto ya implementado.

Las categorías no son mutuamente excluyentes: una plataforma de reservas puede ser SaaS, disponer de aplicación móvil y portal de clientes. En el futuro será necesaria una clasificación multidimensional para evitar duplicar plantillas completas. Propuesta de criterio editorial: una ubicación canónica para cada plantilla y referencias cruzadas cuando proceda; no definir todavía su esquema, motor de clasificación o mecanismo de selección.

## 5. Hojas de cálculo animadas e interactivas

La categoría interactive-spreadsheets abarca herramientas con celdas editables, fórmulas, animaciones, gráficos dinámicos, escenarios, importación de Excel, exportación, persistencia y colaboración cuando la necesidad del producto lo justifique. Las animaciones deben contribuir a entender cambios de datos, no sustituir la exactitud de los cálculos. No todas las plantillas necesitarán todas esas funciones.

Ejemplo conceptual presentado en la conversación: hoja financiera interactiva con facturación mensual inicial de 12.000 €, gastos mensuales de 6.500 €, crecimiento mensual del 5 %, controles ajustables para las tres variables, beneficio mensual, margen, tabla de seis meses y gráfico de ingresos que cambia con los parámetros. Beneficio inicial = ingresos menos gastos = 5.500 €. Margen = beneficio dividido por ingresos = 45,8 % aproximadamente. Para el escenario ilustrativo de gastos constantes, ingresos del mes n = facturación inicial × (1 + crecimiento/100)^(n−1), beneficio del mes n = ingresos del mes n − gastos. Es una demostración conceptual, no una herramienta financiera validada ni una plantilla añadida al árbol.

Las hojas pueden ser productos web autónomos, documentos vivos, herramientas colaborativas o partes de aplicaciones persistentes; la importación/exportación de formatos de hoja de cálculo deberá respetar las limitaciones reales de cada formato. Interactividad web y compatibilidad nativa de Excel no son equivalentes.

## 6. Formularios y herramientas profesionales

Los formularios inteligentes incluyen lógica condicional y pueden adaptarse a la información introducida. Las herramientas profesionales son instrumentos especializados por oficio, sector o proceso; se diferencian de los sistemas empresariales completos por su alcance, aunque puedan integrarse más adelante.

| Profesión o sector | Ejemplos |
|---|---|
| Arquitectos | Mediciones, superficies, presupuestos |
| Abogados | Expedientes, contratos, plazos |
| Gestores | Fiscalidad, facturación, contabilidad |
| Inmobiliarias | Rentabilidad, hipotecas, valoraciones |
| Comerciales | Comisiones, ofertas, previsiones |
| Ingenieros | Dimensionamiento, simulaciones |
| Agricultores | Cultivos, riego, productividad |
| Restaurantes | Escandallos, márgenes, inventarios |
| Recursos humanos | Evaluaciones, turnos, remuneración |
| Talleres | Diagnósticos, presupuestos, mantenimiento |
| Consultores | Auditorías, diagnósticos, informes |
| Profesores | Evaluaciones, ejercicios interactivos |

Estos ejemplos representan futuras familias de productos, no herramientas ya desarrolladas ni validadas para uso profesional. Cuando se construyan deberán verificarse sus fórmulas, supuestos, requisitos y restricciones específicas, especialmente si tienen consecuencias financieras, jurídicas, científicas o de ingeniería.

## 7. Niveles de complejidad

| Nivel | Descripción |
|---|---|
| Artefactos interactivos | HTML autónomo, sin backend obligatorio |
| Documentos vivos | Datos, fórmulas y controles |
| Microaplicaciones | Herramientas con una función concreta |
| Aplicaciones persistentes | Usuarios, datos y backend cuando corresponda |
| Productos empresariales | Sistemas completos con múltiples servicios |

La arquitectura debe ser proporcional a las necesidades: no utilizar una arquitectura full-stack compleja para una calculadora que funciona de forma autónoma. El nivel de complejidad es una dimensión distinta de la categoría de producto y del sistema de diseño. El stack del paquete middleware no determina el stack de los productos que se generen.

## 8. Dimensión potencial del catálogo

La propuesta inicial de 25 categorías y 20 plantillas por categoría equivalía a 500 productos base. La ampliación a 45 categorías con 20 plantillas por categoría daría 900 productos base, sin contar variantes visuales y funcionales. Son horizontes ilustrativos, no cuotas obligatorias ni inventario existente. Deben evitarse duplicaciones y priorizarse funcionalidad, reutilización y calidad certificada.

## 9. Alcance actual e invariantes

Esta ampliación solo reserva taxonomía y conserva las ideas aprobadas. No inicia C01 ni otra campaña, no desarrolla plantillas, no añade dependencias al middleware y no modifica agente, su chat, su logo, su VM, su harness, su runtime ni sus contratos. Tampoco inventa SOPs, domains, policies, features, mecanismos de selección o propagación. La instalación técnica definida en el documento 02 sigue siendo independiente de este catálogo.

El árbol y la documentación se publican juntos en main. El trabajo futuro deberá distinguir directorio reservado, especificación, implementación, pruebas y certificación. No presentar una categoría vacía como capacidad operativa.
