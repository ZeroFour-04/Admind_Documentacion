---
resumen: "Construye HU-32: cuando Administración cambia su horario de atención, el sistema muestra las citas que quedan por fuera, exige una explicación, las cancela, y a cada residente le avisa con tres alternativas cercanas, libres y sin repetirse entre afectados. Aceptar una es agendar normal."
titulo: "AdMind V2 — Plan de cambio de horario con alternativas (HU-32)"
tipo: plan
modo: guiado
estado: activo
serie: V2
orden: 14
hu: [HU-32, HU-31]
fecha: 2026-11-30
para: "Opus construye; Alejo decide y revisa"
modelo_sugerido: "Opus"
depende_de: [V2-13]
alcance: "Back: apps/citas (estado nuevo, modelo de alternativas, migración con FK compuesta, servicios, vistas y rutas), prueba del intruso. Front: cliente_api/citas.py, apps/citas (horario.html en dos pasos, agenda.html con las alternativas) y pruebas"
punto_de_partida: "Backend main a27c37b (866 pruebas), Frontend main ee4a84f (558 pruebas). Con V2-13 hecho, citas/0003 es la última migración de su app. Verificado el 2026-11-30"
---

# AdMind V2 — Plan de cambio de horario con alternativas (HU-32)

> [!IMPORTANT]
> **Alejo:** llena la columna *Respuesta* de la sección 3. Para empezar: `Ejecuta el plan Documentacion/Admind_Documentacion/07_Planes/activos/V2/V2-14_Cambio_De_Horario_HU-32.md en modo construido.` `citas` es la app de Camilo: **avísale** del estado nuevo, la tabla nueva y el cambio en `PUT /citas/horario/`.

## 1. Seguimiento

**Dónde voy:** sin empezar.

| Fase | Deja funcionando | Estado | Modo | Explicada de vuelta | Verificación | Commit | Fecha |
|---|---|---|---|---|---|---|---|
| F0 | Punto de partida confirmado | pendiente | — | — | | — | |
| F1 | El cálculo de afectadas y alternativas, probado como función pura | pendiente | | | | | |
| F2 | Guardar el horario cancela, guarda alternativas y avisa | pendiente | | | | | |
| F3 | Administración revisa el cambio antes de guardarlo | pendiente | | | | | |
| F4 | El residente ve la cancelación y toma una alternativa | pendiente | | | | | |
| F5 | Notas e historia al día | pendiente | | | | | |

### Desviaciones

Ninguna.

### Conceptos por repasar

Ninguno.

## 2. Instrucciones para el agente

### 2.1 Qué leer antes de empezar

1. [README de la serie V2](README.md).
2. Este plan completo.
3. [citas](../../../05_Modulos/citas.md): *Cambio de horario de atención*, los cinco pasos y por qué el cambio no se bloquea.
4. [reservas](../../../05_Modulos/reservas.md): el panel de confirmación de contenido (HU-12), que se usa también al aceptar una alternativa.
5. [invariantes](../../../03_Reglas/invariantes.md) (tabla nueva con conjunto y FK compuesta).
6. `Backend/Admind_Backend/apps/citas/README.md` y `Frontend/Admind_Front-End/apps/citas/README.md`.

### 2.2 Reglas propias de este plan

- **Las alternativas no se bloquean** ([citas](../../../05_Modulos/citas.md)): son sugerencias. Aceptar una es llamar a `agendar()` como siempre, y puede fallar si alguien la tomó antes.
- **Nada se borra:** la cita afectada cambia de estado y guarda la explicación; las alternativas son filas nuevas.
- El cálculo de alternativas es una **función pura**: recibe datos y devuelve datos, sin tocar la base, para probarlo con casos pequeños.

## 3. Decisiones que toma Alejo

| ID | Decisión | Opciones | Recomendada | Respuesta |
|---|---|---|---|---|
| D1 | Cuántas alternativas | a) Tres, como dice el diseño b) Otro número | a | |
| D2 | Dónde se buscan | a) En los próximos 14 días desde mañana, las franjas libres del horario nuevo más cercanas a la hora original b) En cualquier día futuro | a | |
| D3 | Hasta cuándo sirven | a) Hasta que pasen o las tome otro: no vencen ni se bloquean (diseño) b) Vencen a las 48 horas | a | |
| D4 | El residente que no quiere ninguna | a) Agenda libremente en la agenda de siempre, como dice el diseño b) Además, un botón «Ninguna me sirve» que avisa a Administración | a | |

## 4. Decisiones menores que el plan ya fija

| ID | Decisión |
|---|---|
| P1 | Estado nuevo `CANCELADA_POR_ADMIN` («Cancelada por la administración»); `Cita` gana `explicacion_cancelacion` y `cancelada_en`. El estado sale de la restricción `cita_unica_por_persona` (solo cuenta `AGENDADA`), así que la persona puede volver a agendar |
| P2 | Una cita es **afectada** si está `AGENDADA`, no ha pasado y su `(fecha, hora_inicio)` no es una franja de `franjas_del_dia(dias_nuevos, fecha)` |
| P3 | Tabla nueva `AlternativaDeCita` (hereda `ModeloDeConjunto`): `cita` (FK compuesta), `orden` (1 a 3), `fecha`, `hora_inicio`, `hora_fin`. Única por `(conjunto, cita, orden)` |
| P4 | Reparto sin solaparse: las afectadas se atienden en el orden de su fecha y hora original; cada una toma las franjas libres más cercanas que ninguna afectada anterior tomó. Una franja ocupada por una cita `AGENDADA` no se ofrece |
| P5 | `PUT /citas/horario/` acepta `explicacion`. Con afectadas y sin explicación: 400 `{"explicacion": ["…"], "afectadas": N}`. Nueva `POST /citas/horario/revision/` con los `dias` nuevos: responde las afectadas sin guardar nada (nombre `cita-horario-revision`) |
| P6 | El aviso a cada residente: «La administración cambió su horario de atención y tu cita del martes 2 de diciembre a las 10:00 quedó cancelada. Motivo: … Te proponemos: miércoles 3 a las 8:00, miércoles 3 a las 10:00 y jueves 4 a las 8:00. Puedes tomar una en tu agenda o elegir otra hora.» |
| P7 | Auditoría: la de `cita.horario` que ya existe gana en `detalle` cuántas citas canceló; además una fila `cita.cancelar_por_horario` por cada cita, con sus alternativas |
| P8 | `GET /citas/agenda/` del residente trae sus citas `CANCELADA_POR_ADMIN` futuras con `explicacion_cancelacion` y las alternativas que siguen libres |

## 5. Punto de partida verificado

- `Backend/Admind_Backend/apps/citas/models.py`: `EstadoCita` (`AGENDADA`, `ATENDIDA`); `HorarioDeAtencion` (`dias` en JSON, `actualizado_por`); `Cita` con `cita_unica_por_persona` (condición `estado=AGENDADA`).
- `apps/citas/servicios.py`: `franjas_del_dia(dias, fecha)` (línea 33, bloques de dos horas sin cruzar el descanso), `disponibilidad(...)` (línea 55), `expirar_citas()` (línea 97: pasa a `ATENDIDA` las agendadas vencidas), `agendar(persona, conjunto_id, fecha, hora_inicio)` (línea 115, serializa por conjunto con `select_for_update` sobre `Conjunto`), `guardar_horario(actor, conjunto_id, dias)` (línea 185, misma serialización y auditoría del horario).
- `apps/citas/views.py:25`: `HorarioDeAtencionView` (`GET` con `cita.gestionar_horario` o `cita.agendar_propia`; `PUT` con `cita.gestionar_horario`); `:44` `AgendaDeCitasView`.
- `apps/comun/aislamiento/migraciones.py:6`: `fk_compuesta(...)`.
- Front: `apps/citas/views.py` (`horario` y la agenda), plantillas `apps/citas/templates/citas/horario.html` y `agenda.html`.

## 6. Mapa de la funcionalidad

```mermaid
sequenceDiagram
  participant A as Administración
  participant F as Front
  participant API
  A->>F: edita el horario y pulsa «Revisar cambio»
  F->>API: POST /citas/horario/revision/ (días nuevos)
  API-->>F: 3 citas quedan por fuera (quién, cuándo)
  A->>F: escribe la explicación y «Guardar horario y avisar»
  F->>API: PUT /citas/horario/ (días + explicación)
  API->>API: cancela las 3, calcula 9 alternativas sin repetir, audita
  API-->>F: horario guardado
  API--)Residentes: aviso con la explicación y sus 3 alternativas
```

## F0 · Confirmar el punto de partida

- [ ] **B0.1** · Las dos suites y `makemigrations --check`. Rama `v2/14-cambio-de-horario` en los dos repos.

## F1 · El cálculo, como funciones puras

**Deja funcionando:** dos funciones probadas con datos pequeños, sin base.

**Concepto de la fase:** separar el algoritmo de la base hace que el caso difícil (varias afectadas compitiendo por pocas franjas) se pruebe en milisegundos.

- [ ] **B1.1** · explicado · `apps/citas/alternativas.py` (nuevo)
  - **Forma:**
    ```python
    """Afectadas por un cambio de horario y sus alternativas (HU-32). Funciones puras: sin base ni reloj propio."""

    def afectadas(citas, dias_nuevos, ahora):
        """Las citas agendadas y futuras cuya franja ya no existe en el horario nuevo (P2)."""


    def repartir_alternativas(afectadas, dias_nuevos, ocupadas, desde, hasta, cuantas=3):
        """{id_de_cita: [(fecha, inicio, fin), …]} sin repetir franjas entre afectadas (P4).

        `ocupadas` es el conjunto de (fecha, inicio) con una cita agendada que no es afectada.
        Para cada afectada, en el orden de su fecha y hora, toma las `cuantas` franjas libres más
        cercanas a su momento original entre `desde` y `hasta` (D2). Si no alcanzan, devuelve las que haya.
        """
    ```
    Las franjas candidatas salen de `franjas_del_dia(dias_nuevos, fecha)` para cada fecha del rango; la cercanía es el valor absoluto de la diferencia entre `datetime.combine(fecha, inicio)` y el momento original.
- [ ] **B1.2** · explicado · `apps/citas/test_alternativas.py` (nuevo), sin `django_db`:
  - una cita del martes a las 10:00 con el martes cerrado en el horario nuevo es afectada; la misma hora con el martes abierto no;
  - una cita pasada nunca es afectada;
  - con una sola afectada, sus tres alternativas son las tres franjas libres más cercanas;
  - con dos afectadas a la misma hora, las seis alternativas son distintas y la primera afectada (la más temprana) recibe las más cercanas;
  - una franja ocupada por otra cita agendada no se ofrece;
  - con pocas franjas libres, cada una devuelve las que alcancen, sin repetir.

**Cierre de F1**

- **Verificación:** `./.venv/Scripts/python.exe -m pytest -q apps/citas/test_alternativas.py`.
- **Explicar de vuelta:** cómo se reparten las franjas entre dos residentes afectados a la misma hora.
- **Pregunta de jurado:** ¿por qué las alternativas no se bloquean?
- **Commit sugerido:** `feat(citas): cálculo de citas afectadas y alternativas sin repetir [HU-32]`

## F2 · Guardar el horario con sus consecuencias

**Deja funcionando:** guardar un horario que deja citas por fuera exige explicación; con ella, las cancela, guarda las alternativas, audita y avisa.

- [ ] **B2.1** · explicado · `apps/citas/models.py` y la migración `citas/0004_cambio_de_horario`
  - **Qué:** `CANCELADA_POR_ADMIN` en `EstadoCita`; `explicacion_cancelacion` y `cancelada_en` en `Cita` (P1); el modelo `AlternativaDeCita` (P3). En la migración, después del `CreateModel`: `fk_compuesta("citas_alternativadecita", "cita_id", "citas_cita")`. Si `Cita` tiene una `CHECK` de estados, se actualiza con el nuevo valor.
- [ ] **B2.2** · explicado · `apps/citas/servicios.py`, `guardar_horario(actor, conjunto_id, dias, explicacion="")`
  - **Qué:** dentro de la transacción que ya bloquea el conjunto: calcula las afectadas con `alternativas.afectadas(...)`; si hay y `explicacion` está vacía, `raise ExplicacionRequerida(len(afectadas))`; guarda el horario como hoy; pasa cada afectada a `CANCELADA_POR_ADMIN` con la explicación y `cancelada_en`; reparte con `repartir_alternativas(...)` (D1 y D2) y crea las filas; audita (P7); y con `transaction.on_commit`, avisa a cada residente (P6) con `notificaciones.canal.notificar`.
- [ ] **B2.3** · `tuyo` (modelo: B2.2) · `revisar_cambio(conjunto_id, dias)`: las afectadas, sin guardar nada (para P5).
- [ ] **B2.4** · `tuyo` (modelo: la vista de horario) · `apps/citas/views.py` y `urls.py`: `PUT /citas/horario/` con `explicacion` y el 400 de P5; `RevisionDeHorarioView` (`POST`, `cita.gestionar_horario`) en `horario/revision/`; `AgendaDeCitasView.get` agrega P8. `"cita-horario-revision"` en `ACCIONES` de la prueba del intruso.
- [ ] **B2.5** · explicado · pruebas en `apps/citas/test_citas.py`
  - `test_hu32_revisar_un_cambio_lista_las_afectadas_sin_guardar`.
  - `test_hu32_guardar_con_afectadas_y_sin_explicacion_responde_400_con_la_cuenta`.
  - `test_hu32_guardar_con_explicacion_cancela_las_afectadas_y_guarda_tres_alternativas_cada_una`.
  - `test_hu32_las_alternativas_estan_en_el_horario_nuevo_libres_y_sin_repetirse`.
  - `test_hu32_cada_residente_recibe_su_aviso_con_la_explicacion` (`mail.outbox` y la bandeja).
  - `test_hu32_un_cambio_sin_afectadas_no_pide_explicacion`.
  - `test_hu32_aceptar_una_alternativa_es_agendar_normal` y `test_hu32_si_otro_la_tomo_antes_agendar_falla` (409 de `agendar`).
  - `test_hu32_el_residente_cancelado_puede_volver_a_agendar` (la restricción de P1).
  - `test_hu32_deja_auditoria_del_horario_y_de_cada_cita`.
  - **Ninguna prueba existente de Camilo cambia de aserción.**

**Cierre de F2**

- **Verificación:** suite del back en verde y `makemigrations --check`.
- **Explicar de vuelta:** «desde que Administración guarda el horario nuevo hasta que el residente recibe sus alternativas».
- **Pregunta de jurado:** ¿por qué el cambio de horario no se bloquea cuando hay citas afectadas?
- **Commit sugerido:** `feat(citas): cambio de horario con cancelación, alternativas y aviso [HU-32]`

## F3 · Administración revisa antes de guardar

**Deja funcionando:** el formulario del horario tiene dos pasos cuando hay afectadas.

- [ ] **B3.1** · `Frontend/Admind_Front-End/cliente_api/citas.py`: `revisar_horario(request, dias)` y `guardar_horario(request, dias, explicacion="")`.
- [ ] **B3.2** · explicado · `apps/citas/views.py` (`horario`) y `templates/citas/horario.html`
  - **Qué:** «Guardar horario» primero llama a la revisión. Sin afectadas, guarda. Con afectadas, la misma página muestra «Este cambio deja por fuera 3 citas», la lista (residente, día en letras y hora), un campo obligatorio «Explicación para los residentes» y «Guardar horario y avisar»; los días editados viajan ocultos para no perderlos. Un 400 de la API vuelve a este paso con el error.
- [ ] **B3.3** · pruebas en `tests/test_citas.py`: sin afectadas, guarda directo; con afectadas, muestra la lista y el campo; sin explicación, el error; con explicación, llama a guardar con los mismos días.

**Cierre de F3**

- **Commit sugerido:** `feat(citas): revisar las citas afectadas antes de cambiar el horario [HU-32]`

## F4 · El residente y sus alternativas

**Deja funcionando:** en su agenda, el residente ve «Tu cita del martes 2 a las 10:00 fue cancelada» con la explicación y tres botones; tomar una confirma el contenido y agenda.

- [ ] **B4.1** · explicado · `templates/citas/agenda.html` y su vista
  - **Qué:** arriba, un bloque por cita `CANCELADA_POR_ADMIN` futura (P8): la explicación y cada alternativa libre como «Tomar miércoles 3 de diciembre a las 8:00»; al tocarla, el panel de confirmación de contenido (como al agendar) y el `POST` normal de agendar. Si falla porque la tomó otro, el mensaje de la API y las alternativas que quedan. Debajo, la agenda de siempre (D4 a).
- [ ] **B4.2** · pruebas: el bloque sale con la explicación y las alternativas; tomar una manda fecha y hora al agendar; el 409 se muestra.

**Cierre de F4**

- **Commit sugerido:** `feat(citas): el residente toma una alternativa tras el cambio de horario [HU-32]`

## F5 · Notas e historia

- [ ] **B5.1** · [citas](../../../05_Modulos/citas.md): el estado nuevo, la tabla, las rutas y el algoritmo de reparto. [restricciones_bd](../../../02_Arquitectura/restricciones_bd.md): la FK compuesta. [construccion](../../../06_Decisiones/construccion.md): D1 a D4.
- [ ] **B5.2** · [historias](../../../08_Estado/historias.md): HU-32 construida y HU-31 al día. [pendientes](../../../08_Estado/pendientes.md) §3: avisarle a Camilo.

## Cierre del plan

Las dos suites, `makemigrations --check` y [actualizar_contexto](../../../09_Protocolos/actualizar_contexto.md).

## Lo que el agente no puede hacer

- `migrate` en `admind_db` y en el VPS. Avisarle a Camilo. La prueba manual.

## Guion de prueba manual

1. Horario de lunes a viernes de 8:00 a 12:00. Dos residentes agendan el martes a las 10:00 y a las 8:00.
2. Administración quita el martes: la revisión muestra las dos citas; sin explicación no guarda; con «El martes hay asamblea» guarda.
3. A cada residente le llega el aviso con tres alternativas distintas entre sí. Uno toma la primera: queda agendado.
4. El otro intenta tomar la misma que ya se tomó: el mensaje lo dice y le quedan las otras dos.

## Fuera de este plan

- Bloquear el cambio de horario mientras haya citas (el diseño lo descarta).
- Recordatorios de cita por correo antes de la hora.
