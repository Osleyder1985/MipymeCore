# EXPEDIENTE DE REEVALUACIÓN TÉCNICA — ARTÍCULO 08. ÁMBITO TERRITORIAL DE ACTUACIÓN

**Sociedad:** JABEZ S.U.R.L.  
**Protocolo:** v2.4.6. **Rama:** `audit/estatutos-articulos-01-09-protocolo-v2.4.6`  
**Estado:** investigación jurídica ampliada; validación final pendiente.

## 1. Texto limpio examinado
`docs/estatutos/articulos/texto-limpio/articulo-08-ambito-territorial.md` en `main`:

> **Artículo 8. Ámbito territorial de actuación.**  
> 1. La sociedad podrá desarrollar las actividades comprendidas en su objeto social en todo el territorio nacional, conforme a la legislación vigente.  
> 2. Podrá abrir establecimientos mercantiles dentro o fuera de la provincia de su domicilio social, con sujeción al procedimiento de solicitud, certificación, formalización e inscripción registral establecido en la legislación vigente.  
> 3. Las operaciones de exportación e importación directas requerirán autorización previa del Ministerio de Comercio Exterior e Inversión Extranjera y se realizarán conforme a la legislación aplicable.

## 2. Marco normativo relevante
- **DL 88/2024, art. 9, inciso g), según DL 133/2026:** reconoce la facultad de exportar e importar directamente, previa autorización del Ministerio de Comercio Exterior e Inversión Extranjera.
- **DL 88/2024, art. 21, en el texto anotado y concordado GOC-2026-496-ES12:** debe leerse junto con el procedimiento de la Resolución 2/2026; no basta citarlo aisladamente para describir los pasos administrativos.
- **Resolución 2/2026, art. 13 (GOC-2026-478-O71):** dispone expresamente que la modificación del domicilio y la apertura de establecimientos mercantiles se solicitan mediante la plataforma y se aprueban por la Dirección de Desarrollo Municipal, en un término de hasta diez días hábiles desde la recepción.
- **Resolución 2/2026, art. 30.1 b) y apartado 2:** incluye entre los supuestos que requieren nueva autorización la modificación del domicilio social y la creación de nuevos establecimientos; el apartado 2 fija hasta diez días hábiles para emitir el documento de modificación o denegación.
- **Resolución 2/2026, arts. 20–25:** describen el circuito notarial y registral de la constitución inicial. No deben extrapolarse automáticamente a toda modificación posterior de domicilio o apertura de establecimientos.
- **Resolución 2/2026, arts. 6 y 7:** contempla autorizaciones específicas para actividades en zonas priorizadas para conservación y en el área de la Zona Especial de Desarrollo Mariel, cuando corresponda.

## 3. Hallazgos
### 3.1 Actuación nacional
La autorización estatutaria para actuar en todo el territorio nacional es compatible con la posibilidad de desarrollar el objeto social en el país, pero no dispensa de autorizaciones territoriales o sectoriales especiales ni habilita actividades fuera del objeto social. El inciso 1 contiene la reserva «conforme a la legislación vigente», que evita interpretar el ámbito como habilitación incondicional.

### 3.2 Establecimientos mercantiles
El inciso 2 es demasiado comprimido al agrupar «solicitud, certificación, formalización e inscripción registral» como una secuencia uniforme. El procedimiento normativo distingue solicitud por plataforma y aprobación/certificación administrativa; la formalización e inscripción deben verificarse según la naturaleza del acto y el texto vigente del DL 88, sin trasladar mecánicamente al cambio de domicilio los requisitos específicos de apertura de establecimientos.

La Resolución 2/2026, arts. 13 y 30, ofrece una regla procedimental más concreta: ambos trámites se presentan por la plataforma y se someten a aprobación de la Dirección de Desarrollo Municipal; la norma no permite inferir, por esa sola referencia, que cada apertura o cambio de domicilio siga el mismo trámite notarial y registral que la constitución inicial. Los arts. 20–25 de la Resolución regulan precisamente esa fase constitutiva. Por tanto, el apartado 2 del artículo estatutario debe evitar afirmar una secuencia general de formalización e inscripción sin identificar el supuesto normativo que la exige.

### 3.3 Comercio exterior directo
El inciso 3 recoge la autorización previa prevista en el DL 88, art. 9 g), según DL 133/2026. La cláusula no debe interpretarse como autorización para operar por el solo hecho de que los Estatutos la mencionen. Tampoco debe confundirse la importación/exportación directa con la compra o venta interna de mercancías importadas por operadores autorizados.

## 4. Clasificación jurídica provisional
- **Origen:** autonomía empresarial reconocida por DL 88 art. 9; normas procedimentales DL 88 art. 21 y Resolución 2/2026; autorización de comercio exterior prevista legalmente.
- **Régimen:** facultad de actuación nacional dentro del objeto; procedimiento administrativo obligatorio para domicilio/establecimientos; autorización previa imperativa para comercio exterior directo.
- **Modalidad:** facultad, límite legal, requisito de procedimiento y autorización previa.

## 5. Pruebas funcionales
| ID | Supuesto | Resultado esperado | Estado |
|---|---|---|---|
| A8-P01 | Actividad del objeto en otra provincia sin establecimiento permanente | El ámbito nacional no se interpreta como prohibición territorial | Pendiente |
| A8-P02 | Apertura de establecimiento en otro municipio | Se tramita por la plataforma y autoridad competente | Pendiente |
| A8-P03 | Cambio de domicilio social | Se aplica su procedimiento específico; no se confunde con apertura de establecimiento | Pendiente |
| A8-P04 | Apertura en zona priorizada para conservación | Se obtiene autorización especial si resulta exigible | Pendiente |
| A8-P05 | Actividad dentro del derrotero de ZED Mariel | Se obtiene autorización previa de la Oficina de la Zona cuando corresponda | Pendiente |
| A8-P06 | Importación directa | No se inicia sin autorización previa del MINCEX | Pendiente |
| A8-P07 | Compra nacional de producto importado por tercero autorizado | No se califica automáticamente como importación directa de la sociedad | Pendiente |
| A8-P08 | Incorporación de socios | El ámbito territorial permanece salvo modificación válida | Pendiente |

## 6. Dependencias transversales
Artículos 4, 5 y 7; régimen de establecimientos; licencias sectoriales; facultades de comercio exterior; cambios estatutarios y registrales. El objeto social (art. 5) debe permitir la actividad concreta antes de evaluar su ejecución territorial.

## 7. Decisión técnica provisional
**Se identifica un defecto de precisión procedimental en el apartado 2.** La referencia indiferenciada a «solicitud, certificación, formalización e inscripción registral» puede inducir a aplicar el mismo itinerario a dos trámites distintos. Se recomienda reformular el apartado para:
1. separar el cambio de domicilio social de la apertura de establecimientos;
2. mencionar la solicitud mediante la Plataforma de Actores Económicos y la intervención de la Dirección de Desarrollo Municipal;
3. remitir la formalización e inscripción a los casos y términos en que la legislación lo exija, sin afirmar un requisito universal no demostrado.

La base normativa procedimental ya está identificada en la Resolución 2/2026, arts. 13 y 30. Se recomienda corregir el apartado 2 para reflejar solicitud por plataforma y aprobación por la Dirección de Desarrollo Municipal, y eliminar la afirmación genérica de formalización e inscripción registral como paso universal. La redacción definitiva debe armonizarse con el texto íntegro del DL 88 concordado y la regulación registral aplicable al acto concreto.

## 8. Protocolo v2.4.6
Investigación ampliada y defecto de precisión identificado. Faltan ficha de 18 componentes, matriz de diez criterios, pruebas ejecutadas, puntuación ponderada y segunda pasada crítica. No se declara validación final.

## 9. Fuentes y cautela
- DL 88/2024 anotado y concordado, GOC-2026-496-ES12, Gaceta Oficial Edición Especial No. 12, 7/9/2026: [texto de la edición](https://cuba.vlex.com/vid/decreto-ley-no-88-1133638689).
- DL 133/2026, GOC-2026-475-O71, Gaceta Oficial Ordinaria No. 71, 2/9/2026: [texto de la edición](https://cuba.vlex.com/vid/diario-oficial-republica-cuba-1134294012).
- Resolución 2/2026, GOC-2026-478-O71, Gaceta Oficial Ordinaria No. 71, 2/9/2026: [texto íntegro transcrito](https://www.cibercuba.com/s/gacetaoficial/resolucion-2-de-2026-de-instituto-nacional-de-actores-economicos-no-estatales) y [copia PDF alojada en FAOLEX](https://faolex.fao.org/docs/pdf/cub247654.pdf#page=3), donde se reproduce el art. 13.
- Estas fuentes reproducen o identifican la edición oficial y permiten cotejar el texto normativo, pero no se ha verificado el PDF directamente desde el dominio oficial de la Gaceta. Se mantiene esa limitación de procedencia/archivo; no se afirma haber descargado el original del portal oficial.


---

## 5. Ficha técnica de 18 componentes — control de integridad

**Artículo 08: Ámbito territorial de actuación.** Esta matriz documenta la aplicación del formato exigido por el apartado IV del Protocolo v2.4.6. No convierte los campos pendientes en cumplidos ni sustituye la evidencia primaria.

1. **Identificación (capítulo, número y denominación):** Parcial: existe identificación/antecedente en este expediente; requiere completar y verificar evidencia.
2. **Objeto de regulación (materia, finalidad y función):** Parcial: existe identificación/antecedente en este expediente; requiere completar y verificar evidencia.
3. **Clasificación (origen, régimen normativo, modalidad y tipo funcional):** Pendiente de cierre documental y evidencia específica.
4. **Fundamento jurídico (norma, número/año, precepto, Gaceta, versión, vigencia y fecha de corte):** Pendiente de cierre documental y evidencia específica.
5. **Análisis jurídico (interpretación, límites, autonomía, incertidumbres y efecto):** Pendiente de cierre documental y evidencia específica.
6. **Diseño de la disposición (sujetos, derechos, obligaciones, competencias, requisitos, procedimientos y efectos):** Pendiente de cierre documental y evidencia específica.
7. **Análisis de riesgos (riesgos propios/acumulados, medidas y proporcionalidad):** Pendiente de cierre documental y evidencia específica.
8. **Texto estatutario propuesto (texto íntegro y limpio):** Identificado el archivo limpio de main; no se reproduce aquí ni se propone modificación en esta ficha.
9. **Control de coherencia (artículos relacionados, dependencias, remisiones e impacto):** Parcial: existe identificación/antecedente en este expediente; requiere completar y verificar evidencia.
10. **Validación de efectos (ejecutabilidad, consecuencias y prueba de resistencia):** Pendiente de cierre documental y evidencia específica.
11. **Pruebas societarias (S.U.R.L., S.R.L., transición y situaciones especiales):** Pendiente de cierre documental y evidencia específica.
12. **Evaluación (puntuación, defectos, clasificación y resultado):** Pendiente de cierre documental y evidencia específica.
13. **Lista de diez criterios (Cumple/No cumple/No aplica y justificación):** Pendiente de cierre documental y evidencia específica.
14. **Revisión crítica (primera y segunda pasada, observaciones y correcciones):** Pendiente de cierre documental y evidencia específica.
15. **Separación documental (texto limpio, expediente y referencias):** Parcial: existe identificación/antecedente en este expediente; requiere completar y verificar evidencia.
16. **Estado (estado actual y transiciones con evidencia):** Reevaluación inicial; no validado, no aprobado ni integrado.
17. **Aprobación e integración (versión, decisión, fecha, evidencia, PR y estado):** Pendiente de cierre documental y evidencia específica.
18. **Registro individual de transiciones y control de estados:** Pendiente de cierre documental y evidencia específica.

### Controles sustantivos específicos

Control especial: DL 88/2024 art. 9 g), art. 21 en texto concordado; Resolución 2/2026 arts. 13 y 30.1 b). El apartado 2 del texto limpio presenta defecto de precisión al agrupar procedimientos de cambio de domicilio y apertura de establecimientos. El apartado 3 debe conservar la exigencia de autorización previa MINCEX para importación/exportación directa.

### Lista de diez criterios — estado preliminar

1. **Fundamento:** No cerrado: requiere evaluación formal y evidencia.
2. **Ubicación:** No cerrado: requiere evaluación formal y evidencia.
3. **Precisión:** No cumple provisionalmente: defecto de precisión procedimental identificado en el apartado 2.
4. **Concisión:** No cerrado: requiere evaluación formal y evidencia.
5. **Legalidad:** No cerrado: requiere evaluación formal y evidencia.
6. **Coherencia:** No cerrado: requiere evaluación formal y evidencia.
7. **Uniformidad terminológica:** No cerrado: requiere evaluación formal y evidencia.
8. **Aplicabilidad:** No cerrado: requiere evaluación formal y evidencia.
9. **Adecuación societaria:** No cerrado: requiere evaluación formal y evidencia.
10. **Separación documental:** No cerrado: requiere evaluación formal y evidencia.

**Resultado de la lista:** no se declara ningún artículo validado en esta etapa. «No cerrado» no equivale automáticamente a «No cumple»; solo el defecto concreto identificado se marca provisionalmente como incumplimiento sujeto a confirmación y corrección.

### Evaluación numérica

**Puntuación individual: no asignada.** La matriz de 100 puntos y sus rúbricas requieren completar evidencia y controles; no se estiman puntuaciones para aparentar cumplimiento del umbral de 95/100.

### Segunda pasada crítica y pruebas

**Segunda pasada crítica:** pendiente. **Pruebas societarias:** diseñadas o identificadas, pero no registradas como ejecutadas y superadas en esta fase. Cada prueba deberá conservar supuesto, criterio de aceptación, evidencia, resultado, corrección y repetición, cuando proceda.

### Estado de cierre

**Estado:** investigación ampliada / ficha en completamiento. No técnicamente validado. No presentado para aprobación. No autorizado para integración. El texto limpio de `main` permanece intacto.


## 6. Segunda pasada crítica adversarial

**Identificación de la revisión:** segunda pasada realizada en una etapa separada por el mismo analista que efectuó la primera revisión. Conforme al apartado 11.2 del Protocolo v2.4.6, se denomina exclusivamente «segunda pasada crítica»; no es una revisión independiente.

- **Lectura adversarial:** el apartado 2 sugiere una única secuencia procedimental para abrir establecimientos, pero las normas distinguen solicitud/aprobación administrativa y los actos societarios, notariales o registrales que procedan. La redacción no permite saber cuáles son obligatorios en cada supuesto.
- **Pregunta crítica:** ¿la apertura de cada establecimiento requiere siempre formalización e inscripción registral, o el artículo está generalizando trámites propios de la constitución/modificación estatutaria?
- **Riesgo:** crear una obligación procedimental inexistente o describir incorrectamente el procedimiento aplicable.
- **Conclusión adversarial:** defecto de precisión confirmado a nivel de redacción; corregir el apartado 2. El apartado 3 debe mantener la autorización previa MINCEX para importación/exportación directa, sin sugerir que el ámbito territorial por sí solo habilita esas operaciones.

**Resultado de esta pasada:** los riesgos señalados se incorporan como observaciones de revisión y, cuando corresponda, como causas de corrección. Esta pasada no sustituye el cotejo de fuentes oficiales, las pruebas de funcionamiento ni la repetición de controles después de corregir. No se asigna puntuación ni se declara validación técnica.
