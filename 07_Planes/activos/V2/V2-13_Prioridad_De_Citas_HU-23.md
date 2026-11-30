---
resumen: "Termina HU-23: las citas ganan la prioridad que ya tienen los casos (Baja, Normal, Alta, Urgente con justificación), con historia en la auditoría, orden por prioridad y luego antigüedad en la pestaña Citas del panel, y la vista por antigüedad a un clic."
titulo: "AdMind V2 — Plan de prioridad sobre las citas (HU-23)"
tipo: plan
modo: guiado
estado: activo
serie: V2
orden: 13
hu: [HU-23, HU-22]
fecha: 2026-11-30
para: "Sonnet construye; Alejo decide y revisa"
modelo_sugerido: "Sonnet"
depende_de: [V2-02]
alcance: "Back: apps/comun/prioridad.py (nuevo), apps/casos (usa los niveles comunes), apps/citas (modelo, migración, servicio, vista, ruta, orden de la bandeja), prueba del intruso. Front: cliente_api/citas.py, la pestaña Citas de apps/triage y pruebas"
punto_de_partida: "Backend main a27c37b (866 pruebas), Frontend main ee4a84f (558 pruebas), citas/0002 como última migración de su app. Verificado el 2026-11-30"
---

# AdMind V2 — Plan de prioridad sobre las citas (HU-23)

> [!IMPORTANT]
> **Alejo:** llena la columna *Respuesta* de la sección 3. Para empezar: `Ejecuta el plan Documentacion/Admind_Documentacion/07_Planes/activos/V2/V2-13_Prioridad_De_Citas_HU-23.md en modo construido.` `citas` es la app de Camilo: **avísale** de la migración y de la ruta nueva.

## 1. Seguimiento

**Dónde voy:** sin empezar.

| Fase | Deja funcionando | Estado | Modo | Explicada de vuelta | Verificación | Commit | Fecha |
|---|---|---|---|---|---|---|---|
| F0 | Punto de partida confirmado | pendiente | — | — | | — | |
| F1 | Los niveles de prioridad viven en `comun` y los usa casos | pendiente | | | | | |
| F2 | La API prioriza citas y ordena la bandeja | pendiente | | | | | |
| F3 | La pestaña Citas muestra y cambia la prioridad | pendiente | | | | | |
| F4 | Notas e historias al día | pendiente | | | | | |

### Desviaciones

Ninguna.

### Conceptos por repasar

Ninguno.

## 2. Instrucciones para el agente

### 2.1 Qué leer antes de empezar

1. [README de la serie V2](README.md).
2. Este plan completo.
3. [triage](../../../05_Modulos/triage.md): *La prioridad* (cuatro niveles fijos, `NORMAL` lo pone el sistema, `URGENTE` exige justificación, campo con historia, orden no configurable, vista por antigüedad a un clic) y *Por qué el Evento no lleva prioridad*.
4. [citas](../../../05_Modulos/citas.md) y [riesgos](../../../06_Decisiones/riesgos.md) R13.
5. `Backend/Admind_Backend/apps/citas/README.md`, `apps/casos/README.md`; `Frontend/Admind_Front-End/apps/triage/README.md`.

### 2.2 Reglas propias de este plan

- **Las reservas no llevan prioridad** ([triage](../../../05_Modulos/triage.md)): no se toca nada de `reservas`.
- **La prioridad no avisa al residente**, como en los casos (D2 a).
- El cambio de F1 en `casos` es solo de dónde vienen los niveles: ninguna prueba de casos cambia de aserción.

## 3. Decisiones que toma Alejo

| ID | Decisión | Opciones | Recomendada | Respuesta |
|---|---|---|---|---|
| D1 | Dónde se cambia la prioridad de una cita | a) En su fila de la pestaña Citas del panel, con un formulario plegado b) En una pantalla de detalle de cita nueva | a | |
| D2 | ¿Se avisa al residente? | a) No: es conveniencia de gestión, como en los casos b) Sí | a | |
| D3 | Los niveles | a) Se mueven a `apps/comun/prioridad.py` y los usan casos y citas b) Se copian en `citas` | a | |

## 4. Decisiones menores que el plan ya fija

| ID | Decisión |
|---|---|
| P1 | `Cita` gana `prioridad` (`NORMAL` por defecto, también `db_default`) y `justificacion_prioridad`, con las mismas dos `CHECK` de `Caso`: nivel válido y `URGENTE` con justificación |
| P2 | Solo se prioriza una cita `AGENDADA` que no ha pasado; si no, 409 |
| P3 | Ruta `POST /citas/<uuid:cita_id>/prioridad/` con `{"prioridad", "justificacion"}`, permiso `solicitud.priorizar` (Secretaría y Administración ya lo tienen), nombre `cita-prioridad` |
| P4 | Auditoría `cita.priorizar` con el valor anterior y el nuevo, como `caso.priorizar` |
| P5 | `GET /citas/bandeja/` acepta `orden=prioridad` (por defecto: prioridad de mayor a menor, luego `creada_en`) u `orden=antiguedad` (solo `creada_en`), igual que la pestaña Casos |

## 5. Punto de partida verificado

- `Backend/Admind_Backend/apps/casos/models.py:7`: `PrioridadCaso` (`BAJA`, `NORMAL`, `ALTA`, `URGENTE`); el modelo `Caso` con `prioridad`, `justificacion_prioridad` y las restricciones `caso_prioridad_valida` y la de `URGENTE`. `apps/casos/servicios.py:257`: `priorizar(actor, caso_id, prioridad, justificacion="")` con `select_for_update`, auditoría y sin aviso.
- `apps/citas/models.py`: `EstadoCita` (`AGENDADA`, `ATENDIDA`), `HorarioDeAtencion` y `Cita` (`persona`, `fecha`, `hora_inicio`, `hora_fin`, `estado`, `vence_en`, `creada_en`) con `cita_unica_por_persona`. Última migración: `citas/0002_cita.py`.
- `apps/citas/servicios.py:108`: `citas_para_administracion(conjunto_id)` ordena por `fecha` y `hora_inicio`. `apps/citas/views.py:86`: `CitasDeAdministracionView` (`GET /citas/bandeja/`, `cita.ver_todas`).
- `tests/aislamiento/test_intruso.py`: `"cita-bandeja"` está en `LISTADOS`; `"caso-prioridad"` en `ACCIONES`.
- Front: `apps/triage/views.py:115` `fila_de_cita(cita, hoy)`, `:235` pide la bandeja de citas y `:278` pinta la pestaña; la pestaña Casos ya tiene el conmutador de orden (`orden`) que sirve de modelo.

## 6. Mapa de la funcionalidad

Pestaña Citas → fila → «Cambiar prioridad» (plegado) → `POST /solicitudes/citas/<id>/prioridad/` (front) → `cliente_api.citas.priorizar(...)` → `POST /citas/<id>/prioridad/` → `citas.servicios.priorizar(...)` → auditoría → vuelta a la pestaña, ordenada por P5.

## F0 · Confirmar el punto de partida

- [ ] **B0.1** · Las dos suites y `makemigrations --check`. Rama `v2/13-prioridad-citas` en los dos repos.

## F1 · Niveles comunes (D3 a)

- [ ] **B1.1** · explicado · `Backend/Admind_Backend/apps/comun/prioridad.py` (nuevo)
  - **Forma:**
    ```python
    """Niveles de prioridad de citas y casos (maestro §5.7). Fijos en código; las reservas no llevan."""
    class Prioridad(models.TextChoices):
        BAJA = "BAJA", "Baja"
        NORMAL = "NORMAL", "Normal"
        ALTA = "ALTA", "Alta"
        URGENTE = "URGENTE", "Urgente"


    def orden_por_prioridad():
        """Expresión para `order_by`: Urgente primero, Baja al final."""
        return Case(*(When(prioridad=valor, then=Value(i)) for i, valor in enumerate(
            [Prioridad.URGENTE, Prioridad.ALTA, Prioridad.NORMAL, Prioridad.BAJA])), default=Value(9))
    ```
- [ ] **B1.2** · `apps/casos/models.py`: `PrioridadCaso = Prioridad` (alias, para no tocar las importaciones ni las migraciones) y, si `casos_para_bandeja` arma su propio `Case` de orden, que use `orden_por_prioridad()`.
- [ ] **B1.3** · Verificación: suite del back en verde sin cambiar pruebas de casos; `makemigrations --check` sin cambios (los valores son los mismos).

**Cierre de F1**

- **Commit sugerido:** `refactor(comun): niveles de prioridad compartidos por casos y citas [HU-23]`

## F2 · Prioridad de citas en la API

**Deja funcionando:** Secretaría marca una cita como Urgente con justificación; la bandeja la pone primera; con `orden=antiguedad`, el orden ignora la prioridad.

- [ ] **B2.1** · explicado · `apps/citas/models.py` y la migración `citas/0003_prioridad` (P1).
- [ ] **B2.2** · `tuyo` (modelo: `casos.servicios.priorizar`) · `apps/citas/servicios.py`: `priorizar(actor, cita_id, prioridad, justificacion="")` con P2 y P4; excepciones `CitaNoEncontrada` y `CitaNoGestionable`.
- [ ] **B2.3** · `apps/citas/servicios.py`: `citas_para_administracion(conjunto_id, orden="prioridad")` con P5 (`order_by(orden_por_prioridad(), "creada_en", "id")` o `("creada_en", "id")`).
- [ ] **B2.4** · `tuyo` (modelo: la vista de prioridad de casos) · `apps/citas/views.py`, `serializers.py` (`PriorizarCitaSerializer`; la salida de la bandeja gana `prioridad` y `justificacion_prioridad`) y `urls.py` (P3). `CitasDeAdministracionView` lee `orden` (400 si no es `prioridad` ni `antiguedad`).
- [ ] **B2.5** · `tests/aislamiento/test_intruso.py`: `"cita-prioridad"` en `ACCIONES`.
- [ ] **B2.6** · explicado · pruebas en `apps/citas/test_citas.py`: `test_hu23_una_cita_nace_normal`, `test_hu23_urgente_sin_justificacion_responde_400`, `test_hu23_priorizar_deja_auditoria_con_antes_y_despues`, `test_hu23_no_avisa_al_residente`, `test_hu23_la_bandeja_ordena_por_prioridad_y_luego_antiguedad`, `test_hu23_por_antiguedad_ignora_la_prioridad`, `test_hu23_el_residente_no_prioriza` (403), `test_hu23_una_cita_pasada_no_se_prioriza` (409), y `test_la_base_no_acepta_urgente_sin_justificacion` (`IntegrityError`). **Ninguna prueba existente de Camilo cambia de aserción.**

**Cierre de F2**

- **Verificación:** suite del back en verde y `makemigrations --check`.
- **Pregunta de jurado:** ¿por qué una cita lleva prioridad y una reserva no?
- **Commit sugerido:** `feat(citas): prioridad de las citas con historia y orden en la bandeja [HU-23]`

## F3 · La pestaña Citas

- [ ] **B3.1** · `Frontend/Admind_Front-End/cliente_api/citas.py`: `bandeja(request, orden=None)` y `priorizar(request, cita_id, prioridad, justificacion="")`.
- [ ] **B3.2** · explicado · `apps/triage/views.py` y su plantilla
  - **Qué:** la pestaña Citas pasa el `orden` (como Casos) y muestra el conmutador «Por prioridad / Por antigüedad»; `fila_de_cita` agrega la prioridad con su pastilla (Urgente y Alta en ámbar, Normal y Baja neutras: son estados, nunca el acento). En cada fila de una cita agendada, para quien tiene `solicitud.priorizar`, un `<details>` «Cambiar prioridad» con la lista de niveles y la justificación (obligatoria con Urgente; el error de la API se muestra en la fila).
- [ ] **B3.3** · vista `POST` en `apps/triage` (o en `apps/citas` del front) que llama a la API y vuelve a la pestaña con el mismo orden y filtros.
- [ ] **B3.4** · pruebas en `tests/test_triage.py`: la pastilla de prioridad sale; el conmutador manda `orden`; sin `solicitud.priorizar` no hay formulario; el error de justificación se muestra.

**Cierre de F3**

- **Commit sugerido:** `feat(triage): prioridad en la pestaña Citas del panel [HU-23]`

## F4 · Notas e historias

- [ ] **B4.1** · [triage](../../../05_Modulos/triage.md) y [citas](../../../05_Modulos/citas.md): la prioridad de las citas construida, la ruta y el orden. [historias](../../../08_Estado/historias.md): HU-23 construida; en HU-22, la pestaña Citas deja de estar «sin función».
- [ ] **B4.2** · [pendientes](../../../08_Estado/pendientes.md) §3: avisarle a Camilo de `citas/0003` y de `POST /citas/<id>/prioridad/`.

## Cierre del plan

Las dos suites, `makemigrations --check` y [actualizar_contexto](../../../09_Protocolos/actualizar_contexto.md).

## Lo que el agente no puede hacer

- `migrate` en `admind_db` y en el VPS. Avisarle a Camilo. La prueba manual.

## Guion de prueba manual

1. Tres residentes agendan citas en orden A, B y C. En la pestaña Citas salen A, B, C.
2. Secretaría pone C en Urgente sin justificación: el error lo pide. Con justificación: C sale primera.
3. «Por antigüedad»: vuelve el orden A, B, C.
4. En el registro de actividades ([V2-11](V2-11_Registro_De_Actividades_HU-38.md)), el cambio aparece con el antes y el después.

## Fuera de este plan

- La vista combinada de reservas, casos y citas de HU-22.
- Prioridad en reservas: no existe por diseño.
