---
resumen: "Rehace la portería para el celular del vigilante: visitas adentro como tarjetas con «Registrar salida» a la vista, formulario de ingreso con tipo de documento (pasaporte incluido), búsqueda por nombre, documento o placa, viviendas agrupadas por torre, y lo mismo en el ingreso a zonas."
titulo: "AdMind V2 — Plan de la portería en el celular"
tipo: plan
modo: guiado
estado: activo
serie: V2
orden: 5
hu: [HU-27, HU-28]
fecha: 2026-11-30
para: "Sonnet construye; Alejo decide y revisa"
modelo_sugerido: "Sonnet"
depende_de: [V2-02]
alcance: "Back: apps/visitantes (modelo, migración, serializers, servicio de búsqueda). Front: apps/visitantes, apps/ingresos, cliente_api/visitantes.py, static/css y static/js de portería, y sus pruebas"
punto_de_partida: "Backend main a27c37b (866 pruebas), Frontend main ee4a84f (558 pruebas), visitantes/0003 como última migración de su app. Verificado el 2026-11-30"
hallazgos: [M11, B6, B7]
---

# AdMind V2 — Plan de la portería en el celular

> [!IMPORTANT]
> **Alejo:** llena la columna *Respuesta* de la sección 3. Para empezar: `Ejecuta el plan Documentacion/Admind_Documentacion/07_Planes/activos/V2/V2-05_Porteria_Movil.md en modo construido.` `visitantes` es la app de Camilo y este plan le agrega una migración y un campo: **avísale antes de fundirlo**.

## 1. Seguimiento

**Dónde voy:** sin empezar.

| Fase | Deja funcionando | Estado | Modo | Explicada de vuelta | Verificación | Commit | Fecha |
|---|---|---|---|---|---|---|---|
| F0 | Punto de partida confirmado | pendiente | — | — | | — | |
| F1 | La API registra visitantes con cualquier tipo de documento y busca por placa | pendiente | | | | | |
| F2 | Visitantes: adentro ahora como tarjetas, salida a la vista, búsqueda | pendiente | | | | | |
| F3 | Formulario de ingreso para el celular | pendiente | | | | | |
| F4 | Ingreso a zonas con el mismo patrón | pendiente | | | | | |
| F5 | Notas y aviso a Camilo | pendiente | | | | | |

### Desviaciones

Ninguna.

### Conceptos por repasar

Ninguno.

## 2. Instrucciones para el agente

### 2.1 Qué leer antes de empezar

1. [README de la serie V2](README.md).
2. Este plan completo.
3. [parqueaderos](../../../05_Modulos/parqueaderos.md) (la visita con parqueadero y su salida) e [ingresos](../../../05_Modulos/ingresos.md) (registro en la puerta y aforo).
4. [personas](../../../05_Modulos/personas.md): tipos de documento y normalización.
5. `Backend/Admind_Backend/apps/visitantes/README.md`, `Frontend/Admind_Front-End/apps/visitantes/README.md` y `apps/ingresos/README.md` del front.

### 2.2 Reglas propias de este plan

- **El campo de la API sigue llamándose `cedula`** (P1): cambiarle el nombre rompería el contrato con todo lo que ya lo usa.
- La confirmación de la salida que ya existe (repite nombre, placa y parqueadero) se conserva: es el patrón de HU-12.
- Nada de lo legal de HU-27 (finalidad, autorización, retención): sigue pendiente ([pendientes](../../../08_Estado/pendientes.md) §4).

## 3. Decisiones que toma Alejo

| ID | Decisión | Opciones | Recomendada | Respuesta |
|---|---|---|---|---|
| D1 | Documento del visitante | a) Tipo de documento (CC, TI, CE, PAS, PPT, la lista de `Persona`) y número validado con las mismas reglas que al crear usuarios b) Solo agregar pasaporte c) Como hoy, solo cédula | a | |
| D2 | Qué ve primero el vigilante | a) «Adentro ahora» arriba, con un botón grande «Registrar visita» que abre el formulario b) El formulario arriba y la lista abajo, como hoy | a | |
| D3 | Búsqueda | a) Un campo «Buscar por nombre, documento o placa» que filtra en la API (ya acepta `buscar`; se agrega la placa) b) Sin búsqueda | a | |

## 4. Decisiones menores que el plan ya fija

| ID | Decisión |
|---|---|
| P1 | `Visitante.tipo_documento` nuevo, con `CC` por defecto para las filas que ya existen. El número sigue en `cedula`; en pantalla se llama «Número de documento» |
| P2 | Las viviendas del formulario se agrupan con `<optgroup>` por agrupación (Torre 1, Torre 2…); sin agrupación, «Sin agrupar» |
| P3 | La hora de entrada se muestra como «hace 25 min» además de la hora, calculada en el servidor del front al pintar la página (sin JavaScript) |
| P4 | Las visitas que ya salieron hoy van en un bloque plegado «Salieron hoy» debajo de «Adentro ahora» |
| P5 | Un vigilante ve lo de hoy y lo que sigue adentro de días anteriores, como hoy (plan P10 de HU-28). El historial completo sigue siendo de `visitante.ver_historico` |

## 5. Punto de partida verificado

- `Backend/Admind_Backend/apps/visitantes/models.py`: `Visitante` con `nombre`, `cedula` (`max_length=20`), `placa_vehiculo`, `tipo_vehiculo`, `unidad`, `parqueadero`, `hora_entrada`, `hora_salida`, `salida_registrada_por`. Última migración: `visitantes/0003_parqueadero.py`.
- `apps/visitantes/serializers.py:9`: `cedula = campo_cedula()` (solo dígitos, de 5 a 11). `tipo_vehiculo` es `Auto`, `Moto` o `Bicicleta`.
- `apps/visitantes/servicios.py:55` `visitantes_para(solo_de_hoy, buscar=None)`: filtra por `nombre` o `cedula`, no por placa. La vista (`apps/visitantes/views.py:33`) ya lee `q` o `buscar`.
- `apps/personas/validadores.py`: `validar_documento(tipo, numero)` (el pasaporte admite letras) y `TipoDocumento` en `apps/personas/models.py`.
- Front: `apps/visitantes/forms.py` usa `campo_cedula()` de `apps/usuarios/validacion.py:71` (etiqueta «CC»); `apps/usuarios/forms.py:40` ya tiene `tipo_documento` con `TIPOS_DE_DOCUMENTO`. `cliente_api/visitantes.py:4` `listar(request)` no manda `buscar`.
- `apps/visitantes/templates/visitantes/lista.html`: el formulario arriba (líneas 18-60) y una tabla de 8 columnas con «Registrar salida» dentro de un `<details>` (líneas 118-140). `static/js/visitantes.js` muestra u oculta los campos del vehículo.
- `apps/ingresos/templates/ingresos/lista.html`: registro y salida de las zonas con ingreso.

## 6. Mapa de la funcionalidad

Vigilante → `visitantes:lista` (GET con `buscar`) → `cliente_api.visitantes.listar(request, buscar)` → `GET /visitantes/?buscar=` → `visitantes_para()` (nombre, documento o placa). Registrar: formulario → `POST /visitantes/` con `tipo_documento` y `cedula` → `validar_documento` → `registrar_ingreso()`. Salida: botón en la tarjeta → confirmación con el contenido → `POST /visitantes/<id>/salida/`.

## F0 · Confirmar el punto de partida

- [ ] **B0.1** · Las dos suites y `makemigrations --check`. Rama `v2/05-porteria-movil` en los dos repos.

## F1 · Documento y búsqueda en la API

**Deja funcionando:** un visitante con pasaporte `AB123456` se registra; buscar `ABC12` encuentra la visita del carro `ABC123`.

- [ ] **B1.1** · explicado · `Backend/Admind_Backend/apps/visitantes/models.py` y la migración `0004_tipo_documento`
  - **Qué:** `tipo_documento = models.CharField(max_length=3, choices=TipoDocumento.choices, default=TipoDocumento.CC)` y una `CheckConstraint` `visitante_tipo_documento_valido` (como `persona_tipo_documento_valido`). Repetir `*ModeloDeConjunto.Meta.constraints` si el `Meta` declara `constraints` ([invariantes](../../../03_Reglas/invariantes.md)).
  - **Comprobación:** `makemigrations visitantes` crea una sola migración; `migrate` sobre una base con visitas deja todas en `CC`.
- [ ] **B1.2** · explicado · `apps/visitantes/serializers.py`
  - **Qué:** en `RegistrarVisitanteSerializer`, `tipo_documento = serializers.ChoiceField(choices=TipoDocumento.choices, default=TipoDocumento.CC)` y `cedula = serializers.CharField(max_length=20)`; en `validate()`, `datos["cedula"] = validar_documento(datos["tipo_documento"], datos["cedula"])`, con el error en `{"cedula": …}`. `VisitanteSerializer` agrega `tipo_documento`. El servicio `registrar_ingreso` recibe y guarda `tipo_documento`.
- [ ] **B1.3** · `tuyo` (modelo: el filtro de `visitantes_para`) · `apps/visitantes/servicios.py:66-69`: agregar `Q(placa_vehiculo__icontains=termino)`.
- [ ] **B1.4** · pruebas en `apps/visitantes/test_visitantes.py`: pasaporte con letras se acepta; cédula con letras da 400 en `cedula`; sin `tipo_documento` queda `CC`; búsqueda por placa; la salida y el parqueadero siguen igual. **No se cambia ninguna aserción existente** de Camilo; si una falla, se para y se avisa.

**Cierre de F1**

- **Verificación:** suite del back en verde y `makemigrations --check`.
- **Pregunta de jurado:** ¿por qué se conserva el nombre `cedula` en la API aunque ya no sea siempre una cédula?
- **Commit sugerido:** `feat(visitantes): tipo de documento del visitante y búsqueda por placa [HU-27]`

## F2 · «Adentro ahora» como tarjetas

**Deja funcionando:** en el celular, el vigilante ve primero quién está adentro y le da salida sin desplazarse a los lados.

- [ ] **B2.1** · explicado · `Frontend/Admind_Front-End/apps/visitantes/views.py` y `cliente_api/visitantes.py`
  - **Qué:** `listar(request, buscar="")` manda `?buscar=`. La vista separa la lista en `adentro` (sin `hora_salida`) y `salieron_hoy`, calcula `hace` (P3) y pasa `buscar` de vuelta al formulario.
- [ ] **B2.2** · explicado · `apps/visitantes/templates/visitantes/lista.html` (con D2 a, para quien registra)
  - **Forma:**
    ```django
    <div class="porteria__acciones">
      <a class="am-btn am-btn--primario porteria__registrar" href="#nueva-visita">Registrar visita</a>
      <form method="get" class="porteria__buscar" role="search">
        <label class="am-campo__etiqueta" for="buscar">Buscar por nombre, documento o placa</label>
        <input class="am-campo__control" id="buscar" name="buscar" value="{{ buscar }}" type="search">
      </form>
    </div>
    <section aria-labelledby="t-adentro">
      <h2 id="t-adentro">Adentro ahora <span class="am-num">({{ adentro|length }})</span></h2>
      <ul class="porteria__tarjetas" role="list">
        {% for visita in adentro %}
          <li class="am-tarjeta porteria__tarjeta">
            … nombre, documento, vivienda, «entró a las 10:40 · hace 25 min», vehículo y parqueadero …
            … el mismo bloque de confirmación de salida de hoy, con el botón visible …
          </li>
        {% empty %}
          <li class="am-vacio">No hay visitas adentro. Cuando registres una, aparece aquí.</li>
        {% endfor %}
      </ul>
    </section>
    <details class="porteria__salieron"><summary>Salieron hoy ({{ salieron_hoy|length }})</summary> … </details>
    ```
    Quien tiene `visitante.ver_historico` y no registra sigue viendo la tabla del historial (con la paginación de [V2-04](V2-04_Listados_Paginados.md) si ya está).
- [ ] **B2.3** · `static/css/porteria.css` (nuevo, cargado por la plantilla): rejilla de una columna en el celular y dos desde 700 px; botón de salida con `min-height:var(--toque-minimo)` y ancho completo en el celular. Solo variables.
- [ ] **B2.4** · pruebas en `tests/test_visitantes.py`: el vigilante ve «Adentro ahora» con las visitas sin salida y el formulario de salida de cada una; «Salieron hoy» con las demás; la búsqueda llega a la API (`buscar` en la URL simulada); el estado vacío invita a registrar.

**Cierre de F2**

- **Commit sugerido:** `feat(visitantes): adentro ahora como tarjetas con la salida a la vista [HU-28]`

## F3 · El formulario de ingreso en el celular

**Deja funcionando:** registrar una visita a pie o en carro se hace con el pulgar.

- [ ] **B3.1** · explicado · `apps/visitantes/forms.py`
  - **Qué:** `tipo_documento` (como en `apps/usuarios/forms.py:40`) y `cedula` con etiqueta «Número de documento»; la validación del front repite la del back (pasaporte con letras) usando lo que ya hay en `apps/usuarios/validacion.py`.
- [ ] **B3.2** · `apps/visitantes/templates/visitantes/lista.html`: el formulario va en `<section id="nueva-visita">` debajo de la lista (D2 a); tipo y número en una fila desde 700 px; el número con `inputmode="numeric"` salvo con pasaporte (`static/js/visitantes.js` lo cambia al elegir el tipo); la vivienda con `<optgroup>` por agrupación (P2: la vista arma los grupos con la agrupación que trae `cliente_api.unidades`); «Registrar ingreso» a ancho completo en el celular.
- [ ] **B3.3** · pruebas: el formulario manda `tipo_documento`; un error de la API en `cedula` se muestra bajo el campo; las viviendas salen agrupadas.

**Cierre de F3**

- **Commit sugerido:** `feat(visitantes): formulario de ingreso para el celular con tipo de documento [HU-27]`

## F4 · Ingreso a zonas con el mismo patrón

- [ ] **B4.1** · `tuyo` (modelo: F2) · `Frontend/Admind_Front-End/apps/ingresos/templates/ingresos/lista.html` y `apps/ingresos/views.py`
  - **Qué:** las personas adentro de cada zona como tarjetas con «Registrar salida» visible, la ocupación de cada zona arriba («Gimnasio: 3 de 12») y la búsqueda del residente por documento con un campo grande. Sin cambios en la API.
- [ ] **B4.2** · pruebas en `tests/test_ingresos.py` para lo que cambia en la pantalla.

**Cierre de F4**

- **Commit sugerido:** `feat(ingresos): ingreso a zonas pensado para el celular [V2-05]`

## F5 · Notas y aviso

- [ ] **B5.1** · [parqueaderos](../../../05_Modulos/parqueaderos.md) y la fila de HU-27 en [historias](../../../08_Estado/historias.md): tipo de documento, búsqueda por placa, pantalla nueva.
- [ ] **B5.2** · [pendientes](../../../08_Estado/pendientes.md) §3: avisarle a Camilo de `visitantes/0004` y del campo `tipo_documento`.

## Cierre del plan

Las dos suites, `makemigrations --check` y [actualizar_contexto](../../../09_Protocolos/actualizar_contexto.md).

## Lo que el agente no puede hacer

- Avisarle a Camilo. Correr `migrate` en `admind_db` y en el VPS.
- Probarlo en el celular del vigilante.

## Guion de prueba manual

1. En un celular, entrar como Vigilancia: arriba «Registrar visita» y «Adentro ahora».
2. Registrar a una visitante con pasaporte `AB123456`, a pie: aparece en «Adentro ahora» con «hace 0 min».
3. Registrar un carro `ABC123` en un parqueadero; buscar `abc`: aparece.
4. Registrar la salida del carro: la confirmación nombra la placa y el parqueadero; la visita pasa a «Salieron hoy» y el puesto queda libre.

## Fuera de este plan

- Pre-registro de visitas por el residente con código o QR: diferenciador para un plan aparte.
- Lo legal de HU-27 (finalidad, autorización y retención) y el aviso al apartamento.
