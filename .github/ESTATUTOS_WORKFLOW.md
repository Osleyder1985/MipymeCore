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

Las plantillas y `CODEOWNERS` no activan por sí solos protección de rama ni convierten una revisión en requisito bloqueante. Para imponer protección en GitHub, el administrador del repositorio debe configurar en **Settings → Rules → Rulesets** (o Branch protection rules) reglas para `main`, incluyendo:
- exigir Pull Request antes de fusionar;
- exigir que el control `Cumplimiento formal del Protocolo` pase;
- exigir revisión de responsable y aprobación requerida;
- descartar aprobaciones obsoletas cuando haya nuevos commits;
- impedir force-push y eliminación de `main`.

La disponibilidad de revisión obligatoria de CODEOWNERS y de reglas de protección depende del plan, permisos y configuración del repositorio. Debe comprobarse en GitHub; estos archivos no afirman haber activado esas opciones.

## Regla de no automatismo

Ningún Issue, plantilla, check verde, revisión, etiqueta o apertura de PR equivale a aprobación del texto o autorización de integración. La aprobación del socio fundador debe quedar documentada para una versión concreta; la autorización de integración debe constar en un acto expreso y separado. El flujo automático no certifica esos actos: corresponde al responsable de la revisión humana comprobar su autoría, alcance y secuencia antes de permitir la fusión. La fusión es un acto separado y requiere autorización expresa.
