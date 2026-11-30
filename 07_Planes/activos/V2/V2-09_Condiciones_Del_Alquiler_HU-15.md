---
resumen: "Construye HU-15: aprobar una reserva deja escritas las condiciones del alquiler, precargadas de la plantilla del área y congeladas; si después cambian, se guarda una versión nueva con fecha y autor, se avisa al residente y nada se borra."
titulo: "AdMind V2 — Plan de condiciones del alquiler congeladas y versionadas (HU-15)"
tipo: plan
modo: guiado
estado: activo
serie: V2
orden: 9
hu: [HU-15, HU-14]
fecha: 2026-11-30
para: "Opus construye; Alejo decide y revisa"
modelo_sugerido: "Opus"
depende_de: [V2-08]
alcance: "Back: apps/reservas (modelo nuevo, migración con FK compuesta y trigger, servicio, serializers, vista y ruta), apps/areas (texto de ayuda), prueba del intruso. Front: cliente_api/reservas.py, apps/reservas (decidir, solicitud.html, solicitudes_area.html), apps/areas (formulario) y pruebas"
punto_de_partida: "Backend main a27c37b (866 pruebas), Frontend main ee4a84f (558 pruebas). Con V2-08 hecho, reservas/0009 es la última migración de su app. Verificado el 2026-11-30"
---

# AdMind V2 — Plan de condiciones del alquiler congeladas y versionadas (HU-15)

> [!IMPORTANT]
> **Alejo:** llena la columna *Respuesta* de la sección 3. Para empezar: `Ejecuta el plan Documentacion/Admind_Documentacion/07_Planes/activos/V2/V2-09_Condiciones_Del_Alquiler_HU-15.md en modo construido.` Cambia lo que exige aprobar una reserva (de «motivo» a «condiciones»): el front y el back se funden juntos.

## 1. Seguimiento

**Dónde voy:** sin empezar.

| Fase | Deja funcionando | Estado | Modo | Explicada de vuelta | Verificación | Commit | Fecha |
|---|---|---|---|---|---|---|---|
| F0 | Punto de partida confirmado | pendiente | — | — | | — | |
| F1 | Aprobar guarda la versión 1 de las condiciones | pendiente | | | | | |
| F2 | Cambiar las condiciones guarda otra versión y avisa | pendiente | | | | | |
| F3 | Pantallas: aprobar con plantilla, ver versiones | pendiente | | | | | |
| F4 | Notas e historia al día | pendiente | | | | | |

### Desviaciones

Ninguna.

### Conceptos por repasar

Ninguno.

## 2. Instrucciones para el agente

### 2.1 Qué leer antes de empezar

1. [README de la serie V2](README.md).
2. Este plan completo.
3. [reservas](../../../05_Modulos/reservas.md): *La aprobación deja contrato* (obligatorio, congelado al aprobar, versión nueva con fecha y autor, plantilla por área, contenido mínimo) y *Decidir una solicitud*.
4. [invariantes](../../../03_Reglas/invariantes.md) (tabla nueva con conjunto y FK compuesta) y [eliminacion](../../../03_Reglas/eliminacion.md) (sin borrado físico).
5. [restricciones_bd](../../../02_Arquitectura/restricciones_bd.md).
6. `Backend/Admind_Backend/apps/reservas/README.md`, `apps/areas/README.md`; `Frontend/Admind_Front-End/apps/reservas/README.md`.

### 2.2 Reglas propias de este plan

- **Una versión no se edita ni se borra.** Corregir es crear otra. Se protege en el modelo (como `Registro` de auditoría) y en la base con el trigger de borrado.
- **El sistema no valida dinero** ([reservas](../../../05_Modulos/reservas.md)): las condiciones son un texto acordado, no un cobro.

## 3. Decisiones que toma Alejo

| ID | Decisión | Opciones | Recomendada | Respuesta |
|---|---|---|---|---|
| D1 | Forma de las condiciones | a) Un texto, precargado con la plantilla del área, con la lista del contenido mínimo a la vista para no olvidar nada b) Campos separados (valor, depósito, devolución, horario, aforo, responsable, cancelación, entrega) | a | |
| D2 | Quién cambia las condiciones después de aprobar | a) Administración (`reserva.aprobar`), con motivo del cambio; se avisa al residente b) Nadie: si cambian, se cancela y se vuelve a pedir | a | |
| D3 | ¿El residente acepta cada versión? | a) No: ve la vigente y el historial, y el aviso le llega b) Sí, con un botón «Acepto estas condiciones» que queda registrado | a | |
| D4 | El campo «motivo» al aprobar | a) Desaparece al aprobar: las condiciones lo reemplazan (al rechazar sigue igual) b) Se conserva como opcional junto a las condiciones | a | |

## 4. Decisiones menores que el plan ya fija

| ID | Decisión |
|---|---|
| P1 | Tabla nueva `CondicionesDeReserva` (hereda `ModeloDeConjunto`): `solicitud` (FK compuesta), `version` (1, 2, 3…), `texto`, `motivo_del_cambio` (vacío en la 1), `creada_por` y `creada_en`. Única por `(conjunto, solicitud, version)`; `CHECK` de texto no vacío |
| P2 | La versión vigente es la de mayor número. No hay columna «vigente» que mantener |
| P3 | Aprobar crea la versión 1 en la misma transacción que pasa la solicitud a `RESERVADA`. Sin condiciones, 400 |
| P4 | Solo se versiona una `RESERVADA` cuya franja no ha terminado; si no, 409 |
| P5 | Ruta `POST /reservas/solicitudes/<id>/condiciones/` con `{"texto", "motivo_del_cambio"}`; los dos obligatorios |
| P6 | Las respuestas de solicitudes traen `condiciones: {"vigente": {...}, "historial": [...]}`. El residente no ve `creada_por` (como no ve quién decidió) |
| P7 | La plantilla del área (`Area.condiciones_alquiler`) se presenta en su formulario como «Plantilla de condiciones del alquiler», con los ocho puntos mínimos como ayuda |
| P8 | Auditoría: `reserva.aprobar` ya existe y gana `detalle` con la versión 1; `reserva.condiciones` para cada versión nueva, con la anterior y la nueva |

## 5. Punto de partida verificado

- `Backend/Admind_Backend/apps/reservas/serializers.py:95-113`: `DecisionDeSolicitudSerializer` exige `motivo` (hasta 1000) al aprobar: «Escribe el motivo o las condiciones de la aprobación». El motivo queda en `Solicitud.motivo_decision`.
- `apps/reservas/servicios.py`: `decidir_solicitud(actor, solicitud_id, decision, motivo, categoria="")` y `_cerrar(...)` (transacción con `select_for_update`, auditoría y aviso).
- `apps/areas/models.py:24`: `condiciones_alquiler = models.TextField(blank=True, default="")`; `apps/areas/serializers.py:22`, `:75` y `:109` la exponen (hasta 1000). `apps/reservas/serializers.py:198` la manda dentro de `area` en el detalle de la solicitud.
- `apps/comun/aislamiento/migraciones.py:6`: `fk_compuesta(tabla, columna, tabla_referida)`. El trigger de borrado se crea como en `apps/reservas/migrations/0008_trigger_no_borrado_fisico.py`.
- `apps/auditoria/models.py`: el patrón de fila inmutable (`save()` que rechaza actualizar y `QuerySet` sin `update()` ni `delete()`).
- Front: `apps/reservas/forms.py:8` (`motivo`, hasta 200), la vista `decidir` en `apps/reservas/views.py:264` y `solicitudes_area.html`.

## 6. Mapa de la funcionalidad

Aprobar: tarjeta de gestión (texto precargado con la plantilla del área) → `POST …/decision/` con `decision=RESERVADA` y `condiciones` → `decidir_solicitud()` → en la misma transacción, `RESERVADA` + `CondicionesDeReserva(version=1)` + auditoría + aviso. Cambiar: «Cambiar condiciones» → `POST …/condiciones/` → `versionar_condiciones()` → versión N+1 + auditoría + aviso al residente. Leer: el detalle trae la vigente y el historial.

## F0 · Confirmar el punto de partida

- [ ] **B0.1** · Las dos suites y `makemigrations --check`. Rama `v2/09-condiciones` en los dos repos.

## F1 · Aprobar deja contrato

**Deja funcionando:** aprobar sin condiciones da 400; con condiciones, la solicitud queda `RESERVADA` y existe la versión 1.

**Concepto de la fase:** un dato que no se cambia sino que se versiona: cada cambio es una fila nueva.

- [ ] **B1.1** · explicado · `apps/reservas/models.py` y la migración `reservas/0010_condiciones_de_reserva`
  - **Qué:** el modelo de P1, con `save()` que rechaza actualizar y un `QuerySet` sin `update()` ni `delete()` (copiar el patrón de `apps/auditoria/models.py`). En la migración, después del `CreateModel`: `fk_compuesta("reservas_condicionesdereserva", "solicitud_id", "reservas_solicitud")` y el trigger `trg_sin_borrado_fisico` sobre la tabla nueva (nombre de restricción de 63 caracteres o menos).
  - **Comprobación:** `test_tablas_globales` sigue en verde (la tabla tiene `conjunto_id`); borrar una fila por SQL lanza el error del trigger.
- [ ] **B1.2** · explicado · `apps/reservas/serializers.py`, `DecisionDeSolicitudSerializer`
  - **Qué:** campo `condiciones` (hasta 4000, sin espacios a los lados); obligatorio con `RESERVADA` (P3); con D4 a, `motivo` deja de exigirse al aprobar.
- [ ] **B1.3** · explicado · `apps/reservas/servicios.py`
  - **Qué:** `decidir_solicitud(..., condiciones="")` pasa las condiciones a `_cerrar`; dentro de su transacción, si la decisión es `RESERVADA`, crea la versión 1 con `creada_por=actor` y suma `{"condiciones_version": 1}` al `detalle` de la auditoría (P8). El aviso de aprobación lleva el texto de las condiciones.
- [ ] **B1.4** · `tuyo` (modelo: `get_pago`) · `SolicitudSerializer.get_condiciones()` con P6; trae las versiones con un `Prefetch` para no hacer una consulta por solicitud en la bandeja.
- [ ] **B1.5** · pruebas en `apps/reservas/tests.py`: `test_hu15_aprobar_sin_condiciones_responde_400`, `test_hu15_aprobar_guarda_la_version_1_con_autor_y_fecha`, `test_hu15_la_version_no_se_edita_ni_se_borra` (modelo y SQL), `test_hu15_el_residente_ve_las_condiciones_sin_el_autor`, y la bandeja de gestión no hace una consulta por fila (`django_assert_max_num_queries`). Las pruebas de aprobación que hoy mandan `motivo` pasan a mandar `condiciones`: es un cambio de contrato pedido por la historia, se anota en *Desviaciones* si alguna cambia de significado.

**Cierre de F1**

- **Verificación:** suite del back en verde y `makemigrations --check`.
- **Explicar de vuelta:** qué queda escrito al aprobar y por qué no se puede editar.
- **Pregunta de jurado:** ¿por qué versionar en filas y no guardar el historial en un JSON de la solicitud?
- **Commit sugerido:** `feat(reservas): aprobar deja escritas las condiciones del alquiler [HU-15]`

## F2 · Versiones nuevas

**Deja funcionando:** con D2 a, Administración cambia las condiciones de una reservada que no ha terminado; queda la versión 2 y el residente recibe el aviso.

- [ ] **B2.1** · explicado · `apps/reservas/servicios.py`
  - **Forma:** `def versionar_condiciones(actor, solicitud_id, texto, motivo_del_cambio):` bloquea la solicitud (`select_for_update`), exige `RESERVADA` y franja sin terminar (P4, si no `NoVersionable` → 409), calcula `version = max + 1` dentro de la transacción (la unicidad de P1 frena dos a la vez), crea la fila, audita `reserva.condiciones` (P8) y avisa al residente: «Cambiaron las condiciones de tu reserva del Salón social, sábado 6 de diciembre. Motivo: …».
- [ ] **B2.2** · `tuyo` (modelo: `DescartarSolicitudView`) · `CondicionesDeSolicitudView`, su serializer y la ruta `solicitudes/<uuid:solicitud_id>/condiciones/` (`solicitud-condiciones`), con `exigir_permiso(request, "reserva.aprobar")`.
- [ ] **B2.3** · `tests/aislamiento/test_intruso.py`: `"solicitud-condiciones"` en `ACCIONES`.
- [ ] **B2.4** · pruebas: `test_hu15_cambiar_condiciones_crea_la_version_2_y_avisa`, `test_hu15_no_se_versiona_una_reserva_terminada_ni_una_apartada` (409), `test_hu15_dos_cambios_a_la_vez_no_repiten_numero` (dos hilos), `test_hu15_sin_motivo_del_cambio_responde_400`, `test_hu15_el_residente_no_puede_cambiar_condiciones` (403).

**Cierre de F2**

- **Commit sugerido:** `feat(reservas): versiones de las condiciones del alquiler con aviso al residente [HU-15]`

## F3 · Las pantallas

**Deja funcionando:** aprobar muestra el texto precargado con la plantilla del área y la lista de mínimos; el residente y gestión ven la vigente y el historial.

- [ ] **B3.1** · explicado · `Frontend/Admind_Front-End/apps/reservas/forms.py` y `solicitudes_area.html`
  - **Qué:** el formulario de aprobar pasa a un `textarea` «Condiciones del alquiler» (hasta 4000) con valor inicial `area.condiciones_alquiler`; al lado, la lista de [reservas](../../../05_Modulos/reservas.md): valor, depósito y devolución, horario, aforo, responsable, política de cancelación y estado de entrega. Con D4 a, el campo «Motivo» sale del aprobar.
- [ ] **B3.2** · `tuyo` (modelo: B3.1) · «Cambiar condiciones» en la tarjeta de una reservada vigente, con texto precargado con la versión vigente y «Motivo del cambio».
- [ ] **B3.3** · explicado · `apps/reservas/templates/reservas/solicitud.html` (residente): un bloque «Condiciones del alquiler» con la vigente («Versión 2, del martes 2 de diciembre») y, plegado, el historial con el motivo de cada cambio. Sin autor.
- [ ] **B3.4** · `apps/areas/` (formulario de área): la etiqueta y la ayuda de P7.
- [ ] **B3.5** · pruebas en `tests/test_reservas.py` y `tests/test_areas.py`: el textarea viene con la plantilla; el error de la API se muestra; el residente ve la versión vigente y el historial; gestión ve el autor.

**Cierre de F3**

- **Commit sugerido:** `feat(reservas): aprobar con plantilla y ver las versiones de las condiciones [HU-15]`

## F4 · Notas e historia

- [ ] **B4.1** · [reservas](../../../05_Modulos/reservas.md): la tabla nueva, la ruta, P3 a P6 y lo elegido en D1 a D4. [restricciones_bd](../../../02_Arquitectura/restricciones_bd.md): la FK compuesta, la unicidad y el trigger. [construccion](../../../06_Decisiones/construccion.md): las decisiones.
- [ ] **B4.2** · [historias](../../../08_Estado/historias.md): HU-15 construida; en HU-16 y HU-35, la tarea de «almacenamiento» sigue como estaba.
- [ ] **B4.3** · [pendientes](../../../08_Estado/pendientes.md) §3: avisarle a Camilo que aprobar ya no recibe `motivo` sino `condiciones`.

## Cierre del plan

Las dos suites, `makemigrations --check` y [actualizar_contexto](../../../09_Protocolos/actualizar_contexto.md).

## Lo que el agente no puede hacer

- `migrate` en `admind_db` y en el VPS.
- La prueba manual de quien no programó.

## Guion de prueba manual

1. Escribir la plantilla del Salón social con los ocho puntos.
2. Aprobar una solicitud: el texto viene precargado; cambiar el depósito y aprobar. El residente ve «Versión 1».
3. Cambiar las condiciones con motivo «Cambio de horario de entrega»: el residente recibe el aviso y ve «Versión 2» con el historial.
4. Intentar cambiar las condiciones de una reserva de ayer: no se ofrece; por la API, 409.

## Fuera de este plan

- Que el residente acepte cada versión (D3 b).
- Montos, cobros o comprobantes ligados a las condiciones: el pago declarado (HU-16) sigue igual.
