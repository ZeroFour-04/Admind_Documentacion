---
resumen: "Cierra los seis hallazgos altos de seguridad y operación: límite de intentos en el ingreso, correos de cuentas fuera de la petición, registro de errores, credenciales, respaldo diario, encabezados de producción, tope de archivos en el front y limpieza de los repos."
titulo: "AdMind V2 — Plan de barandas: seguridad y operación"
tipo: plan
modo: guiado
estado: activo
serie: V2
orden: 1
hu: [HU-01, HU-02]
fecha: 2026-11-30
para: "Sonnet construye; Alejo decide, revisa y hace los pasos marcados [Alejo] en el VPS y en GitHub"
modelo_sugerido: "Sonnet"
depende_de: []
alcance: "Back: config/settings.py, apps/cuentas, despliegue/ (nuevo). Front: config/settings.py, cliente_api/http.py y los cliente_api que suben archivos. Los dos: .env de ejemplo, .gitignore, .gitattributes"
punto_de_partida: "Backend main a27c37b (866 pruebas, 94,4 %), Frontend main ee4a84f (558 pruebas), sin migraciones pendientes. Verificado el 2026-11-30"
hallazgos: [A1, A2, A4, A5, A6, B1, B2, B9, B10, M2, M13]
---

# AdMind V2 — Plan de barandas: seguridad y operación

> [!IMPORTANT]
> **Alejo:** llena la columna *Respuesta* de la sección 3. Para empezar: `Ejecuta el plan Documentacion/Admind_Documentacion/07_Planes/activos/V2/V2-01_Barandas.md en modo construido.` Los pasos marcados **[Alejo]** no los hace el agente: son en el VPS o en GitHub, y el informe final te los deja listados. Es el primer plan de código de la serie: los demás dan por hecho que el ingreso ya tiene límite y que los errores quedan registrados.

## 1. Seguimiento

**Dónde voy:** sin empezar.

| Fase | Deja funcionando | Estado | Modo | Explicada de vuelta | Verificación | Commit | Fecha |
|---|---|---|---|---|---|---|---|
| F0 | Punto de partida confirmado y rama creada | pendiente | — | — | | — | |
| F1 | Ningún archivo versionado trae credenciales; rotación escrita | pendiente | | | | | |
| F2 | El sexto intento de ingreso en 15 min responde 429 | pendiente | | | | | |
| F3 | Recuperación y enlace de 2FA responden igual aunque el correo falle | pendiente | | | | | |
| F4 | Los errores 500 quedan en el registro de los dos servidores | pendiente | | | | | |
| F5 | Respaldo diario con rotación y restauración escrita | pendiente | | | | | |
| F6 | HSTS en el front y CORS con varios orígenes | pendiente | | | | | |
| F7 | Contraseña comparada con correo y nombre; correo repetido da 400 | pendiente | | | | | |
| F8 | El front rechaza un archivo demasiado grande antes de leerlo | pendiente | | | | | |
| F9 | Repos sin archivos sueltos y con fin de línea fijo en vendor | pendiente | | | | | |
| F10 | Ramas protegidas y limpias [Alejo] | pendiente | | | | | |

### Desviaciones

Ninguna.

### Conceptos por repasar

Ninguno.

## 2. Instrucciones para el agente

### 2.1 Qué leer antes de empezar

1. [README de la serie V2](README.md): reglas comunes de todos los planes V2.
2. Este plan completo.
3. [cuentas](../../../05_Modulos/cuentas.md): sesión por token, recuperación y segundo factor.
4. `Backend/Admind_Backend/apps/cuentas/README.md`, `Backend/Admind_Backend/config/README.md` y `Frontend/Admind_Front-End/cliente_api/README.md`.

### 2.2 Reglas propias de este plan

- **No se instala nada.** Ninguna fase agrega paquetes a `requirements.txt` (con D1 a y D3 a no hace falta).
- **`config/settings_pruebas.py` no se toca** (regla de AGENTS.md). Si una prueba necesita otra caché, se resuelve con fixtures.
- Los pasos **[Alejo]** se dejan escritos en el informe final; el agente no entra al VPS ni cambia GitHub.
- No se borran ramas ni se cambian protecciones de GitHub.

## 3. Decisiones que toma Alejo

| ID | Decisión | Opciones | Recomendada | Respuesta |
|---|---|---|---|---|
| D1 | Dónde viven los contadores de los límites | a) Caché en archivos (`FileBasedCache`) en una carpeta del VPS: compartida entre procesos y sobrevive a reinicios, sin instalar nada b) Redis: más rápido, pero hay que instalarlo en el VPS y agregar el paquete `redis` c) Caché en la base: crea una tabla global nueva (R12, va a la lista cerrada) | a | |
| D2 | Límites del ingreso | a) 5 intentos por correo y 30 por IP, cada 15 minutos b) 10 por correo y 60 por IP c) otros números | a | |
| D3 | Dónde quedan los errores | a) Registro a la salida estándar, que journald guarda en el VPS b) Además un servicio de errores (Sentry o GlitchTip): instala `sentry-sdk` y hay que revisar qué datos personales viajan en las trazas (Ley 1581) | a | |
| D4 | Dónde se guarda la copia del respaldo | a) Object Storage de Oracle (con la CLI `oci`) b) Otro equipo por `scp` o `rsync` c) Solo en el VPS: no protege de perder el disco | a | |
| D5 | Versionar los scripts del servidor | a) Carpeta `despliegue/` en el backend con scripts y unidades de systemd, sin secretos b) Dejarlos solo en el VPS | a | |
| D6 | Flujo de ramas desde ahora | a) Ramas cortas → PR a `desarrollo`; al cerrar cada plan, PR `desarrollo` → `main`. Antes de empezar se iguala `desarrollo` a `main` b) Ramas cortas → PR directo a `main`; `desarrollo` y `pruebas` se retiran c) Como está hoy | a | |
| D7 | HSTS en el front | a) Activarlo con 3600 s y subirlo a 31536000 tras una semana sin problemas b) No activarlo (si Cloudflare ya lo manda, se comprueba con `curl -I`) | a | |

## 4. Decisiones menores que el plan ya fija

| ID | Decisión |
|---|---|
| P1 | El límite cuenta todos los intentos, aciertos y fallos, como hace DRF; no se reinicia al acertar |
| P2 | La clave por correo es la huella SHA-256 del correo normalizado, igual que `LimiteDeEnlacesPorCorreo` |
| P3 | La IP del navegador la manda el front en `X-Forwarded-For`; la API usa `NUM_PROXIES = 1`. El front toma `CF-Connecting-IP` si existe (Cloudflare) y si no `REMOTE_ADDR` |
| P4 | Sin `ADMIND_CACHE_DIR` en el entorno, Django usa su caché en memoria de siempre: desarrollo y pruebas no cambian |
| P5 | El 429 del ingreso dice «Demasiados intentos de ingreso. Espera 15 minutos e intenta de nuevo.» y no revela si el correo existe |
| P6 | `.env _ejemplo` pasa a llamarse `.env.ejemplo` en los dos repos, sin ningún valor real |
| P7 | `LOGGING` escribe a stdout con `%(asctime)s %(levelname)s %(name)s %(message)s`; el nivel sale de `DJANGO_LOG_LEVEL` (INFO por defecto) |
| P8 | La API **no** activa `SECURE_SSL_REDIRECT` ni HSTS: el front la llama por `http://127.0.0.1:8000` y una redirección a HTTPS la rompería. Las dos advertencias de `check --deploy` de la API quedan aceptadas y escritas |
| P9 | `.gitattributes` del front: `static/js/vendor/** -text`, para que la huella de Alpine no cambie con el fin de línea |

## 5. Punto de partida verificado

- `Backend/Admind_Backend/apps/cuentas/views.py:52`: `IniciarSesionView` no declara `throttle_classes`; `REST_FRAMEWORK` (en `config/settings.py`) no trae `DEFAULT_THROTTLE_CLASSES` ni `NUM_PROXIES`.
- `apps/cuentas/limites.py`: `LimiteDeEnlacesPorCorreo` y `LimiteDeEnlacesPorCuenta` (`SimpleRateThrottle`, `rate = "3/hour"`). Las pruebas limpian la caché con un fixture `autouse` en `apps/cuentas/tests.py:41` y `apps/cuentas/test_dos_factores.py:24`.
- No hay `CACHES`: Django usa `LocMemCache`, una por proceso de gunicorn.
- `apps/cuentas/servicios.py:157` (`solicitar_recuperacion`) y `apps/cuentas/dos_factores.py:185` (`solicitar_restablecimiento`) envían con `.send()`. `apps/notificaciones/correo.py` ya trae `enviar(mensajes)`: hilo aparte si `CORREO_EN_SEGUNDO_PLANO` y `logger.exception` si falla.
- Ni el back ni el front definen `LOGGING` ni `ADMINS`.
- `Backend/Admind_Backend/config/settings.py:35-39`: `CORS_ALLOWED_ORIGINS = [_cors_allowed_origin]`.
- `apps/cuentas/serializers.py:85`: `validate_password(valor)` sin usuario. `servicios.registrar_con_rol` solo traduce el choque de `persona_documento_unico`.
- `.env _ejemplo` en los dos repos; el del back trae `# DB_PASSWORD=admind2026` en la línea 9.
- `Frontend/Admind_Front-End/hola_front.md` («Prueba de Commit a front end»); ningún repo tiene `.gitattributes`.
- `Frontend/Admind_Front-End/cliente_api/http.py:86`: `enviar(request, metodo, ruta, cabeceras, datos, archivos)` arma las cabeceras de toda llamada a la API.
- El front muestra los errores de la API del ingreso con `errores_de_la_api_al_formulario` (`apps/cuentas/views.py`), y `ErrorDeApi` ya usa el `detail` de un 429.

## 6. Mapa de la funcionalidad

```mermaid
flowchart LR
  N[Navegador] -->|CF-Connecting-IP| F[Front: cuentas:ingreso]
  F -->|X-Forwarded-For| A[API: IniciarSesionView]
  A --> L1{LimiteDeIngresoPorCorreo}
  A --> L2{LimiteDeIngresoPorIp}
  L1 & L2 --> C[(Caché en archivos)]
  A --> S[servicios.iniciar_sesion]
```

Además: los correos de cuentas salen por `notificaciones.correo.enviar`; los errores, por `LOGGING` a stdout; el respaldo, por un timer de systemd que corre `despliegue/respaldo/respaldar_bd.sh`.

## F0 · Confirmar el punto de partida

- [ ] **B0.1** · Correr las dos suites y `makemigrations --check --dry-run`. Tienen que coincidir con el frontmatter.
- [ ] **B0.2** · **[Alejo]** Con D6 a: `git switch desarrollo && git pull && git merge --ff-only origin/main && git push` en los dos repos. Después, en cada repo: `git switch -c v2/01-barandas`.

## F1 · Credenciales fuera del repositorio (A5)

**Deja funcionando:** ningún archivo versionado trae una credencial y los pasos de rotación están escritos.

**Concepto de la fase:** un secreto que estuvo en GitHub se da por filtrado aunque se borre: borrarlo del archivo no basta, hay que cambiarlo.

- [ ] **B1.1** · explicado · `Backend/Admind_Backend/.env _ejemplo` y `Frontend/Admind_Front-End/.env _ejemplo`
  - **Qué:** `git mv ".env _ejemplo" .env.ejemplo` en cada repo. Dejar cada variable sin valor (`DB_PASSWORD=`, `DJANGO_SECRET_KEY=`) y una primera línea: `# Copia este archivo a .env y llena los valores. Nunca subas el .env.`
  - **Comprobación:** `git grep -n "admind2026"` no devuelve nada en ningún repo.
- [ ] **B1.2** · `tuyo` (modelo: B1.1) · referencias al nombre viejo
  - **Qué:** `grep -rn "env _ejemplo"` en los dos repos y en la bóveda (fuera de `Archivo/`, `Guias/` y `Entregables_Sustentacion/`) y cambiar cada una por `.env.ejemplo`.
- [ ] **B1.3** · **[Alejo]** rotación en el VPS, en un horario tranquilo (cierra todas las sesiones):
  1. `sudo -u postgres psql -c "ALTER USER <usuario_de_la_app> WITH PASSWORD '<nueva>';"` y actualizar `DB_PASSWORD` en el `.env` del back.
  2. Una `DJANGO_SECRET_KEY` nueva en cada `.env`: `python -c "import secrets; print(secrets.token_urlsafe(50))"`.
  3. cloudflared: en Cloudflare Zero Trust → *Networks* → *Tunnels* → el túnel → *Refresh token*; luego `sudo cloudflared service uninstall && sudo cloudflared service install <token-nuevo>`.
  4. Reiniciar los dos servicios y entrar a `https://admind.detkor.com`.
  5. Comprobar la exposición: `sudo ss -ltnp | grep -E ':5432|:8000|:8001'` debe mostrar solo `127.0.0.1`; `listen_addresses = 'localhost'` en `postgresql.conf`; en la lista de seguridad de Oracle, solo el puerto 22 de entrada.

**Cierre de F1**

- **Verificación:** el `git grep` de B1.1.
- **Explicar de vuelta:** por qué rotar y no solo borrar.
- **Pregunta de jurado:** ¿qué pasa con las sesiones abiertas al cambiar `DJANGO_SECRET_KEY`?
- **Commit sugerido:** `chore: ejemplo de .env sin credenciales [V2-01]`

## F2 · Límite de intentos en el ingreso (A1)

**Deja funcionando:** el sexto intento con el mismo correo en 15 minutos responde 429 con el mensaje de P5; con D1 a, el límite se comparte entre procesos y sobrevive a reinicios.

**Concepto de la fase:** detrás del front, la API ve siempre la IP del front; por eso el front le pasa la del navegador.

- [ ] **B2.1** · explicado · `Backend/Admind_Backend/config/settings.py`
  - **Qué:** después de `REST_FRAMEWORK`, la caché condicional (P4) y `NUM_PROXIES` dentro del diccionario.
  - **Forma:**
    ```python
    # Límites de intentos compartidos entre procesos (V2-01, D1 a). Sin la variable, caché en memoria.
    _carpeta_de_cache = os.environ.get("ADMIND_CACHE_DIR", "").strip()
    if _carpeta_de_cache:
        CACHES = {"default": {"BACKEND": "django.core.cache.backends.filebased.FileBasedCache",
                              "LOCATION": _carpeta_de_cache}}
    ```
    y en `REST_FRAMEWORK`: `"NUM_PROXIES": 1,  # el front manda la IP del navegador en X-Forwarded-For`.
  - **Comprobación:** la suite sigue en verde sin definir la variable.
- [ ] **B2.2** · explicado · `Backend/Admind_Backend/apps/cuentas/limites.py`
  - **Qué:** una base con ventana propia (DRF solo entiende `s`, `m`, `h` y `d`) y los dos límites.
  - **Forma:**
    ```python
    class LimiteConVentana(SimpleRateThrottle):
        """Como SimpleRateThrottle, pero con ventanas de N segundos."""
        numero = None
        ventana = None
        rate = "propia"  # DRF exige un valor; parse_rate no lo usa

        def parse_rate(self, rate):
            return self.numero, self.ventana


    class LimiteDeIngresoPorCorreo(LimiteConVentana):
        """5 intentos de ingreso cada 15 minutos para un mismo correo, exista o no la cuenta (V2-01)."""
        scope, numero, ventana = "ingreso_correo", 5, 15 * 60

        def get_cache_key(self, request, view):
            ...  # igual que LimiteDeEnlacesPorCorreo: huella del correo normalizado; sin correo, None


    class LimiteDeIngresoPorIp(LimiteConVentana):
        """30 intentos cada 15 minutos desde una misma IP, con cualquier correo (V2-01)."""
        scope, numero, ventana = "ingreso_ip", 30, 15 * 60

        def get_cache_key(self, request, view):
            return self.cache_format % {"scope": self.scope, "ident": self.get_ident(request)}
    ```
    Los números salen de D2.
  - **Comprobación:** B2.5.
- [ ] **B2.3** · `tuyo` (modelo: `SolicitarRecuperacionView`) · `apps/cuentas/views.py`, `IniciarSesionView`
  - **Qué:** `throttle_classes = [LimiteDeIngresoPorCorreo, LimiteDeIngresoPorIp]`, una constante `MENSAJE_DEMASIADOS_INTENTOS` (P5) y `throttled()` que levanta `Throttled(detail=MENSAJE_DEMASIADOS_INTENTOS)`.
- [ ] **B2.4** · explicado · `Frontend/Admind_Front-End/cliente_api/http.py`
  - **Qué:** en `enviar()`, antes de llamar a `requests`, `cabeceras["X-Forwarded-For"] = ip_del_cliente(request)`.
  - **Forma:**
    ```python
    def ip_del_cliente(request):
        """La IP de quien usa el navegador. Detrás de Cloudflare llega en CF-Connecting-IP."""
        return request.META.get("HTTP_CF_CONNECTING_IP") or request.META.get("REMOTE_ADDR", "")
    ```
  - **Concepto:** `CF-Connecting-IP` solo es de fiar si el front no se puede alcanzar sin pasar por cloudflared (lo comprueba B1.3, paso 5).
- [ ] **B2.5** · explicado · pruebas del back en `apps/cuentas/tests.py`
  - `test_el_sexto_intento_con_el_mismo_correo_responde_429`: cinco 401 y el sexto 429, con un correo que no existe (no revela nada).
  - `test_otro_correo_no_hereda_el_limite`.
  - `test_el_limite_por_ip_cuenta_correos_distintos`: 31 intentos con `HTTP_X_FORWARDED_FOR="203.0.113.7"` y correos distintos; el 31 responde 429.
  - `test_el_429_del_ingreso_trae_el_mensaje_propio`.
- [ ] **B2.6** · `tuyo` (modelo: las pruebas de `tests/test_recuperacion.py`) · front
  - `tests/test_errores.py` o uno nuevo `tests/test_cliente_api.py`: con `requests.request` simulado, la cabecera `X-Forwarded-For` lleva `CF-Connecting-IP` cuando viene y `REMOTE_ADDR` cuando no.
  - `tests/test_identidad.py` o el archivo del ingreso: un 429 de la API se muestra en el formulario con su texto.
- [ ] **B2.7** · **[Alejo]** en el VPS: `ADMIND_CACHE_DIR=/var/cache/admind-api` en el `.env` del back; `sudo mkdir -p /var/cache/admind-api && sudo chown <usuario-del-servicio>: /var/cache/admind-api`; reiniciar.

**Cierre de F2**

- **Verificación:** las dos suites en verde.
- **Explicar de vuelta:** «desde que alguien escribe la contraseña mal por sexta vez hasta que ve el aviso».
- **Pregunta de jurado:** ¿por qué la API no puede usar `REMOTE_ADDR` para limitar por IP?
- **Commit sugerido:** `fix(cuentas): limitar los intentos de ingreso por correo y por IP [HU-01]`

## F3 · Correos de cuentas fuera de la petición (A4)

**Deja funcionando:** con el servidor de correo caído, «recuperar contraseña» y «problemas con la verificación» responden igual y a tiempo, exista o no la cuenta.

- [ ] **B3.1** · explicado · `Backend/Admind_Backend/apps/cuentas/servicios.py:157`
  - **Qué:** `armar(...).send()` pasa a `enviar([armar(...)])`, importando `enviar` de `apps.notificaciones.correo`.
  - **Concepto:** `enviar` ya hace lo que hace falta: hilo aparte en producción y registro del fallo sin propagarlo.
- [ ] **B3.2** · `tuyo` (modelo: B3.1) · `apps/cuentas/dos_factores.py:185`.
- [ ] **B3.3** · explicado · prueba en `apps/cuentas/tests.py`
  - `test_si_el_correo_falla_la_recuperacion_responde_igual`: con `apps.notificaciones.correo.get_connection` simulado para que `send_messages` lance `smtplib.SMTPException`, la respuesta es 202 con el mismo cuerpo que para un correo inexistente.
  - La misma para el enlace del segundo factor en `test_dos_factores.py`.
  - En pruebas `CORREO_EN_SEGUNDO_PLANO` es `False`, así que `mail.outbox` sigue sirviendo a las pruebas que ya existen.

**Cierre de F3**

- **Verificación:** suite del back en verde.
- **Pregunta de jurado:** ¿cómo revelaba el código anterior que un correo estaba registrado?
- **Commit sugerido:** `fix(cuentas): enviar los correos de recuperación y de 2FA sin bloquear la respuesta [HU-01]`

## F4 · Registro de errores (A2)

**Deja funcionando:** un 500 deja su traza en la salida del proceso, que en el VPS lee `journalctl`.

- [ ] **B4.1** · explicado · `Backend/Admind_Backend/config/settings.py`, al final
  - **Forma:**
    ```python
    # Sin esto, con DEBUG=False Django solo manda los errores a mail_admins, y sin ADMINS se pierden (V2-01).
    LOGGING = {
        "version": 1,
        "disable_existing_loggers": False,
        "formatters": {"simple": {"format": "%(asctime)s %(levelname)s %(name)s %(message)s"}},
        "handlers": {"consola": {"class": "logging.StreamHandler", "formatter": "simple"}},
        "root": {"handlers": ["consola"], "level": os.environ.get("DJANGO_LOG_LEVEL", "INFO")},
        "loggers": {"django": {"handlers": ["consola"], "level": "INFO", "propagate": False}},
    }
    ```
  - **Concepto:** `django.request` (donde caen los 500) hereda de `django`, que ahora sí tiene un handler activo con `DEBUG=False`.
- [ ] **B4.2** · `tuyo` (modelo: B4.1) · `Frontend/Admind_Front-End/config/settings.py`.
- [ ] **B4.3** · explicado · `Backend/Admind_Backend/tests/test_registro_de_errores.py` (nuevo) y `Frontend/Admind_Front-End/tests/test_errores.py`
  - `test_los_errores_de_django_tienen_a_donde_ir`: `logging.getLogger("django.request")` llega a un `StreamHandler` (recorre `logger` y sus padres hasta uno con handlers).
- [ ] **B4.4** · **[Alejo]** en el VPS, para leerlos: `journalctl -u <servicio-del-back> -p err -S today`. Si D3 es b, el servicio de errores queda para un plan aparte.

**Cierre de F4**

- **Commit sugerido:** `chore(config): registrar los errores en la salida estándar [V2-01]`

## F5 · Respaldo diario de la base (A6)

**Deja funcionando:** con D5 a, la carpeta `Backend/Admind_Backend/despliegue/respaldo/` con el script, las dos unidades de systemd y el README de instalación y restauración.

**Concepto de la fase:** un respaldo que nunca se restauró no es un respaldo ([eliminacion](../../../03_Reglas/eliminacion.md)).

- [ ] **B5.1** · explicado · `despliegue/respaldo/respaldar_bd.sh`
  - **Qué:** bash con `set -euo pipefail`. Lee el `.env` del back desde `ADMIND_ENV_FILE` (`set -a; source "$ADMIND_ENV_FILE"; set +a`) y corre `PGPASSWORD="$DB_PASSWORD" pg_dump -h "$DB_HOST" -U "$DB_USER" -d "$DB_NAME" --format=custom --no-owner -f "$DESTINO/diarios/admind_db_$(date +%F).dump"`. Copia a `semanales/` el domingo (`date +%u` = 7) y a `mensuales/` el día 01. Borra diarios de más de 7 días, semanales de más de 28 y mensuales de más de 93 (`find … -mtime +N -delete`). Con D4 a, si existen `oci` y `ADMIND_BUCKET`, sube el archivo del día con `oci os object put --bucket-name "$ADMIND_BUCKET" --file … --name … --force`. Sin secretos en el archivo.
  - **Comprobación:** `bash -n despliegue/respaldo/respaldar_bd.sh` no da error.
- [ ] **B5.2** · `despliegue/respaldo/admind-respaldo.service` (`Type=oneshot`, `EnvironmentFile=` con `ADMIND_ENV_FILE`, `ADMIND_RESPALDOS` y `ADMIND_BUCKET`, `ExecStart=` al script) y `admind-respaldo.timer` (`OnCalendar=*-*-* 03:15:00`, `Persistent=true`).
- [ ] **B5.3** · `despliegue/respaldo/README.md`: instalar (copiar a `/etc/systemd/system/`, `systemctl daemon-reload`, `systemctl enable --now admind-respaldo.timer`, `systemctl list-timers`), correr a mano la primera vez y **restaurar**: `createdb admind_restauracion && pg_restore --no-owner -d admind_restauracion <archivo>`, contar filas de `reservas_solicitud` y `cuentas_usuario`, y `dropdb admind_restauracion`.
- [ ] **B5.4** · **[Alejo]** instalarlo en el VPS, primera corrida manual, primera restauración, y anotar la fecha en [bitacora](../../../08_Estado/bitacora.md).

**Cierre de F5**

- **Verificación:** `bash -n` y lectura del README por Alejo.
- **Commit sugerido:** `chore(despliegue): respaldo diario de la base con rotación y restauración [V2-01]`

## F6 · Encabezados de producción y CORS (B1, B2)

- [ ] **B6.1** · explicado · `Backend/Admind_Backend/config/entorno.py` (nuevo)
  - **Forma:** `def lista(nombre, defecto=""):` que lee la variable, separa por comas, quita espacios y descarta vacíos.
  - **Qué:** usarla en los `settings.py` de los dos repos para `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS` y, en el back, `CORS_ALLOWED_ORIGINS`. En el front se crea el mismo archivo (no comparten código).
- [ ] **B6.2** · `Frontend/Admind_Front-End/config/settings.py`, dentro de `if not DEBUG:`
  - **Forma:** `SECURE_HSTS_SECONDS = int(os.environ.get("DJANGO_HSTS_SECONDS", "0"))` y `SECURE_SSL_REDIRECT = os.environ.get("DJANGO_SSL_REDIRECT", "False") == "True"`. La API no los lleva (P8): una línea de comentario en su `settings.py` lo explica.
- [ ] **B6.3** · pruebas: `tests/test_entorno.py` en cada repo, con `monkeypatch.setenv`: `"a, b,,c"` da `["a", "b", "c"]`; sin variable, el defecto.
- [ ] **B6.4** · **[Alejo]** en el `.env` del front: `DJANGO_HSTS_SECONDS=3600` y `DJANGO_SSL_REDIRECT=True`; tras una semana, `31536000`. Antes, `curl -sI https://admind.detkor.com | grep -i strict` para ver si Cloudflare ya lo manda. Quitar las dos líneas repetidas de `CORS_ALLOWED_ORIGINS` del `.env` del back.

**Cierre de F6**

- **Commit sugerido:** `chore(config): HSTS en el front y listas del entorno separadas por comas [V2-01]`

## F7 · Contraseña y correo repetido (B9)

- [ ] **B7.1** · explicado · `Backend/Admind_Backend/config/settings.py`, `AUTH_PASSWORD_VALIDATORS`
  - **Qué:** al `UserAttributeSimilarityValidator`, `"OPTIONS": {"user_attributes": ("correo", "nombres", "apellidos")}`.
- [ ] **B7.2** · explicado · `apps/cuentas/serializers.py`, `CrearUsuarioSerializer`
  - **Qué:** la validación de la contraseña se mueve de `validate_contrasena` a `validate()`, donde ya están el correo y los nombres: `validate_password(datos["contrasena"], user=SimpleNamespace(correo=…, nombres=…, apellidos=…))`. Un `ValidationError` se devuelve como `{"contrasena": [...]}`.
- [ ] **B7.3** · `tuyo` (modelo: el `except IntegrityError` de `registrar_con_rol`) · `apps/cuentas/servicios.py`
  - **Qué:** traducir el choque de la restricción única de `correo` (su nombre exacto sale de `./.venv/Scripts/python.exe manage.py sqlmigrate cuentas 0001`) a una excepción nueva `CorreoYaExiste`; `UsuariosView.post` y `SuperusuariosView.post` responden `400 {"correo": ["Ya existe un usuario con este correo."]}`.
- [ ] **B7.4** · pruebas: `test_la_contrasena_no_puede_parecerse_al_correo` y `test_un_correo_repetido_al_mismo_tiempo_responde_400` (simulando el `IntegrityError` en `Usuario.objects.create_user`).

**Cierre de F7**

- **Commit sugerido:** `fix(cuentas): validar la contraseña contra el correo y el nombre [HU-01]`

## F8 · Tope de archivos en el front (M2, primera parte)

**Deja funcionando:** un archivo de más de 5 MB no llega a leerse en la memoria del front: el formulario muestra el error sin llamar a la API.

**Concepto de la fase:** `archivo.read()` sobre un archivo enorme ocupa toda esa memoria en el proceso del front, aunque la API después lo rechace.

- [ ] **B8.1** · explicado · `Frontend/Admind_Front-End/cliente_api/http.py`
  - **Forma:**
    ```python
    TAMANO_MAXIMO_DE_ARCHIVO = 5 * 1024 * 1024  # el mismo tope de la API para comprobantes y fotos


    class ArchivoDemasiadoGrande(Exception):
        """El archivo pasa del tope: no se lee ni se envía."""


    def contenido_de(archivo, maximo=TAMANO_MAXIMO_DE_ARCHIVO):
        """(nombre, bytes, tipo) para `requests`, o ArchivoDemasiadoGrande sin leerlo."""
        if archivo.size > maximo:
            raise ArchivoDemasiadoGrande()
        return archivo.name, archivo.read(), archivo.content_type
    ```
    Antes, comprobar en `Backend/Admind_Backend` el tope real de cada tipo (`TAMANO_MAXIMO_DE_COMPROBANTE` en `apps/comun/archivos/comprobantes.py`, el de fotos de anuncios y casos, el del logo y el de los PDF de documentos) y usar el de cada uno como `maximo`.
- [ ] **B8.2** · `tuyo` (modelo: B8.1) · reemplazar `(archivo.name, archivo.read(), archivo.content_type)` por `contenido_de(archivo, …)` en `cliente_api/documentos.py:12` y `:34`, `anuncios.py:16`, `reservas.py:77` y `:92`, `conjuntos.py:49`, `casos.py:30` y `pagos.py:49`. Cada vista que los llama atrapa `ArchivoDemasiadoGrande` y pone el error en el campo del archivo: «El archivo pesa más de 5 MB».
- [ ] **B8.3** · pruebas del front: un `SimpleUploadedFile` de 5 MB + 1 byte en el formulario de comprobante y en el de fotos de anuncio muestra el error y la API simulada no se llama.

**Cierre de F8**

- **Commit sugerido:** `fix(pantallas): rechazar archivos demasiado grandes antes de leerlos [V2-01]`

## F9 · Limpieza de los repos (B10)

- [ ] **B9.1** · `git rm hola_front.md` en el front.
- [ ] **B9.2** · `Frontend/Admind_Front-End/.gitattributes` con `static/js/vendor/** -text` (P9). Comprobar la huella de `alpine.min.js` contra `static/js/vendor/README.md`.
- [ ] **B9.3** · `.gitignore`: agregar `staticfiles/` y `.cache/` en los dos repos.

**Cierre de F9**

- **Commit sugerido:** `chore: limpieza de archivos sueltos y fin de línea fijo en vendor [V2-01]`

## F10 · Ramas y despliegue [Alejo]

Lo hace Alejo; el agente solo prepara la lista.

- [ ] **B10.1** · El agente corre `git branch -r --merged origin/main` en cada repo y deja en el informe final la lista de ramas fundidas que sobran (`Desarrollo` en mayúscula, `revert-*`, `fix/prueba-ingresos-hora`, `HU-22-Triage`, las `feat/*`, `ci/*` y `fix/*` ya fundidas). Las de Camilo (`pruebas-camilo`) se le consultan.
- [ ] **B10.2** · **[Alejo]** proteger `main` en los dos repos: *Settings* → *Branches* → regla para `main` con *Require a pull request*, *Require status checks* (el trabajo `test` del CI) y sin *force push*. Con D6 a, lo mismo para `desarrollo` sin exigir revisión.
- [ ] **B10.3** · **[Alejo]** borrar las ramas de la lista: `git push origin --delete <rama>`.
- [ ] **B10.4** · **[Alejo]** con D5 a, copiar a `despliegue/` los scripts de despliegue del VPS (sin secretos) para que un plan siguiente corrija que `deploy_queue.py` termine bien aunque el despliegue falle.

## Cierre del plan

1. Las dos suites, `makemigrations --check --dry-run` y `check --deploy` del front con `DEBUG=False` en una consola aparte.
2. Informe final: qué se hizo por fase, los pasos **[Alejo]** pendientes con sus comandos, y la lista de ramas de B10.1.
3. [actualizar_contexto](../../../09_Protocolos/actualizar_contexto.md): [cuentas](../../../05_Modulos/cuentas.md) (límite de ingreso), [backend](../../../02_Arquitectura/backend.md) (registro de errores, `despliegue/`), [entorno_local](../../../02_Arquitectura/entorno_local.md) (`.env.ejemplo`), [pendientes](../../../08_Estado/pendientes.md) §8 (cerrar lo resuelto) y [git](../../../03_Reglas/git.md) con D6.

## Lo que el agente no puede hacer

- Los pasos **[Alejo]** de F0, F1, F2, F4, F5, F6 y F10.
- La prueba manual de quien no programó (abajo).

## Guion de prueba manual

1. En la nube, escribir mal la contraseña de una cuenta de prueba seis veces: el sexto intento dice «Demasiados intentos…». Con otro correo se puede entrar.
2. Reiniciar el servicio del back y repetir: el límite sigue (D1 a).
3. Con `EMAIL_HOST` apuntando a un servidor que no existe, pedir recuperar la contraseña de una cuenta real y de un correo inventado: la misma respuesta, a tiempo.
4. Forzar un error (por ejemplo, detener PostgreSQL un momento) y verlo en `journalctl`.
5. Restaurar el respaldo del día en `admind_restauracion` y contar filas.

## Fuera de este plan

- Servicio de errores externo (D3 b), cola de tareas con reintentos (hallazgo M3) y almacenamiento de archivos fuera de la base (M2).
- La autorización y la política de datos de la Ley 1581 (A3): necesita el texto legal primero.
- Corregir `deploy_queue.py`: depende de B10.4.
