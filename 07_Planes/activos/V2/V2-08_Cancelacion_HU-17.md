---
resumen: "Construye HU-17: el residente cancela su reserva (o retira una solicitud apartada) antes de que empiece, y Administración cancela una ajena con motivo. La franja queda libre, suena la campana, se avisa a la otra parte y todo queda en la auditoría."
titulo: "AdMind V2 — Plan de cancelación de reservas (HU-17)"
tipo: plan
modo: guiado
estado: activo
serie: V2
orden: 8
hu: [HU-17]
fecha: 2026-11-30
para: "Opus construye; Alejo decide y revisa"
modelo_sugerido: "Opus"
depende_de: [V2-01]
alcance: "Back: apps/reservas (modelo, migración, servicio, serializers, vista, ruta), prueba del intruso. Front: cliente_api/reservas.py, apps/reservas (vistas, solicitud.html, solicitudes_area.html) y triage (filtro de estado), y pruebas"
punto_de_partida: "Backend main a27c37b (866 pruebas), Frontend main ee4a84f (558 pruebas), reservas/0008 como última migración de su app. Verificado el 2026-11-30"
---

# AdMind V2 — Plan de cancelación de reservas (HU-17)

> [!IMPORTANT]
> **Alejo:** llena la columna *Respuesta* de la sección 3. Para empezar: `Ejecuta el plan Documentacion/Admind_Documentacion/07_Planes/activos/V2/V2-08_Cancelacion_HU-17.md en modo construido.` Toca `apps/reservas/servicios.py` como [V2-07](V2-07_Calendario_Que_Informa.md), [V2-09](V2-09_Condiciones_Del_Alquiler_HU-15.md) y [V2-10](V2-10_Oportunidades_Y_Campana_HU-19_HU-18.md): no los corras a la vez.

## 1. Seguimiento

**Dónde voy:** sin empezar.

| Fase | Deja funcionando | Estado | Modo | Explicada de vuelta | Verificación | Commit | Fecha |
|---|---|---|---|---|---|---|---|
| F0 | Punto de partida confirmado | pendiente | — | — | | — | |
| F1 | La API cancela con las reglas de la sección 6 | pendiente | | | | | |
| F2 | El residente cancela desde su solicitud | pendiente | | | | | |
| F3 | Administración cancela con motivo y ve las canceladas | pendiente | | | | | |
| F4 | Notas e historia al día | pendiente | | | | | |

### Desviaciones

Ninguna.

### Conceptos por repasar

Ninguno.

## 2. Instrucciones para el agente

### 2.1 Qué leer antes de empezar

1. [README de la serie V2](README.md).
2. Este plan completo.
3. [reservas](../../../05_Modulos/reservas.md): la tabla de estados (`CANCELADA` «deshace una reserva en firme, libera la franja»), la campana y *Decidir una solicitud*.
4. [capas](../../../03_Reglas/capas.md) (409 para un estado que no permite la operación) e [invariantes](../../../03_Reglas/invariantes.md).
5. `Backend/Admind_Backend/apps/reservas/README.md` y `Frontend/Admind_Front-End/apps/reservas/README.md`.

### 2.2 Reglas propias de este plan

- **Sin borrado:** cancelar cambia el estado; la fila y su historia se quedan.
- **No se toca el dinero.** Si el pago estaba declarado, la declaración se conserva y el aviso lo dice (D5 a), como ya pasa al rechazar.
- **Ningún permiso nuevo:** Administración usa `reserva.cancelar_ajena`, que ya existe en el catálogo y hoy no exige nada.

## 3. Decisiones que toma Alejo

| ID | Decisión | Opciones | Recomendada | Respuesta |
|---|---|---|---|---|
| D1 | Hasta cuándo cancela el residente | a) Hasta que empiece la franja; lo que pase con el depósito lo dicen las condiciones del alquiler ([V2-09](V2-09_Condiciones_Del_Alquiler_HU-15.md)), fuera del sistema b) Hasta N horas antes, con una regla nueva del área (cambia el catálogo de reglas) c) Solo Administración cancela | a | |
| D2 | ¿El residente puede retirar una solicitud **apartada** (aún sin decisión)? | a) Sí, queda `CANCELADA` igual b) No: espera la decisión | a | |
| D3 | Motivo | a) Obligatorio para Administración y opcional para el residente b) Obligatorio para los dos | a | |
| D4 | Hasta cuándo cancela Administración | a) Hasta que termine la franja (puede cerrar el área a última hora) b) Hasta que empiece | a | |
| D5 | Cancelar con el pago declarado | a) Se permite; la declaración se conserva y el aviso dice que hay un dinero por resolver por fuera b) No se permite hasta retirar la declaración | a | |

## 4. Decisiones menores que el plan ya fija

| ID | Decisión |
|---|---|
| P1 | `Solicitud` gana `cancelada_por`, `cancelada_en` y `motivo_cancelacion`, y una `CheckConstraint` `solicitud_cancelada_completa`: `estado = CANCELADA` si y solo si `cancelada_por` y `cancelada_en` no son nulos |
| P2 | Ruta `POST /reservas/solicitudes/<id>/cancelacion/` con `{"motivo": "…"}`. Una sola ruta para los dos: si quien pide es el dueño y tiene `reserva.solicitar`, cancela como residente; si no, exige `reserva.cancelar_ajena` |
| P3 | Auditoría: `reserva.cancelar` (residente) o `reserva.cancelar_ajena` (Administración), con estado anterior, motivo y si había pago declarado |
| P4 | Avisos: si cancela el residente, a Administración (como al enviar); si cancela Administración, al residente, sin decir quién. Después, `notificar_disponibilidad()` para la campana de la franja |
| P5 | Respuestas: 404 si no existe, es de otro conjunto o (como residente) no es suya; 409 si el estado o la hora ya no lo permiten; 400 sin motivo cuando es obligatorio |
| P6 | Las respuestas de solicitudes ganan `cancelable` (booleano, calculado para quien pregunta), `cancelada_en` y `motivo_cancelacion`. El residente no ve `cancelada_por` |
| P7 | La confirmación en pantalla repite el contenido, como HU-12: «Vas a cancelar el **Salón social** del **sábado 6 de diciembre**, de **14:00 a 18:00**» |

## 5. Punto de partida verificado

- `Backend/Admind_Backend/apps/reservas/models.py:19`: `CANCELADA` ya existe en `EstadoSolicitud`; nada lo produce ([reservas](../../../05_Modulos/reservas.md): «"Cancelada" existe como valor y nada la produce»).
- `apps/reservas/servicios.py`: `_cerrar()` es el modelo de una transición con `select_for_update`, auditoría y aviso; `notificar_disponibilidad(area, fecha, hora_inicio, hora_fin)` hace sonar la campana; `avisar_a_la_administracion(solicitud)` y `avisar_de_la_decision(solicitud)` arman los avisos; `inicio_de(fecha, hora)` da el momento local; `solicitudes_para_bandeja()` filtra `APARTADA`, `RESERVADA` y `RECHAZADA`.
- `apps/reservas/serializers.py:139`: `SolicitudSerializer` (con `get_pago`, `get_completada`), `ConsultarBandejaSerializer` (línea 116).
- `apps/permisos/catalogo.py`: `reserva.cancelar_ajena` está en Administración y en `PERMISOS`; ninguna vista lo exige.
- Front: `apps/reservas/templates/reservas/solicitud.html` (detalle del residente), `solicitudes_area.html` (tarjetas de gestión) y `_pago.html`; `apps/reservas/views.py:264` (`decidir`) y `:292` (`descartar`) son el modelo de una acción de gestión con formulario. El filtro de estado de la pestaña Reservas está en `apps/triage/`.

## 6. Mapa de la funcionalidad

```mermaid
stateDiagram-v2
    APARTADA --> CANCELADA: el residente la retira (D2 a)
    RESERVADA --> CANCELADA: el residente, antes de que empiece (D1 a)
    APARTADA --> CANCELADA: Administración, con motivo
    RESERVADA --> CANCELADA: Administración, con motivo, antes de que termine (D4 a)
```

`POST /reservas/solicitudes/<id>/cancelacion/` → `CancelarSolicitudView` → `servicios.cancelar(actor, solicitud_id, motivo, como_administracion)` → `select_for_update` → reglas de D1 a D5 → guarda (P1) → auditoría (P3) → avisos (P4) → campana.

## F0 · Confirmar el punto de partida

- [ ] **B0.1** · Las dos suites y `makemigrations --check`. Rama `v2/08-cancelacion` en los dos repos.

## F1 · Cancelar en la API

**Deja funcionando:** las transiciones del mapa, con sus 404, 409 y 400.

**Concepto de la fase:** una transición de estado segura: bloquear la fila, comprobar el estado y la hora dentro de la transacción, escribir, auditar y avisar al confirmar.

- [ ] **B1.1** · explicado · `apps/reservas/models.py` y la migración `reservas/0009_cancelacion`
  - **Qué:** los tres campos de P1 (`cancelada_por` FK a `personas.Persona` con `PROTECT`, nulo; `cancelada_en`; `motivo_cancelacion` texto en blanco) y la restricción. En el `Meta`, repetir `*ModeloDeConjunto.Meta.constraints`.
  - **Comprobación:** `makemigrations reservas` crea una sola migración; ninguna fila existente queda `CANCELADA`, así que la restricción entra sin datos que corregir.
- [ ] **B1.2** · explicado · `apps/reservas/servicios.py`
  - **Forma:**
    ```python
    class NoCancelable(Exception):
        """El estado o la hora ya no permiten cancelar (409)."""


    class MotivoObligatorio(Exception):
        """Administración cancela con motivo (D3 a)."""


    def cancelar(actor, solicitud_id, motivo, como_administracion):
        motivo = (motivo or "").strip()
        if como_administracion and not motivo:
            raise MotivoObligatorio()
        with transaction.atomic():
            solicitud = Solicitud.objects.select_for_update().select_related("area").filter(pk=solicitud_id).first()
            if solicitud is None or (not como_administracion and solicitud.persona_id != actor.id):
                raise SolicitudNoEncontrada()
            if not se_puede_cancelar(solicitud, como_administracion):
                raise NoCancelable()
            ...  # guardar P1, auditar P3, avisar P4, notificar_disponibilidad
        return solicitud


    def se_puede_cancelar(solicitud, como_administracion, ahora=None):
        """Las reglas de D1, D2 y D4 en un solo sitio; la usa también el serializer para `cancelable`."""
    ```
- [ ] **B1.3** · `tuyo` (modelo: `avisar_de_la_decision`) · `apps/reservas/servicios.py`: `avisar_de_la_cancelacion(solicitud, como_administracion)` con P4 y, si el pago estaba declarado, la frase de D5 a.
- [ ] **B1.4** · `tuyo` (modelo: `DescartarSolicitudView`) · `apps/reservas/views.py`, `serializers.py` y `urls.py`
  - **Qué:** `CancelacionSerializer` (`motivo`, hasta 500 caracteres); `CancelarSolicitudView` decide `como_administracion` según P2, traduce las excepciones (P5) y responde el detalle. Ruta `solicitudes/<uuid:solicitud_id>/cancelacion/` con nombre `solicitud-cancelacion`. `SolicitudSerializer` gana los campos de P6 (`cancelable` con `se_puede_cancelar` y el contexto de quién pregunta).
- [ ] **B1.5** · `ConsultarBandejaSerializer` y `solicitudes_para_bandeja()`: `CANCELADA` entra en los estados que lista y filtra la pestaña «Todas».
- [ ] **B1.6** · explicado · `tests/aislamiento/test_intruso.py`: `"solicitud-cancelacion"` en `ACCIONES`, con un ayudante como `cerrar_solicitud_en(...)` (manda `conjunto` en el cuerpo y espera 400; la solicitud del otro conjunto queda intacta).
- [ ] **B1.7** · explicado · pruebas en `apps/reservas/tests.py`, una por criterio
  - `test_hu17_el_residente_cancela_su_reserva_y_la_franja_queda_libre` (otro residente toma la franja después).
  - `test_hu17_el_residente_retira_una_apartada` (con D2 a).
  - `test_hu17_no_se_cancela_una_reserva_que_ya_empezo` (409).
  - `test_hu17_un_residente_no_cancela_la_de_otro` (404).
  - `test_hu17_administracion_cancela_con_motivo_y_avisa_al_residente` (bandeja de notificaciones y `mail.outbox`, sin el nombre de quien canceló).
  - `test_hu17_administracion_sin_motivo_responde_400`.
  - `test_hu17_cancelar_suena_la_campana_de_la_franja`.
  - `test_hu17_cancelar_deja_auditoria_con_estado_anterior`.
  - `test_hu17_cancelar_una_rechazada_o_expirada_responde_409`.
  - `test_hu17_con_pago_declarado_se_conserva_la_declaracion` (D5 a).
  - `test_hu17_dos_cancelaciones_a_la_vez_dejan_una_sola_fila_de_auditoria` (dos hilos, como las pruebas de `tests/concurrencia/`).
  - `test_la_base_no_acepta_una_cancelada_sin_quien_ni_cuando` (`IntegrityError`).

**Cierre de F1**

- **Verificación:** suite del back en verde y `makemigrations --check`.
- **Explicar de vuelta:** «desde que el residente pulsa Cancelar hasta que otro puede tomar la franja».
- **Pregunta de jurado:** ¿qué pasaría sin `select_for_update` si el residente cancela mientras Administración aprueba?
- **Commit sugerido:** `feat(reservas): cancelación de reservas por el residente y por Administración [HU-17]`

## F2 · El residente cancela

**Deja funcionando:** en el detalle de su solicitud, si `cancelable`, el residente ve «Cancelar reserva» (o «Retirar solicitud» si está apartada), confirma el contenido y vuelve con el aviso «Reserva cancelada».

- [ ] **B2.1** · `Frontend/Admind_Front-End/cliente_api/reservas.py`: `cancelar(request, solicitud_id, motivo="")`.
- [ ] **B2.2** · explicado · `apps/reservas/views.py` y `urls.py`: vista `cancelar` (solo `POST`, ruta `solicitudes/<uuid:solicitud_id>/cancelacion/`) con el patrón de `decidir`: atrapa `ErrorDeApi` y muestra su mensaje en la misma pantalla.
- [ ] **B2.3** · explicado · `apps/reservas/templates/reservas/solicitud.html`
  - **Qué:** si `solicitud.cancelable`, un bloque con la confirmación de P7, un campo opcional de motivo y el botón (verbo activo, `am-btn--peligro`). Si está `CANCELADA`, la pastilla neutra «Cancelada» con la fecha y el motivo.
- [ ] **B2.4** · pruebas en `tests/test_reservas.py`: el botón sale solo con `cancelable`; la confirmación repite área, día en letras y horas; un 409 de la API se muestra con su texto; una cancelada muestra su pastilla.

**Cierre de F2**

- **Commit sugerido:** `feat(reservas): el residente cancela su reserva desde el detalle [HU-17]`

## F3 · Administración cancela

- [ ] **B3.1** · `tuyo` (modelo: F2 y el bloque de decisión) · `apps/reservas/templates/reservas/solicitudes_area.html`: en la tarjeta de una solicitud `cancelable` para quien tiene `reserva.cancelar_ajena`, «Cancelar reserva» con motivo obligatorio y la confirmación de P7.
- [ ] **B3.2** · `apps/triage/`: el filtro de estado de la pestaña Reservas ofrece «Cancelada» y la tabla la muestra con su pastilla.
- [ ] **B3.3** · pruebas: sin `reserva.cancelar_ajena` no hay botón; el motivo vacío muestra el error de la API; el filtro manda `estado=CANCELADA`.

**Cierre de F3**

- **Commit sugerido:** `feat(reservas): Administración cancela reservas con motivo [HU-17]`

## F4 · Notas e historia

- [ ] **B4.1** · [reservas](../../../05_Modulos/reservas.md): el diagrama de estados sin «sin construir», la tabla de la ruta nueva y D1 a D5 con lo elegido. [construccion](../../../06_Decisiones/construccion.md): D1 a D5 con fecha.
- [ ] **B4.2** · [historias](../../../08_Estado/historias.md): HU-17 construida, con este plan.

## Cierre del plan

Las dos suites, `makemigrations --check` y [actualizar_contexto](../../../09_Protocolos/actualizar_contexto.md).

## Lo que el agente no puede hacer

- `migrate` en `admind_db` y en el VPS.
- La prueba manual de quien no programó.

## Guion de prueba manual

1. Residente A con una reserva aprobada para mañana: «Cancelar reserva», confirmar. Administración recibe el aviso; la franja aparece libre.
2. Residente B tenía la campana puesta en esa franja: le llega «Zona disponible».
3. Administración cancela otra reserva sin escribir motivo: error. Con motivo: el residente recibe el aviso sin el nombre de quien canceló.
4. Intentar cancelar una reserva que ya empezó: el botón no aparece; por la API, 409.

## Fuera de este plan

- Penalizaciones por cancelar tarde: el sistema no sanciona ([legal](../../../01_Contexto/legal.md)).
- Devolver el depósito: es dinero, fuera del sistema; lo dicen las condiciones (HU-15).
