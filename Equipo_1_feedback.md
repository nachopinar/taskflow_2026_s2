# Equipo 1 — Calificaciones por equipo, Testing y Calidad de Software 2026

**Repo:** https://github.com/nachopinar/taskflow_2026_s2

Este archivo tiene solo las tareas calificadas por equipo. Las notas individuales (cuestionario de la clase 1, cuestionarios de Moodle y participación) se llevan aparte.

_Escala de las notas: 0-100._

## Primera ronda de corrección

### Resumen

- **Nota de las tareas en equipo ya corregidas: 85 / 100.** Es el promedio ponderado de las 7 tareas calificadas: suman 22,52 de los 26,50 puntos posibles.
- **Puntos acumulados en el curso hasta ahora: 22,52 / 100.** El número es bajo porque falta corregir la mayor parte del curso: 3 tareas en equipo, las tareas individuales y el proyecto final.

### Cómo se reparten los 100 puntos del curso

| Bloque | Puntos máximos | Obtenidos hasta ahora | Estado |
|---|---|---|---|
| Tareas en equipo ya corregidas | 26,50 | **22,52** (nota 85) | Calificadas |
| Tareas en equipo sin entregar | 17,00 | — | Pendientes |
| Tareas individuales (Moodle, participación, cuestionario de la clase 1) | 6,50 | — | Se llevan aparte, ver `Calificacion_final.md` |
| Proyecto final corregido | 50,00 | — | Se califica después de que arreglen lo señalado en estas tareas |
| **Total** | **100,00** | **22,52** | |

### Tareas en equipo ya corregidas

Cada tarea aporta **nota × puntos máximos ÷ 100**.

| Tarea | Clase | Nota | Puntos obtenidos / máximo | Observaciones |
|---|---|---|---|---|
| Integration + cobertura + refactor (código pestilente + Ej. 1 de clase 7) | 3 y 7 | 94 | 4,98 / 5,30 | Refactor sólido con tests de caracterización previos y cobertura de ramas de 70 % con umbral en Jest. Falta documentar qué smells detectaron. |
| Postman + Supertest, caza de bugs | 5 | 80 | 2,12 / 2,65 | Supertest completo (patrón AAA, status y cuerpo). Postman no se cuenta. Los reportes de bug no tienen entorno, reproducibilidad, evidencia ni severidad. |
| ADR | 6 | 100 | 2,65 / 2,65 | ADR completo (contexto, decisión, consecuencias y alternativas) y Component Object implementado dentro del framework Playwright. |
| E2E + bugs | 7 y 8 | **64** | 3,39 / 5,30 | Suite rigurosa y verificada contra falsos negativos. US-14 y US-12 no llegan a 3 casos y los bugs D1-D11 están en una tabla de docs/, no como GitHub issues con el formato completo. |
| Performance (k6: tabla seed chica vs grande + issue) | 9 | 100 | 2,65 / 2,65 | Tabla seed chica vs. grande, hipótesis e issue #14 completos, con los criterios de la spec citados. |
| Seguridad + accesibilidad (ZAP, axe-core, CVSS) | 11 | **70** | 1,85 / 2,65 | Buenos hallazgos manuales, axe-core con fix verificado y user stories de remediación. No usaron OWASP ZAP y falta el puntaje CVSS. |
| Pipeline (`ci.yml` y job de E2E) | 12 | 92 | 4,88 / 5,30 | ci.yml con 5 jobs y cache en la rama chore/ci (PR #18 sin mergear). Calificado por la estructura porque los runs fallan por un bloqueo de facturación de GitHub. Falta instalar ESLint y el job de E2E (opcional). |
| **Total** | | **85** | **22,52 / 26,50** | |

### Tareas en equipo pendientes de entrega

| Tarea | Clase | Puntos máximos | Observaciones |
|---|---|---|---|
| Taller de refinamiento | 2 | 2,65 | No figura en el repo. |
| Informe de una página | 12 | 6,40 | Pendiente de entrega. |
| Presentación (por definir) | 16 | 7,95 | Todavía no la hicieron. |
| **Total** | | **17,00** | |

_Equivalencia con el **peso** de cada tarea: los pesos de todas las tareas suman 100 (87 en equipo y 13 individuales) y las tareas valen el 50 % del curso, así que **puntos del curso = peso ÷ 2** (por ejemplo, peso 10,6 → 5,30 puntos). Los pesos de las tareas individuales (Moodle 6, participación 5, cuestionario de la clase 1 2) son provisorios, pendientes de confirmar._

## Proyecto corregido

| Concepto | Nota | Observaciones |
|---|---|---|
| Nota del proyecto corregido (incluye Rúbrica C de Pact) | 97 | Aporta 48,50 de 50 puntos del curso. Detalle en [Segunda ronda de corrección](#segunda-ronda-de-corrección-proyecto-corregido-2026-12-16). |

## Sugerencias de arreglo para el equipo (2026-11-17)

Notas en escala 0-100. Los "GitHub issues" son los tickets de la pestaña Issues del repo.

### E2E + bugs
- **Bugs como GitHub issues:** D1-D11 están en una tabla de `docs/reporte-tests-e2e.md`, no como GitHub issues, y les faltan entorno, pasos, reproducibilidad, evidencia y severidad. Abrir un GitHub issue por defecto con el mismo molde del issue #14 (título, criterio violado citando la spec, entorno, pasos, esperado/obtenido, reproducibilidad, evidencia, severidad). Recupera hasta unos 28 puntos de la tarea.
- **US-14 y US-12 con menos de 3 casos:** agregar un caso por historia. US-14: asignar a alguien que no es miembro y comprobar que se rechaza. US-12: editar la descripción, recargar y ver que persiste. Hasta 8 puntos cada una.

### Seguridad + accesibilidad
- **Falta OWASP ZAP:** correr un baseline scan contra la app local, exportar el reporte HTML y agregar a `docs/` una tabla que cruce los hallazgos de ZAP con los manuales. Hasta 13 puntos.
- **Falta CVSS:** calcular vector y puntaje (CVSS 3.1, calculadora de first.org/cvss/calculator/3.1) de SEC-01 y SEC-02, y anotarlos en la fila de severidad. Hasta 17 puntos.

### Postman + Supertest
- **Reportes de bug incompletos:** en `docs/reporte-tests-fallidos.md` sumar columnas de entorno, reproducibilidad, evidencia y severidad a los 5 hallazgos. Hasta 20 puntos.

### Pipeline
- **ESLint sin instalar:** `npm --prefix server i -D eslint@9 @eslint/js@9 typescript-eslint@8`, pegar `eslint.config.mjs` en `server/` y commitear `server/package.json`, el lock y el config. 5 puntos.
- **Job de E2E (opcional):** agregar un job con checkout, setup-node con cache, `npm ci`, `npx prisma generate` (en `server`), `npx playwright install --with-deps chromium` (en `e2e`) y `npm run test:e2e`, subiendo el reporte como artefacto. 3 puntos.
- **Runs y PR:** resolver el bloqueo de facturación de la cuenta de GitHub, volver a correr y mergear el PR #18 a `dev`.

### Integration + cobertura + refactor
- **Smells sin documentar:** agregar a `docs/` una tabla "smell, dónde estaba, refactor que lo resolvió, commit". 6 puntos.

### Pendientes de entrega
- Taller de refinamiento, Presentación e Informe de una página.


## Segunda ronda de corrección: proyecto corregido (2026-12-16)

_La primera ronda queda arriba como histórico. Esta sección califica el repo con las correcciones aplicadas (`main` en `d60ac35`), que vale el 50 % de la nota final del curso._

### Nota: 97 / 100, que aporta 48,50 de los 50 puntos del proyecto

El equipo aplicó todas las correcciones de la primera ronda, incluido el job de E2E, que era opcional. Además de leer los documentos, se corrió todo en una copia aparte de `main`:

- **Lint y tipos:** el lint (antes no funcionaba) y el chequeo de tipos terminan sin errores.
- **Tests de API:** fallan solo los 5 conocidos. La cobertura queda en 91 % de líneas y 70 % de ramas.
- **E2E:** fallan exactamente los 12 tests marcados como bugs conocidos. Los 3 tests nuevos pasan.
- **Pact:** pasan tanto los tests del consumidor como la verificación contra la API.
- **Bugs como GitHub issues:** los 11 issues (#20 a #30) tienen todos los campos que se pedían.
- **CVSS:** se recalcularon los puntajes y son correctos.
- **Smells:** los commits citados en la tabla existen y corresponden a cada refactor.
- **CI:** se resolvió el bloqueo de facturación y los runs se ejecutan.

| Componente | Ronda 1 | Ahora |
|---|---|---|
| Integration + refactor | 94 | 100 |
| Postman + Supertest | 80 | 100 |
| ADR | 100 | 100 |
| E2E + bugs | 64 | 100 |
| Performance | 100 | 100 |
| Seguridad (ZAP + CVSS) | 70 | 100 |
| Pipeline | 92 | 96 |
| Pact (Rúbrica C) | — | 85 |

**Por qué no llega a 100:**

- **Pipeline:** el job de cobertura del CI baja el umbral de ramas a 40 %, cuando la configuración del repo exige 60 %.
- **Pact:** tiene un solo caso negativo (un 404), no cubre auth, proyectos ni miembros, y no corre en el CI.

### Cómo se calcula la nota

Es el promedio ponderado de las notas de la columna "Ahora", con los mismos pesos de la primera ronda (10,6 para Integration, E2E y Pipeline; 5,3 para el resto) y peso 10,6 para Pact: 6158,6 ÷ 63,6 = 96,8 → **97**. Aporte a la nota final: 97 × 50 ÷ 100 = **48,50 puntos**.
