# Prueba de enero: ¿se queda la fábrica?

Función elegida por Ulises el 29-dic-2026: **KYC #1265, tipo de sociedad según el país**. Fecha límite: viernes 29 de enero de 2027.

## Qué se sabe al 28-dic-2026

- La fábrica ha recibido 6 issues, todos de opsflow, entre el 20 y el 21 de noviembre. Terminó 4; uno espera a una persona (#44) y otro espera información (#43).
- Está instalada en Attenza desde el 11-dic (PR #153 de ese repo) y no ha recibido ningún issue ahí.
- Ninguna función de un producto de cliente ha pasado por ella.
- Corre en la Mac, con Codex como revisor.

## Con qué se compara

Tiempo entre abrir y fusionar un PR `feat`, leído de GitHub el 28-dic:

| Producto | PR `feat` | Desde | Mediana | Tres de cada cuatro, en menos de |
|---|---|---|---|---|
| KYC | 16 | 11-dic | 2,7 h | 6,4 h |
| Attenza | 21 | 4-dic | 0,3 h | 0,6 h |

Esa medida no incluye el trabajo antes de abrir el PR. En la prueba se mide desde que el issue entra a la fábrica.

## Función de la prueba

**KYC #1265, tipo de sociedad según el país.** Cuatro criterios ya escritos en el issue.

- La fábrica trabaja con empresas inventadas que repiten los casos del issue. No recibe documentos ni datos de producción.
- Las dos empresas con fuentes en conflicto no se corrigen antes: son el caso que CA2 tiene que mostrar. La corrección la hace una persona, con el documento vigente.
- Toca la lectura de documentos y los formularios, así que la política la deja esperando el sí de Ulises.
- Antes hay que instalar la fábrica en KYC, en un PR aparte que también espera su sí.

La otra candidata era KYC #755, desactivar un usuario en vez de borrarlo. Queda en el backlog.

## Qué se anota

| Dato | De dónde sale |
|---|---|
| Horas desde que el issue entra hasta fusionar | `factory/jobs/<n>/job.json` y el PR |
| Rondas, y por qué falló cada una | `factory/bin/retro` |
| Veces que hizo falta Ulises | `needs-info`, `needs-human` y el sí al PR |
| Fallos que llegaron a staging o producción | veredicto de `verify`, Sentry y PR `fix` de los 7 días siguientes |

## Regla de decisión

- **Se queda** si cumple los criterios en un máximo de 3 rondas, no necesita más de dos intervenciones de Ulises (aclarar y aprobar) y en 7 días no aparece un `fix` sobre esa función.
- **Se retira** si no cumple alguna de las tres, o si el 29 de enero no se ha corrido. Retirarla es archivar opsflow y quitar `factory/` de Attenza, en dos PR aparte.

Es un solo caso: alcanza para decidir si vale la pena mantenerla, no para afirmar que es más rápida.
