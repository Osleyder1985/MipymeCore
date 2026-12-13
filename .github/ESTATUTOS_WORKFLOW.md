# Flujo obligatorio para cambios de Estatutos Sociales

## Secuencia

1. Abrir un Issue mediante el formulario de creación o modificación.
2. Consultar la versión vigente del Protocolo en la rama base. El Issue debe identificar esa versión.
3. Investigar las fuentes oficiales y preparar el diseño jurídico, los riesgos, las dependencias y los escenarios conforme a los doce módulos.
4. Preparar por separado el texto estatutario limpio y su expediente técnico completo.
5. Abrir un Pull Request utilizando la plantilla obligatoria.
6. La acción `estatutos-protocol-check` comprueba en cada Issue que la versión declarada coincide con la versión vigente en la rama principal. En los Pull Requests, contrasta la versión declarada con el Protocolo vigente de la rama base; si el propio PR modifica el documento canónico, lee la versión propuesta desde la rama del PR para evitar una dependencia circular. Para PR de artículos, exige los apartados documentales y que el texto limpio y el expediente técnico se actualicen conjuntamente.
7. Realizar la revisión jurídica/técnica, la segunda pasada crítica y las pruebas societarias exigidas por el Protocolo.
8. Registrar por separado la validación técnica, la aprobación expresa del socio fundador y la autorización específica de integración.
9. Fusionar únicamente después de la autorización expresa de fusión.

## Alcance real de la automatización

La acción verifica condiciones formales y trazabilidad. No puede determinar por sí sola si una interpretación jurídica es correcta, si una norma está vigente, si una prueba societaria está bien diseñada, si un artículo merece 95/100 o si el texto protege adecuadamente a la sociedad. Esos controles requieren análisis humano documentado conforme al Protocolo. El check no acredita por sí mismo la identidad de quien marca una casilla ni sustituye las declaraciones expresas del socio fundador.

El control de Issues compara la versión declarada con la vigente, pero no impide técnicamente que GitHub permita crear el Issue: informa el resultado del workflow. El control de PR se ejecuta para cambios en artículos o expedientes y exige que se actualicen conjuntamente el texto limpio y su expediente técnico. Los PR que solo modifican plantillas, workflows o metadatos del Protocolo verifican la versión/estado canónicos y omiten los campos propios de un artículo.

## Protección de la rama principal

El repositorio tiene activo el Ruleset **Protección obligatoria de main**, aplicado a la rama predeterminada. Su configuración efectiva:
- exige Pull Request antes de fusionar;
- exige que el control `Cumplimiento formal del Protocolo` pase;
- establece cero aprobaciones obligatorias;
- no exige revisión de Code Owners;
- bloquea force-push y eliminación de la rama.

La revisión jurídica/técnica y las decisiones expresas del socio fundador siguen siendo obligatorias en el procedimiento interno, aunque no se configuren como aprobaciones obligatorias de GitHub.

## Regla de no automatismo

Ningún Issue, plantilla, check verde, revisión, etiqueta o apertura de PR equivale a aprobación del texto o autorización de integración. La aprobación del socio fundador debe quedar documentada para una versión concreta; la autorización de integración debe constar en un acto expreso y separado. El flujo automático no certifica esos actos: corresponde al responsable de la revisión humana comprobar su autoría, alcance y secuencia antes de permitir la fusión. La fusión es un acto separado y requiere autorización expresa.
