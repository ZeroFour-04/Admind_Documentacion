---
resumen: "Construye HU-20: el Superusuario anula, con motivo, un registro equivocado (anuncio, visita de portería, ingreso a zona o vínculo de vivienda). La fila se queda, tachada y consultable; deja de contar donde contaba y todo queda en la auditoría."
titulo: "AdMind V2 — Plan de anulación de registros (HU-20)"
tipo: plan
modo: guiado
estado: activo
serie: V2
orden: 12
hu: [HU-20]
fecha: 2026-11-30
para: "Opus construye; Alejo decide y revisa"
modelo_sugerido: "Opus"
depende_de: [V2-05]
alcance: "Back: apps/comun (campos y ayudante comunes), apps/anuncios, apps/visitantes, apps/ingresos y apps/unidades (modelo, migración, servicio, vista y ruta de anulación en cada una), prueba del intruso. Front: un parcial de anulación y las pantallas de esos cuatro módulos"
punto_de_partida: "Backend main a27c37b (866 pruebas), Frontend main ee4a84f (558 pruebas). Con V2-05 hecho, visitantes/0004 es la última migración de su app. Verificado el 2026-11-30"
---

# AdMind V2 — Plan de anulación de registros (HU-20)

> [!IMPORTANT]
> **Alejo:** llena la columna *Respuesta* de la sección 3. Para empezar: `Ejecuta el plan Documentacion/Admind_Documentacion/07_Planes/activos/V2/V2-12_Anulacion_HU-20.md en modo construido.` Cada tipo de registro es una fase independiente: si D1 deja fuera alguno, su fase se salta. Toca `visitantes` (de Camilo) y la función SQL del aforo: **avísale antes de fundirlo**.

## 1. Seguimiento

**Dónde voy:** sin empezar.

| Fase | Deja funcionando | Estado | Modo | Explicada de vuelta | Verificación | Commit | Fecha |
|---|---|---|---|---|---|---|---|
| F0 | Punto de partida confirmado | pendiente | — | — | | — | |
| F1 | Campos y ayudante comunes de anulación | pendiente | | | | | |
| F2 | Anular un anuncio | pendiente | | | | | |
| F3 | Anular una visita de portería | pendiente | | | | | |
| F4 | Anular un ingreso a zona | pendiente | | | | | |
| F5 | Anular un vínculo de vivienda | pendiente | | | | | |
| F6 | Pantallas: botón, confirmación y tachado | pendiente | | | | | |
| F7 | Notas e historia al día | pendiente | | | | | |

### Desviaciones

Ninguna.

### Conceptos por repasar

Ninguno.

## 2. Instrucciones para el agente

### 2.1 Qué leer antes de empezar

1. [README de la serie V2](README.md).
2. Este plan completo.
3. [eliminacion](../../../03_Reglas/eliminacion.md): *La anulación no es borrado* (la fila permanece, tachada y consultable) y [cerradas](../../../06_Decisiones/cerradas.md), decisión 16.
4. [infracciones](../../../05_Modulos/infracciones.md): la anulación que ya existe, que es el modelo de este plan.
5. [triage](../../../05_Modulos/triage.md) (anuncios), [parqueaderos](../../../05_Modulos/parqueaderos.md) (visitas), [ingresos](../../../05_Modulos/ingresos.md) y [unidades](../../../05_Modulos/unidades.md) (vínculos).
6. Los `README.md` de esas cuatro apps en los dos repos y el de `apps/comun/`.

### 2.2 Reglas propias de este plan

- **Anular no borra ni edita** el registro: solo lo marca. Una fila anulada ya no se puede editar ni volver a anular (409).
- **La infracción no cambia:** conserva su anulación propia con `infraccion.anular`.
- Cada consulta que **cuenta** o **decide** (aforo, parqueadero ocupado, quién reside, a quién se avisa, el tablón del residente) deja fuera lo anulado. Cada consulta que **muestra historial** lo incluye, tachado.

## 3. Decisiones que toma Alejo

| ID | Decisión | Opciones | Recomendada | Respuesta |
|---|---|---|---|---|
| D1 | Qué se puede anular | a) Anuncios, visitas de portería, ingresos a zonas y vínculos de vivienda b) Solo anuncios y visitas c) Otra lista | a | |
| D2 | Quién anula | a) Solo el Superusuario, con `registro.anular` (ya está en el catálogo, de plataforma y sensible) b) También Administración (cambia el catálogo) | a | |
| D3 | Al anular un anuncio | a) Se avisa a quienes lo recibieron, con el motivo b) No se avisa | a | |
| D4 | Hasta cuándo se anula | a) Sin límite: la auditoría registra cuándo y por qué b) Solo dentro de 30 días | a | |

## 4. Decisiones menores que el plan ya fija

| ID | Decisión |
|---|---|
| P1 | Los mismos cuatro campos de la infracción: `anulado`, `anulacion_motivo`, `anulado_por` y `anulado_en`, con un `CHECK` `<tabla>_anulacion_completa` como `infraccion_anulacion_completa` |
| P2 | Un modelo abstracto `Anulable` y una función `marcar_anulado(registro, actor, motivo)` en `apps/comun/anulacion.py`; cada app hace su servicio `anular()` con su auditoría y sus efectos |
| P3 | Ruta en cada recurso: `POST /<recurso>/<id>/anulacion/` con `{"motivo"}` (como infracciones); 404, 409 si ya está anulado, 400 sin motivo, 403 sin `registro.anular` |
| P4 | Auditoría: `<entidad>.anular` con el antes, el motivo y `via_superusuario=True` |
| P5 | Efectos: un **anuncio** anulado sale del tablón del residente y gestión lo ve tachado; una **visita** anulada deja de ocupar su parqueadero y sale de «Adentro ahora»; un **ingreso** anulado deja de contar en el aforo; un **vínculo** anulado deja de dar derecho a reservar y de recibir avisos, y en el detalle de la vivienda se ve tachado |
| P6 | En pantalla, lo anulado lleva la pastilla neutra «Anulado» y su motivo; el texto principal, tachado. Ningún estado solo con color |

## 5. Punto de partida verificado

- `Backend/Admind_Backend/apps/infracciones/models.py:31-50` (campos y `CHECK`), `apps/infracciones/servicios.py:151` (`anular()` con `select_for_update` y auditoría), `apps/infracciones/views.py:84` (`AnulacionView` con `exigir_permiso(request, "infraccion.anular")` y 409 si ya está anulada).
- `apps/permisos/catalogo.py`: `registro.anular` está en `PERMISOS_DE_PLATAFORMA` (solo Superusuario) y en `PERMISOS_SENSIBLES`; ninguna vista lo exige hoy.
- Anuncios: `apps/anuncios/servicios.py:123` `tablon(persona, conjunto_id)`, `:109` `editar(...)`, `:100` `destinatarios(anuncio)`. Hoy los anuncios no se eliminan ([pendientes](../../../08_Estado/pendientes.md) §5, «¿Los anuncios se pueden eliminar?»).
- Visitas: `apps/visitantes/models.py:35-38`, índice único parcial del parqueadero con `condition=Q(hora_salida__isnull=True, parqueadero__isnull=False)`; `visitantes_para()` en `servicios.py:55`.
- Ingresos: `apps/ingresos/migrations/0002_funcion_aforo_actual.py` crea `fn_aforo_actual(p_conjunto, p_area)`; `apps/ingresos/servicios.py` (`ocupacion`, `adentro`, `historial`) y su evaluador.
- Vínculos: `apps/unidades/models.py:76` `VinculoQuerySet.vigentes()`; `apps/unidades/servicios.py` `destinatarios()`, `unidades_para_solicitar()` y `cerrar_vinculo()`.
- La infracción tiene además `trg_infraccion_anulada_inmutable` en la base (`apps/infracciones/migrations/0003_…`).

## 6. Mapa de la funcionalidad

Superusuario en el detalle o la lista de un registro → «Anular» → motivo y confirmación del contenido → `POST /<recurso>/<id>/anulacion/` → `exigir_permiso("registro.anular")` → `<app>.servicios.anular(actor, id, motivo)` → `select_for_update`, `marcar_anulado()` (P2), efectos (P5), auditoría (P4) → la lista lo muestra tachado.

## F0 · Confirmar el punto de partida

- [ ] **B0.1** · Las dos suites y `makemigrations --check`. Rama `v2/12-anulacion` en los dos repos.

## F1 · Lo común

**Deja funcionando:** `apps/comun/anulacion.py` probado sin apps de negocio.

- [ ] **B1.1** · explicado · `Backend/Admind_Backend/apps/comun/anulacion.py`
  - **Forma:**
    ```python
    """Anulación de un registro equivocado (HU-20, maestro §5.11): la fila se queda, marcada. No importa apps de negocio."""
    class YaAnulado(Exception):
        """El registro ya estaba anulado (409)."""


    class Anulable(models.Model):
        anulado = models.BooleanField(default=False)
        anulacion_motivo = models.TextField(blank=True, default="")
        anulado_por = models.ForeignKey("personas.Persona", on_delete=models.PROTECT, null=True, blank=True, related_name="+")
        anulado_en = models.DateTimeField(null=True, blank=True)

        class Meta:
            abstract = True


    def restriccion_de_anulacion(nombre):
        """El CHECK que exige motivo, quién y cuándo en toda fila anulada."""
        return models.CheckConstraint(
            condition=Q(anulado=False) | (~Q(anulacion_motivo="") & Q(anulado_por__isnull=False) & Q(anulado_en__isnull=False)),
            name=nombre,
        )


    def marcar_anulado(registro, actor, motivo):
        if registro.anulado:
            raise YaAnulado()
        registro.anulado, registro.anulacion_motivo = True, motivo.strip()
        registro.anulado_por, registro.anulado_en = actor, timezone.now()
        registro.save(update_fields=["anulado", "anulacion_motivo", "anulado_por", "anulado_en"])
    ```
    `personas.Persona` va como texto: no es importar la app.
- [ ] **B1.2** · pruebas de `marcar_anulado` en `apps/comun/` con un modelo de prueba de `tests/aislamiento` (o con anuncios en F2, si no hay modelo de prueba que sirva).

**Cierre de F1**

- **Commit sugerido:** `feat(comun): campos y ayudante comunes de anulación [HU-20]`

## F2 · Anuncios

**Deja funcionando:** el Superusuario anula un anuncio; el residente ya no lo ve; gestión lo ve tachado; con D3 a, a quienes lo recibieron les llega «Se anuló el anuncio "…": motivo».

- [ ] **B2.1** · explicado · `apps/anuncios/models.py` (hereda `Anulable`, agrega `restriccion_de_anulacion("anuncio_anulacion_completa")` repitiendo `*ModeloDeConjunto.Meta.constraints`) y la migración `anuncios/0003_anulacion`.
- [ ] **B2.2** · explicado · `apps/anuncios/servicios.py`
  - **Qué:** `anular(actor, anuncio_id, motivo)` con `select_for_update`, `marcar_anulado`, auditoría `anuncio.anular` (P4) y, con D3 a, `notificar(Aviso(...), destinatarios(anuncio))` con una `referencia` distinta de la del anuncio (para que el canal no lo trate como repetido). `tablon()` excluye los anulados para quien no ve todo el tablón; `editar()` rechaza un anulado (409).
- [ ] **B2.3** · `tuyo` (modelo: `AnulacionView` de infracciones) · vista, serializer y ruta `<uuid:anuncio_id>/anulacion/` (`anuncio-anulacion`); entrada en `ACCIONES` de la prueba del intruso.
- [ ] **B2.4** · pruebas: `test_hu20_el_superusuario_anula_un_anuncio_con_motivo`, `test_hu20_administracion_no_anula` (403), `test_hu20_el_residente_ya_no_ve_el_anuncio_anulado`, `test_hu20_gestion_lo_ve_marcado`, `test_hu20_un_anuncio_anulado_no_se_edita` (409), `test_hu20_anular_dos_veces_responde_409`, `test_hu20_avisa_a_quienes_lo_recibieron` (D3 a).

**Cierre de F2**

- **Commit sugerido:** `feat(anuncios): anular un anuncio equivocado [HU-20]`

## F3 · Visitas de portería

**Deja funcionando:** una visita anulada deja libre su parqueadero y sale de «Adentro ahora»; el historial la muestra tachada.

- [ ] **B3.1** · explicado · `apps/visitantes/models.py` y la migración `visitantes/0005_anulacion`
  - **Qué:** heredar `Anulable` y su restricción; el índice único parcial del parqueadero pasa a `condition=Q(hora_salida__isnull=True, parqueadero__isnull=False, anulado=False)` (en la migración: quitar y volver a crear la restricción).
  - **Concepto:** el puesto ocupado lo da la visita sin salida; una anulada no puede seguir ocupándolo.
- [ ] **B3.2** · `tuyo` (modelo: F2) · `apps/visitantes/servicios.py`: `anular()`; `visitantes_para()` y la consulta de parqueaderos libres excluyen los anulados de lo que cuenta («adentro», «libre»), y el historial los incluye. Vista, ruta `<uuid:visitante_id>/anulacion/` (`visitante-anulacion`) y su entrada en `ACCIONES`.
- [ ] **B3.3** · pruebas: anular libera el parqueadero (otra visita puede ocuparlo); no aparece en «adentro»; aparece en el historial con `anulado`; registrar la salida de una anulada da 409. **Ninguna prueba existente de Camilo cambia de aserción.**

**Cierre de F3**

- **Commit sugerido:** `feat(visitantes): anular una visita registrada por error [HU-20]`

## F4 · Ingresos a zonas

**Deja funcionando:** un ingreso anulado deja de contar en el aforo.

- [ ] **B4.1** · explicado · `apps/ingresos/models.py` (`Anulable` y restricción) y dos migraciones: `ingresos/0003_anulacion` (los campos) y `ingresos/0004_aforo_sin_anulados`, un `RunSQL` con `CREATE OR REPLACE FUNCTION fn_aforo_actual(...)` igual a la de `0002` más `AND NOT i.anulado` (o el alias que use) en el conteo, y su `reverse_sql` con la versión anterior.
- [ ] **B4.2** · `tuyo` (modelo: F2) · `apps/ingresos/servicios.py`: `anular()`; `ocupacion()`, `adentro()`, `dar_salida_a_vencidos()` y el evaluador excluyen los anulados; `historial()` los incluye. Vista, ruta `<uuid:ingreso_id>/anulacion/` (`ingreso-anulacion`) y su entrada en `ACCIONES`.
- [ ] **B4.3** · pruebas: con aforo 2 y dos personas adentro, anular un ingreso deja entrar a una tercera; `fn_aforo_actual` no cuenta el anulado (prueba en `tests/esquema/test_procedimientos.py`, junto a las de la función).

**Cierre de F4**

- **Commit sugerido:** `feat(ingresos): anular un ingreso registrado por error [HU-20]`

## F5 · Vínculos de vivienda

**Deja funcionando:** un vínculo anulado no da derecho a reservar ni recibe avisos, y en el detalle de la vivienda se ve tachado (distinto de un vínculo cerrado, que sí existió).

- [ ] **B5.1** · explicado · `apps/unidades/models.py` (`VinculoUnidad` hereda `Anulable`) y la migración `unidades/0003_anulacion`. `VinculoQuerySet.vigentes()` agrega `anulado=False`.
- [ ] **B5.2** · `tuyo` (modelo: F2) · `apps/unidades/servicios.py`: `anular()`; `detalle_de_unidad()` incluye los anulados marcados. Vista, ruta `<uuid:unidad_id>/vinculos/<uuid:vinculo_id>/anulacion/` (`vinculo-anulacion`) y su entrada en `ACCIONES`.
- [ ] **B5.3** · pruebas: tras anular el único vínculo con `reside`, el residente no puede tomar un bloqueo (`SinUnidadParaSolicitar`); un anuncio a la vivienda no le llega; `cerrar_vinculo()` sobre uno anulado da 409.

**Cierre de F5**

- **Commit sugerido:** `feat(unidades): anular un vínculo registrado por error [HU-20]`

## F6 · Las pantallas

**Deja funcionando:** el Superusuario ve «Anular» en las cuatro pantallas; cualquiera con acceso ve lo anulado tachado y con su motivo.

- [ ] **B6.1** · explicado · `Frontend/Admind_Front-End/templates/componentes/_anulacion.html` (parcial): `<details class="confirmar-accion">` con «Anular», el texto que repite lo que se anula («Vas a anular el anuncio "Corte de agua el sábado", publicado el martes 2 de diciembre»), el motivo obligatorio y «Anular registro» (`am-btn--peligro`). Se incluye con `with accion=… resumen=…`. Solo se muestra con `registro.anular` en la sesión.
- [ ] **B6.2** · `static/css/estructura.css`: `.am-anulado{text-decoration:line-through;color:var(--texto-suave)}` para el texto principal; la pastilla «Anulado» usa `am-pastilla--neutro` (o el nombre que tenga la neutra en `design-system/tokens/componentes.css`).
- [ ] **B6.3** · `tuyo` (modelo: B6.1) · `cliente_api/` (`anular` en `anuncios.py`, `visitantes.py`, `ingresos.py` y `unidades.py`), una vista `POST` por módulo y el parcial en: el tablón de anuncios, el historial y «Adentro ahora» de visitantes, el historial de ingresos y el detalle de la vivienda.
- [ ] **B6.4** · pruebas del front: el botón sale solo con `registro.anular`; el motivo vacío muestra el error de la API; lo anulado sale tachado con la pastilla y el motivo.

**Cierre de F6**

- **Commit sugerido:** `feat(pantallas): anular registros desde cada módulo [HU-20]`

## F7 · Notas e historia

- [ ] **B7.1** · [eliminacion](../../../03_Reglas/eliminacion.md) (la anulación construida, qué se anula y qué cuenta), las notas de módulo de los cuatro tipos, [historias](../../../08_Estado/historias.md) (HU-20 construida) y [construccion](../../../06_Decisiones/construccion.md) (D1 a D4).
- [ ] **B7.2** · [pendientes](../../../08_Estado/pendientes.md): cerrar «¿Los anuncios se pueden eliminar?» con la respuesta (se anulan) y avisarle a Camilo de `visitantes/0005`.

## Cierre del plan

Las dos suites, `makemigrations --check` y [actualizar_contexto](../../../09_Protocolos/actualizar_contexto.md).

## Lo que el agente no puede hacer

- `migrate` en `admind_db` y en el VPS (con respaldo antes: hay migraciones que cambian una restricción y una función).
- Avisarle a Camilo. La prueba manual de quien no programó.

## Guion de prueba manual

1. Como Superusuario, anular un anuncio con motivo: el residente ya no lo ve y le llega el aviso (D3 a); Administración lo ve tachado.
2. Vigilancia registra una visita en el parqueadero V-01 a la vivienda equivocada; el Superusuario la anula: V-01 queda libre y la visita sale de «Adentro ahora».
3. Con el gimnasio lleno, anular un ingreso: entra una persona más.
4. Anular el vínculo de un residente registrado en la vivienda equivocada: ya no puede reservar.
5. Como Administración, el botón «Anular» no aparece.

## Fuera de este plan

- Anular reservas, casos, pagos o decisiones: tienen su propia salida (cancelar, rechazar, desmarcar).
- Revertir una anulación.
