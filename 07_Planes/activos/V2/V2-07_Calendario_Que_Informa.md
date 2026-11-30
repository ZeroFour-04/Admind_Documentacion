---
resumen: "El calendario de zonas comunes dice el estado de cada día antes de tocarlo: pasado, cerrado (con su motivo), fuera de la anticipación permitida, lleno o con N franjas libres. Una ruta nueva de la API calcula el mes con una sola consulta de ocupación."
titulo: "AdMind V2 — Plan del calendario que informa"
tipo: plan
modo: guiado
estado: activo
serie: V2
orden: 7
hu: [HU-11, HU-13]
fecha: 2026-11-30
para: "Opus construye F1 (API); Sonnet puede construir F2 (pantalla). Alejo decide y revisa"
modelo_sugerido: "Opus para F1, Sonnet para F2"
depende_de: [V2-02]
alcance: "Back: apps/reservas (servicio, vista, ruta), prueba del intruso. Front: cliente_api/reservas.py, apps/reservas (vista y calendario.html), static/css/reservas.css y pruebas"
punto_de_partida: "Backend main a27c37b (866 pruebas), Frontend main ee4a84f (558 pruebas). Verificado el 2026-11-30"
hallazgos: [M7]
---

# AdMind V2 — Plan del calendario que informa

> [!IMPORTANT]
> **Alejo:** llena la columna *Respuesta* de la sección 3. Para empezar: `Ejecuta el plan Documentacion/Admind_Documentacion/07_Planes/activos/V2/V2-07_Calendario_Que_Informa.md en modo construido.` Necesita [V2-02](V2-02_Arreglos_Visuales.md) hecho (los días pasados ya se ven).

## 1. Seguimiento

**Dónde voy:** sin empezar.

| Fase | Deja funcionando | Estado | Modo | Explicada de vuelta | Verificación | Commit | Fecha |
|---|---|---|---|---|---|---|---|
| F0 | Punto de partida confirmado | pendiente | — | — | | — | |
| F1 | `GET /reservas/calendario/` devuelve el estado de cada día del mes | pendiente | | | | | |
| F2 | El calendario pinta el estado y lo dice con texto | pendiente | | | | | |
| F3 | Notas al día | pendiente | | | | | |

### Desviaciones

Ninguna.

### Conceptos por repasar

Ninguno.

## 2. Instrucciones para el agente

### 2.1 Qué leer antes de empezar

1. [README de la serie V2](README.md).
2. Este plan completo.
3. [reservas](../../../05_Modulos/reservas.md): el estado vive en la solicitud, no en la franja; el calendario no se materializa en la base.
4. [motor_reglas](../../../05_Modulos/motor_reglas.md): anticipación mínima y máxima, días que no abre, una reserva al día.
5. `Backend/Admind_Backend/apps/reservas/README.md`, `apps/reglas/README.md`, `apps/areas/README.md`; `Frontend/Admind_Front-End/apps/reservas/README.md`.

### 2.2 Reglas propias de este plan

- **El calendario no decide.** Es una vista previa: la decisión sigue en `tomar_bloqueo()` y en el evaluador al enviar. Si el calendario dice «disponible» y al tomar la franja ya no lo está, gana la API.
- **Una sola consulta de ocupación por mes**, no una por día.
- No se guarda nada nuevo en la base.

## 3. Decisiones que toma Alejo

| ID | Decisión | Opciones | Recomendada | Respuesta |
|---|---|---|---|---|
| D1 | Qué días se pueden tocar | a) Los disponibles y los llenos (en un día lleno se ven las franjas y, con [V2-10](V2-10_Oportunidades_Y_Campana_HU-19_HU-18.md), se pide el aviso) b) Solo los disponibles | a | |
| D2 | Qué dice un día disponible | a) Cuántas franjas libres tiene («3 libres») b) Solo «Disponible» | a | |
| D3 | La agenda de citas | a) Queda como está en este plan b) Recibe el mismo tratamiento (más trabajo: su API es otra) | a | |

## 4. Decisiones menores que el plan ya fija

| ID | Decisión |
|---|---|
| P1 | Estados, en este orden de prioridad: `pasado`, `cerrado`, `fuera_de_rango`, `lleno`, `disponible` |
| P2 | `cerrado` cubre el área inactiva o en mantenimiento y los días de la regla *días que no abre*; trae `motivo` |
| P3 | `fuera_de_rango` es un día más allá de la anticipación máxima vigente del conjunto; trae `abre_el` (la fecha desde la que se podrá pedir) |
| P4 | `libres` cuenta las franjas del día sin solicitud bloqueante y que todavía se pueden pedir con la anticipación mínima. Con *una reserva al día* y el día ya tomado, el día es `lleno` |
| P5 | Un área con ingreso responde 409, como `POST /reservas/solicitudes/` |
| P6 | En pantalla, cada día que no es pasado lleva debajo del número un texto corto («3 libres», «Lleno», «Cerrado», «Aún no»), y su `aria-label` lo dice completo («martes 2 de diciembre, 3 franjas libres») |
| P7 | Si quedan cero días disponibles en el mes, debajo del calendario: «No quedan días este mes» con un enlace al mes siguiente |

## 5. Punto de partida verificado

- `Backend/Admind_Backend/apps/reservas/servicios.py`: `franjas(persona, area, fecha)` arma el estado de las franjas de **un** día (expira lo vencido, consulta las bloqueantes del día y mira *una reserva al día*); `inicio_de(fecha, hora)` da el momento local; `BLOQUEANTES` viene de `models.py`.
- `apps/areas/servicios.py:117`: `franjas_del_dia(area, fecha)` calcula los bloques del día desde el horario del área.
- `apps/reglas/servicios.py:56`: `reglas_vigentes(area, fecha)`. `apps/reglas/evaluador.py`: `anticipacion_minima` (parámetro `horas`), `anticipacion_maxima` (parámetro `dias`) y `dias_que_no_abre`, que usa `motivos_del_dia(fecha, renglones)`.
- `apps/reservas/views.py:53`: `FranjasView` exige `reserva.solicitar` o `reserva.ver_todas`; su ruta `franjas` está en `DETALLES` de `tests/aislamiento/test_intruso.py` con `franjas_de_area_ajena`.
- Front: `apps/reservas/templates/reservas/calendario.html:108-136` pinta la tabla del mes desde `semanas` (lista de semanas con `date`); los días son enlaces `?area=…&mes=…&dia=…`. `cliente_api/reservas.py:7` `franjas(request, area_id, fecha)`.

## 6. Mapa de la funcionalidad

`reservas:calendario?area=X&mes=2026-12` → `cliente_api.reservas.calendario(request, X, "2026-12")` → `GET /reservas/calendario/?area=X&mes=2026-12` → `servicios.calendario(area, primer_dia)`: una consulta de solicitudes bloqueantes del mes, una de reglas vigentes, y por cada día `estado_del_dia(...)` (función pura) → `{"dias": [{"fecha", "estado", "libres", "motivo", "abre_el"}]}` → la plantilla pinta clase, texto corto y `aria-label`.

## F0 · Confirmar el punto de partida

- [ ] **B0.1** · Las dos suites. Rama `v2/07-calendario` en los dos repos.

## F1 · El mes en la API

**Deja funcionando:** `GET /reservas/calendario/?area=…&mes=AAAA-MM` responde los días del mes con su estado.

**Concepto de la fase:** separar el cálculo (función pura, fácil de probar) de la consulta (una por mes).

- [ ] **B1.1** · explicado · `apps/reservas/servicios.py`, función pura
  - **Forma:**
    ```python
    def estado_del_dia(fecha, ahora, bloques, ocupadas, reglas):
        """El estado de un día del calendario (V2-07). Pura: no toca la base.

        `bloques`: [(inicio, fin)] de `franjas_del_dia`. `ocupadas`: horas de inicio con solicitud
        bloqueante ese día, y si alguna ya está enviada o decidida. `reglas`: lo que importa de las
        reglas vigentes (anticipación mínima en horas, máxima en días, renglones de días que no
        abre, si hay «una reserva al día»).
        Devuelve {"estado", "libres", "motivo", "abre_el"}.
        """
    ```
    Sigue el orden de P1 a P4. Reutiliza `motivos_del_dia` del evaluador de reglas (importarlo está permitido: `reservas` ya usa `reglas`).
- [ ] **B1.2** · explicado · `apps/reservas/servicios.py`, la consulta
  - **Forma:** `def calendario(area, primer_dia, ahora=None):` llama `expirar_vencidas()`; si el área es de ingreso, `raise AreaSinReserva()`; si está inactiva o en mantenimiento, todos los días futuros son `cerrado` con ese motivo; si no, **una** consulta `Solicitud.objects.filter(area=area, fecha__range=(primer_dia, ultimo_dia), estado__in=BLOQUEANTES).values_list("fecha", "hora_inicio", "estado")` agrupada por fecha en Python, y una lectura de `reglas_vigentes(area, hoy)` convertida al `dict` que espera `estado_del_dia`.
- [ ] **B1.3** · `tuyo` (modelo: `FranjasView`) · `apps/reservas/views.py` y `urls.py`
  - **Qué:** `CalendarioView(VistaDeConjunto)` con `GET`, el mismo permiso que `FranjasView`, un serializer de consulta con `area` (UUID) y `mes` (`AAAA-MM`, 400 si no sirve), el área buscada por el manager (otro conjunto da 404) y `AreaSinReserva` → 409. Ruta `calendario/` con nombre `reservas-calendario`.
- [ ] **B1.4** · explicado · `tests/aislamiento/test_intruso.py`: `"reservas-calendario"` en `DETALLES`, con un ayudante como `franjas_de_area_ajena` que pide el calendario de un área del otro conjunto y espera 404.
- [ ] **B1.5** · explicado · pruebas en `apps/reservas/tests.py`
  - De la función pura, una por estado: pasado; cerrado por mantenimiento y por *días que no abre* (con su motivo); fuera de rango con `abre_el`; lleno porque todas las franjas están tomadas; lleno por *una reserva al día*; disponible con `libres == 2`; la anticipación mínima resta franjas de hoy.
  - De la ruta: 200 con 31 días para diciembre; 400 con `mes=2026-13`; 409 con un área con ingreso; 403 sin permiso; `django_assert_max_num_queries(6)` para todo el mes.

**Cierre de F1**

- **Verificación:** suite del back en verde, incluida la del intruso.
- **Explicar de vuelta:** «desde que el residente elige el salón hasta que la API sabe que el sábado está lleno».
- **Pregunta de jurado:** si el calendario dice «disponible» y al tocar la franja ya no lo está, ¿qué pasa y por qué está bien?
- **Commit sugerido:** `feat(reservas): estado de cada día del mes para el calendario [HU-11]`

## F2 · El calendario en pantalla

**Deja funcionando:** con un área elegida, cada día dice su estado con texto y color; sin área, el calendario es el de [V2-02](V2-02_Arreglos_Visuales.md).

- [ ] **B2.1** · `Frontend/Admind_Front-End/cliente_api/reservas.py`: `calendario(request, area_id, mes)`.
- [ ] **B2.2** · explicado · `apps/reservas/views.py`, vista del calendario
  - **Qué:** con un área de reserva elegida, pedir el calendario del mes mostrado y pasar a la plantilla un `dict` `fecha → día`. Si la API falla, se pinta el calendario sin estados y un aviso «No pudimos consultar la disponibilidad del mes; elige un día para ver sus franjas».
- [ ] **B2.3** · explicado · `apps/reservas/templates/reservas/calendario.html:121-131`
  - **Qué:** cada día futuro lleva la clase de su estado (`calendario__dia--cerrado`, `--fuera`, `--lleno`, `--disponible`), el texto corto de P6 en `<span class="calendario__marca">` y el `aria-label` completo. Con D1 a, enlace solo en `disponible` y `lleno`; los demás son `<span>`. Debajo, P7.
- [ ] **B2.4** · `static/css/reservas.css`: los cuatro modificadores con colores de **estado** (los de las pastillas: `ok` para disponible, `neutro` para lleno, fuera y cerrado), nunca el acento ([sistema_visual](../../../04_Diseno/sistema_visual.md) 6.1). Bajo 480 px, `.calendario__marca` en `--tipo-meta` y con salto de línea permitido.
- [ ] **B2.5** · pruebas en `tests/test_reservas.py`: con la API simulada, un día de cada estado pinta su clase, su texto y su `aria-label`; los días cerrados no son enlaces; con la API caída se ve el aviso y los días futuros siguen enlazados; P7 aparece cuando no queda ningún día disponible.

**Cierre de F2**

- **Verificación:** suite del front en verde; a mano, a 1366 px y a 390 px.
- **Commit sugerido:** `feat(reservas): el calendario muestra el estado de cada día [HU-11]`

## F3 · Notas

- [ ] **B3.1** · [reservas](../../../05_Modulos/reservas.md): la ruta nueva, que el calendario es vista previa y que decide `tomar_bloqueo()`. [frontend](../../../02_Arquitectura/frontend.md): la fila de Zonas comunes.

## Cierre del plan

Las dos suites y [actualizar_contexto](../../../09_Protocolos/actualizar_contexto.md).

## Lo que el agente no puede hacer

- La prueba manual con reglas reales del conjunto.

## Guion de prueba manual

1. Con una regla de anticipación máxima de 30 días, el mes siguiente muestra «Aún no» desde el día 31 en adelante.
2. Con *días que no abre* el lunes, cada lunes dice «Cerrado» y al pasar el puntero se lee el motivo.
3. Tomar las cuatro franjas de un sábado con cuatro residentes: el sábado dice «Lleno»; al liberar una, «1 libre».
4. El último día del mes, el calendario dice «No quedan días este mes» con el enlace al siguiente.

## Fuera de este plan

- La agenda de citas (D3 a).
- Fechas de alta demanda (PB-24).
