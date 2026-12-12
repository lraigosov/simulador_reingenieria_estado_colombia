# Simulador de Reingeniería del Estado Colombiano

Laboratorio fiscal ciudadano para explorar, con datos públicos y escenarios reproducibles, los efectos de mantener, reducir, ampliar, fusionar o eliminar estructuras del Estado colombiano financiadas total o parcialmente con recursos de la Nación.

**Versión documentada:** V7 · **Referencia del catálogo:** 12 de diciembre de 2026.

## Propósito

Facilitar que cualquier ciudadano pueda responder preguntas sobre el costo del Estado y las consecuencias de reorganizarlo, sin necesitar conocimientos especializados en economía, programación o contabilidad pública. El proyecto busca aportar evidencia al debate sobre sostenibilidad fiscal, empleo, productividad institucional y calidad de los servicios públicos.

No parte de la premisa de que un Estado más pequeño o más grande sea necesariamente mejor. Una reducción de gasto puede generar beneficios fiscales, pero también costos de transición, pérdida de recaudo o deterioro de servicios; una ampliación puede aumentar los costos y, a la vez, contribuir a mejorar la capacidad institucional. El resultado depende de los datos, las funciones afectadas y las condiciones de implementación.

## Alcance

El catálogo comprende grupos presupuestales, organismos y dependencias de la administración central y descentralizada, ramas del poder público, organismos de control, organización electoral y nóminas financiadas mediante transferencias nacionales. Incluye referencias al magisterio, universidades públicas, Fuerzas Militares, Policía Nacional, Fiscalía, Rama Judicial, Congreso, ministerios, consulados, embajadas y entidades adscritas o vinculadas.

La inclusión de una entidad en el directorio no significa que se disponga de su costo individual ni que sea jurídicamente posible modificarla mediante una decisión administrativa ordinaria.

| Cobertura de la base inicial 2026 | Registros |
| --- | ---: |
| Unidades y grupos seleccionables | 210 |
| Con gasto de personal identificado | 98 |
| Pendientes de costo individual o desglose | 112 |
| Grupos presupuestales de referencia por vigencia | 40 |
| Alternativas documentadas de reorganización | 12 |

Los conteos corresponden al catálogo incorporado en V7; no representan el número total de entidades del Estado, ni certifican la cobertura del gasto nacional. Los grupos y sus fichas individuales pueden solaparse y no deben sumarse directamente. La cobertura cambia al seleccionar otra vigencia o consultar fuentes externas.

## Cómo utilizarlo

1. Abrir [`simulador_reingenieria_estado_colombia_v7.html`](./simulador_reingenieria_estado_colombia_v7.html) en un navegador moderno.
2. Buscar una entidad o grupo por nombre, sector, tipo de unidad y disponibilidad de datos.
3. Consultar su ficha, costo de personal, información presupuestal, personal de referencia y fuente, cuando estén disponibles.
4. Seleccionar una acción: mantener, reducir o ampliar nómina, fusionar o compartir funciones, o eliminar la entidad en un escenario hipotético.
5. Indicar la magnitud de la decisión y agregarla al escenario acumulado. Repetir para otras entidades; las decisiones pueden editarse o retirarse.
6. Revisar el impacto individual y consolidado, las proyecciones y las advertencias sobre continuidad de servicios.
7. Exportar resultados CSV, guardar o recuperar escenarios JSON o imprimir los resultados.

Las opciones técnicas y de actualización de datos están disponibles para quien necesite profundizar, sin ser un requisito para el uso ordinario de la herramienta.

## Principios definidos por el desarrollador

La concepción, los objetivos, las reglas de independencia y los criterios de selección, interpretación y presentación de hechos y datos corresponden al desarrollador del proyecto. Estos criterios orientan tanto el desarrollo convencional como el asistido por inteligencia artificial generativa.

| Principio | Regla metodológica |
| --- | --- |
| Independencia | Proyecto ciudadano, no afiliado a organismos públicos; no representa posiciones de gobiernos, partidos, candidatos o entidades evaluadas. |
| Neutralidad | Aplicar los mismos criterios a reducciones, ampliaciones, fusiones y cierres, sin ajustar los resultados para favorecer una conclusión política o ideológica. |
| Primacía de la evidencia | Priorizar fuentes primarias, oficiales, públicas y verificables; preferir datos observados, definitivos y consolidados. |
| Hechos frente a supuestos | Diferenciar datos observados, apropiaciones, programación, proyecciones, estimaciones e hipótesis del usuario o del modelo. |
| Trazabilidad | Identificar origen, vigencia, fecha de corte, unidad monetaria y alcance cuando la fuente los permita; declarar las limitaciones cuando falten. |
| Integridad | No fabricar cifras, imputar costos arbitrariamente ni convertir datos desconocidos en cero. Evitar la doble contabilización de grupos, dependencias y transferencias. |
| Simetría | Incluir tanto los posibles beneficios como los costos y riesgos de cada decisión, independientemente de quién la proponga. |
| Reproducibilidad | Utilizar cálculos deterministas, fórmulas consultables y parámetros explícitos; a iguales entradas y versión, iguales resultados. |
| Responsabilidad institucional | Considerar las obligaciones legales, laborales y presupuestales, la independencia de los órganos y la continuidad de los servicios. |
| Corrección | Rectificar cifras, referencias y errores metodológicos cuando se identifique evidencia mejor o se reproduzca un defecto. |

La independencia es un compromiso metodológico, no una garantía de ausencia de errores o sesgos. Los supuestos del modelo deben poder ser cuestionados y contrastados con evidencia.

## Desarrollo asistido por GenAI (OpenAI Codex)

El proyecto se desarrolla con apoyo de **Codex, agente de desarrollo de software de OpenAI**, como herramienta de asistencia en la implementación y evolución del código, la estructuración de la solución, la revisión de lógica, la identificación de errores, las pruebas y la documentación.

La participación de GenAI es instrumental. No define autónomamente la orientación del proyecto, sus criterios de independencia, las preguntas que se evalúan ni qué afirmaciones deben presentarse como hechos. Estas decisiones y los criterios de aceptación corresponden al desarrollador, quien mantiene la responsabilidad de revisar el código, contrastar las fuentes y corregir los resultados cuando corresponda.

Las cifras generadas, sugeridas o extraídas con apoyo de GenAI no adquieren validez por ese hecho. Deben contrastarse con sus fuentes y clasificarse de acuerdo con su naturaleza. La participación de Codex no implica patrocinio, afiliación, aval institucional ni certificación de los resultados por parte de OpenAI.

El motor de simulación funciona en JavaScript y **no requiere llamadas a modelos de IA durante su ejecución**, claves de API ni suscripciones a servicios de inteligencia artificial.

Referencia técnica: [OpenAI Codex](https://github.com/openai/codex).

## Interpretación de los datos

| Clasificación | Qué representa |
| --- | --- |
| Observado | Información medida o reportada por una fuente para un período determinado. |
| Apropiación presupuestal | Autorización de gasto inicial o vigente; no equivale a pagos realizados. |
| Programación / anteproyecto | Recursos o cargos previstos o solicitados, no necesariamente aprobados ni ejecutados. |
| Proyección externa | Trayectoria prevista por una fuente identificada, no un hecho futuro. |
| Supuesto del modelo | Parámetro analítico empleado para construir un escenario, no un dato observado. |
| Dato manual | Información suministrada por el usuario, no verificada automáticamente. |
| N/D | Información no identificada, no publicada o sin desglose suficiente; no significa cero. |

Los gastos de personal pueden comprender prestaciones y aportes patronales además de salarios. Una planta autorizada no equivale a cargos ocupados, y los cargos programados no representan necesariamente personas vinculadas. Cuando se estima empleo mediante un costo medio, el resultado corresponde a empleos equivalentes, no a un conteo confirmado de funcionarios.

Las cifras monetarias se expresan en pesos colombianos (COP). La unidad interna del motor para los agregados monetarios es **miles de millones de pesos**; un billón equivale a mil miles de millones de pesos. La interfaz adapta la presentación según la magnitud.

## Modelo de simulación

El escenario base se compara con las decisiones incorporadas por el usuario. Se consideran el gasto de personal, los gastos adicionales identificados, el ritmo de implementación, los costos de reorganización e indemnización, la reposición de funciones, la financiación nacional y el retorno fiscal efectivo.

De forma simplificada:

```text
Recorte bruto = gasto afectado × proporción de reducción × implementación
Efecto de caja nacional = (recorte bruto − reposición − transición)
                         × participación financiada por Nación
                         × retorno efectivo al PGN
Beneficio fiscal = efecto de caja nacional − pérdida de recaudo
                   − costos fiscales adicionales − reinversión
                   + efecto estimado de intereses
```

En ampliaciones, el recorte bruto es negativo y se consideran los costos de incorporación. En fusiones, el costo de las funciones trasladadas se conserva en la entidad receptora y no se contabiliza automáticamente como ahorro. La metodología detallada, incluidos los criterios de indexación y retroalimentación fiscal, está en el HTML.

Los efectos se presentan sobre presupuesto, déficit y deuda del Gobierno Nacional Central (GNC), intereses, gasto de personal, empleo directo e indirecto equivalente, aportes sociales, consumo, PIB e inflación. El PGN y el déficit del GNC corresponden a perímetros distintos y no deben interpretarse como equivalentes.

### Variables y supuestos de referencia

El desarrollador establece los criterios para usar datos externos y distinguirlos de parámetros de simulación. La V7 incorpora, entre otros, los siguientes valores iniciales; se documentan aquí para que puedan auditarse, no como cifras certificadas ni recomendaciones de política.

| Variable | Valor inicial en V7 | Naturaleza |
| --- | ---: | --- |
| Año inicial / horizonte | 2027 / 10 años | Configuración del modelo |
| Fuerza laboral nacional | 26.248.000 personas | Referencia DANE, octubre de 2026 |
| Desocupación nacional | 8,4 % | Referencia DANE, octubre de 2026 |
| Crecimiento real inicial | 1,8 % | Proyección externa incorporada |
| Inflación inicial | 4,4 % | Proyección de programación incorporada |
| Déficit GNC inicial | 7,2 % del PIB | Proyección externa incorporada |
| Deuda GNC inicial | 60 % del PIB | Supuesto |
| Crecimiento nominal del PGN | 6 % anual | Supuesto |
| Indexación del gasto de personal | 7 % anual | Supuesto |
| Costo marginal de deuda | 9 % anual | Supuesto |
| Implementación | 2 años | Supuesto |
| Indemnización de referencia | 8 meses; 70 % elegible | Supuesto, no liquidación legal |
| Reinserción laboral | 40 % | Supuesto |
| Multiplicador del gasto sobre PIB | 0,7 | Supuesto no calibrado |
| Costo medio anual de empleo público / privado | $120 / $80 millones COP | Supuestos para empleos equivalentes |
| Tasa real de descuento | 3 % | Supuesto |

Los valores se extraen de la configuración del código V7. Las referencias externas no son proyecciones propias del desarrollador; los parámetros hipotéticos no han sido validados econométricamente. Consulte la sección de metodología para el conjunto completo de parámetros y las sensibilidades alternativas.

El efecto sobre la desocupación se expresa como variación en puntos porcentuales respecto de una fuerza laboral de referencia, no como una predicción de la tasa futura. Una disminución de nómina tampoco demuestra por sí misma una mejora de productividad.

### Fusiones, supresiones y transferencias

El catálogo V7 incluye antecedentes de fusiones ministeriales y posibles servicios compartidos o mecanismos de coordinación, diferenciando las funciones que deben preservarse. Las alternativas son **hipótesis de reorganización susceptibles de estudio**, no dictámenes de viabilidad jurídica, técnica o financiera. Las restricciones constitucionales y legales deben analizarse caso a caso; en particular, el artículo 51 de la Ley 489 de 1998 fue declarado inexequible y no debe invocarse como autorización vigente.

En las nóminas financiadas por transferencias, una reducción de gasto en la entidad receptora no implica automáticamente una reducción del PGN. El modelo distingue la proporción financiada por Nación y el retorno efectivo al presupuesto, con tratamiento conservador para los grupos de transferencias.

## Fuentes públicas

| Fuente | Uso en el proyecto |
| --- | --- |
| [Portal de Transparencia Económica – MinHacienda](https://www.pte.gov.co/) | Programación, apropiaciones y ejecución presupuestal. |
| [PGN 2026 – programación](https://www.pte.gov.co/presupuesto-general-nacion/programacion/2026/proyecto) y [PGN 2027 – programación](https://www.pte.gov.co/presupuesto-general-nacion/programacion/2027/proyecto) | Grupos de nómina y referencias presupuestales de distintas etapas. |
| [SIIF Nación](https://www.pte.gov.co/web/portal/siif/siif-nacion/informacion-general) y [datos abiertos SIIF por rubro](https://www.datos.gov.co/d/5phs-yqfw) | Consulta de unidades presupuestales, apropiaciones y ejecución. |
| [Función Pública – inventario de información](https://www.funcionpublica.gov.co/inventario-de-informacion) y [plantas de personal](https://www.datos.gov.co/d/fvq4-wwtz) | Referencias de empleo público y planta. La cobertura depende del régimen y del registro. |
| [Manual de Estructura del Estado](https://www.funcionpublica.gov.co/gestor-normativo/manual-estructura-del-estado/) | Organización institucional y directorio. |
| [DANE – GEIH](https://www.dane.gov.co/index.php/estadisticas-por-tema/mercado-laboral/empleo-y-desempleo) | Mercado laboral y denominador de impactos sobre desocupación. |
| [Marco Fiscal de Mediano Plazo](https://www.pte.gov.co/es/web/portal/politica-fiscal/documentos-planeacion-financiera/marco-fiscal-mediano-plazo) y [OCDE – Colombia](https://www.oecd.org/es/topics/sub-issues/economic-surveys/colombia-economic-snapshot.html) | Contexto y proyecciones fiscales y macroeconómicas. |
| [Constitución Política](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=4125), [Ley 489 de 1998](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=186), [Ley 790 de 2002](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=6675) y [Ley 1444 de 2011](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=42796) | Competencias, reorganización administrativa y antecedentes de fusiones y escisiones. |
| [Ley 1176 de 2007](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=28306) y [Ley 909 de 2004](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=14861) | Transferencias y reglas de empleo público, según su ámbito de aplicación. |

Las fichas y la metodología del simulador contienen referencias adicionales a documentos presupuestales e informes institucionales. La existencia de una fuente no implica que todos sus registros se hayan incorporado o conciliado.

## Arquitectura y publicación

Aplicación estática en HTML5, CSS y JavaScript, con catálogo de referencia incorporado y motor de cálculo ejecutado en el navegador. No requiere servidor de aplicaciones, base de datos externa ni instalación de dependencias para utilizar el catálogo local.

```text
README.md
simulador_reingenieria_estado_colombia_v7.html
```

Para publicar en GitHub Pages, colocar ambos archivos en el repositorio y habilitar Pages sobre la rama y directorio correspondientes. Se puede renombrar el HTML a `index.html` para utilizarlo como página principal; en ese caso, actualizar el enlace de este README.

La consulta de fuentes abiertas necesita conexión a Internet y depende de la disponibilidad, esquema y políticas de acceso de los portales oficiales. Los escenarios se calculan localmente y pueden guardarse mediante archivos JSON. No se requiere enviar las decisiones del usuario a un servicio de IA.

## Limitaciones y próximos desarrollos

- Completar los costos, plantas ocupadas, vacantes y financiación de cada entidad y dependencia; no imputar automáticamente costos de un grupo a sus integrantes.
- Conciliar apropiaciones, obligaciones y pagos para un corte común y distinguir gastos presupuestados de costos laborales efectivos.
- Validar las consultas en vivo a SIIF y SIGEP, incluyendo cambios de esquema, coincidencias institucionales y cobertura de regímenes especiales.
- Integrar contratación y tercerización (SECOP), información territorial (CHIP/CUIPO), transferencias y costos de transición con reglas de deduplicación.
- Ampliar el catálogo de reorganizaciones con normas vigentes, manuales de funciones y estudios de cargas laborales. Corregir la descripción metodológica heredada del HTML que aún menciona selección libre de receptores: en V7 la interfaz usa el catálogo documentado.
- Calibrar los parámetros macroeconómicos y de empleo; evaluar efectos sobre cobertura, tiempos de atención, calidad, seguridad, justicia y capacidad de control con indicadores verificables.
- Mantener pruebas de regresión de la interfaz y el motor, incluyendo importaciones, datos faltantes y escenarios simultáneos.

No se ofrece una predicción causal de pobreza, informalidad, corrupción, inversión privada o tasa de cambio. Tampoco se certifica que el cierre o la fusión de una entidad preserve sus funciones o genere un ahorro realizable.

## Contribuciones y revisión

Se agradecen reportes de errores, fuentes adicionales y propuestas de mejora. Para facilitar su revisión, indicar la versión, entidad, vigencia, valor observado, documento oficial (página o tabla), comportamiento esperado y pasos para reproducir el resultado. Las propuestas de cambio metodológico deben explicitar el supuesto y su efecto sobre escenarios comparables.

La publicación del código no establece por sí sola una licencia de software. La licencia y las condiciones de reutilización quedan sujetas a la definición expresa del titular del proyecto.

## Aviso de uso

Herramienta independiente de exploración y análisis ciudadano. No constituye una auditoría fiscal, un estudio actuarial, un concepto jurídico ni una recomendación de política pública. Los resultados dependen de la cobertura de los datos, los parámetros y las decisiones simuladas. Su finalidad es facilitar preguntas informadas y comparaciones reproducibles, no reemplazar los estudios técnicos requeridos para reorganizar instituciones públicas.
