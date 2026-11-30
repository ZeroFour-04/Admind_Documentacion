---
resumen: "Pone la bóveda al día con el código de main del 2026-11-30: planes ejecutados a hechos, estado, historias, mapa del código y notas de módulo que quedaron en octubre."
titulo: "AdMind V2 — Plan de poner la bóveda al día"
tipo: plan
modo: guiado
estado: activo
serie: V2
orden: 0
hu: []
fecha: 2026-11-30
para: "Sonnet lo construye; Alejo revisa. Solo toca la documentación"
modelo_sugerido: "Sonnet"
depende_de: []
alcance: "Solo Documentacion/Admind_Documentacion. Ningún archivo de Backend ni de Frontend"
punto_de_partida: "Backend main a27c37b (866 pruebas, 94,4 %), Frontend main ee4a84f (558 pruebas), Documentación main c616369. makemigrations --check limpio. Verificado el 2026-11-30"
---

# AdMind V2 — Plan de poner la bóveda al día

> [!IMPORTANT]
> **Alejo:** este plan no tiene decisiones. Para empezar: `Ejecuta el plan Documentacion/Admind_Documentacion/07_Planes/activos/V2/V2-00_Boveda_Al_Dia.md en modo construido.` Conviene hacerlo **antes** de los demás planes V2: todos los agentes leen la bóveda antes de tocar código y hoy les dice cosas que ya no son ciertas.

## 1. Seguimiento

**Dónde voy:** sin empezar.

| Fase | Deja funcionando | Estado | Modo | Explicada de vuelta | Verificación | Commit | Fecha |
|---|---|---|---|---|---|---|---|
| F0 | Punto de partida confirmado | pendiente | — | — | | — | |
| F1 | Planes ejecutados en `hechos/` y `planes.md` al día | pendiente | | | | | |
| F2 | Estado, historias, pendientes y bitácora al día | pendiente | | | | | |
| F3 | Mapa del código, arquitectura y notas de módulo al día | pendiente | | | | | |
| F4 | Índice de la bóveda y revisión final | pendiente | | | | | |

### Desviaciones

Ninguna.

### Conceptos por repasar

Ninguno.

## 2. Instrucciones para el agente

### 2.1 Qué leer antes de empezar

1. [README de la serie V2](README.md): reglas comunes de todos los planes V2.
2. Este plan completo.
3. [actualizar_contexto](../../../09_Protocolos/actualizar_contexto.md): cómo se actualiza una nota y su frontmatter.
4. [documentacion](../../../03_Reglas/documentacion.md): cómo se escribe en esta bóveda.
5. [abrir_y_cerrar_un_plan](../../../09_Protocolos/abrir_y_cerrar_un_plan.md), sección *Cerrar*: cómo se mueve un plan a `hechos/`.

### 2.2 Reglas propias de este plan

- **Solo documentación.** No se edita código, no se corren servidores ni migraciones.
- **Manda el código.** Cada frase que escribas sobre el código se comprueba antes con `git log`, `grep` o leyendo el archivo. Si no lo puedes comprobar, escribe «sin verificar».
- **No se reescribe la historia.** `Archivo/`, `Guias/`, `Entregables_Sustentacion/` y los planes de `hechos/` no se tocan.
- **No se resuelven decisiones abiertas.** Si una nota describe algo que el equipo no ha decidido, queda como abierto.
- En cada nota que cambies: `actualizado` y `revisado` a la fecha del día.

## 3. Decisiones que toma Alejo

Ninguna.

## 4. Decisiones menores que el plan ya fija

| ID | Decisión |
|---|---|
| P1 | La fecha `ejecutado:` de un plan movido a `hechos/` es la de su commit en `main` (la sacas de `git log --format=%ad --date=short`) |
| P2 | Los números de pruebas se toman corriendo las suites ese día, no copiándolos de esta nota |
| P3 | Lo que cambió desde octubre se cuenta una vez, en la bitácora, con fecha y commit; las demás notas dicen cómo es hoy |

## 5. Punto de partida verificado

Diferencias entre la bóveda y `main` encontradas el 2026-11-30:

| Nota | Dice | En el código |
|---|---|---|
| `07_Planes/planes.md` | Siete planes «activos»: Parqueaderos, Infracciones, Documentos «construido, sin commit»; Quitar_Lista_Propia y los tres Estilo_Visual «escrito, sin ejecutar» | Los siete están en `main`. El front tiene los commits `cdaffa2`, `bedaeec`, `514e0b0` y `1b21eb0` del 30-oct; `apps/infracciones`, `apps/documentos` y la asignación de parqueaderos existen en los dos repos |
| `08_Estado/estado_actual.md` | Corte 24-oct; ramas «sin commit»; 850 y 435 pruebas | `main` en `a27c37b` y `ee4a84f`; 866 y 558 pruebas; `desarrollo` 11 commits detrás de `main` en los dos repos |
| `08_Estado/historias.md` | HU-31 «solo backend, el front no tiene pantallas»; HU-30, HU-33 y HU-34 «sin commit ni migrate» | El front tiene `apps/citas` con horario y agenda; HU-30, HU-33 y HU-34 están en `main` con sus migraciones |
| `08_Estado/pendientes.md` §8 | «`makemigrations --check` falla» | Pasa: `personas/0003` existe y no hay cambios pendientes |
| `02_Arquitectura/mapa_codigo.md:21` y `:41` | `citas` «solo README» | `apps/citas` tiene modelos, servicios, vistas y 3 rutas (`horario/`, `agenda/`, `bandeja/`). Falta además `apps/reportes` (back y front) |
| `05_Modulos/citas.md` | «Sin construir» | HU-31 construida en parte (ver arriba) |
| `04_Diseno/sistema_visual.md` | El sistema v1, sin la capa «apariencia» | `static/css/apariencia.css` y `design-system/tokens/efectos.css` (30-oct). **No lo corrijas aquí**: lo decide el plan [V2-02](V2-02_Arreglos_Visuales.md) (D4) |
| `README.md` de la bóveda | «Última revisión completa: 2026-10-11» | — |

## 6. Mapa de la funcionalidad

No hay funcionalidad nueva: el recorrido es *código de `main` → comprobación → nota*. El orden de las fases va de lo que más engaña a un agente (planes y estado) a lo que menos.

## F0 · Confirmar el punto de partida

- [ ] **B0.1** · Correr las dos suites y `makemigrations --check --dry-run` ([pruebas_y_ejecucion](../../../02_Arquitectura/pruebas_y_ejecucion.md)) en `main` actualizado. Anotar los números en *Verificación*.
- [ ] **B0.2** · `git log --oneline -15` en los dos repos de código y `git rev-list --left-right --count origin/main...origin/desarrollo`. Anotar los commits.

## F1 · Planes ejecutados a `hechos/`

**Deja funcionando:** `07_Planes/activos/` solo tiene lo que de verdad está sin ejecutar (la carpeta `V2/`).

- [ ] **B1.1** · explicado · `07_Planes/activos/` → `07_Planes/hechos/`
  - **Qué:** mover con `git mv` los siete planes ejecutados y la carpeta `Plan_Estilo_Visual_Recursos/`. En cada uno: `estado: hecho` y `ejecutado:` con la fecha del commit (P1).
  - **Comprobación:** `ls 07_Planes/activos` muestra solo `V2/` y `.gitkeep`.
- [ ] **B1.2** · `07_Planes/planes.md`
  - **Qué:** pasar las siete filas a *Hechos* con su columna *Lo vigente*; dejar en *Activos* la serie V2 (ya la agregó quien escribió estos planes); corregir el párrafo «Escritos el 2026-10-24…».
  - **Comprobación:** ningún enlace de la bóveda apunta a `activos/Plan_…` de un plan movido: `grep -rn "activos/Plan_" --include=*.md .` solo devuelve enlaces dentro de `Archivo/` o de planes hechos.
- [ ] **B1.3** · `08_Estado/historias.md`, columna *Plan*: enlaces a `hechos/` para HU-30, HU-33, HU-34, HU-26, HU-11 y HU-39.

**Cierre de F1**

- **Verificación:** el `grep` de B1.2.
- **Commit sugerido:** `docs(planes): mover a hechos los siete planes ejecutados en octubre`

## F2 · Estado, historias y pendientes

**Deja funcionando:** quien abra [estado_actual](../../../08_Estado/estado_actual.md) ve el proyecto como está hoy.

- [ ] **B2.1** · `08_Estado/estado_actual.md`: tabla *Resumen* con corte del día: commits de `main` y `desarrollo` de los tres repos, pruebas y cobertura (F0), migraciones, ramas que sobran (`Desarrollo` en mayúscula, `revert-*`), despliegue en `admind.detkor.com`. La sección *Lo que frena* se reemplaza por un enlace al [índice V2](README.md).
- [ ] **B2.2** · `08_Estado/historias.md`: estado de HU-30, HU-31 (parcial: horario, agenda y bandeja; sin HU-32), HU-33, HU-34 y HU-18 (parcial: la API avisa al liberarse la franja y tiene `POST /reservas/campanas/`; el front no ofrece suscribirse). Totales de la tabla.
- [ ] **B2.3** · `08_Estado/pendientes.md`: cerrar lo resuelto (`makemigrations --check`, commits del triage, los tres planes del 25-oct, la prueba de ingresos con la hora real) en la tabla *Cerrado al revisar esta lista*; lo demás se queda.
- [ ] **B2.4** · `08_Estado/bitacora.md`: una fila por hecho de noviembre con fecha y commit (CI, cobertura, correo HTML, triggers y funciones, CORS, Swagger, validación de campos, casos de Administración, «atrás» tras salir, auditoría del 2026-11-30).

**Cierre de F2**

- **Verificación:** cada número y commit escrito coincide con F0.
- **Commit sugerido:** `docs(estado): estado, historias y pendientes al 2026-11-30`

## F3 · Mapa del código y notas de módulo

**Deja funcionando:** el mapa y las notas describen las apps que existen.

- [ ] **B3.1** · `02_Arquitectura/mapa_codigo.md`: `citas` con código; filas nuevas para `reportes` (back: `/api/reportes/zonas.pdf` y `pagos.xlsx`; front: `/reportes/`) y para `paneles` (front, maqueta); los apps del front `documentos`, `citas`, `reportes`.
- [ ] **B3.2** · `02_Arquitectura/frontend.md`: filas de Citas (horario para `cita.gestionar_horario`, agenda para `cita.agendar_propia`), Reportes y Documentos; el fondo elegible y la capa «apariencia» en una línea, enlazando a [V2-02](V2-02_Arreglos_Visuales.md).
- [ ] **B3.3** · `02_Arquitectura/backend.md`: las funciones SQL (`fn_estado_pagos`, `fn_ocupacion_areas`, `fn_aforo_actual`, la de casos), el procedimiento `sp_expirar_bloqueos_vencidos` y los triggers `trg_sin_borrado_fisico` y `trg_infraccion_anulada_inmutable`, con la migración de cada uno (búscalos con `grep -rln "CREATE FUNCTION\|CREATE PROCEDURE\|CREATE TRIGGER" apps/*/migrations`).
- [ ] **B3.4** · `02_Arquitectura/stack.md` y `pruebas_y_ejecucion.md`: Python 3.14, `drf-spectacular`, `django-cors-headers`, `reportlab`, `openpyxl`, `gunicorn`, `whitenoise`; los dos CI; los números de F0.
- [ ] **B3.5** · `05_Modulos/citas.md`: quitar «Sin construir»; describir lo que existe (modelos `HorarioDeAtencion` y `Cita`, estados `AGENDADA` y `ATENDIDA`, rutas y pantallas) y dejar HU-32 como pendiente con enlace a [V2-14](V2-14_Cambio_De_Horario_HU-32.md).

**Cierre de F3**

- **Verificación:** cada ruta de API nombrada aparece en `config/urls.py` o en el `urls.py` de su app.
- **Commit sugerido:** `docs(arquitectura): mapa del código y notas de módulo al 2026-11-30`

## F4 · Índice y revisión final

- [ ] **B4.1** · `README.md` de la bóveda: «Última revisión completa» con la fecha y los commits de F0; la tabla *05 Módulos* con el estado de cada módulo.
- [ ] **B4.2** · Buscar enlaces rotos: `grep -rnoE "\]\([^)]+\.md\)" --include=*.md . | grep -v Archivo` y comprobar que cada destino existe.

**Cierre de F4**

- **Commit sugerido:** `docs: revisión completa de la bóveda al 2026-11-30`

## Cierre del plan

Informe final en el chat (qué nota cambió y por qué) y los pasos de *Cerrar* de [abrir_y_cerrar_un_plan](../../../09_Protocolos/abrir_y_cerrar_un_plan.md): este plan pasa a `hechos/`.

## Lo que el agente no puede hacer

- Corregir Notion: lo hace Alejo con las diferencias que deje el informe.
- Decidir si se reescribe el texto de diseño: queda en [V2-02](V2-02_Arreglos_Visuales.md).

## Guion de prueba manual

Alejo abre la bóveda en Obsidian y comprueba: el grafo no tiene enlaces rotos en `07_Planes/` y `08_Estado/`, y `estado_actual` coincide con lo que ve en GitHub.

## Fuera de este plan

- Reescribir `Guias/` o los entregables de la sustentación.
- Actualizar `AGENTS.md` y `CLAUDE.md` de los repos de código.
