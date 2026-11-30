---
resumen: "Pagina los ocho listados de la API que crecen sin fin (visitantes, ingresos, casos, bandeja de reservas, solicitudes por área, infracciones, notificaciones y anuncios) con un paginador común, agrega los controles de página en el front y convierte las tablas en tarjetas en el celular."
titulo: "AdMind V2 — Plan de listados paginados y tablas en el celular"
tipo: plan
modo: guiado
estado: activo
serie: V2
orden: 4
hu: []
fecha: 2026-11-30
para: "Opus construye F1 y F2 (cambio de contrato en dos repos); Sonnet puede hacer F3. Alejo decide y revisa"
modelo_sugerido: "Opus para F1 y F2, Sonnet para F3"
depende_de: [V2-02]
alcance: "Back: apps/comun/paginacion.py (nuevo), las vistas de los ocho listados, prueba del intruso. Front: cliente_api de esos listados, sus vistas y plantillas, un parcial de paginación, CSS de tablas apilables y pruebas"
punto_de_partida: "Backend main a27c37b (866 pruebas), Frontend main ee4a84f (558 pruebas). Verificado el 2026-11-30"
hallazgos: [M1]
---

# AdMind V2 — Plan de listados paginados y tablas en el celular

> [!IMPORTANT]
> **Alejo:** llena la columna *Respuesta* de la sección 3. Para empezar: `Ejecuta el plan Documentacion/Admind_Documentacion/07_Planes/activos/V2/V2-04_Listados_Paginados.md en modo construido.` Cambia el JSON de ocho rutas, dos de ellas de Camilo (`visitantes` y `casos`): **avísale antes de fundirlo**. F1 y F2 van juntas al mismo PR en cada repo: el front de `main` no entiende la respuesta nueva.

## 1. Seguimiento

**Dónde voy:** sin empezar.

| Fase | Deja funcionando | Estado | Modo | Explicada de vuelta | Verificación | Commit | Fecha |
|---|---|---|---|---|---|---|---|
| F0 | Punto de partida confirmado | pendiente | — | — | | — | |
| F1 | Las ocho rutas responden por páginas | pendiente | | | | | |
| F2 | Las pantallas muestran «Página N de M» y navegan | pendiente | | | | | |
| F3 | Las tablas se leen como tarjetas bajo 640 px | pendiente | | | | | |
| F4 | Notas y aviso a Camilo | pendiente | | | | | |

### Desviaciones

Ninguna.

### Conceptos por repasar

Ninguno.

## 2. Instrucciones para el agente

### 2.1 Qué leer antes de empezar

1. [README de la serie V2](README.md).
2. Este plan completo.
3. [capas](../../../03_Reglas/capas.md) (qué código HTTP usar) y [aislamiento](../../../03_Reglas/aislamiento.md) (la prueba del intruso).
4. [reglas_frontend](../../../03_Reglas/reglas_frontend.md) (el inventario de componentes es cerrado).
5. Los `README.md` de `apps/comun/` y de cada app que se toca, en los dos repos.

### 2.2 Reglas propias de este plan

- **El orden no cambia.** Cada listado conserva el orden de hoy; paginar solo corta. Toda consulta que se pagina tiene `order_by` con un desempate único (el `id`), para que una fila no salte entre páginas.
- **Los filtros de hoy siguen funcionando** y se combinan con `pagina`.
- `apps/comun` no importa apps de negocio: el paginador es genérico.

## 3. Decisiones que toma Alejo

| ID | Decisión | Opciones | Recomendada | Respuesta |
|---|---|---|---|---|
| D1 | Forma de la respuesta | a) Siempre un sobre: `{"resultados": […], "pagina": 1, "paginas": 7, "total": 160}` con `?pagina=N`. Un solo comportamiento; se actualizan los consumidores y sus pruebas b) El sobre solo si llega `?pagina=`; sin él, la lista de hoy cortada en 200. Nada se rompe, pero quedan dos comportamientos | a | |
| D2 | Cuántas filas por página | a) 25 b) 50 c) Que la pida el front con `por_pagina`, hasta 100 | a | |
| D3 | La paginación en pantalla | a) Un parcial `componentes/paginacion.html` como pie del componente Tabla (no es un componente nuevo) b) Un componente nuevo del inventario (decisión de equipo, [reglas_frontend](../../../03_Reglas/reglas_frontend.md)) | a | |
| D4 | Qué tablas pasan a tarjetas en el celular | a) Las de visitantes, ingresos, las dos pestañas del panel de solicitudes, pagos, infracciones, parqueaderos y unidades b) Solo las de portería (visitantes e ingresos) | a | |

## 4. Decisiones menores que el plan ya fija

| ID | Decisión |
|---|---|
| P1 | Las ocho rutas: `visitantes`, `ingresos` (el historial), `casos`, `solicitudes-bandeja`, `solicitudes-area`, `infracciones`, `notificaciones` y `anuncios`. Usuarios, unidades, pagos, parqueaderos, áreas y reglas no se paginan: su tamaño lo pone el conjunto, no el tiempo |
| P2 | `pagina` que no es un entero positivo o que pasa del final responde 400 con `{"pagina": ["Esa página no existe."]}` |
| P3 | Notificaciones deja de cortar en 100 (`LIMITE_DE_LA_BANDEJA`): la paginación lo reemplaza |
| P4 | El parcial de paginación conserva los demás parámetros de la URL (filtros, pestaña) |
| P5 | Las tablas apilables son un modificador, `am-tabla--apilable`, con `data-etiqueta` en cada `<td>`. El encabezado se oculta a la vista, no al lector de pantalla |

## 5. Punto de partida verificado

- `config/settings.py`: `REST_FRAMEWORK` sin `DEFAULT_PAGINATION_CLASS`.
- Rutas y servicios: `apps/visitantes/servicios.py:55` (`visitantes_para`), `apps/ingresos/servicios.py:259` (`historial`), `apps/casos/servicios.py:80` y `:85` (`casos_de`, `casos_para_bandeja`), `apps/reservas/servicios.py` (`solicitudes_para_bandeja`, `solicitudes_para_area`), `apps/infracciones/servicios.py`, `apps/notificaciones/servicios.py:4` (`LIMITE_DE_LA_BANDEJA = 100`) y `apps/anuncios/servicios.py:123` (`tablon`).
- Consumidores en el front: `apps/visitantes/views.py:64`, `apps/ingresos/views.py:55`, `apps/casos/views.py:49`, `apps/triage/views.py:225` y `:250` (casos) y la pestaña de reservas (función `pedir_filas`), `apps/infracciones/views.py:50`, `apps/notificaciones/views.py:12`, `apps/anuncios/views.py:37` y la pantalla de solicitudes del área en `apps/reservas/views.py`. Las funciones de `cliente_api/` devuelven listas.
- `tests/aislamiento/test_intruso.py:863`: los ayudantes de `LISTADOS` leen la respuesta como lista.

## 6. Mapa de la funcionalidad

Petición: `GET /visitantes/?pagina=2` → vista → servicio (mismo de hoy, ya filtrado y ordenado) → `comun.paginacion.respuesta_paginada()` → `{"resultados": [...25], "pagina": 2, "paginas": 7, "total": 160}`. En el front: `cliente_api.visitantes.listar(request, pagina=2)` → la vista pasa `resultados` a la tabla y el resto a `componentes/paginacion.html`.

## F0 · Confirmar el punto de partida

- [ ] **B0.1** · Las dos suites. Rama `v2/04-listados-paginados` en los dos repos.

## F1 · El paginador de la API

**Deja funcionando:** las ocho rutas de P1 responden con el sobre de D1; `pagina` inválida da 400.

**Concepto de la fase:** paginar en la base (con `LIMIT` y `OFFSET`) y no en Python: solo viajan las 25 filas de la página.

- [ ] **B1.1** · explicado · `Backend/Admind_Backend/apps/comun/paginacion.py` (nuevo)
  - **Forma:**
    ```python
    """Paginación común de los listados que crecen con el tiempo (V2-04). Genérica: no conoce apps de negocio."""
    from django.core.paginator import EmptyPage, Paginator
    from rest_framework.exceptions import ValidationError
    from rest_framework.response import Response

    POR_PAGINA = 25
    MENSAJE = "Esa página no existe."


    def numero_de_pagina(request):
        texto = request.query_params.get("pagina", "1")
        if not texto.isdigit() or int(texto) < 1:
            raise ValidationError({"pagina": [MENSAJE]})
        return int(texto)


    def respuesta_paginada(request, consulta, serializar, por_pagina=POR_PAGINA):
        """`serializar` recibe las filas de la página y devuelve su lista de dicts."""
        paginador = Paginator(consulta, por_pagina, allow_empty_first_page=True)
        try:
            pagina = paginador.page(numero_de_pagina(request))
        except EmptyPage:
            raise ValidationError({"pagina": [MENSAJE]})
        return Response({
            "resultados": serializar(list(pagina.object_list)),
            "pagina": pagina.number,
            "paginas": paginador.num_pages,
            "total": paginador.count,
        })
    ```
  - **Comprobación:** B1.4.
- [ ] **B1.2** · explicado · `apps/visitantes/views.py` (la primera de las ocho)
  - **Qué:** el `get` deja de devolver `Response(Serializer(consulta, many=True).data)` y devuelve `respuesta_paginada(request, consulta, lambda filas: VisitanteSerializer(filas, many=True).data)`. Si la consulta no tiene un orden con desempate, se agrega `"-id"` al final de su `order_by` en el servicio.
- [ ] **B1.3** · `tuyo` (modelo: B1.2) · las otras siete rutas de P1
  - **Qué:** el mismo cambio. En `notificaciones`, quitar el corte de `LIMITE_DE_LA_BANDEJA` (P3). En `casos`, el residente (que recibe `casos_de`) y gestión (que recibe `casos_para_bandeja`) se paginan igual.
- [ ] **B1.4** · explicado · pruebas
  - En cada app, una prueba con 30 filas: la página 1 trae 25 y `paginas == 2`; la 2 trae 5; `pagina=3` y `pagina=cero` dan 400; los filtros de hoy se combinan con `pagina`.
  - Las pruebas que hoy leen la lista (`respuesta.data[0]`, `len(respuesta.data)`) pasan a leer `respuesta.data["resultados"]`. Es un cambio mecánico: si una prueba cambia de **significado**, se para y se avisa.
  - `tests/aislamiento/test_intruso.py`: un ayudante `filas(respuesta)` que devuelve `respuesta.data["resultados"]` si es un sobre y la lista si no; los ayudantes de `LISTADOS` lo usan.

**Cierre de F1**

- **Verificación:** suite del back en verde.
- **Explicar de vuelta:** qué pasa en la base cuando alguien pide la página 3.
- **Pregunta de jurado:** ¿por qué hace falta un desempate en el `order_by` para paginar?
- **Commit sugerido:** `feat(comun): paginar los listados que crecen con el tiempo [V2-04]`

## F2 · La paginación en las pantallas

**Deja funcionando:** cada una de esas pantallas muestra «Página 2 de 7 · 160 en total» con «Anterior» y «Siguiente».

- [ ] **B2.1** · explicado · `Frontend/Admind_Front-End/cliente_api/visitantes.py`
  - **Qué:** `listar(request, pagina=1)` agrega `?pagina=` a la ruta y devuelve el sobre tal cual.
- [ ] **B2.2** · explicado · `templates/componentes/paginacion.html` (nuevo, D3 a) y una etiqueta `url_con_pagina` en `apps/cuentas/templatetags/paginacion.py`
  - **Forma del parcial:**
    ```django
    {% load paginacion %}
    {% if paginas > 1 %}
    <nav class="paginacion" aria-label="Páginas">
      {% if pagina > 1 %}<a class="am-btn am-btn--secundario" href="{% url_con_pagina request pagina|add:'-1' %}">Anterior</a>{% endif %}
      <span class="am-num">Página {{ pagina }} de {{ paginas }} · {{ total }} en total</span>
      {% if pagina < paginas %}<a class="am-btn am-btn--secundario" href="{% url_con_pagina request pagina|add:'1' %}">Siguiente</a>{% endif %}
    </nav>
    {% endif %}
    ```
    `url_con_pagina` copia `request.GET`, cambia `pagina` y devuelve `?…` (P4). Usar el nombre de clase de botón secundario que exista en `design-system/tokens/componentes.css`.
  - **CSS:** `.paginacion{display:flex;flex-wrap:wrap;align-items:center;gap:var(--e-3);margin-top:var(--e-4)}` en `static/css/estructura.css`.
- [ ] **B2.3** · `tuyo` (modelo: B2.1 y la pantalla de visitantes) · las otras siete pantallas
  - **Qué:** cada vista lee `request.GET.get("pagina")` (entero positivo, si no 1), lo pasa a su función de `cliente_api`, entrega `resultados` a la tabla y el resto al parcial. En `apps/triage/views.py`, `pedir_filas` devuelve también los metadatos de la página.
- [ ] **B2.4** · pruebas: en cada `tests/test_<pantalla>.py`, la API simulada devuelve un sobre; la pantalla muestra «Página 1 de 2» y el enlace «Siguiente» conserva los filtros. Las pruebas que hoy simulan una lista pasan a simular `{"resultados": [...], "pagina": 1, "paginas": 1, "total": N}`.

**Cierre de F2**

- **Verificación:** las dos suites en verde.
- **Commit sugerido:** `feat(pantallas): paginación en los listados largos [V2-04]`

## F3 · Tablas que se leen en el celular

**Deja funcionando:** bajo 640 px, cada fila de las tablas de D4 es una tarjeta con «Etiqueta: valor».

- [ ] **B3.1** · explicado · `static/css/estructura.css`
  - **Forma:**
    ```css
    @media (max-width:640px){
      .am-tabla--apilable thead{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0)}
      .am-tabla--apilable tr{display:block;padding:var(--e-3) 0;border-bottom:1px solid var(--borde)}
      .am-tabla--apilable td{display:grid;grid-template-columns:minmax(0,2fr) minmax(0,3fr);gap:var(--e-2);padding:var(--e-1) var(--e-3);border:0}
      .am-tabla--apilable td::before{content:attr(data-etiqueta);color:var(--texto-suave);font-size:var(--tipo-meta)}
    }
    ```
- [ ] **B3.2** · explicado · `apps/visitantes/templates/visitantes/lista.html`
  - **Qué:** `class="am-tabla am-tabla--apilable"` y `data-etiqueta="…"` en cada `<td>`, con el mismo texto de su `<th>`. La celda de acciones lleva `data-etiqueta=""`.
- [ ] **B3.3** · `tuyo` (modelo: B3.2) · las demás tablas de D4.
- [ ] **B3.4** · prueba `tests/test_apariencia.py`: `test_cada_celda_de_una_tabla_apilable_tiene_etiqueta` recorre las plantillas con `am-tabla--apilable` y comprueba que cada `<td` tenga `data-etiqueta`.

**Cierre de F3**

- **Verificación:** suite en verde y, a mano, cada tabla a 390 px.
- **Commit sugerido:** `feat(diseno): tablas apilables en pantallas angostas [V2-04]`

## F4 · Notas y aviso

- [ ] **B4.1** · Cada nota de módulo que describe una de esas rutas dice que responde por páginas, con el sobre de D1. [frontend](../../../02_Arquitectura/frontend.md) menciona el parcial y las tablas apilables; [implementacion](../../../04_Diseno/implementacion.md), el modificador.
- [ ] **B4.2** · En [pendientes](../../../08_Estado/pendientes.md) §3, *Avisarle a Camilo*: el contrato nuevo de `visitantes` y `casos`.

## Cierre del plan

Las dos suites y [actualizar_contexto](../../../09_Protocolos/actualizar_contexto.md).

## Lo que el agente no puede hacer

- Avisarle a Camilo. Fundir el back y el front a la vez.

## Guion de prueba manual

1. Con 30 visitas registradas, Visitantes muestra 25 y «Página 1 de 2»; «Siguiente» muestra las 5 restantes.
2. En el panel de solicitudes, filtrar por estado y pasar de página: el filtro se conserva.
3. A 390 px, la tabla de visitantes se lee como tarjetas y «Registrar salida» se ve sin desplazar a los lados.

## Fuera de este plan

- Búsqueda de texto completo o desplazamiento infinito.
- Paginación del registro de actividades: la usa [V2-11](V2-11_Registro_De_Actividades_HU-38.md) con este mismo paginador.
