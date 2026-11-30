---
resumen: "Arreglos visuales y de vistas, solo en el front: fondo liviano por defecto y sin movimiento continuo, calendario que muestra los días pasados, accesibilidad base, textos de la interfaz y un lateral agrupado y fijo."
titulo: "AdMind V2 — Plan de arreglos visuales y de vistas"
tipo: plan
modo: guiado
estado: activo
serie: V2
orden: 2
hu: [HU-11, HU-40]
fecha: 2026-11-30
para: "Sonnet construye; Alejo decide y revisa"
modelo_sugerido: "Sonnet"
depende_de: [V2-01]
alcance: "Solo Frontend/Admind_Front-End: static/js/apariencia.js, static/css/*.css, templates/base/aplicacion.html, templates/componentes/lateral.html y _enlaces_gestion.html, plantillas de reservas, citas, triage y visitantes, una etiqueta de plantilla nueva y sus pruebas. En la bóveda, las notas de diseño"
punto_de_partida: "Frontend main ee4a84f (558 pruebas). Verificado el 2026-11-30"
hallazgos: [M7, M8, B6, B7]
---

# AdMind V2 — Plan de arreglos visuales y de vistas

> [!IMPORTANT]
> **Alejo:** llena la columna *Respuesta* de la sección 3. Para empezar: `Ejecuta el plan Documentacion/Admind_Documentacion/07_Planes/activos/V2/V2-02_Arreglos_Visuales.md en modo construido.` D1 y D4 revisan lo que elegiste el 30-oct para el fondo: léelas con calma.

## 1. Seguimiento

**Dónde voy:** sin empezar.

| Fase | Deja funcionando | Estado | Modo | Explicada de vuelta | Verificación | Commit | Fecha |
|---|---|---|---|---|---|---|---|
| F0 | Punto de partida confirmado | pendiente | — | — | | — | |
| F1 | Fondo liviano por defecto y sin movimiento continuo | pendiente | | | | | |
| F2 | El calendario muestra los días pasados sin enlace | pendiente | | | | | |
| F3 | Saltar al contenido, controles de 44 px, ícono de Citas y opciones con estilo | pendiente | | | | | |
| F4 | Textos de la interfaz corregidos | pendiente | | | | | |
| F5 | Lateral agrupado, armado desde datos y fijo en escritorio | pendiente | | | | | |
| F6 | Notas de diseño al día | pendiente | | | | | |

### Desviaciones

Ninguna.

### Conceptos por repasar

Ninguno.

## 2. Instrucciones para el agente

### 2.1 Qué leer antes de empezar

1. [README de la serie V2](README.md): reglas comunes.
2. Este plan completo.
3. [reglas_frontend](../../../03_Reglas/reglas_frontend.md): qué va en cada carpeta del front y qué no se hace nunca (ningún hex, ningún token nuevo, todo autoalojado).
4. [implementacion](../../../04_Diseno/implementacion.md): tokens, componentes `am-*` y acento.
5. `Frontend/Admind_Front-End/static/css/README.md`, `static/js/README.md`, `templates/componentes/README.md` y `design-system/README.md`.

### 2.2 Reglas propias de este plan

- **Solo el front.** Ningún cambio en la API.
- **Ningún hex y ningún token nuevo** en `static/css/`: todo con las variables que ya existen (`--texto-suave`, `--toque-minimo`, `--superficie-tarjeta`, `--borde-fuerte`, `--acento-600`, `--e-*`, `--radio-control`…). Si falta una, se para y se pregunta.
- **No se edita `design-system/`** salvo lo que diga D4.
- El marcado de cada enlace del lateral se conserva idéntico (`<a class="am-lateral__item…"><svg class="am-icono" …><use href="#i-…"></use></svg>Texto</a>`): varias pruebas lo buscan tal cual.
- Pruebas que cambian de aserción: solo las que nombra este plan. Si otra falla, se para y se avisa.

## 3. Decisiones que toma Alejo

| ID | Decisión | Opciones | Recomendada | Respuesta |
|---|---|---|---|---|
| D1 | Fondo para quien no ha elegido uno | a) **Liso** b) Color (degradado suave, tarjetas blancas) c) Cristal, como hoy (tu decisión del 30-oct) | a | |
| D2 | El fondo cristal, para quien lo elija | a) Quieto (sin la deriva de las manchas) y sólido cuando el sistema pide menos transparencia (`prefers-reduced-transparency`) b) Como hoy | a | |
| D3 | Animación de entrada de cada pantalla | a) Una sola entrada corta de toda la vista (200 ms), sin escalonar b) Ninguna c) Como hoy (escalonada hasta 400 ms) | a | |
| D4 | Qué texto manda en el sistema visual | a) La capa «apariencia» del 30-oct, con D1 a D3: se reescriben sistema_visual 6.1, 6.2 y 6.4 y se agrega una nota al README de `design-system/` b) El sistema v1: se retira lo que lo contradice | a | |
| D5 | Grupos del lateral | a) Sin título: Inicio. **Día a día**, **Comunidad**, **Mi vivienda**, **Administración** y **Configuración** (tabla de F5) b) Separadores sin título c) Como hoy, una lista | a | |
| D6 | Textos | a) «Panel de solicitudes» como título del dashboard, «Visitantes» en el menú y la página, «Documento» en vez de «CC» b) Otros que propongas | a | |

**Por qué se revisa D1.** En la auditoría del 2026-11-30, en un Chromium sin GPU, la pantalla de zonas comunes pintó 12 cuadros por segundo con cristal y 61 con liso. Las manchas animadas con `filter: blur(80px)` y el `backdrop-filter` en barra, lateral, tarjetas y tablas cuestan en celulares de gama baja, que son los de portería y muchos residentes. Quien quiera cristal lo sigue eligiendo en el botón de la paleta.

## 4. Decisiones menores que el plan ya fija

| ID | Decisión |
|---|---|
| P1 | Los días pasados del calendario se muestran con su número, atenuados, como `<span>` sin enlace. Los días de otro mes siguen vacíos |
| P2 | El enlace para saltar se llama «Saltar al contenido», va primero en el `<body>` de las pantallas con sesión y lleva a `<main id="contenido" tabindex="-1">` |
| P3 | Citas usa el ícono `i-reloj`, que ya existe en `templates/componentes/_iconos.html`. No se dibujan íconos nuevos |
| P4 | Las opciones (`label.am-opcion`) completan el componente Campo: no son un componente nuevo |
| P5 | El lateral se arma en una etiqueta de plantilla nueva (`apps/cuentas/templatetags/menu_lateral.py`) con una lista de grupos e ítems; la plantilla solo recorre la lista. Cada ítem conserva **exactamente** la condición de visibilidad de hoy (tabla de F5) |
| P6 | Un grupo sin ítems visibles no muestra su título |
| P7 | El lateral queda fijo (`position: sticky`) solo desde 901 px; debajo sigue siendo el panel que sale de la izquierda |

## 5. Punto de partida verificado

- `static/js/apariencia.js:9`: `var PREDETERMINADO = "cristal";`. `tests/test_apariencia.py:75` lo afirma tal cual.
- `static/css/apariencia.css:12-17`: las manchas con `filter: blur(80px)`, `will-change: transform` y la animación infinita `deriva-a`/`deriva-b`; `:19-25` el `backdrop-filter`; `:30-32` el comentario de por qué no se respeta `prefers-reduced-transparency`; `:91-98` la entrada escalonada de `.vista > *`. `static/css/reservas.css:27` anima el medidor 900 ms.
- `design-system/README.md:181`: «No hay animación de entrada al cargar… y no hay nada que se mueva por su cuenta».
- `apps/reservas/templates/reservas/calendario.html:121-131` y `apps/citas/templates/citas/agenda.html:67`: si el día ya pasó, la celda queda vacía. `tests/test_reservas.py:82` (`test_el_calendario_no_enlaza_dias_anteriores_a_hoy`) tiene que seguir pasando.
- `templates/base/aplicacion.html`: `<main class="vista">` sin `id`; no hay enlace para saltar.
- `templates/componentes/lateral.html:46` y `:48`: los dos enlaces de Citas sin `<svg>`. `tests/test_apariencia.py:41` no lo detecta porque su sesión no trae permisos de citas.
- `apps/visitantes/templates/visitantes/lista.html:24-34`: `fieldset.am-campo` con `label.am-opcion`, pero no existe ninguna regla de CSS para `.am-opcion` ni para `fieldset.am-campo` (radios nativos y borde de fieldset del navegador).
- `apps/pagos/templates/pagos/gestion.html:73`: casilla «Pagado» de 16 px.
- `apps/triage/views.py:33-35`: títulos «Dashboard de Gestión de Reservas», «… de Casos» y «… de Citas».
- `apps/usuarios/validacion.py:71`: `def campo_cedula(label="CC")`, que usa el formulario de visitantes; `lista.html:100` dice `<th>CC</th>`. El lateral dice «Visitante» a quien solo registra.
- `static/css/estructura.css:42`: `.aplicacion` en rejilla de dos columnas; la barra mide 65 px. La clase `.am-lateral__grupo` ya existe (el tipo de usuario del pie): los títulos nuevos usan otra.
- Existe `.solo-lector` para texto que solo lee el lector de pantalla.

## 6. Mapa de la funcionalidad

Todo es presentación: plantilla → CSS → navegador. Lo único con lógica es el lateral (F5): `menu_lateral(request)` lee `request.session.permisos`, `roles` y `tipo_usuario` y devuelve los grupos visibles; `lateral.html` los recorre. Quien decide de verdad sigue siendo la API en cada petición.

## F0 · Confirmar el punto de partida

- [ ] **B0.1** · Suite del front en verde (558). Rama `v2/02-arreglos-visuales`.

## F1 · Fondo y movimiento (M8)

**Deja funcionando:** quien entra por primera vez ve el fondo de D1; con cristal elegido, nada se mueve solo.

- [ ] **B1.1** · explicado · `static/js/apariencia.js:9`
  - **Qué:** `var PREDETERMINADO = "liso";` (o el de D1). Actualizar la aserción de `tests/test_apariencia.py:75`.
  - **Concepto:** lo que guardó cada navegador en `localStorage` se respeta; solo cambia lo que ve quien no eligió.
- [ ] **B1.2** · explicado · `static/css/apariencia.css` (con D2 a)
  - **Qué:** quitar `animation:deriva-a …` y `animation:deriva-b …` de las líneas 14 y 15, los dos `@keyframes deriva-*` y el `will-change:transform` de la 13. Reemplazar el comentario de las líneas 30-32 por una regla que respete la preferencia del sistema:
    ```css
    @media (prefers-reduced-transparency:reduce){
      html[data-fondo="cristal"] :is(.am-tarjeta,.am-tesela,.am-tabla-caja,.am-vacio,.am-modal,.zona-tarjeta,.am-barra,.am-lateral){
        background:var(--superficie-tarjeta);-webkit-backdrop-filter:none;backdrop-filter:none}
    }
    ```
  - **Comprobación:** `grep -n "deriva" static/css/apariencia.css` no devuelve nada.
- [ ] **B1.3** · `tuyo` (modelo: B1.2) · `static/css/apariencia.css:91-98` (con D3 a)
  - **Qué:** las reglas escalonadas se cambian por una sola: `.vista{animation:aparecer 200ms var(--curva-entrada) both}`. El medidor de `reservas.css:27` pasa de 900 ms a 300 ms. Con D3 b se quitan las dos. `prefers-reduced-motion` ya lo apaga todo (`design-system/tokens/base.css:19`).
- [ ] **B1.4** · prueba `tests/test_apariencia.py`: `test_el_fondo_cristal_no_se_mueve_solo` (no hay `animation:` en las reglas de `body::before` ni `body::after`) y `test_la_vista_entra_una_sola_vez` (no hay `.vista > :nth-child`).

**Cierre de F1**

- **Verificación:** suite del front en verde y, a mano, abrir zonas comunes con cada fondo.
- **Explicar de vuelta:** qué cuesta el cristal y por qué se dejó como opción.
- **Pregunta de jurado:** ¿qué diferencia hay entre `filter: blur` y `backdrop-filter`?
- **Commit sugerido:** `feat(diseno): fondo liso por defecto y cristal sin movimiento continuo [V2-02]`

## F2 · Calendario sin huecos (M7, la parte del front)

**Deja funcionando:** el calendario del mes muestra todos sus días; los pasados, atenuados y sin enlace.

- [ ] **B2.1** · explicado · `apps/reservas/templates/reservas/calendario.html:121-131`
  - **Forma:**
    ```django
    {% if fecha.month == mes.month %}
      {% if fecha >= hoy %}
        … el <a class="calendario__dia"> de hoy, sin cambios …
      {% else %}
        <span class="calendario__dia calendario__dia--pasado">
          <span class="am-num">{{ fecha.day }}</span><span class="solo-lector">, ya pasó</span>
        </span>
      {% endif %}
    {% endif %}
    ```
- [ ] **B2.2** · `tuyo` (modelo: B2.1) · `apps/citas/templates/citas/agenda.html:67` (allí la condición está en una sola línea: separarla igual).
- [ ] **B2.3** · `static/css/reservas.css`, junto a `.calendario__dia`: `.calendario__dia--pasado{color:var(--texto-suave);background:none;cursor:default}`. Si la agenda de citas no carga `reservas.css`, la misma regla en `static/css/citas.css`.
- [ ] **B2.4** · pruebas: `test_el_calendario_muestra_los_dias_pasados_sin_enlace` en `tests/test_reservas.py` y la equivalente en `tests/test_citas.py`. La de la línea 82 sigue en verde.

**Cierre de F2**

- **Commit sugerido:** `fix(reservas): el calendario muestra los días pasados sin enlace [HU-11]`

## F3 · Accesibilidad base (B6)

**Deja funcionando:** con `Tab`, lo primero es «Saltar al contenido»; Citas tiene ícono; las opciones de radio y casilla miden 44 px.

- [ ] **B3.1** · explicado · `templates/base/aplicacion.html` y `static/css/estructura.css`
  - **Qué:** primera línea de `{% block cuerpo %}`: `<a class="am-saltar" href="#contenido">Saltar al contenido</a>`; el `<main>` pasa a `<main class="vista" id="contenido" tabindex="-1">`.
  - **Forma del CSS:** `.am-saltar{position:absolute;left:var(--e-3);top:-120px;z-index:40;padding:var(--e-2) var(--e-3);background:var(--superficie-tarjeta);border:1px solid var(--borde-fuerte);border-radius:var(--radio-control)}` y `.am-saltar:focus{top:var(--e-3)}`.
- [ ] **B3.2** · `templates/componentes/lateral.html:46` y `:48`: el `<svg class="am-icono" viewBox="0 0 24 24" aria-hidden="true" focusable="false"><use href="#i-reloj"></use></svg>` delante de «Citas» (P3). Ampliar `tests/test_apariencia.py:41` con una sesión que tenga `cita.agendar_propia` y otra con `cita.gestionar_horario`.
- [ ] **B3.3** · explicado · `static/css/estructura.css`: el componente Campo con opciones (P4)
  - **Forma:**
    ```css
    fieldset.am-campo{margin:0;padding:0;border:0;min-width:0}
    fieldset.am-campo > legend{padding:0;margin-bottom:var(--e-1)}
    .am-opcion{display:flex;align-items:center;gap:var(--e-2);min-height:var(--toque-minimo);cursor:pointer}
    .am-opcion input{inline-size:20px;block-size:20px;margin:0;accent-color:var(--acento-600)}
    ```
  - **Comprobación:** en Visitante, «No» y «Sí» quedan en una fila cada uno, alineados con el texto.
- [ ] **B3.4** · `tuyo` (modelo: B3.3) · controles chicos
  - **Qué:** llevar a 44 px de alto el área que se toca en: la casilla «Pagado» (`apps/pagos/templates/pagos/gestion.html:73`: envolverla en `label.am-opcion`), las pestañas de `apps/triage/templates/triage/_dashboard.html` (`.am-pestana`), el enlace «Actualizar» de zonas comunes y «Cambiar de conjunto» en la barra. Para encontrar otros, en la consola del navegador:
    ```js
    [...document.querySelectorAll('a[href],button,input[type=checkbox],input[type=radio],select')].filter(e=>{const r=e.getBoundingClientRect();return r.width&&r.height&&(r.width<44||r.height<44)}).map(e=>e.outerHTML.slice(0,90))
    ```
- [ ] **B3.5** · pruebas: `test_toda_pagina_con_sesion_trae_saltar_al_contenido` en `tests/test_apariencia.py` (busca `href="#contenido"` y `id="contenido"`).

**Cierre de F3**

- **Verificación:** suite en verde; recorrer Inicio, Zonas comunes y Visitante solo con el teclado.
- **Pregunta de jurado:** ¿para qué sirve `tabindex="-1"` en el `<main>`?
- **Commit sugerido:** `fix(accesibilidad): saltar al contenido, ícono de Citas y opciones de 44 px [HU-40]`

## F4 · Textos de la interfaz (B7)

- [ ] **B4.1** · `apps/triage/views.py:33-35`: con D6 a, el título de las tres pestañas es «Panel de solicitudes» (la pestaña ya dice cuál es). Actualizar las aserciones de `tests/test_triage.py` que buscan «Dashboard de Gestión».
- [ ] **B4.2** · Visitantes: en `templates/componentes/lateral.html`, el ítem de quien solo registra dice «Visitantes»; el título de `apps/visitantes/templates/visitantes/lista.html` también. En `apps/visitantes/forms.py`, `campo_cedula("Número de documento")`; en `lista.html:100`, `<th>Documento</th>`. Actualizar `tests/test_visitantes.py` donde busque `>Visitante<` o `CC`.
- [ ] **B4.3** · Buscar anglicismos y Mayúsculas De Título en títulos de vista: `grep -rn "titulo_vista" apps/*/templates | grep -E "[A-Z][a-z]+ [A-Z]"` y corregir los que rompan la voz de [sistema_visual](../../../04_Diseno/sistema_visual.md) 6.5. Solo títulos; los textos de ayuda no.

**Cierre de F4**

- **Commit sugerido:** `fix(textos): panel de solicitudes, visitantes y documento [V2-02]`

## F5 · Lateral agrupado y fijo

**Deja funcionando:** el lateral muestra títulos de grupo, cada rol ve exactamente los mismos ítems que hoy y en escritorio el lateral no se va al desplazar la página.

**Concepto de la fase:** pasar de una plantilla con veinte `{% if %}` a una lista de datos que se puede probar sola.

Condiciones de hoy, que se conservan tal cual. *No V* = `"Vigilancia" not in roles and tipo_usuario != "Vigilancia"`. *Gestión* = `roles` contiene Superusuario, Administrador o Secretaría (o, sin roles, el `tipo_usuario` es uno de esos).

| Grupo (D5 a) | Ítem | Destino | Ícono | Se ve si |
|---|---|---|---|---|
| — | Inicio | `paneles:inicio` | `i-inicio` | siempre |
| Día a día | Solicitudes | `triage:bandeja` | `i-bandeja` | No V |
| Día a día | Casos | `casos:lista` | `i-maletin` | `caso.crear` o `caso.ver_todos` |
| Día a día | Citas | `citas:horario` si `cita.gestionar_horario`; si no `citas:agenda` | `i-reloj` | `cita.gestionar_horario` o `cita.agendar_propia` |
| Día a día | Visitantes | `visitantes:lista` | `i-visitantes` | `visitante.ver_historico` o `visitante.registrar` |
| Día a día | Ingreso a zonas / Ingresos | `ingresos:lista` | `i-puerta` | «Ingreso a zonas» con `ingreso.registrar`; si no, «Ingresos» con `ingreso.ver_historico` |
| Día a día | Notificaciones | `notificaciones:bandeja` | `i-campana` | No V |
| Comunidad | Zonas comunes | `reservas:calendario` | `i-calendario` | `area.ver` o `area.gestionar` |
| Comunidad | Anuncios | `anuncios:lista` | `i-anuncio` | siempre |
| Comunidad | Documentos | `documentos:lista` | `i-documento` | `documento.ver` o `documento.subir` |
| Mi vivienda | Pagos | `pagos:administracion` | `i-tarjeta` | `pago.reportar` **sin** `pago.ver` |
| Mi vivienda | Mi parqueadero | `parqueaderos:mios` | `i-carro` | Residente en `roles` o `tipo_usuario` |
| Administración | Pagos | `pagos:administracion` | `i-tarjeta` | `pago.ver` |
| Administración | Parqueaderos | `parqueaderos:lista` | `i-carro` | Gestión y (`parqueadero.ver`, `.gestionar` o `.asignar`) |
| Administración | Infracciones | `infracciones:lista` | `i-alerta` | `infraccion.ver` |
| Administración | Reportes | `reportes:inicio` | `i-documento` | `reporte.ver` |
| Configuración | Conjunto | `conjuntos:asistente-resumen` | `i-edificio` | No V y (`conjunto.editar` o `conjunto.activar`) |
| Configuración | Áreas comunes | `areas:lista` | `i-area` | No V y (`area.gestionar`, `reserva.ver_todas` o `reserva.aprobar`) |
| Configuración | Reglas | `reglas:lista` | `i-reglas` | `regla.ver` |
| Configuración | Usuarios | `usuarios:lista` | `i-usuarios` | Gestión y `usuario.gestionar` |
| Configuración | Unidades | `unidades:lista` | `i-unidades` | Gestión |

El ítem activo se sigue marcando con `request.resolver_match.app_name` (el `app` de cada destino) y `aria-current="page"`.

- [ ] **B5.1** · explicado · `apps/cuentas/templatetags/menu_lateral.py` (nuevo)
  - **Qué:** `@register.simple_tag(takes_context=True) def menu_lateral(context)` que devuelve `[{"titulo": str | None, "id": str, "items": [{"texto", "url", "icono", "activo"}]}]` solo con los grupos que tienen ítems visibles (P6). Una función por condición de la tabla (`no_es_vigilancia(sesion)`, `es_gestion(sesion)`, `tiene(sesion, *permisos)`), copiadas de la plantilla de hoy.
  - **Comprobación:** B5.4.
- [ ] **B5.2** · explicado · `templates/componentes/lateral.html`
  - **Qué:** reemplazar los ítems (desde Inicio hasta el `{% include "componentes/_enlaces_gestion.html" %}`) por:
    ```django
    {% menu_lateral as grupos %}
    {% for grupo in grupos %}
      <div class="am-lateral__seccion"{% if grupo.titulo %} role="group" aria-labelledby="lateral-{{ grupo.id }}"{% endif %}>
        {% if grupo.titulo %}<p class="am-lateral__titulo" id="lateral-{{ grupo.id }}">{{ grupo.titulo }}</p>{% endif %}
        {% for item in grupo.items %}<a class="am-lateral__item{% if item.activo %} am-es-activo{% endif %}" href="{{ item.url }}"{% if item.activo %} aria-current="page"{% endif %}><svg class="am-icono" viewBox="0 0 24 24" aria-hidden="true" focusable="false"><use href="#{{ item.icono }}"></use></svg>{{ item.texto }}</a>{% endfor %}
      </div>
    {% endfor %}
    ```
    La cabeza y el pie no cambian. `_enlaces_gestion.html` deja de incluirse; si nada más lo usa (`grep -rn "_enlaces_gestion" templates apps`), se borra.
- [ ] **B5.3** · `static/css/estructura.css`
  - **Forma:** `.am-lateral__seccion{display:flex;flex-direction:column;gap:2px}`, `.am-lateral__seccion + .am-lateral__seccion{margin-top:var(--e-3)}`, `.am-lateral__titulo{margin:0;padding:0 var(--e-3) var(--e-1);font-size:var(--tipo-meta);font-weight:var(--peso-texto-medio);color:var(--texto-suave)}` y, dentro de `@media (min-width:901px)`, `.am-lateral{position:sticky;top:65px;align-self:start;max-height:calc(100vh - 65px);overflow-y:auto}` (P7).
- [ ] **B5.4** · explicado · `tests/test_menu_lateral.py` (nuevo)
  - Una prueba parametrizada por rol (Superusuario, Administrador, Secretaría, Vigilancia, Residente, con los permisos de `Backend/Admind_Backend/apps/permisos/catalogo.py` copiados como datos) que compara la lista de textos visibles con la de hoy **antes** de tocar la plantilla: corre la prueba sobre `main`, guarda los textos esperados en la prueba y después la hace pasar con la plantilla nueva.
  - `test_un_grupo_vacio_no_muestra_su_titulo` y `test_residente_ve_pagos_en_mi_vivienda_y_administracion_en_administracion`.
  - Las pruebas de lateral que ya existen (`test_areas.py:220`, `test_documentos.py:70`, `test_identidad.py:56` y `:71`, `test_infracciones.py:82`, `test_pagos.py:369`, `test_apariencia.py:41` y `:52`) siguen en verde sin cambiarlas.

**Cierre de F5**

- **Verificación:** suite en verde; a mano, entrar con cada rol de prueba y comparar el lateral con una captura de antes.
- **Explicar de vuelta:** qué se gana armando el menú desde datos.
- **Pregunta de jurado:** si el lateral oculta «Usuarios» a Vigilancia, ¿qué impide que Vigilancia abra `/usuarios/` a mano?
- **Commit sugerido:** `feat(diseno): lateral agrupado, armado desde datos y fijo en escritorio [V2-02]`

## F6 · Notas de diseño

- [ ] **B6.1** · Con D4 a: [sistema_visual](../../../04_Diseno/sistema_visual.md) 6.1 y 6.2 recogen el acento como adorno, el fondo elegible con «Liso» por defecto, cristal quieto y la entrada única; 6.4 queda para [V2-03](V2-03_Inicio_Por_Rol.md). Su aviso inicial deja de decir «Sigue abierto» lo que este plan cierra. [implementacion](../../../04_Diseno/implementacion.md) describe `apariencia.css`, `efectos.css`, el lateral desde datos y `.am-opcion`.
- [ ] **B6.2** · Con D4 a: una nota al final de `Frontend/Admind_Front-End/design-system/README.md` que diga que el movimiento y el fondo elegible los define ahora `static/css/apariencia.css`, con la fecha y el enlace a este plan.
- [ ] **B6.3** · [reglas_frontend](../../../03_Reglas/reglas_frontend.md): la fila de `templates/componentes/` menciona la etiqueta `menu_lateral`.

**Cierre de F6**

- **Commit sugerido (bóveda):** `docs(diseno): sistema visual con la capa de apariencia y el lateral agrupado [V2-02]`

## Cierre del plan

Suite del front en verde y [actualizar_contexto](../../../09_Protocolos/actualizar_contexto.md): [frontend](../../../02_Arquitectura/frontend.md) (lateral y fondo), [pendientes](../../../08_Estado/pendientes.md) (lo cerrado) y la fila de este plan en [planes](../../planes.md).

## Lo que el agente no puede hacer

- La prueba manual con los cinco roles en un celular real.

## Guion de prueba manual

1. En una ventana privada, entrar: el fondo es el de D1. Elegir cristal en la paleta: las manchas no se mueven.
2. Zonas comunes el último día del mes: se ven todos los días; los pasados no se pueden tocar.
3. Con el teclado, desde la barra de direcciones: `Tab` muestra «Saltar al contenido» y `Enter` lleva al título.
4. Entrar con Residente, Vigilancia, Secretaría y Administración y comparar el lateral con la tabla de F5.
5. En un celular, Visitante: «No» y «Sí» se tocan sin errar.

## Fuera de este plan

- Marcar en el calendario los días cerrados y los llenos: [V2-07](V2-07_Calendario_Que_Informa.md).
- El inicio por rol: [V2-03](V2-03_Inicio_Por_Rol.md). Las tablas en el celular: [V2-04](V2-04_Listados_Paginados.md). La portería: [V2-05](V2-05_Porteria_Movil.md).
- Modo oscuro: sigue Condicional ([alcance](../../../01_Contexto/alcance.md) 3.3).
