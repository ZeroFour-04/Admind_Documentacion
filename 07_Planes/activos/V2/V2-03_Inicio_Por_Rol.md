---
resumen: "Reemplaza el Inicio vacío por un panel por rol (bento): Administración y Secretaría ven lo que espera su decisión, el residente su próxima reserva, sus casos y su pago, y Vigilancia quién está adentro. Un endpoint nuevo en la API arma las teselas según los permisos."
titulo: "AdMind V2 — Plan del inicio por rol"
tipo: plan
modo: guiado
estado: activo
serie: V2
orden: 3
hu: []
fecha: 2026-11-30
para: "Opus construye F1 (API); Sonnet puede construir F2 (pantalla). Alejo decide y revisa"
modelo_sugerido: "Opus para F1, Sonnet para F2"
depende_de: [V2-02]
alcance: "Back: app nueva apps/paneles, config (INSTALLED_APPS, urls, openapi), una función de servicio en reservas, prueba del intruso. Front: cliente_api/paneles.py, apps/paneles, static/css/paneles.css y sus pruebas"
punto_de_partida: "Backend main a27c37b (866 pruebas), Frontend main ee4a84f (558 pruebas). Verificado el 2026-11-30"
hallazgos: [M9]
---

# AdMind V2 — Plan del inicio por rol

> [!IMPORTANT]
> **Alejo:** llena la columna *Respuesta* de la sección 3. Para empezar: `Ejecuta el plan Documentacion/Admind_Documentacion/07_Planes/activos/V2/V2-03_Inicio_Por_Rol.md en modo construido.` Este plan crea una app nueva en la API y toca `config/`: **avísale a Camilo** antes de fundirlo ([trabajo_con_ia](../../../03_Reglas/trabajo_con_ia.md), *Avisar al otro integrante*).

## 1. Seguimiento

**Dónde voy:** sin empezar.

| Fase | Deja funcionando | Estado | Modo | Explicada de vuelta | Verificación | Commit | Fecha |
|---|---|---|---|---|---|---|---|
| F0 | Punto de partida confirmado | pendiente | — | — | | — | |
| F1 | `GET /paneles/inicio/` devuelve las teselas de cada rol | pendiente | | | | | |
| F2 | El Inicio del front pinta el bento de cada rol | pendiente | | | | | |
| F3 | Notas al día | pendiente | | | | | |

### Desviaciones

Ninguna.

### Conceptos por repasar

Ninguno.

## 2. Instrucciones para el agente

### 2.1 Qué leer antes de empezar

1. [README de la serie V2](README.md).
2. Este plan completo.
3. [sistema_visual](../../../04_Diseno/sistema_visual.md) 6.4 (el bento: 12 columnas, 4 tamaños, máximo 6 teselas, una columna bajo 900 px) y 6.5 (la voz).
4. [capas](../../../03_Reglas/capas.md) e [invariantes](../../../03_Reglas/invariantes.md): una app pide reglas y datos a otra por su servicio.
5. [aislamiento](../../../03_Reglas/aislamiento.md): `VistaDeConjunto` y la prueba del intruso.
6. `Backend/Admind_Backend/apps/README.md`, `apps/reservas/README.md`, `apps/casos/README.md`, `apps/pagos/README.md`, `apps/ingresos/README.md`, `apps/visitantes/README.md`, `apps/anuncios/README.md`; `Frontend/Admind_Front-End/apps/paneles/README.md` y `cliente_api/README.md`.

### 2.2 Reglas propias de este plan

- **Solo lectura.** El panel no escribe nada ni deja auditoría (no hay escritura), y no muestra datos que el permiso no daría en su pantalla propia.
- **Cada tesela sale de un servicio que ya existe** en su app; si hace falta uno nuevo, va en esa app (por ejemplo `reservas.servicios.reservas_de_hoy`), no en `paneles`.
- La ruta nueva se registra en `tests/aislamiento/test_intruso.py` (si no, falla `test_toda_ruta_de_la_api_esta_cubierta`).

## 3. Decisiones que toma Alejo

| ID | Decisión | Opciones | Recomendada | Respuesta |
|---|---|---|---|---|
| D1 | Dónde se arma el panel | a) Un endpoint nuevo `GET /paneles/inicio/` en una app nueva `apps/paneles` de la API: una sola llamada, decide por permisos y se prueba en el back b) El front llama a los endpoints que ya existen: 4 a 6 llamadas por carga y la lógica queda en las vistas del front | a | |
| D2 | Qué teselas ve cada rol | a) Las de la tabla de la sección 6 b) Otras: escríbelas en la respuesta | a | |
| D3 | Cómo se actualiza | a) Al cargar la página, con un enlace «Actualizar» b) Además, Vigilancia se actualiza sola cada 60 s | a | |

## 4. Decisiones menores que el plan ya fija

| ID | Decisión |
|---|---|
| P1 | Cada tesela sale por un permiso, no por el nombre del rol. Secretaría ve lo que sus permisos permiten (D2 a lo resuelve sin caso especial) |
| P2 | Las cifras de pagos son agregadas: cuántas viviendas confirmadas de cuántas. Ningún nombre ni documento en el panel |
| P3 | La API manda fechas ISO; el front las escribe con el día de la semana en letras |
| P4 | Si la API no responde, el Inicio no se cae: muestra un aviso y los enlaces del lateral siguen sirviendo |
| P5 | Los tamaños de tesela los decide el front (son presentación); la API solo dice qué teselas y con qué datos |
| P6 | Las clases del bento (`.am-bento`, `.am-bento__4x1`…) viven en `static/css/paneles.css`: son la rejilla que ya define sistema_visual 6.4, no un componente nuevo |

## 5. Punto de partida verificado

- `Frontend/Admind_Front-End/apps/paneles/views.py`: `inicio()` solo renderiza `paneles/inicio.html`, un `am-vacio` que remite al lateral. En el back no existe `apps/paneles`.
- Ninguna hoja define el bento: `.am-tesela`, `.am-tesela__titulo`, `.am-tesela__cifra` y `.am-tesela__pie` existen en `design-system/tokens/componentes.css:72-75`.
- Servicios que alimentan las teselas (todos en el back, firmas a confirmar al leerlos):
  - `apps/reservas/servicios.py`: `solicitudes_para_bandeja(estado=…)`, `solicitudes_de(persona)`.
  - `apps/casos/servicios.py`: `casos_para_bandeja(...)` (línea 85) y `casos_de(persona)` (línea 80).
  - `apps/pagos/servicios.py`: `filas_del_periodo(periodo, buscar="")` (línea 111) y `mis_pagos(persona, hoy=None)` (línea 245); `apps/pagos/periodos.py` para el periodo actual.
  - `apps/ingresos/servicios.py`: `zonas(ahora=None)` (línea 110) y `adentro(ahora=None)` (línea 246).
  - `apps/visitantes/servicios.py`: `visitantes_para(solo_de_hoy, buscar=None)` (línea 55).
  - `apps/anuncios/servicios.py`: `tablon(persona, conjunto_id)` (línea 123).
- `tests/aislamiento/test_intruso.py`: los listados se registran en `LISTADOS` (línea 863) con una función que crea datos en el otro conjunto y comprueba que no aparezcan.
- `config/openapi.py`: `ETIQUETAS_POR_RUTA` agrupa las rutas en Swagger.

## 6. Mapa de la funcionalidad

```mermaid
flowchart LR
  P[Front: paneles:inicio] --> C[cliente_api.paneles.inicio]
  C --> V[API: InicioView, VistaDeConjunto]
  V --> S[paneles.servicios.teselas_para]
  S --> R[reservas.servicios]
  S --> K[casos.servicios]
  S --> G[pagos.servicios]
  S --> I[ingresos y visitantes]
  S --> A[anuncios.servicios.tablon]
```

Teselas (D2 a). Cada una aparece si quien pregunta tiene el permiso; el front pone el tamaño (P5).

| Clave | Permiso | Qué trae | Tamaño en el front |
|---|---|---|---|
| `solicitudes_pendientes` | `solicitud.bandeja_ver` | Cuántas reservas esperan decisión y desde cuándo espera la más antigua | 6x1 |
| `casos_abiertos` | `caso.ver_todos` | Cuántos casos abiertos y cuántos urgentes | 6x1 |
| `pagos_del_mes` | `pago.ver` | Viviendas con el mes confirmado y total de viviendas | 4x1 |
| `hoy_en_zonas` | `area.gestionar` o `reserva.ver_todas` | Reservas aprobadas de hoy por zona y, en zonas con ingreso, ocupados y aforo | 6x2 |
| `visitas_adentro` | `visitante.registrar` o `visitante.ver_historico` | Visitas sin salida: cuántas y las 5 más recientes (nombre, vivienda, hora) | 6x2 |
| `mi_proxima_reserva` | `reserva.solicitar` | La próxima apartada o reservada de la persona | 6x2 |
| `mis_casos` | `caso.crear` | Sus casos abiertos y el último | 6x1 |
| `mi_pago_del_mes` | `pago.reportar` | El estado del mes de su vivienda | 6x1 |
| `anuncios` | todos | Los 3 últimos del tablón que ve | 12x1 |

Con esta tabla: Administración ve 5 o 6 teselas, Secretaría 3 o 4, Vigilancia 3 y Residente 4.

## F0 · Confirmar el punto de partida

- [ ] **B0.1** · Las dos suites y `makemigrations --check --dry-run`. Rama `v2/03-inicio-por-rol` en los dos repos.

## F1 · La API del panel

**Deja funcionando:** `GET /paneles/inicio/` responde 200 con las teselas que permite cada rol, sin datos de otro conjunto.

**Concepto de la fase:** una vista que agrega no decide reglas: pide a cada app su dato por su servicio.

- [ ] **B1.1** · explicado · `Backend/Admind_Backend/apps/paneles/` (nueva)
  - **Qué:** `__init__.py`, `apps.py` (`name = "apps.paneles"`), `README.md` (para qué existe, que no tiene modelos y que solo lee), `servicios.py`, `views.py`, `urls.py` y `tests.py`. Registrar `"apps.paneles"` en `INSTALLED_APPS`, `path("paneles/", include("apps.paneles.urls"))` en `config/urls.py` y `("/paneles/", "Paneles")` en `config/openapi.py`.
  - **Comprobación:** `manage.py check` sin errores y `makemigrations --check` sin cambios (la app no tiene modelos).
- [ ] **B1.2** · explicado · `apps/paneles/servicios.py`
  - **Forma:**
    ```python
    def teselas_para(persona, conjunto_id, permisos, hoy=None):
        """Las teselas del inicio que esta persona puede ver, en el orden de la tabla del plan.

        `permisos` es el conjunto de permisos efectivos en el conjunto activo. Ninguna tesela
        escribe ni trae datos que la pantalla propia de su módulo no mostraría con ese permiso.
        """
        teselas = []
        if "solicitud.bandeja_ver" in permisos:
            teselas.append(solicitudes_pendientes())
        ...
        teselas.append(anuncios(persona, conjunto_id))
        return teselas
    ```
    Una función pequeña por tesela, cada una con un `dict` de forma fija (`{"clave": "solicitudes_pendientes", "cifra": 3, "mas_antigua": "2026-11-24T10:20:00-05:00"}`). Los conteos con `.count()` y `aggregate(Min(...))`, sin traer filas que no se muestran.
- [ ] **B1.3** · `tuyo` (modelo: `reservas_por_cumplir` en `apps/reservas/servicios.py`) · `apps/reservas/servicios.py`
  - **Qué:** `def reservas_de_hoy():` las `RESERVADA` con `fecha == timezone.localdate()`, ordenadas por área y hora, con `select_related("area")`.
- [ ] **B1.4** · explicado · `apps/paneles/views.py` y `urls.py`
  - **Forma:**
    ```python
    class InicioView(VistaDeConjunto):
        @extend_schema(responses=OpenApiTypes.OBJECT)
        def get(self, request):
            permisos = permisos_efectivos(request.user.persona, request.auth.conjunto_activo_id)
            teselas = servicios.teselas_para(request.user.persona, request.auth.conjunto_activo_id, permisos)
            return Response({"teselas": teselas})
    ```
    `path("inicio/", InicioView.as_view(), name="panel-inicio")`. Sin `exigir_permiso`: toda persona con conjunto activo tiene al menos la tesela de anuncios.
- [ ] **B1.5** · explicado · `tests/aislamiento/test_intruso.py`
  - **Qué:** entrada `"panel-inicio"` en `LISTADOS`, con una función que crea en el otro conjunto una solicitud apartada, un caso y un anuncio, y comprueba que sus ids no aparezcan en la respuesta y que las cifras no los cuenten.
- [ ] **B1.6** · explicado · `apps/paneles/tests.py`
  - Una prueba por rol (Administración, Secretaría, Vigilancia, Residente) que afirma qué claves vienen y cuáles no.
  - Cifras: 2 solicitudes apartadas y 1 reservada dan `cifra == 2`; la más antigua es la de menor `enviada_en`.
  - `mi_proxima_reserva` trae la propia y nunca la de otro residente; sin reservas, `null`.
  - `pagos_del_mes` no trae nombres ni documentos (busca en el JSON que no aparezca el documento de un residente de prueba).
  - Rendimiento: con Administración, `django_assert_max_num_queries(20)` alrededor de la petición.
  - Con un permiso sensible y el segundo factor sin verificar responde 403 (lo da `DosFactoresAlDia`).

**Cierre de F1**

- **Verificación:** suite del back en verde, incluido `test_toda_ruta_de_la_api_esta_cubierta`.
- **Explicar de vuelta:** «desde que Administración abre Inicio hasta que la API arma la tesela de pagos».
- **Pregunta de jurado:** ¿por qué la tesela sale por permiso y no por el nombre del rol?
- **Commit sugerido:** `feat(paneles): API del inicio por rol con teselas según permisos [V2-03]`

## F2 · El bento en el front

**Deja funcionando:** cada rol ve su panel en escritorio (rejilla de 12 columnas) y en el celular (una columna).

- [ ] **B2.1** · `Frontend/Admind_Front-End/cliente_api/paneles.py` (nuevo): `def inicio(request): return pedir(request, "GET", "paneles/inicio/")`.
- [ ] **B2.2** · explicado · `apps/paneles/views.py`
  - **Qué:** pedir las teselas; atrapar `ApiNoDisponible` y `ErrorDeApi` (salvo el 401, que maneja el middleware) y mostrar el aviso de P4. Pasar a la plantilla una lista `[(tamano, tesela)]` con el tamaño de la tabla de la sección 6. Las fechas ISO se convierten a `datetime` aquí.
- [ ] **B2.3** · explicado · `apps/paneles/templates/paneles/inicio.html`
  - **Qué:** `{% block estado_vista %}{% endblock %}` se queda vacío (es pantalla real). Un `<div class="am-bento">` con una `<section class="am-tesela am-bento__6x1" aria-labelledby="t-…">` por tesela: `<h2 class="am-tesela__titulo">`, la cifra con `am-tesela__cifra` y un pie con el enlace a su pantalla («Ver solicitudes», «Reservar», «Registrar visita»…). Cada tesela vacía dice qué hacer, no «sin datos»: «No tienes reservas próximas» con el botón «Reservar».
  - **Forma de una tesela:** `{% include "paneles/_tesela_solicitudes.html" %}`, un parcial por clave, para que la plantilla principal sea solo la rejilla.
- [ ] **B2.4** · `static/css/paneles.css` (nuevo, P6), cargado en `{% block estilos %}`:
  ```css
  .am-bento{display:grid;grid-template-columns:repeat(12,minmax(0,1fr));grid-auto-rows:minmax(140px,auto);gap:var(--e-4)}
  .am-bento__4x1{grid-column:span 4}
  .am-bento__6x1{grid-column:span 6}
  .am-bento__6x2{grid-column:span 6;grid-row:span 2}
  .am-bento__12x1{grid-column:span 12}
  @media (max-width:900px){.am-bento{grid-template-columns:minmax(0,1fr)}.am-bento > *{grid-column:auto;grid-row:auto}}
  ```
- [ ] **B2.5** · con D3 b: `static/js/panel-vigilancia.js` que recarga la página cada 60 s solo si no hay un formulario con foco. Con D3 a, se omite.
- [ ] **B2.6** · explicado · `tests/test_paneles.py` (nuevo)
  - Con la API simulada: una prueba por rol que afirma los títulos de tesela visibles; las teselas vacías con su invitación; la API caída muestra el aviso y responde 200; ningún hex en `paneles.css` (como `test_las_hojas_nuevas_no_escriben_colores_en_hex`); la fecha de la próxima reserva con el día en letras.

**Cierre de F2**

- **Verificación:** suite del front en verde; a mano, los cuatro roles a 1366 px y a 390 px.
- **Pregunta de jurado:** ¿por qué el tamaño de una tesela lo decide el front y no la API?
- **Commit sugerido:** `feat(paneles): inicio por rol en bento [V2-03]`

## F3 · Notas

- [ ] **B3.1** · [sistema_visual](../../../04_Diseno/sistema_visual.md) 6.4: qué teselas tiene cada panel y que Secretaría usa el de Administración recortado por permisos.
- [ ] **B3.2** · [mapa_codigo](../../../02_Arquitectura/mapa_codigo.md) (app `paneles` en los dos repos), [frontend](../../../02_Arquitectura/frontend.md) (Inicio deja de ser maqueta) y la nota de pendientes para avisarle a Camilo.

## Cierre del plan

Las dos suites, `makemigrations --check` y [actualizar_contexto](../../../09_Protocolos/actualizar_contexto.md).

## Lo que el agente no puede hacer

- Avisarle a Camilo de la app nueva y de la ruta nueva.
- La prueba manual con usuarios reales.

## Guion de prueba manual

1. Administración: con una solicitud apartada de ayer, Inicio dice «1» y «espera desde ayer»; el enlace lleva al panel de solicitudes.
2. Residente con una reserva aprobada para el sábado: «Sábado 6 de diciembre, de 14:00 a 18:00», con su pastilla.
3. Vigilancia con dos visitas sin salida: las dos aparecen; registrar la salida de una y «Actualizar»: queda una.
4. Apagar la API: Inicio muestra el aviso y el lateral sigue funcionando.

## Fuera de este plan

- Indicadores históricos (tiempo de respuesta de casos, ocupación por mes): necesitan su propio plan.
- Notificaciones push y sondeo en segundo plano.
