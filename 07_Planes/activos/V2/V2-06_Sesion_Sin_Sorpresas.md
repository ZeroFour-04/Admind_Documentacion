---
resumen: "La sesión deja de cortarse a la hora exacta: vence por inactividad con un máximo, avisa dos minutos antes con «Seguir conectado», vuelve a la página donde estaba tras entrar de nuevo, guarda en el navegador lo escrito en formularios largos y se limpian los tokens y sesiones vencidos."
titulo: "AdMind V2 — Plan de sesión sin sorpresas"
tipo: plan
modo: guiado
estado: activo
serie: V2
orden: 6
hu: [HU-01]
fecha: 2026-11-30
para: "Opus construye; Alejo decide y revisa"
modelo_sugerido: "Opus"
depende_de: [V2-01]
alcance: "Back: apps/cuentas (modelo TokenDeSesion, servicios, vista nueva, middleware, comando), config/settings.py. Front: apps/cuentas (sesión, middleware, vistas de ingreso), cliente_api/http.py, templates/base, static/js/sesion.js y borradores.js"
punto_de_partida: "Backend main a27c37b (866 pruebas), Frontend main ee4a84f (558 pruebas), cuentas/0002 como última migración de su app. Verificado el 2026-11-30"
hallazgos: [M6]
---

# AdMind V2 — Plan de sesión sin sorpresas

> [!IMPORTANT]
> **Alejo:** llena la columna *Respuesta* de la sección 3. Para empezar: `Ejecuta el plan Documentacion/Admind_Documentacion/07_Planes/activos/V2/V2-06_Sesion_Sin_Sorpresas.md en modo construido.` Toca `apps/cuentas` y `config/` en los dos repos: no lo corras al mismo tiempo que [V2-01](V2-01_Barandas.md).

## 1. Seguimiento

**Dónde voy:** sin empezar.

| Fase | Deja funcionando | Estado | Modo | Explicada de vuelta | Verificación | Commit | Fecha |
|---|---|---|---|---|---|---|---|
| F0 | Punto de partida confirmado | pendiente | — | — | | — | |
| F1 | La API vence por inactividad con máximo y dice cuándo vence | pendiente | | | | | |
| F2 | El front avisa antes de vencer y renueva sin recargar | pendiente | | | | | |
| F3 | Al vencer, vuelve a la misma página tras entrar | pendiente | | | | | |
| F4 | Borradores en el navegador para formularios largos | pendiente | | | | | |
| F5 | Limpieza de tokens y sesiones vencidos | pendiente | | | | | |
| F6 | Notas al día | pendiente | | | | | |

### Desviaciones

Ninguna.

### Conceptos por repasar

Ninguno.

## 2. Instrucciones para el agente

### 2.1 Qué leer antes de empezar

1. [README de la serie V2](README.md).
2. Este plan completo.
3. [cuentas](../../../05_Modulos/cuentas.md): el token opaco, su huella y el conjunto activo.
4. [frontend](../../../02_Arquitectura/frontend.md), sección *`apps/cuentas/sesion.py`*.
5. `Backend/Admind_Backend/apps/cuentas/README.md` y `Frontend/Admind_Front-End/apps/cuentas/README.md`.

### 2.2 Reglas propias de este plan

- **El token nunca llega al navegador** ([cuentas](../../../05_Modulos/cuentas.md)): el aviso y la renovación pasan por el servidor del front.
- **El reloj del navegador no decide.** Si el JavaScript cree que queda tiempo y la API dice que no, gana la API (un 401 cierra la sesión como hoy).
- `next` solo acepta rutas del mismo sitio (`url_has_allowed_host_and_scheme`): nunca una dirección de afuera.

## 3. Decisiones que toma Alejo

| ID | Decisión | Opciones | Recomendada | Respuesta |
|---|---|---|---|---|
| D1 | Cuánto dura la sesión | a) Vence tras 30 min sin uso, con un máximo de 8 h desde el ingreso b) 60 min sin uso y máximo 12 h c) 1 h fija desde el ingreso, como hoy, y solo se agrega el aviso | a | |
| D2 | Aviso antes de vencer | a) Dos minutos antes, con «Seguir conectado» b) Sin aviso | a | |
| D3 | Lo escrito en formularios largos | a) Se guarda en el navegador (`sessionStorage`) mientras no se envíe: anuncios, casos e infracciones b) No se guarda | a | |

Con D1 a o b cambia lo que se dijo en la sustentación («la sesión dura 1 hora contada desde el ingreso»): [estudio_alejo](../../../10_Sustentacion/estudio_alejo.md) no se toca, pero [cuentas](../../../05_Modulos/cuentas.md) sí.

## 4. Decisiones menores que el plan ya fija

| ID | Decisión |
|---|---|
| P1 | `TokenDeSesion` gana `vence_maximo`. `vence_en` pasa a ser «vence si no se usa». Los tokens viejos (sin `vence_maximo`) usan `vence_en` como máximo |
| P2 | Renovar escribe en la base a lo sumo una vez por minuto por sesión: solo si al token le quedan menos de `inactividad - 1 min` |
| P3 | La API responde en toda petición autenticada la cabecera `X-Sesion-Vence-En` (ISO 8601). El front la copia a su sesión |
| P4 | `POST /auth/sesion/renovar/` responde `{"vence_en": …}`. No cuenta como un uso distinto: renueva igual que cualquier petición. Va en `RUTAS_SIN_CONJUNTO` de la prueba del intruso |
| P5 | La sesión del front vence en `vence_maximo`; la inactividad la controla la API |
| P6 | El aviso de ingreso tras vencer dice «Tu sesión terminó. Vuelve a entrar para seguir donde estabas.» |
| P7 | Un borrador se borra al enviar el formulario con éxito (la página siguiente lo indica con `data-borrador-enviado`) o al cerrar la pestaña |

## 5. Punto de partida verificado

- `Backend/Admind_Backend/apps/cuentas/models.py`: `TokenDeSesion` con `huella`, `conjunto_activo`, `dos_factores_verificado`, `creado_en`, `vence_en`. Última migración: `cuentas/0002_tokendesesion.py`.
- `config/settings.py`: `DURACION_TOKEN_DE_SESION = timedelta(hours=1)`.
- `apps/cuentas/servicios.py`: `iniciar_sesion()` fija `vence_en`; `sesion_vigente(token)` busca por huella y `vence_en__gt=now`; `cerrar_sesion()` borra la fila. Nada borra los tokens vencidos.
- `apps/cuentas/views.py:52`: `IniciarSesionView` responde `token`, `vence_en` y el estado de la sesión.
- `tests/aislamiento/test_intruso.py:935`: `RUTAS_SIN_CONJUNTO`.
- Front: `apps/cuentas/sesion.py` `abrir_sesion()` hace `set_expiry(vence_en)`; `SesionRequeridaMiddleware` manda al ingreso sin `next`; `apps/cuentas/errores.py` (`ErroresDeApiMiddleware`) ante un 401 hace `cerrar_sesion()` y redirige al ingreso sin mensaje. `SESSION_ENGINE` es de archivos.
- `static/js/sesion.js` (8 líneas): evita que «atrás» muestre páginas con sesión después de salir. `templates/base/base.html` lo carga con `defer`.

## 6. Mapa de la funcionalidad

```mermaid
sequenceDiagram
  participant N as Navegador
  participant F as Front
  participant A as API
  N->>F: cualquier página
  F->>A: petición con Token
  A-->>F: respuesta + X-Sesion-Vence-En (renovado)
  F-->>N: página con data-sesion-vence
  Note over N: 2 min antes: aviso «Seguir conectado»
  N->>F: POST /sesion/renovar/ (fetch, CSRF)
  F->>A: POST /auth/sesion/renovar/
  A-->>F: {vence_en}
  F-->>N: {vence_en} y el aviso se va
```

## F0 · Confirmar el punto de partida

- [ ] **B0.1** · Las dos suites y `makemigrations --check`. Rama `v2/06-sesion` en los dos repos.

## F1 · Vencimiento por inactividad en la API

**Deja funcionando:** una sesión usada cada 10 minutos sigue viva hasta el máximo; una sin uso 30 minutos responde 401.

**Concepto de la fase:** vencimiento deslizante con tope: cada uso corre la fecha, pero nunca más allá del máximo.

- [ ] **B1.1** · explicado · `Backend/Admind_Backend/config/settings.py`
  - **Forma:** `SESION_INACTIVIDAD = timedelta(minutes=int(os.environ.get("ADMIND_SESION_INACTIVIDAD_MIN", "30")))` y `SESION_MAXIMA = timedelta(hours=int(os.environ.get("ADMIND_SESION_MAXIMA_H", "8")))` (con los números de D1). `DURACION_TOKEN_DE_SESION` se borra cuando nada lo use (`grep -rn DURACION_TOKEN_DE_SESION`).
- [ ] **B1.2** · explicado · `apps/cuentas/models.py` y la migración `cuentas/0003_sesion_por_inactividad`
  - **Qué:** `vence_maximo = models.DateTimeField(null=True, blank=True)` (P1). Un índice en `vence_en` para la limpieza de F5.
- [ ] **B1.3** · explicado · `apps/cuentas/servicios.py`
  - **Forma:**
    ```python
    def iniciar_sesion(correo, contrasena):
        ...
        ahora = timezone.now()
        sesion = TokenDeSesion.objects.create(..., vence_en=ahora + settings.SESION_INACTIVIDAD,
                                              vence_maximo=ahora + settings.SESION_MAXIMA)


    def renovar(sesion, ahora=None):
        """Corre el vencimiento por inactividad, sin pasar del máximo. Escribe a lo sumo una vez por minuto (P2)."""
        ahora = ahora or timezone.now()
        tope = sesion.vence_maximo or sesion.vence_en
        nuevo = min(ahora + settings.SESION_INACTIVIDAD, tope)
        if nuevo - sesion.vence_en >= timedelta(minutes=1):
            TokenDeSesion.objects.filter(pk=sesion.pk).update(vence_en=nuevo)
            sesion.vence_en = nuevo
        return sesion
    ```
    `sesion_vigente()` llama `renovar(sesion)` después de las comprobaciones que ya hace.
- [ ] **B1.4** · explicado · `apps/cuentas/middleware.py` (nuevo) y `MIDDLEWARE` en `config/settings.py`
  - **Qué:** `CabeceraDeVencimientoMiddleware`: después de la respuesta, si `getattr(request, "auth", None)` es un `TokenDeSesion`, pone `X-Sesion-Vence-En` con `sesion.vence_en.isoformat()` (P3). DRF copia `request.auth` al `HttpRequest` al autenticar.
- [ ] **B1.5** · `tuyo` (modelo: `CerrarSesionView`) · `apps/cuentas/views.py` y `urls.py`: `RenovarSesionView` (`POST`, `permitida_sin_segundo_factor = True`) que responde `{"vence_en": request.auth.vence_en}`; ruta `sesion/renovar/` con nombre `sesion-renovar`. El login responde además `vence_maximo`. Agregar `"sesion-renovar"` a `RUTAS_SIN_CONJUNTO` con un comentario.
- [ ] **B1.6** · explicado · pruebas en `apps/cuentas/tests.py` (sin instalar `freezegun`: se pasa `ahora` a `renovar()` o se mueve `vence_en` en la base)
  - `test_usar_la_sesion_corre_el_vencimiento`, `test_el_vencimiento_no_pasa_del_maximo`, `test_sin_uso_por_mas_de_la_inactividad_responde_401`, `test_renovar_escribe_a_lo_sumo_una_vez_por_minuto` (`django_assert_num_queries`), `test_toda_respuesta_autenticada_trae_x_sesion_vence_en`, `test_un_token_sin_vence_maximo_usa_vence_en_como_tope`.

**Cierre de F1**

- **Verificación:** suite del back en verde y `makemigrations --check`.
- **Explicar de vuelta:** qué pasa con `vence_en` desde el ingreso hasta el máximo.
- **Pregunta de jurado:** ¿por qué no se escribe en la base en cada petición?
- **Commit sugerido:** `feat(cuentas): sesión que vence por inactividad con un máximo [HU-01]`

## F2 · El aviso antes de vencer

**Deja funcionando:** dos minutos antes de vencer aparece el aviso; «Seguir conectado» renueva sin recargar y no se pierde lo escrito.

- [ ] **B2.1** · explicado · `Frontend/Admind_Front-End/cliente_api/http.py`
  - **Qué:** una constante `CLAVE_VENCE_EN = "vence_en"`; en `enviar()`, si la respuesta trae `X-Sesion-Vence-En`, se guarda en `request.session[CLAVE_VENCE_EN]`. `cliente_api/cuentas.py` gana `renovar_sesion(request)`.
- [ ] **B2.2** · `tuyo` (modelo: `cerrar_sesion` en `apps/cuentas/views.py`) · vista `renovar` en `apps/cuentas/views.py`, ruta `sesion/renovar/` (`cuentas:renovar`), solo `POST`: llama a la API y responde `JsonResponse({"vence_en": …})`; ante `NoAutenticado`, `401` en JSON.
- [ ] **B2.3** · explicado · `templates/base/aplicacion.html`
  - **Qué:** el `<main>` (o el `<body>`) lleva `data-sesion-vence="{{ request.session.vence_en }}"` y un bloque oculto:
    ```django
    <div class="aviso-sesion" data-aviso-sesion hidden role="alertdialog" aria-labelledby="aviso-sesion-texto">
      <p id="aviso-sesion-texto">Tu sesión se cierra en dos minutos por inactividad.</p>
      <form data-renovar-sesion action="{% url 'cuentas:renovar' %}" method="post">{% csrf_token %}
        <button class="am-btn am-btn--primario" type="submit">Seguir conectado</button>
      </form>
    </div>
    ```
- [ ] **B2.4** · explicado · `static/js/sesion.js` (se amplía; lo de «atrás» se queda)
  - **Qué:** lee `data-sesion-vence`; programa el aviso para `vence - 120 s`; al enviar el formulario del aviso, `preventDefault()` y `fetch(action, {method: "POST", body: new FormData(form)})`; con la respuesta nueva, esconde el aviso y reprograma. Al llegar a `vence` sin renovar, `location.assign` a la página de ingreso con `?next=` de la ruta actual. Sin librerías.
- [ ] **B2.5** · CSS del aviso en `static/css/estructura.css`: fijo abajo a la derecha, ancho completo bajo 640 px, con `--sombra-flotante` (flota). Solo variables.
- [ ] **B2.6** · pruebas del front: la vista `renovar` (200 con JSON; 401 en JSON), la cabecera se guarda en la sesión, la plantilla trae `data-sesion-vence` y el aviso oculto. El JavaScript se prueba a mano (guion).

**Cierre de F2**

- **Commit sugerido:** `feat(cuentas): aviso antes de vencer la sesión con «Seguir conectado» [HU-01]`

## F3 · Volver a donde estaba

**Deja funcionando:** si la sesión vence en `/casos/123/`, después de entrar (y del segundo factor, si aplica) se vuelve a `/casos/123/`, con el aviso de P6.

- [ ] **B3.1** · explicado · `apps/cuentas/errores.py` y `apps/cuentas/sesion.py`
  - **Qué:** ante un 401, `cerrar_sesion()`, después `request.session["aviso_de_ingreso"] = MENSAJE_SESION_TERMINADA` y redirección a `cuentas:ingreso` con `?next=` (la ruta actual si fue `GET`; en un `POST`, la ruta del `Referer` si es del mismo sitio). `SesionRequeridaMiddleware` hace lo mismo cuando no hay token.
- [ ] **B3.2** · `apps/cuentas/views.py`, vista de ingreso: muestra y borra `aviso_de_ingreso`; guarda `next` en la sesión (`siguiente`) si pasa `url_has_allowed_host_and_scheme(next, {request.get_host()}, request.is_secure())`; `destino_despues_de_entrar()` (en `sesion.py`) va a `siguiente` cuando ya no falta el segundo factor ni elegir conjunto.
- [ ] **B3.3** · pruebas: `test_un_401_vuelve_al_ingreso_con_next_y_aviso`, `test_tras_entrar_vuelve_a_next`, `test_next_de_otro_sitio_se_ignora`, `test_next_sobrevive_al_segundo_factor`.

**Cierre de F3**

- **Pregunta de jurado:** ¿qué ataque evita validar `next`?
- **Commit sugerido:** `feat(cuentas): volver a la página de antes tras entrar de nuevo [HU-01]`

## F4 · Borradores en el navegador (D3 a)

- [ ] **B4.1** · explicado · `static/js/borradores.js` (nuevo)
  - **Qué:** a todo `<form data-borrador="<clave>">`, guarda en `sessionStorage` el valor de sus `textarea` e `input[type=text]` al escribir; al cargar, si los campos están vacíos, los llena y muestra «Recuperamos lo que estabas escribiendo» con un botón «Descartar»; si la página tiene `data-borrador-enviado="<clave>"`, borra esa clave (P7). Todo dentro de `try`: sin `sessionStorage`, no hace nada.
- [ ] **B4.2** · `tuyo` (modelo: B4.1) · `data-borrador` en los formularios de `apps/anuncios/templates/anuncios/nuevo.html`, `apps/casos/templates/casos/nuevo.html` e `apps/infracciones/templates/infracciones/nueva.html`; las vistas, al guardar con éxito, marcan `data-borrador-enviado` en la página a la que redirigen (por un valor en la sesión que se lee una vez).
- [ ] **B4.3** · pruebas: las tres plantillas traen `data-borrador`; la página tras guardar trae `data-borrador-enviado`.

**Cierre de F4**

- **Commit sugerido:** `feat(pantallas): borradores en el navegador para anuncios, casos e infracciones [V2-06]`

## F5 · Limpieza de lo vencido

- [ ] **B5.1** · explicado · `Backend/Admind_Backend/apps/cuentas/management/commands/limpiar_sesiones.py`
  - **Qué:** borra los `TokenDeSesion` con `vence_en` de hace más de un día y dice cuántos. Los tokens no son registros del conjunto: cerrar sesión ya los borra hoy.
- [ ] **B5.2** · prueba del comando (crea uno vencido y uno vigente; queda el vigente).
- [ ] **B5.3** · Con [V2-01](V2-01_Barandas.md) D5 a: `despliegue/limpieza/` con un timer diario que corre `manage.py limpiar_sesiones` en el back y `manage.py clearsessions` en el front, y su README.

**Cierre de F5**

- **Commit sugerido:** `chore(cuentas): limpiar tokens y sesiones vencidos [V2-06]`

## F6 · Notas

- [ ] **B6.1** · [cuentas](../../../05_Modulos/cuentas.md) (vencimiento, cabecera, renovar, limpieza), [frontend](../../../02_Arquitectura/frontend.md) (aviso, `next`, borradores) y la lista de rutas de la API en [endpoints_api](../../../10_Sustentacion/datos/endpoints_api.md) solo si se regenera con su script.

## Cierre del plan

Las dos suites, `makemigrations --check` y [actualizar_contexto](../../../09_Protocolos/actualizar_contexto.md).

## Lo que el agente no puede hacer

- Correr `migrate` en `admind_db` y en el VPS; instalar el timer de F5.
- Probar el aviso esperando de verdad.

## Guion de prueba manual

Con `ADMIND_SESION_INACTIVIDAD_MIN=3` en el `.env` del back para probar rápido:

1. Entrar y dejar la pestaña quieta: al minuto 1 aparece el aviso; «Seguir conectado» lo quita y la página no se recarga.
2. Empezar un caso, escribir dos párrafos y esperar sin tocar nada: la sesión vence, el ingreso dice P6; al entrar se vuelve al formulario y el texto sigue ahí.
3. Usar la aplicación cada minuto durante más tiempo que el máximo de prueba: al llegar al máximo hay que entrar de nuevo.
4. Pegar en la barra `/?next=https://otro-sitio.com`: tras entrar se queda en AdMind.

## Fuera de este plan

- «Recordarme en este equipo» y sesiones de días.
- Ver y cerrar las sesiones abiertas desde el perfil.
