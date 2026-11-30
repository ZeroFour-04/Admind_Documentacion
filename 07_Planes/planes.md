---
resumen: "Lista de planes de trabajo: cuáles están activos y cuáles ya se ejecutaron, con la historia que cubre cada uno y la nota donde quedó lo vigente."
tipo: plan
origen: "reorganización del 2026-09-30; revisada contra el código el 2026-10-11"
actualizado: 2026-11-30
revisado: 2026-10-30
---

# Planes

Cómo se escribe y se cierra uno: [abrir_y_cerrar_un_plan](../09_Protocolos/abrir_y_cerrar_un_plan.md).

## Serie V2 (2026-11-30)

Quince planes salidos de la auditoría del 2026-11-30, en `activos/V2/`. El orden, las dependencias, el modelo sugerido, lo que no se corre en paralelo y las decisiones recomendadas están en su índice: [V2/README](activos/V2/README.md).

| Plan | Historia | Qué cubre | Estado |
|---|---|---|---|
| [V2-00 Bóveda al día](activos/V2/V2-00_Boveda_Al_Dia.md) | — | Mueve a `hechos/` los planes ejecutados y pone al día estado, historias, mapa y notas de módulo | Escrito, sin ejecutar |
| [V2-01 Barandas](activos/V2/V2-01_Barandas.md) | HU-01, HU-02 | Límite de intentos en el ingreso, correos de cuentas fuera de la petición, registro de errores, credenciales, respaldo, encabezados, tope de archivos, limpieza y ramas. D1 a D7 | Escrito, sin ejecutar |
| [V2-02 Arreglos visuales](activos/V2/V2-02_Arreglos_Visuales.md) | HU-11, HU-40 | Fondo liso por defecto, cristal quieto, calendario sin huecos, accesibilidad base, textos y lateral agrupado desde datos. D1 a D6 | Escrito, sin ejecutar |
| [V2-03 Inicio por rol](activos/V2/V2-03_Inicio_Por_Rol.md) | — | `GET /paneles/inicio/` y el bento de cada rol. D1 a D3 | Escrito, sin ejecutar |
| [V2-04 Listados paginados](activos/V2/V2-04_Listados_Paginados.md) | — | Paginador común para ocho listados y tablas apilables en el celular. D1 a D4 | Escrito, sin ejecutar |
| [V2-05 Portería en el celular](activos/V2/V2-05_Porteria_Movil.md) | HU-27, HU-28 | Adentro ahora como tarjetas, tipo de documento del visitante y búsqueda por placa. D1 a D3 | Escrito, sin ejecutar |
| [V2-06 Sesión sin sorpresas](activos/V2/V2-06_Sesion_Sin_Sorpresas.md) | HU-01 | Vencimiento por inactividad con máximo, aviso, volver a la página, borradores y limpieza. D1 a D3 | Escrito, sin ejecutar |
| [V2-07 Calendario que informa](activos/V2/V2-07_Calendario_Que_Informa.md) | HU-11, HU-13 | `GET /reservas/calendario/` y el estado de cada día en pantalla. D1 a D3 | Escrito, sin ejecutar |
| [V2-08 Cancelación](activos/V2/V2-08_Cancelacion_HU-17.md) | HU-17 | Cancelar una reserva (residente y Administración). D1 a D5 | Escrito, sin ejecutar |
| [V2-09 Condiciones del alquiler](activos/V2/V2-09_Condiciones_Del_Alquiler_HU-15.md) | HU-15 | Condiciones congeladas al aprobar y versionadas. D1 a D4 | Escrito, sin ejecutar |
| [V2-10 Oportunidades y campana](activos/V2/V2-10_Oportunidades_Y_Campana_HU-19_HU-18.md) | HU-19, HU-18 | R9 y la campana en la pantalla. D1 a D4 | Escrito, sin ejecutar |
| [V2-11 Registro de actividades](activos/V2/V2-11_Registro_De_Actividades_HU-38.md) | HU-38 | Consulta de la auditoría con filtros y paginación. D1 a D4 | Escrito, sin ejecutar |
| [V2-12 Anulación](activos/V2/V2-12_Anulacion_HU-20.md) | HU-20 | Anular anuncios, visitas, ingresos y vínculos. D1 a D4 | Escrito, sin ejecutar |
| [V2-13 Prioridad de citas](activos/V2/V2-13_Prioridad_De_Citas_HU-23.md) | HU-23 | Prioridad de las citas y orden de la pestaña Citas. D1 a D3 | Escrito, sin ejecutar |
| [V2-14 Cambio de horario](activos/V2/V2-14_Cambio_De_Horario_HU-32.md) | HU-32 | Citas afectadas, explicación obligatoria y tres alternativas sin repetir. D1 a D4 | Escrito, sin ejecutar |

## Activos

> [!WARNING] Verificado el 2026-11-30
> Los siete planes de esta tabla ya están ejecutados y en `main` de los dos repos (los de estilo y el de «Los escribo yo», con los commits del front del 30-oct). Los mueve a *Hechos* el plan [V2-00](activos/V2/V2-00_Boveda_Al_Dia.md).

| Plan | Historia | Qué cubre | Estado |
|---|---|---|---|
| [Plan_Parqueaderos_De_Residentes](activos/Plan_Parqueaderos_De_Residentes.md) | HU-34 | Asignar, reasignar y liberar parqueaderos de residentes con historial, tope por tipo de vehículo (regla del conjunto) y «Mi parqueadero». F0 a F3; D1 a D6 respondidas. Una ejecución en la nube se descartó el 24/10. Construido el 25/10 en `feat/parqueaderos-asignacion`, sin commit | Construido, falta PR y prueba manual |
| [Plan_Infracciones](activos/Plan_Infracciones.md) | HU-30 | Registro de infracción que se comunica a propietario y arrendatario, se cierra con fecha y comentario y solo el Superusuario anula; sin campo de sanción. F0 a F4; D1 a D5 respondidas. Construido el 25/10 en `feat/infracciones-registro`, sin commit | Construido, falta `migrate`, PR y prueba manual |
| [Plan_Documentos](activos/Plan_Documentos.md) | HU-33 | Reglamento y manual de convivencia con versiones, pantalla «Documentos» y auditoría de cada descarga; sin actas. F0 a F3; D1 a D4 respondidas. Construido el 25/10 en `feat/documentos-por-tipo`, sin commit | Construido, falta respaldo, `migrate`, PR y prueba manual |

| [Plan_Quitar_Lista_Propia](activos/Plan_Quitar_Lista_Propia.md) | HU-39 | Quita del asistente de creación la opción «Los escribo yo» (patrón `lista`), solo en el front; la API la sigue aceptando. F0 a F5, sin decisiones. Para Gemini Flash. Validado el 30/10 en una copia: 496 pruebas | Escrito, sin ejecutar |
| [Plan_Estilo_Visual_Base](activos/Plan_Estilo_Visual_Base.md) | Sin historia | La capa visual «con vida», solo en el front: degradados y sombras teñidos con el acento de cada conjunto, íconos en el lateral, animación de entrada y fondo elegible (liso, color o cristal). **Relaja** sistema_visual 6.1 y 6.2. F0 a F6, D1 y D2 con respuesta recomendada. Para Gemini Flash; **va primero** | Escrito, sin ejecutar |
| [Plan_Estilo_Visual_Conjuntos](activos/Plan_Estilo_Visual_Conjuntos.md) | HU-26, HU-03 | Selector de conjuntos con portada del color de cada uno y asistente con píldoras, solo con CSS. F0 a F4. Necesita el plan base | Escrito, sin ejecutar |
| [Plan_Estilo_Visual_Zonas_Comunes](activos/Plan_Estilo_Visual_Zonas_Comunes.md) | HU-11 | «Zonas comunes» pasa de tabla a tarjetas por zona, con medidor de cupos y calendario y franjas lado a lado. Cambia 5 aserciones de `test_reservas.py`. F0 a F4. Necesita el plan base | Escrito, sin ejecutar |

Los tres planes de estilo comparten la carpeta [Plan_Estilo_Visual_Recursos](activos/Plan_Estilo_Visual_Recursos/): CSS, JS y plantillas ya probados que el agente copia con `cp` (escritos y validados el 2026-10-30 en una copia del front: Frontend `734a8f7`, 495 pruebas antes y 504 con los cuatro planes). Se mueven a *Hechos* juntos, cuando los tres estén cerrados.

Escritos el 2026-10-24 sobre Backend `7eb5b5a` y Frontend `8279616`. Los doce planes ejecutados están en *Hechos*, los once primeros con commit y sus migraciones aplicadas en `admind_db` (el del dashboard, 13/10, en Backend `85f9f23` y Frontend `d0e4af7`); el de triage (24/10) sigue sin commit.

Lo que sigue sin plan está en [pendientes](../08_Estado/pendientes.md), sección 9. Qué entra antes de la entrega sigue sin decidir ([abiertas](../06_Decisiones/abiertas.md), 12.8).

## Hechos

Un plan hecho es histórico y no se edita: menciona el rol Consejo, alfa y beta con el sentido anterior y otras cosas que cambiaron después. **Lo vigente está en la nota de la última columna** y en [construccion](../06_Decisiones/construccion.md). A todos les falta lo mismo: la prueba manual con el guion que trae cada uno ([pendientes](../08_Estado/pendientes.md), sección 2).

| Plan | Ejecutado | Historia | Qué cubrió | Lo vigente |
|---|---|---|---|---|
| [Admind_Plan_Sprints_2_3](hechos/Admind_Plan_Sprints_2_3.md) | 2026-09-27 | HU-06 a HU-13 | Roles, vínculos, áreas, reglas, bloqueo, confirmación y envío, más la auditoría mínima. Fases F0 a F10. Trae las decisiones D1 a D12, las menores P1 a P15 y el guion de prueba manual (§6) | [permisos](../05_Modulos/permisos.md), [unidades](../05_Modulos/unidades.md), [reservas](../05_Modulos/reservas.md), [invariantes](../03_Reglas/invariantes.md) |
| [Plan_Recuperacion_Contrasena](hechos/Plan_Recuperacion_Contrasena.md) | 2026-10-05 | HU-01 | Límite de 3 enlaces por hora y correo, correo real por SMTP y pruebas del front de las dos pantallas. F0 a F4, D1 a D6. Mixto: F0, F1 y F4 guiadas | [cuentas](../05_Modulos/cuentas.md) |
| [Plan_Anuncios_Con_Fotos](hechos/Plan_Anuncios_Con_Fotos.md) | 2026-10-05 | HU-25 | Publicar un anuncio con texto y hasta 4 fotos, y verlas en el tablón. F0 a F4, D1 a D8 y las menores P1 a P16. No fue guiado | [triage](../05_Modulos/triage.md) |
| [Plan_Estructura_De_Viviendas](hechos/Plan_Estructura_De_Viviendas.md) | 2026-10-06 | HU-39, primera parte | Agrupaciones, generador de viviendas con vista previa, su API y el paso «Viviendas» del asistente, con conjuntos mixtos y el requisito para quedar operativo. F0 a F4, D1 a D5 en a | [unidades](../05_Modulos/unidades.md) |
| [Plan_Motor_De_Reglas](hechos/Plan_Motor_De_Reglas.md) | 2026-10-06 | HU-09, HU-10, HU-13 | El motor por niveles para las áreas con reserva: aforo obligatorio en el área, reglas del conjunto (alfa) y del área (beta) una sola vez por tipo, descripción fija, días que no abre con motivo y el tablero de reglas. F0 a F5, D1 a D4 en a | [motor_reglas](../05_Modulos/motor_reglas.md) |
| [Plan_Asistente_De_Creacion](hechos/Plan_Asistente_De_Creacion.md) | 2026-10-06 | HU-03 y lo mínimo de HU-33 | El paso del reglamento en PDF, los requisitos para quedar operativo y el resumen de siete pasos. Dice en qué orden iban los tres planes del 06/10. F0 a F3; D1 en b, D2 a D5 en a | [conjuntos](../05_Modulos/conjuntos.md) |
| [Plan_Zonas_Con_Ingreso](hechos/Plan_Zonas_Con_Ingreso.md) | 2026-10-08 | Sin historia | El segundo modo de uso de una zona: modo de uso y permanencia en el área, regla de acompañantes, registro de entrada y salida por Vigilancia con aforo simultáneo, cupos a la vista y pantallas por rol. F0 a F7, D1 a D9. No fue guiado. Construido sin verificar lo legal (D3 a) | [ingresos](../05_Modulos/ingresos.md) |
| [Plan_Pago_De_Reserva](hechos/Plan_Pago_De_Reserva.md) | 2026-10-10 | HU-16 | Administración declara el pago de una reserva, con comprobante opcional; el residente puede subir el suyo; el archivo se valida por su firma y se sirve por una ruta validada. F0 a F4, D1 a D7 | [reservas](../05_Modulos/reservas.md) |
| [Plan_Parqueadero_De_Visitantes](hechos/Plan_Parqueadero_De_Visitantes.md) | 2026-10-10 | HU-28 y parte de HU-27 | Catálogo de parqueaderos con código, ocupación atada a la visita y liberación al registrar la salida; incluye la salida del visitante y la capa de servicio de `visitantes`. F0 a F5, D1 a D8 | [parqueaderos](../05_Modulos/parqueaderos.md) |
| [Plan_Pago_De_Administracion](hechos/Plan_Pago_De_Administracion.md) | 2026-10-10 | HU-35 | Tabla por vivienda y mes con buscador, check que pone Administración, comprobante que sube el residente y la mora que alimenta *paz y salvo* (F5, construida sin verificar lo legal). F0 a F5, D1 a D10 | [pagos](../05_Modulos/pagos.md) |
| [Plan_Dashboard_De_Solicitudes](hechos/Plan_Dashboard_De_Solicitudes.md) | 2026-10-13 | HU-14 y HU-29 | El dashboard de gestión con pestañas (Reservas, Casos y Citas sin función): categoría de rechazo, descarte de Secretaría, aviso al residente y orden por antigüedad; el ciclo completo de los casos sobre lo que subió Camilo; y la Secretaría deja de aprobar. F0 a F5, D1 a D9. Lo construyó el agente | [reservas](../05_Modulos/reservas.md), [triage](../05_Modulos/triage.md), [permisos](../05_Modulos/permisos.md) |
| [Plan_Triage_HU-22_HU-24](hechos/Plan_Triage_HU-22_HU-24.md) | 2026-10-24 | HU-22 y HU-24 | Una prueba por criterio del rechazo formal y los filtros de las pestañas de Reservas y Casos del dashboard (API validada, URL, antigüedad siempre visible). F0 a F4, D1 a D5. Lo construyó el agente, sin commit. Una ejecución anterior en la nube se descartó | [triage](../05_Modulos/triage.md), [reservas](../05_Modulos/reservas.md) |
| [Plan_Alta_De_Superusuarios](hechos/Plan_Alta_De_Superusuarios.md) | 2026-10-30 | HU-06 | Alta de Superusuarios desde el selector sin conjunto activo: POST /auth/superusuarios/ en la API y botón con formulario en el front. F0 a F2; D1 a D3 en a. Lo construyó el agente en `feat/superusuarios-desde-selector` | [cuentas](../05_Modulos/cuentas.md), [permisos](../05_Modulos/permisos.md) |

Los seis planes del 06/10 y del 10/10 se escribieron como guiados y Alejo pidió en todos que **los construyera el agente**; el de zonas con ingreso (08/10) no era guiado.

## Si se abre uno nuevo

Dos planes en dos chats a la vez se pisan en `config/`, `apps/permisos/catalogo.py`, el lateral del front y `tests/aislamiento/test_intruso.py`. La validación de un archivo por su firma ya existe en `apps/comun/archivos/comprobantes.py`: se reutiliza, no se crea otra.

## Ver también

- [abrir_y_cerrar_un_plan](../09_Protocolos/abrir_y_cerrar_un_plan.md) — cómo se abre, se ejecuta y se cierra
- [Inicio](../Inicio.md) — el arranque de un chat de planeación
- [historias](../08_Estado/historias.md) — de la historia a su plan
- [pendientes](../08_Estado/pendientes.md) — las pruebas manuales de cada plan y lo que sigue sin plan
