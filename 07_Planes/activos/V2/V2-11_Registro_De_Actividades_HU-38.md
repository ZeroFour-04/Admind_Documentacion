---
resumen: "Construye HU-38: el registro de actividades, una vista de solo lectura sobre la auditoría del conjunto activo con filtros por fecha, persona, acción y entidad, paginada, con el antes y el después de cada cambio. Consultarla también queda registrado."
titulo: "AdMind V2 — Plan del registro de actividades (HU-38)"
tipo: plan
modo: guiado
estado: activo
serie: V2
orden: 11
hu: [HU-38]
fecha: 2026-11-30
para: "Sonnet construye; Alejo decide y revisa"
modelo_sugerido: "Sonnet"
depende_de: [V2-04]
alcance: "Back: app nueva apps/actividades (solo lectura sobre apps/auditoria), config, prueba del intruso. Front: cliente_api/actividades.py, apps/auditoria (la carpeta reservada), el menú lateral y pruebas"
punto_de_partida: "Backend main a27c37b (866 pruebas), Frontend main ee4a84f (558 pruebas). Verificado el 2026-11-30"
---

# AdMind V2 — Plan del registro de actividades (HU-38)

> [!IMPORTANT]
> **Alejo:** llena la columna *Respuesta* de la sección 3. HU-38 está en *Condicional* ([alcance](../../../01_Contexto/alcance.md) 3.3): D1 decide si entra en V2. Para empezar: `Ejecuta el plan Documentacion/Admind_Documentacion/07_Planes/activos/V2/V2-11_Registro_De_Actividades_HU-38.md en modo construido.` Usa el paginador de [V2-04](V2-04_Listados_Paginados.md). Crea una app en la API y toca `config/`: **avísale a Camilo**.

## 1. Seguimiento

**Dónde voy:** sin empezar.

| Fase | Deja funcionando | Estado | Modo | Explicada de vuelta | Verificación | Commit | Fecha |
|---|---|---|---|---|---|---|---|
| F0 | Punto de partida confirmado | pendiente | — | — | | — | |
| F1 | `GET /actividades/` con filtros, paginado y consulta registrada | pendiente | | | | | |
| F2 | Pantalla «Registro de actividades» | pendiente | | | | | |
| F3 | Notas e historia al día | pendiente | | | | | |

### Desviaciones

Ninguna.

### Conceptos por repasar

Ninguno.

## 2. Instrucciones para el agente

### 2.1 Qué leer antes de empezar

1. [README de la serie V2](README.md).
2. Este plan completo.
3. [backend](../../../02_Arquitectura/backend.md), *La auditoría*: registro de solo inserción, `Registro` sin `update()` ni `delete()`.
4. [capas](../../../03_Reglas/capas.md), *Cómo se hablan las apps*: `comun` y `auditoria` no importan apps de negocio.
5. [riesgos](../../../06_Decisiones/riesgos.md): R10 (el Superusuario y sus consultas).
6. `Backend/Admind_Backend/apps/auditoria/README.md` y `Frontend/Admind_Front-End/apps/auditoria/README.md` (la carpeta ya está reservada para esta consulta).

### 2.2 Reglas propias de este plan

- **Solo lectura.** Ninguna ruta escribe en la auditoría salvo la fila de la propia consulta (D3 a).
- **`apps/auditoria` no cambia de reglas:** la lectura vive en una app nueva, `apps/actividades`, que puede importar `auditoria` y `permisos` (P1).
- Los textos de las acciones («Envió una solicitud de reserva») son presentación: viven en el front ([capas](../../../03_Reglas/capas.md), pregunta 7). La API manda el código (`reserva.enviar`).

## 3. Decisiones que toma Alejo

| ID | Decisión | Opciones | Recomendada | Respuesta |
|---|---|---|---|---|
| D1 | ¿Entra en V2? | a) Sí: la auditoría se escribe en cada operación y hoy nadie la puede leer b) No: queda en Condicional | a | |
| D2 | Quién la ve | a) Administración y Superusuario, con `auditoria.ver` (ya está en el catálogo y es sensible) b) Solo el Superusuario | a | |
| D3 | ¿Consultar el registro deja fila? | a) Sí: `actividades.consultar` con los filtros usados (Ley 1581: quién miró datos personales) b) No | a | |
| D4 | Exportar | a) No, como la bandeja de triage b) Sí, a Excel | a | |

## 4. Decisiones menores que el plan ya fija

| ID | Decisión |
|---|---|
| P1 | App nueva `apps/actividades` en el back, sin modelos; ruta `GET /actividades/` con nombre `actividades` |
| P2 | Filtros: `desde` y `hasta` (fechas locales, inclusivas), `actor` (UUID de persona), `accion` (texto exacto, o prefijo si termina en `.`: `reserva.`), `entidad` (texto exacto). Un filtro que no sirve da 400, como en la bandeja de triage |
| P3 | Orden: el más reciente primero (`-creado_en`, `-id`); paginado con `apps/comun/paginacion.py` |
| P4 | Cada fila trae `id`, `creado_en`, `actor` (`id` y nombre), `accion`, `entidad`, `entidad_id`, `antes`, `despues`, `detalle` y `via_superusuario` |
| P5 | En pantalla, la acción con su texto si está en el diccionario del front y, si no, el código tal cual; el antes y el después como lista «campo: antes → después» |
| P6 | El ítem del lateral se llama «Registro de actividades», va en el grupo Configuración ([V2-02](V2-02_Arreglos_Visuales.md), F5) y sale con `auditoria.ver` |

## 5. Punto de partida verificado

- `Backend/Admind_Backend/apps/auditoria/models.py`: `Registro(ModeloDeConjunto)` con `actor` (FK a `personas.Persona`), `accion`, `entidad`, `entidad_id`, `antes`, `despues`, `detalle`, `via_superusuario`, `creado_en`; manager por conjunto con `QuerySet` sin `update()` ni `delete()`; índices `auditoria_reciente (conjunto, -creado_en)` y `auditoria_por_actor (conjunto, actor, accion, creado_en)`.
- `apps/auditoria/servicios.py`: `registrar(...)` y `contar(...)`. El docstring dice que no importa ninguna app de negocio.
- `apps/permisos/catalogo.py`: `auditoria.ver` en Administración, en `PERMISOS` y en `PERMISOS_SENSIBLES`; ninguna vista lo exige hoy.
- `tests/aislamiento/test_intruso.py:863`: `LISTADOS`.
- Front: `apps/auditoria/` solo tiene `README.md`; no está en `INSTALLED_APPS` del front ni en `config/urls.py`.

## 6. Mapa de la funcionalidad

`/actividades/?desde=…&accion=reserva.` (front) → `cliente_api.actividades.listar(request, **filtros, pagina)` → `GET /actividades/` → `ActividadesView(VistaDeConjunto)`: `exigir_permiso("auditoria.ver")` → `ConsultarActividadesSerializer` → `actividades.servicios.consultar(**filtros)` (filtra `Registro.objects`, ya acotado al conjunto) → `respuesta_paginada()`; con D3 a, `auditoria.servicios.registrar(actor, "actividades.consultar", "Registro", detalle={"filtros": …})`.

## F0 · Confirmar el punto de partida

- [ ] **B0.1** · Las dos suites. Que exista `apps/comun/paginacion.py` ([V2-04](V2-04_Listados_Paginados.md)); si no, se para. Rama `v2/11-actividades` en los dos repos.

## F1 · La consulta en la API

**Deja funcionando:** Administración con el segundo factor verificado lista la auditoría de su conjunto con filtros; Secretaría recibe 403; nada de otro conjunto aparece.

- [ ] **B1.1** · explicado · `Backend/Admind_Backend/apps/actividades/` (nueva)
  - **Qué:** `__init__.py`, `apps.py`, `README.md` (solo lectura sobre `auditoria`, por qué es otra app), `servicios.py`, `serializers.py`, `views.py`, `urls.py`, `tests.py`. Registrar la app, `path("actividades/", include("apps.actividades.urls"))` y `("/actividades/", "Actividades")` en `config/openapi.py`.
- [ ] **B1.2** · explicado · `apps/actividades/servicios.py`
  - **Forma:**
    ```python
    def consultar(desde=None, hasta=None, actor=None, accion="", entidad=""):
        """La auditoría del conjunto activo, del más reciente al más antiguo (HU-38). Solo lectura."""
        registros = Registro.objects.select_related("actor").order_by("-creado_en", "-id")
        if desde:
            registros = registros.filter(creado_en__date__gte=desde)
        ...
        if accion.endswith("."):
            registros = registros.filter(accion__startswith=accion)
        elif accion:
            registros = registros.filter(accion=accion)
        return registros
    ```
- [ ] **B1.3** · `tuyo` (modelo: `ConsultarBandejaSerializer` de reservas) · `ConsultarActividadesSerializer` (P2, `desde` posterior a `hasta` da 400) y `RegistroSerializer` (P4, el nombre del actor como `f"{nombres} {apellidos}"`).
- [ ] **B1.4** · explicado · `apps/actividades/views.py`
  - **Qué:** `ActividadesView(VistaDeConjunto)` con `GET`: `exigir_permiso(request, "auditoria.ver")`, valida la consulta, con D3 a registra `actividades.consultar` y responde `respuesta_paginada(request, consulta, lambda filas: RegistroSerializer(filas, many=True).data)`.
- [ ] **B1.5** · `tests/aislamiento/test_intruso.py`: `"actividades"` en `LISTADOS`, con un ayudante que registra una fila en el otro conjunto y comprueba que su `id` no aparezca.
- [ ] **B1.6** · explicado · `apps/actividades/tests.py`
  - `test_hu38_administracion_lista_la_auditoria_del_conjunto`, `test_hu38_sin_auditoria_ver_responde_403` (Secretaría, Residente), `test_hu38_pide_el_segundo_factor`, `test_hu38_filtra_por_fechas_persona_accion_y_prefijo`, `test_hu38_un_filtro_que_no_sirve_responde_400`, `test_hu38_consultar_deja_su_propia_fila` (D3 a), `test_hu38_no_hay_ruta_que_escriba` (`POST`, `PUT` y `DELETE` dan 405).

**Cierre de F1**

- **Verificación:** suite del back en verde.
- **Explicar de vuelta:** por qué la lectura vive en otra app y no en `auditoria`.
- **Pregunta de jurado:** ¿qué garantiza que Administración del conjunto A no vea la auditoría del B?
- **Commit sugerido:** `feat(actividades): consulta del registro de actividades [HU-38]`

## F2 · La pantalla

**Deja funcionando:** «Registro de actividades» en el lateral de Administración, con filtros, tabla paginada y el detalle de cada cambio.

- [ ] **B2.1** · `Frontend/Admind_Front-End/cliente_api/actividades.py`: `listar(request, pagina=1, **filtros)`.
- [ ] **B2.2** · explicado · `apps/auditoria/` del front: `apps.py`, `urls.py` (`""` con nombre `lista`, montado en `config/urls.py` como `actividades/`), `views.py`, `forms.py` (los filtros de P2; la persona como lista de usuarios de `cliente_api.cuentas.listar_usuarios`), `etiquetas.py` (P5) y `templates/auditoria/lista.html`. Registrar la app en `INSTALLED_APPS`.
  - **Qué en `etiquetas.py`:** un `dict` `codigo → texto` construido con las acciones que hoy se registran: `grep -rhn "registrar(" -A3 Backend/Admind_Backend/apps --include=servicios.py | grep -oE '"[a-z_]+\.[a-z_]+"' | sort -u`. Las que falten salen con su código (P5).
- [ ] **B2.3** · explicado · `templates/auditoria/lista.html`
  - **Qué:** el formulario de filtros (como el del panel de solicitudes), una tabla `am-tabla am-tabla--apilable` con fecha (día en letras y hora), persona, acción (texto) y entidad, y en cada fila un `<details>` «Ver cambios» con P5 y la marca «Vía Superusuario» cuando aplique. El parcial de paginación de [V2-04](V2-04_Listados_Paginados.md). Estado vacío: «No hay actividades con esos filtros».
- [ ] **B2.4** · el ítem del lateral (P6) en `apps/cuentas/templatetags/menu_lateral.py` si [V2-02](V2-02_Arreglos_Visuales.md) F5 ya está; si no, en `templates/componentes/lateral.html` con el mismo marcado de los demás ítems.
- [ ] **B2.5** · pruebas en `tests/test_actividades.py`: sin `auditoria.ver` redirige o muestra «No tienes acceso»; la tabla muestra el texto de una acción conocida y el código de una desconocida; los filtros llegan a la API; el detalle muestra «campo: antes → después»; el ítem del lateral sale solo con el permiso.

**Cierre de F2**

- **Commit sugerido:** `feat(actividades): pantalla del registro de actividades [HU-38]`

## F3 · Notas e historia

- [ ] **B3.1** · [backend](../../../02_Arquitectura/backend.md) (la consulta), [mapa_codigo](../../../02_Arquitectura/mapa_codigo.md) (la app nueva en los dos repos), [alcance](../../../01_Contexto/alcance.md) (si D1 a, el registro de actividades deja Condicional) y [historias](../../../08_Estado/historias.md) (HU-38 construida).
- [ ] **B3.2** · [riesgos](../../../06_Decisiones/riesgos.md) R10: con D3 a, «las consultas del registro sí quedan»; las demás lecturas del Superusuario siguen abiertas.

## Cierre del plan

Las dos suites y [actualizar_contexto](../../../09_Protocolos/actualizar_contexto.md).

## Lo que el agente no puede hacer

- Avisarle a Camilo. La prueba manual de quien no programó.

## Guion de prueba manual

1. Como Administración, aprobar una reserva y cambiar un rol; en «Registro de actividades», las dos acciones arriba, con su detalle.
2. Filtrar por `reserva.` y por la fecha de hoy: solo las de reservas de hoy.
3. Como Secretaría, el ítem no aparece y `/actividades/` no se abre.
4. Con D3 a, la consulta del paso 2 aparece como «Consultó el registro de actividades».

## Fuera de este plan

- Registrar las lecturas del Superusuario en otros módulos (R10).
- La auditoría técnica de plataforma (`auditoria_tecnica.ver`) y la vista entre conjuntos.
- Que el usuario de la base no tenga `UPDATE` ni `DELETE` sobre la auditoría (necesita dos usuarios de base, [pendientes](../../../08_Estado/pendientes.md) §5).
