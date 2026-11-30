---
resumen: "Construye HU-19 (dos oportunidades por franja: dejar vencer el bloqueo una vez avisa que la siguiente es la última; dos veces, ya no se puede tomar) y termina HU-18 (la campana que ya existe en la API llega a la pantalla: «Avísame si se libera», «Te avisaremos» y «Quitar aviso»)."
titulo: "AdMind V2 — Plan de oportunidades por franja y campana (HU-19 y HU-18)"
tipo: plan
modo: guiado
estado: activo
serie: V2
orden: 10
hu: [HU-19, HU-18, HU-24]
fecha: 2026-11-30
para: "Opus construye; Alejo decide y revisa"
modelo_sugerido: "Opus"
depende_de: [V2-07]
alcance: "Back: apps/reservas (servicio de bloqueo, franjas, avisos, campanas, serializers, vista y ruta nuevas), prueba del intruso. Front: cliente_api/reservas.py, apps/reservas (vistas, calendario.html, solicitud.html) y pruebas"
punto_de_partida: "Backend main a27c37b (866 pruebas), Frontend main ee4a84f (558 pruebas). Verificado el 2026-11-30"
---

# AdMind V2 — Plan de oportunidades por franja y campana (HU-19 y HU-18)

> [!IMPORTANT]
> **Alejo:** llena la columna *Respuesta* de la sección 3. Para empezar: `Ejecuta el plan Documentacion/Admind_Documentacion/07_Planes/activos/V2/V2-10_Oportunidades_Y_Campana_HU-19_HU-18.md en modo construido.` Pide [V2-07](V2-07_Calendario_Que_Informa.md) hecho: en un día lleno es donde se ofrece la campana.

## 1. Seguimiento

**Dónde voy:** sin empezar.

| Fase | Deja funcionando | Estado | Modo | Explicada de vuelta | Verificación | Commit | Fecha |
|---|---|---|---|---|---|---|---|
| F0 | Punto de partida confirmado | pendiente | — | — | | — | |
| F1 | La API cuenta las oportunidades (R9) | pendiente | | | | | |
| F2 | La API dice en cada franja si hay campana y deja quitarla | pendiente | | | | | |
| F3 | Pantallas: última oportunidad, franja agotada y campana | pendiente | | | | | |
| F4 | Notas e historias al día | pendiente | | | | | |

### Desviaciones

Ninguna.

### Conceptos por repasar

Ninguno.

## 2. Instrucciones para el agente

### 2.1 Qué leer antes de empezar

1. [README de la serie V2](README.md).
2. Este plan completo.
3. [reservas](../../../05_Modulos/reservas.md): *Dos oportunidades por franja (R9)*, *La campana* y la diferencia entre `LIBERADA` y `EXPIRADA`.
4. [riesgos](../../../06_Decisiones/riesgos.md): R9. [triage](../../../05_Modulos/triage.md): el descarte de Secretaría no consume oportunidad.
5. `Backend/Admind_Backend/apps/reservas/README.md` y `Frontend/Admind_Front-End/apps/reservas/README.md`.

### 2.2 Reglas propias de este plan

- **Solo cuenta `EXPIRADA`.** Liberar a propósito, incumplir las reglas (`LIBERADA`), el rechazo y el descarte (`RECHAZADA`) no gastan oportunidad (R9 y HU-24).
- **El contador no se guarda:** se cuenta en la base cada vez (las solicitudes vencidas ya quedan como filas). No hay columna ni tabla nueva.
- **La campana no se borra:** quitarla es `activa = False`, como cuando se consume.

## 3. Decisiones que toma Alejo

| ID | Decisión | Opciones | Recomendada | Respuesta |
|---|---|---|---|---|
| D1 | Tercer intento sobre la franja | a) 409 con explicación, y la franja se muestra como «Ya no puedes tomarla» b) Solo un aviso, sin impedirlo (no cumple R9) | a | |
| D2 | ¿Las oportunidades se reinician? | a) Nunca para esa franja (área, fecha y hora): R9 tal cual b) Se reinician cuando otra persona reserva y luego cancela | a | |
| D3 | Quitar la campana | a) Sí: «Quitar aviso» en la misma franja b) No: se consume sola al avisar | a | |
| D4 | Lista de mis avisos activos | a) Un bloque en Notificaciones con los avisos de franja activos b) No hace falta: se ven en la propia franja | b | |

## 4. Decisiones menores que el plan ya fija

| ID | Decisión |
|---|---|
| P1 | `vencimientos(persona, area, fecha, hora_inicio)` cuenta las `EXPIRADA` de ese par residente-franja. Con 0, normal; con 1, la siguiente es la última; con 2, `SinOportunidades` |
| P2 | `tomar_bloqueo()` revisa P1 **después** de `expirar_vencidas()` (un vencimiento recién ocurrido cuenta) y antes de crear la solicitud |
| P3 | `avisos(solicitud)` del panel de confirmación (HU-12) gana `ultima_oportunidad` cuando a esa persona ya se le venció una vez esa franja |
| P4 | `franjas()` devuelve `agotada` para la persona en una franja libre donde ya gastó las dos, y cada franja trae `campana: true` si esa persona tiene una activa |
| P5 | Quitar la campana: `POST /reservas/campanas/quitar/` con `{area, fecha, hora_inicio}`, nombre `campanas-quitar`. Sin campana activa, 404 |
| P6 | El mensaje del 409: «Dejaste vencer esta franja dos veces. Puedes elegir otra.» |

## 5. Punto de partida verificado

- `Backend/Admind_Backend/apps/reservas/servicios.py`: `tomar_bloqueo()` (expira, revisa modo, vivienda y área, crea con `bloqueo.tomar`), `franjas()` (estados `libre`, `en_solicitud`, `apartada`, `reservada`, `pasada`, `propia` y `no_disponible`), `avisos(solicitud)` (`menos_de_24h`, `limite_de_anticipacion`, `otra_solicitud`), `activar_campana()` y `notificar_disponibilidad()`. Ya suenan la campana: vencer, liberar, incumplir reglas, rechazar y descartar.
- `apps/reservas/models.py:149`: `Campana` con `activa` y `notificada_en`, y la restricción `campana_activa_unica_por_franja`; índice `solicitud_por_franja` `(conjunto, area, fecha)`.
- `apps/reservas/views.py:123`: `MarcarDisponibilidadView` (`POST /reservas/campanas/`, `reserva.solicitar`, 201 con `CampanaSerializer`). En `tests/aislamiento/test_intruso.py` está en `ACCIONES` como `"campanas"`.
- `apps/reservas/serializers.py:37`: `FranjaSerializer` con `hora_inicio`, `hora_fin` y `estado`.
- `apps/reservas/tests.py:605`: `test_hu24_el_residente_vuelve_a_tomar_la_franja_sin_gastar_oportunidad` hoy prueba que queda `RECHAZADA` y no `EXPIRADA`, porque el contador no existía.
- Front: ni `cliente_api/` ni `apps/reservas/` usan la campana (`grep -rn campana` no devuelve nada). Las franjas del día se pintan en `apps/reservas/templates/reservas/calendario.html` (desde la línea 140) y la solicitud en trámite en `solicitud.html`.

## 6. Mapa de la funcionalidad

Tomar: «Reservar» → `POST /reservas/solicitudes/` → `tomar_bloqueo()` → `expirar_vencidas()` → `vencimientos()` (P1): 2 → 409 (P6); si no, crea. Confirmar: el panel muestra `ultima_oportunidad` (P3). Ver el día: `GET /reservas/franjas/` → cada franja con `estado` (incluido `agotada`) y `campana`. Campana: «Avísame si se libera» → `POST /reservas/campanas/`; «Quitar aviso» → `POST /reservas/campanas/quitar/`.

## F0 · Confirmar el punto de partida

- [ ] **B0.1** · Las dos suites. Rama `v2/10-oportunidades` en los dos repos.

## F1 · Las dos oportunidades (HU-19)

**Deja funcionando:** tras dos vencimientos de la misma persona en la misma franja, tomarla responde 409.

**Concepto de la fase:** una regla que se calcula de lo que ya está en la base, sin un contador que se pueda desincronizar.

- [ ] **B1.1** · explicado · `apps/reservas/servicios.py`
  - **Forma:**
    ```python
    OPORTUNIDADES_POR_FRANJA = 2  # R9: constante del sistema, no regla del conjunto


    class SinOportunidades(Exception):
        """La persona ya dejó vencer dos veces esta franja (R9)."""


    def vencimientos(persona, area, fecha, hora_inicio):
        """Cuántas veces dejó vencer esta persona el bloqueo de esta franja. Solo cuenta EXPIRADA."""
        return Solicitud.objects.filter(
            persona=persona, area=area, fecha=fecha, hora_inicio=hora_inicio, estado=EstadoSolicitud.EXPIRADA
        ).count()
    ```
    En `tomar_bloqueo()`, después de `expirar_vencidas()` y de validar la franja: `if vencimientos(...) >= OPORTUNIDADES_POR_FRANJA: raise SinOportunidades()`.
- [ ] **B1.2** · `tuyo` (modelo: el aviso `otra_solicitud`) · `avisos(solicitud)`: agregar `"ultima_oportunidad"` cuando `vencimientos(...) == OPORTUNIDADES_POR_FRANJA - 1` (P3).
- [ ] **B1.3** · `tuyo` (modelo: `YaTienesUnBloqueo` en la vista que toma el bloqueo) · `apps/reservas/views.py`: `SinOportunidades` → 409 con P6.
- [ ] **B1.4** · explicado · pruebas en `apps/reservas/tests.py`, una por criterio
  - `test_hu19_tras_un_vencimiento_se_toma_otra_vez_y_avisa_que_es_la_ultima`.
  - `test_hu19_tras_dos_vencimientos_no_se_puede_tomar` (409 con P6).
  - `test_hu19_liberar_a_proposito_no_gasta_oportunidad` (tres `LIBERADA` voluntarias y se puede tomar).
  - `test_hu19_incumplir_reglas_no_gasta_oportunidad`.
  - `test_hu19_el_contador_es_por_persona_y_franja` (otra franja u otra persona no se afectan).
  - `test_hu24_el_descarte_no_gasta_oportunidad`: dos descartes de Secretaría y la persona toma la franja (completa el criterio que hoy es parcial).

**Cierre de F1**

- **Verificación:** suite del back en verde.
- **Explicar de vuelta:** por qué liberar no gasta oportunidad y vencer sí.
- **Pregunta de jurado:** ¿por qué no guardar un contador en una columna?
- **Commit sugerido:** `feat(reservas): dos oportunidades por franja [HU-19]`

## F2 · La campana en la API (HU-18)

**Deja funcionando:** las franjas dicen si la persona tiene la campana puesta y se puede quitar.

- [ ] **B2.1** · explicado · `apps/reservas/servicios.py`, `franjas()`
  - **Qué:** una consulta de las campanas activas de la persona en esa área y fecha (un `set` de horas de inicio) y una de sus vencimientos de ese día agrupados por hora; cada franja gana `campana`, y una `libre` con dos vencimientos pasa a `agotada` (P4). Sin una consulta por franja.
- [ ] **B2.2** · `tuyo` (modelo: `activar_campana`) · `quitar_campana(persona, area, fecha, hora_inicio)`: pone `activa = False` en la suya (sin borrar); sin campana activa, `CampanaNoEncontrada`.
- [ ] **B2.3** · `tuyo` (modelo: `MarcarDisponibilidadView`) · `QuitarCampanaView`, ruta `campanas/quitar/` con nombre `campanas-quitar` (P5) y su entrada en `ACCIONES` de la prueba del intruso. `FranjaSerializer` gana `campana`.
- [ ] **B2.4** · pruebas: `test_hu18_la_franja_dice_si_tengo_la_campana_puesta`, `test_hu18_quitar_la_campana_no_la_borra_y_ya_no_avisa`, `test_hu18_quitar_sin_campana_responde_404`, `test_franjas_muestra_agotada_tras_dos_vencimientos`, y `django_assert_max_num_queries` para `GET /reservas/franjas/`.

**Cierre de F2**

- **Commit sugerido:** `feat(reservas): la campana se ve y se quita desde la franja [HU-18]`

## F3 · Las pantallas

**Deja funcionando:** en un día lleno, cada franja ocupada ofrece «Avísame si se libera»; con la campana puesta dice «Te avisaremos» y «Quitar aviso»; la franja agotada se explica; en la solicitud en trámite aparece el aviso de última oportunidad.

- [ ] **B3.1** · `Frontend/Admind_Front-End/cliente_api/reservas.py`: `marcar_disponibilidad(request, area_id, fecha, hora_inicio)` y `quitar_disponibilidad(...)`.
- [ ] **B3.2** · explicado · `apps/reservas/views.py` y `urls.py`: dos vistas `POST` (`campana`, `campana-quitar`) que llaman a la API y vuelven al calendario del mismo día (`url_del_calendario(area_id, dia)`) con un aviso corto.
- [ ] **B3.3** · explicado · `apps/reservas/templates/reservas/calendario.html`, lista de franjas
  - **Qué:** en `en_solicitud`, `apartada` y `reservada`: un formulario con «Avísame si se libera» si `campana` es falso; si es verdadero, la pastilla informativa «Te avisaremos» y «Quitar aviso». En `agotada`: la pastilla neutra «Ya no puedes tomarla» y, debajo, P6.
- [ ] **B3.4** · `tuyo` (modelo: los avisos de `menos_de_24h`) · `apps/reservas/templates/reservas/solicitud.html`: con `ultima_oportunidad`, un aviso ámbar «Es tu última oportunidad para esta franja: si se vence el tiempo, no podrás volver a tomarla». Un 409 al tomar muestra P6 en el calendario.
- [ ] **B3.5** · pruebas en `tests/test_reservas.py`: botón según `campana`; los dos `POST` llaman a la API y redirigen al día; `agotada` muestra su texto y no ofrece «Reservar»; el aviso de última oportunidad sale con ese aviso en la respuesta simulada.

**Cierre de F3**

- **Commit sugerido:** `feat(reservas): campana y última oportunidad en pantalla [HU-18] [HU-19]`

## F4 · Notas e historias

- [ ] **B4.1** · [reservas](../../../05_Modulos/reservas.md): R9 construido (cómo se cuenta y qué no cuenta), la campana en la pantalla y la ruta para quitarla. [construccion](../../../06_Decisiones/construccion.md): D1 a D4.
- [ ] **B4.2** · [historias](../../../08_Estado/historias.md): HU-18 y HU-19 construidas; en HU-24, el criterio «no consume sus dos oportunidades» pasa a cumplido.

## Cierre del plan

Las dos suites y [actualizar_contexto](../../../09_Protocolos/actualizar_contexto.md).

## Lo que el agente no puede hacer

- La prueba manual de quien no programó, con dos navegadores.

## Guion de prueba manual

1. Residente A toma el Salón social del sábado a las 14:00 y deja pasar los 3 minutos. Vuelve a tomarla: el panel dice que es la última oportunidad. La deja vencer otra vez: al intentarlo por tercera vez, el aviso de P6 y la franja dice «Ya no puedes tomarla».
2. Residente B, con la franja de 16:00 reservada por otro, pulsa «Avísame si se libera»: dice «Te avisaremos». Administración cancela esa reserva ([V2-08](V2-08_Cancelacion_HU-17.md)): a B le llega «Zona disponible».
3. B pone otra campana y la quita: al liberarse esa franja, no le llega nada.

## Fuera de este plan

- Fechas de alta demanda (PB-24) y avisos por otros canales (push, WhatsApp).
