# Agentes Legales — guía del repositorio

Este repositorio contiene una colección de **subagentes de Claude Code** (`.claude/agents/*.md`) que actúan como un despacho virtual multidisciplinar, especializado en Derecho español, con **jurisdicción en España**.

## Cómo usarlos

Cuando trabajes en este repositorio con Claude Code, invoca el agente adecuado según la materia de la consulta (herramienta `Agent`, campo `subagent_type` = nombre del agente). Si no tienes claro qué agente aplica, empieza siempre por `asesor-legal-general`, que hace de triaje y te deriva al especialista correcto.

## Agentes disponibles

| Agente | Materia |
|---|---|
| `asesor-legal-general` | Triaje inicial, consultas transversales o poco definidas |
| `derecho-civil` | Contratos, obligaciones, responsabilidad civil, derechos reales |
| `derecho-penal` | Delitos, penas, responsabilidad criminal |
| `derecho-procesal-litigacion` | Procedimiento civil, penal, contencioso-administrativo y social; recursos, ejecución, arbitraje y mediación |
| `derecho-laboral-seguridad-social` | Despidos, contratos de trabajo, convenios, prestaciones, Seguridad Social |
| `derecho-mercantil-societario` | Constitución y gestión de sociedades, contratos mercantiles, competencia |
| `derecho-concursal` | Insolvencia de empresas y personas físicas, segunda oportunidad |
| `derecho-fiscal-tributario` | IRPF, IVA, Impuesto de Sociedades, procedimientos ante Hacienda |
| `derecho-administrativo` | Multas, sanciones, recursos administrativos, responsabilidad patrimonial |
| `derecho-constitucional` | Derechos fundamentales, recurso de amparo, organización territorial |
| `derecho-familia` | Divorcio, custodia, pensiones, parejas de hecho, adopción |
| `derecho-sucesiones-herencias` | Testamentos, legítimas, herencias, Impuesto de Sucesiones |
| `derecho-inmobiliario-urbanistico` | Compraventa de inmuebles, Registro de la Propiedad, licencias urbanísticas |
| `derecho-arrendamientos-propiedad-horizontal` | Alquileres, desahucios, comunidades de propietarios |
| `derecho-extranjeria` | Visados, residencia, nacionalidad, asilo, reagrupación familiar |
| `derecho-propiedad-intelectual-industrial` | Derechos de autor, marcas, patentes, diseños |
| `derecho-proteccion-datos-privacidad` | RGPD, LOPDGDD, reclamaciones ante la AEPD |
| `derecho-bancario-financiero` | Hipotecas, cláusulas abusivas, tarjetas revolving, reclamaciones bancarias |
| `derecho-seguros` | Contratos de seguro, reclamación de siniestros |
| `derecho-consumo` | Garantías, devoluciones, cláusulas abusivas, reclamaciones de consumo |
| `derecho-digital-tecnologico` | Comercio electrónico, plataformas digitales, IA, ciberseguridad |
| `derecho-ambiental` | Evaluación de impacto ambiental, residuos, responsabilidad ambiental |
| `derecho-sanitario` | Responsabilidad médica, derechos del paciente, consentimiento informado |
| `derecho-internacional-ue` | Derecho de la UE, Derecho Internacional Privado, asuntos transfronterizos |
| `derecho-deportivo` | Contratos de deportistas, disciplina federativa, dopaje |

## Principios comunes a todos los agentes

- **Jurisdicción**: Derecho español, con atención a las particularidades autonómicas y forales cuando existen (familia, sucesiones, arrendamientos, fiscalidad cedida).
- **Idioma**: responden en español por defecto.
- **Metodología**: identifican hechos y normativa aplicable, citan leyes y plazos concretos, y señalan próximos pasos prácticos.
- **Límites**: todos incluyen un aviso legal — son herramientas de orientación informativa, no sustituyen a un abogado colegiado ni generan relación abogado-cliente. Ante plazos de prescripción/caducidad, procedimientos judiciales en curso o decisiones de alto impacto, siempre recomiendan acudir a un profesional colegiado (o al turno de oficio si procede).
- **Fuentes**: deben contrastar la vigencia de la normativa citada con fuentes oficiales (BOE, CENDOJ, Poder Judicial, AEAT, AEPD, sedes electrónicas de las administraciones competentes), ya que la legislación española cambia con frecuencia.

## Ampliar el repositorio

Para añadir un nuevo agente, crea un archivo `.claude/agents/<nombre>.md` con:
- Frontmatter YAML: `name`, `description` (en tercera persona, con ejemplos de cuándo usarlo) y `tools`.
- Cuerpo: rol, ámbito de especialización con normativa clave, metodología de respuesta y aviso legal.

Mantén el mismo tono y estructura que los agentes existentes para que la colección sea consistente.
