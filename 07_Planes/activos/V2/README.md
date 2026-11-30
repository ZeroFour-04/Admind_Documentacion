---
resumen: "Índice de los quince planes de AdMind V2: en qué orden se ejecutan, de qué depende cada uno, qué modelo conviene, cómo se arranca un agente, qué no se corre en paralelo, qué decide Alejo antes de cada uno y qué hallazgo de la auditoría del 2026-11-30 resuelve."
titulo: "AdMind V2 — índice de planes"
tipo: plan
estado: activo
serie: V2
fecha: 2026-11-30
origen: "auditoría de los tres repositorios del 2026-11-30 sobre Backend main a27c37b, Frontend main ee4a84f y Documentación main c616369"
actualizado: 2026-11-30
revisado: 2026-11-30
---

# AdMind V2 — índice de planes

Quince planes salidos de la auditoría del 2026-11-30, para pulir la plataforma en 10 a 12 semanas. Cada plan se sostiene solo: dice qué leer, qué decide Alejo, qué archivos toca con su ruta y su línea, qué prueba da cada fase por hecha y qué commit deja. Usan la plantilla de [plan guiado](../../../09_Protocolos/Plantillas/plan_guiado.md), así que sirven para que un agente construya o para estudiarlos guiado.

## Cómo se arranca un plan

**Antes:** llena la columna *Respuesta* de la sección 3 del plan. Un agente no empieza una fase cuya decisión esté vacía. Las recomendadas están juntas más abajo.

**En un chat nuevo** de Claude Code abierto en `A D M I N D/`, pega una de estas líneas:

```text
Lee Documentacion/Admind_Documentacion/AGENTS.md y ejecuta el plan Documentacion/Admind_Documentacion/07_Planes/activos/V2/<archivo>.md en modo construido. Trabaja en la rama v2/<nn>-<tema> de cada repositorio. Al cerrar cada fase corre las pruebas, actualiza el Seguimiento del plan y haz un commit con el mensaje sugerido. Sin push ni PR.
```

- **Sin commits del agente:** quita la frase del commit; el agente deja la fase lista y te propone el mensaje.
- **Retomar:** `Retoma el plan …/V2/<archivo>.md desde su Seguimiento.` El avance vive en el plan, no en el chat.
- **Estudiarlo:** `Ejecuta el plan …/V2/<archivo>.md en modo guiado.` ([ejecutar_plan_guiado](../../../09_Protocolos/ejecutar_plan_guiado.md)).
- **Un plan por chat.** Al terminar, el agente sigue *Cerrar* de [abrir_y_cerrar_un_plan](../../../09_Protocolos/abrir_y_cerrar_un_plan.md): actualiza el contexto y mueve el plan a `hechos/`.

## Orden

Tres olas. Dentro de una ola, el orden de la tabla es el recomendado; la columna *Depende de* dice lo que de verdad no se puede saltar.

| Plan | Qué resuelve | Depende de | Modelo | Repos | Sesiones |
|---|---|---|---|---|---|
| **Ola 0 · Antes de todo** | | | | | |
| [V2-00 Bóveda al día](V2-00_Boveda_Al_Dia.md) | La documentación quedó en octubre: los agentes leen un mapa equivocado | — | Sonnet | Docs | 1 |
| [V2-01 Barandas](V2-01_Barandas.md) | Límite de intentos en el ingreso, registro de errores, correos de cuentas, credenciales, respaldo, encabezados, tope de archivos, limpieza y ramas | — | Sonnet | Back, Front | 2 |
| **Ola 1 · Lo visual, la interfaz y las vistas** | | | | | |
| [V2-02 Arreglos visuales](V2-02_Arreglos_Visuales.md) | Fondo liviano, calendario sin huecos, accesibilidad base, textos y lateral agrupado | V2-01 | Sonnet | Front | 2 |
| [V2-03 Inicio por rol](V2-03_Inicio_Por_Rol.md) | El Inicio vacío pasa a un bento por rol con lo urgente | V2-02 | Opus (API), Sonnet (pantalla) | Back, Front | 2 |
| [V2-04 Listados paginados](V2-04_Listados_Paginados.md) | Ocho listados sin paginar y tablas que no se leen en el celular | V2-02 | Opus, Sonnet en F3 | Back, Front | 2 a 3 |
| [V2-05 Portería en el celular](V2-05_Porteria_Movil.md) | Vigilancia: adentro ahora, salida a la vista, pasaporte, búsqueda por placa | V2-02 | Sonnet | Back, Front | 2 |
| [V2-06 Sesión sin sorpresas](V2-06_Sesion_Sin_Sorpresas.md) | La sesión se corta a la hora exacta y se pierde lo escrito | V2-01 | Opus | Back, Front | 2 |
| [V2-07 Calendario que informa](V2-07_Calendario_Que_Informa.md) | El calendario no dice qué días están cerrados, llenos o disponibles | V2-02 | Opus (API), Sonnet (pantalla) | Back, Front | 1 a 2 |
| **Ola 2 · El núcleo** | | | | | |
| [V2-08 Cancelación (HU-17)](V2-08_Cancelacion_HU-17.md) | `CANCELADA` existe y nada la produce | V2-01 | Opus | Back, Front | 2 |
| [V2-09 Condiciones del alquiler (HU-15)](V2-09_Condiciones_Del_Alquiler_HU-15.md) | Aprobar no deja un contrato congelado y versionado | V2-08 | Opus | Back, Front | 2 |
| [V2-10 Oportunidades y campana (HU-19, HU-18)](V2-10_Oportunidades_Y_Campana_HU-19_HU-18.md) | R9 sin construir; la campana no llega a la pantalla | V2-07 | Opus | Back, Front | 2 |
| [V2-11 Registro de actividades (HU-38)](V2-11_Registro_De_Actividades_HU-38.md) | La auditoría se escribe y nadie la puede leer | V2-04 | Sonnet | Back, Front | 1 a 2 |
| [V2-12 Anulación (HU-20)](V2-12_Anulacion_HU-20.md) | Un registro equivocado no se puede anular | V2-05 | Opus | Back, Front | 3 |
| [V2-13 Prioridad de citas (HU-23)](V2-13_Prioridad_De_Citas_HU-23.md) | Las citas no tienen la prioridad que sí tienen los casos | V2-02 | Sonnet | Back, Front | 1 |
| [V2-14 Cambio de horario (HU-32)](V2-14_Cambio_De_Horario_HU-32.md) | Cambiar el horario no avisa ni ofrece alternativas | V2-13 | Opus | Back, Front | 2 a 3 |

**Cuál modelo.** Sonnet para lo que el plan ya deja casi escrito: CSS, plantillas, patrones que se repiten. Opus para lo que tiene estados, concurrencia, cambios de contrato entre los dos repos o un algoritmo (V2-04, V2-06, V2-08 a V2-10, V2-12 y V2-14). Si un plan marca dos modelos, se puede abrir un chat por fase.

**Tiempo.** Unas 29 sesiones de agente en total. Con dos personas, cabe en 10 a 12 semanas junto con las pruebas manuales; con dos meses, se deja V2-12 y V2-14 para después.

## Qué no correr al mismo tiempo

Dos planes en dos chats a la vez se pisan si tocan los mismos archivos ([planes](../../planes.md), *Si se abre uno nuevo*). Estos son los puntos calientes de la serie:

| Archivo | Lo tocan |
|---|---|
| `Backend/…/tests/aislamiento/test_intruso.py` | V2-03, V2-04, V2-06, V2-07, V2-08, V2-09, V2-10, V2-11, V2-12, V2-13, V2-14 (agregan entradas: el choque se resuelve fácil) |
| `Backend/…/apps/reservas/servicios.py` | V2-03 (una función), V2-07, V2-08, V2-09, V2-10 |
| `Backend/…/config/settings.py` y `config/urls.py` | V2-01, V2-03, V2-06, V2-11 |
| `Frontend/…/templates/componentes/lateral.html` y el menú | V2-02, V2-05, V2-11 |
| `Frontend/…/cliente_api/http.py` | V2-01, V2-06 |
| `Frontend/…/templates/base/aplicacion.html` | V2-02, V2-06 |
| `Frontend/…/static/css/estructura.css` | V2-02, V2-04, V2-06, V2-12 |
| `apps/visitantes` (de Camilo) | V2-04, V2-05, V2-12 |
| `apps/citas` (de Camilo) | V2-13, V2-14 |

Dos carriles que casi no se cruzan, uno por persona, después de V2-00 y V2-01: **A** V2-02 → V2-05 → V2-03 → V2-04 (pantallas) y **B** V2-08 → V2-09 → V2-07 → V2-10 (reservas; V2-07 espera a que A haya cerrado V2-02). Lo que tocan los dos en `test_intruso.py` es agregar líneas, y V2-03 agrega una sola función a `reservas/servicios.py`.

## Reglas comunes de la serie

Todo plan V2 respeta, además de las suyas:

1. **Punto de partida.** Backend `main` en `a27c37b` (866 pruebas, 94,4 % de cobertura), Frontend `main` en `ee4a84f` (558 pruebas), `makemigrations --check` limpio. La fase F0 de cada plan lo confirma; si no coincide, se para.
2. **Ramas.** Una rama corta por plan, `v2/<nn>-<tema>`, en cada repo que toque, desde la rama que decida [V2-01](V2-01_Barandas.md) D6. Antes del primer plan, `desarrollo` se iguala a `main` (V2-01, B0.2). Los PR los abre Alejo ([git](../../../03_Reglas/git.md)).
3. **Commits.** `tipo(app): qué hace [HU-XX]`, o `[V2-NN]` si no hay historia. Uno por fase, con la suite en verde.
4. **Verificación**, desde cada repo, en Git Bash: `./.venv/Scripts/python.exe -m pytest -q` y, en el back, `./.venv/Scripts/python.exe manage.py makemigrations --check --dry-run`. Con la suite en rojo no se sigue.
5. **Lo que no se hace sin Alejo:** instalar o descargar algo, tocar `config/settings_pruebas.py`, un permiso o un rol nuevo, una tabla global nueva, un componente o un color nuevo, cualquier cosa que borre datos ([trabajo_con_ia](../../../03_Reglas/trabajo_con_ia.md)). Si el plan no lo previó, se para y se pregunta.
6. **Toda ruta nueva de la API** se registra en `tests/aislamiento/test_intruso.py` ([invariantes](../../../03_Reglas/invariantes.md)).
7. **Las pruebas de Camilo** no cambian de aserción salvo que el plan lo nombre; las migraciones en sus apps se le avisan.
8. **Al cerrar** un plan: [actualizar_contexto](../../../09_Protocolos/actualizar_contexto.md), la fila de la historia en [historias](../../../08_Estado/historias.md), las decisiones respondidas a [construccion](../../../06_Decisiones/construccion.md), y la parte humana (prueba manual de quien no programó, `migrate` en `admind_db` y en el VPS) a [pendientes](../../../08_Estado/pendientes.md).

## Decisiones por llenar

La recomendada de cada una. El detalle, las opciones y el porqué están en la sección 3 de cada plan.

| Plan | Decisiones (recomendada) |
|---|---|
| V2-00 | Ninguna |
| V2-01 | D1 caché en archivos · D2 5 intentos por correo y 30 por IP cada 15 min · D3 errores a la salida estándar · D4 respaldo en Object Storage de Oracle · D5 carpeta `despliegue/` · D6 ramas cortas → `desarrollo` → `main`, con `desarrollo` igualado · D7 HSTS gradual |
| V2-02 | D1 fondo **liso** por defecto (revisa lo del 30-oct) · D2 cristal quieto · D3 una sola entrada de 200 ms · D4 manda la capa «apariencia» · D5 lateral en cinco grupos · D6 «Panel de solicitudes», «Visitantes», «Documento» |
| V2-03 | D1 endpoint `GET /paneles/inicio/` · D2 las teselas de la tabla · D3 actualizar al cargar |
| V2-04 | D1 respuesta siempre en sobre · D2 25 por página · D3 la paginación como pie de Tabla · D4 ocho tablas apilables |
| V2-05 | D1 tipo de documento completo · D2 «Adentro ahora» primero · D3 búsqueda por nombre, documento o placa |
| V2-06 | D1 30 min sin uso y máximo 8 h · D2 aviso dos minutos antes · D3 borradores en el navegador |
| V2-07 | D1 se tocan los disponibles y los llenos · D2 decir cuántas franjas libres · D3 la agenda de citas queda igual |
| V2-08 | D1 el residente cancela hasta que empiece · D2 puede retirar una apartada · D3 motivo obligatorio solo para Administración · D4 Administración hasta que termine · D5 con pago declarado se permite |
| V2-09 | D1 un texto con plantilla · D2 Administración versiona con motivo · D3 sin aceptación del residente · D4 las condiciones reemplazan el motivo al aprobar |
| V2-10 | D1 el tercer intento da 409 · D2 las oportunidades no se reinician · D3 se puede quitar la campana · D4 sin lista de avisos aparte |
| V2-11 | D1 entra en V2 · D2 Administración y Superusuario · D3 consultar deja fila · D4 sin exportar |
| V2-12 | D1 anuncios, visitas, ingresos y vínculos · D2 solo el Superusuario · D3 avisar al anular un anuncio · D4 sin límite de tiempo |
| V2-13 | D1 en la fila de la pestaña Citas · D2 sin aviso al residente · D3 niveles comunes en `comun` |
| V2-14 | D1 tres alternativas · D2 en los próximos 14 días, las más cercanas · D3 no vencen · D4 agenda libre si no quiere ninguna |

## De la auditoría a los planes

Hallazgos de la auditoría del 2026-11-30 y dónde se resuelven.

| Hallazgo | Plan |
|---|---|
| A1 Ingreso sin límite de intentos | V2-01 F2 |
| A2 Errores 500 sin registro | V2-01 F4 |
| A4 Correos de cuentas dentro de la petición | V2-01 F3 |
| A5 Credenciales vistas sin rotar | V2-01 F1 |
| A6 Sin respaldo automático documentado | V2-01 F5 |
| M1 Listados sin paginar | V2-04 |
| M2 Archivos sin tope en el front | V2-01 F8 (el tope); el almacenamiento fuera de la base queda fuera |
| M6 Sesión que se corta sin aviso | V2-06 |
| M7 Calendario con días en blanco | V2-02 F2 y V2-07 |
| M8 Fondo cristal pesado por defecto | V2-02 F1 |
| M9 Inicio vacío | V2-03 |
| M10 Documentación en octubre | V2-00 |
| M11 Portería solo con cédula | V2-05 |
| M13 Ramas y despliegue sin barandas | V2-01 F10 |
| B1 y B2 Encabezados y CORS | V2-01 F6 |
| B6 Accesibilidad base | V2-02 F3 |
| B7 Textos de la interfaz | V2-02 F4 |
| B9 Contraseña y correo repetido | V2-01 F7 |
| B10 Limpieza de los repos | V2-01 F9 |
| Núcleo: HU-15, HU-17, HU-18, HU-19, HU-20, HU-23, HU-32, HU-38 | V2-08 a V2-14 |

**Corrección a la auditoría:** el hallazgo B7 decía que el tipo de vehículo salía crudo («carro»). Era un dato de prueba sembrado directo en la base; la API solo acepta Auto, Moto o Bicicleta. Lo demás de B7 sigue en pie.

## Lo que queda fuera de esta serie

Sin plan todavía; cada uno se puede escribir con [Inicio](../../../Inicio.md):

- **A3, Ley 1581:** política de tratamiento, autorización al registrar personas y visitantes, aviso de finalidad real y depuración por retención. Necesita el texto legal validado antes de programar.
- **M3** cola de tareas con reintentos; **M2** almacenamiento de archivos fuera de la base.
- **M4** baja del conjunto completa (auditoría, confirmación con el nombre, reactivación) y **M5** exigir conjunto operativo para reservar: son decisiones abiertas en [pendientes](../../../08_Estado/pendientes.md) §5.
- **M12** reportes duplicados y descargas sin auditoría; **M14** CI del front (cobertura, ruff, Dependabot); **B3** teléfonos en E.164; **B5** tipos de Swagger; **B8** rendimiento menor.
- Funcionalidad nueva: importación masiva con ensayo (HU-36), respaldo por conjunto (HU-37), habitantes de la vivienda, pre-registro de visitas con código, avisos push, indicadores para Administración.

## Ver también

- [planes](../../planes.md) — la lista de todos los planes
- [abrir_y_cerrar_un_plan](../../../09_Protocolos/abrir_y_cerrar_un_plan.md) — ejecutar y cerrar un plan
- [pendientes](../../../08_Estado/pendientes.md) — lo que sigue abierto
- [historias](../../../08_Estado/historias.md) — de la historia a su plan
