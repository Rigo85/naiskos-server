# Naiskos Server

Servicio central de Naiskos. Reúne la API HTTP, el webhook y los flujos del bot
de Telegram, el aprovisionamiento de marcos y el worker que normaliza
fotografías y videos antes de publicarlos mediante manifiestos versionados.

## Arquitectura

El proyecto genera dos procesos independientes:

- `naiskos-api`: autenticación de marcos, manifiestos, archivos, clima,
  aprovisionamiento y webhook de Telegram.
- `naiskos-worker`: descarga el contenido aceptado, lo valida, crea variantes y
  pósteres y publica los cambios al finalizar.

PostgreSQL conserva estado, auditoría, usuarios, relaciones con marcos,
versiones y cola de trabajo. El almacenamiento de objetos permanece fuera de
las releases. El Telegram Bot API local es opcional: también puede utilizarse
la API HTTPS oficial configurando `TELEGRAM_API_BASE`.

La telemetría acepta agentes anteriores durante la actualización gradual. El
contrato nuevo separa heartbeat ligero y muestra completa: conserva último
contacto, temperatura y firmware, memoria/swap, capacidad y data de Naiskos,
estado de servicios y sincronización, versiones, pantalla, audio y reloj. El
estado opcional del visor permite distinguir agente vivo, interfaz viva y
reproductor detenido durante una actualización gradual. El
último estado queda en `frame_runtime`; las muestras completas se retienen 30
días por defecto en `frame_telemetry_samples`.

Las notificaciones operativas se persisten por marco. El servicio deduplica
incidentes, conserva lectura/ocultación y entrega al agente los últimos 100
avisos visibles. Cuando el disco reportado llega al 90 %, el contenido nuevo se
procesa pero queda `pending_capacity`, fuera del manifiesto, hasta que la
telemetría confirme la recuperación.

El monitor central evalúa una vez por minuto los marcos sin contacto y abre un
incidente a los 15 minutos. Las alertas técnicas se crean y resuelven por
transición, sin reenviar el mismo incidente en cada muestra, y se notifican a
los administradores por Telegram. `/marcos`, `/marco <nombre-o-ID>` y
`/alertas` permiten consultar la flota sin una web administrativa.

El mismo monitor crea una campaña general del SO el primer domingo de cada mes
a las 00:30 de `America/Lima`. Cada campaña caduca, y cada asignación posee un
`attemptId` que impide aceptar reportes atrasados de otro intento. Las
asignaciones avanzan por piloto, 10 % y resto después de 60 minutos de salud;
los intentos sin resultado final vencen y el umbral de fallos pausa la
expansión. `/sistema` muestra fecha de caducidad y permite pausar, reanudar o
cancelar. Los marcos reciben sólo un permiso cerrado para su propia asignación;
el central nunca envía shell ni credenciales administrativas.

## Requisitos

- Node.js 24 y npm 11.
- PostgreSQL 16.
- FFmpeg y FFprobe para videos.
- Dependencias nativas requeridas por `sharp` para la plataforma utilizada.
- Opcionalmente `geoipupdate` y una base GeoLite2 City.

Los servicios externos utilizados son Telegram, Google Geolocation —sólo si se
configura una clave—, MaxMind GeoLite2 y Open-Meteo. Las peticiones externas
tienen timeout y al menos tres reintentos posteriores al intento inicial.

## Desarrollo local

1. Crea una base PostgreSQL exclusiva y desechable.
2. Copia `.env.example` a `.env` y reemplaza todos los valores de ejemplo.
3. Instala, compila y migra:

```bash
npm ci
npm run build
node --env-file=.env dist/migrate.js
npm test
```

Inicia la API:

```bash
node --env-file=.env dist/api-main.js
```

En otra terminal inicia el worker:

```bash
node --env-file=.env dist/worker-main.js
```

Comprueba la API con `GET http://127.0.0.1:8090/health`. No apuntes pruebas,
migraciones exploratorias ni el ensayo completo a una base compartida o de
producción.

Comandos:

| Comando | Función |
| --- | --- |
| `npm run build` | Compilar TypeScript en `dist/` |
| `npm run build:release` | Compilar para despliegue: audita el lockfile completo, bloquea alertas altas o críticas y errores del registro, y valida tipos antes de compilar. |
| `npm run typecheck` | Validar tipos sin emitir archivos |
| `npm test` | Pruebas unitarias y de integración aislada |
| `npm run migrate` | Aplicar migraciones con el entorno ya cargado |
| `npm run admin -- --help` | CLI de administración y aprovisionamiento |
| `npm run reconcile:telegram-notification-failures` | Auditar falsos fallos por límites de Telegram; `-- --apply` los reconcilia |
| `npm run prepare:test-photos` | Normalizar un lote fotográfico de prueba |
| `npm run prepare:test-videos` | Normalizar un lote de videos de prueba |
| `npm run test:full-pipeline` | Ensayo API–worker–agente con PostgreSQL temporal |

## Configuración

La aplicación no carga `.env` implícitamente. Usa `node --env-file`, PM2,
systemd o un gestor de secretos. Consulta `.env.example`; las variables se
agrupan así:

| Grupo | Variables principales |
| --- | --- |
| HTTP | `NAISKOS_HOST`, `NAISKOS_PORT`, `NAISKOS_PUBLIC_URL`, `NAISKOS_TRUSTED_PROXIES` |
| PostgreSQL | `DATABASE_URL`, `NAISKOS_ADMIN_DATABASE_URL`, `NAISKOS_DB_POOL_MAX` |
| Archivos | `NAISKOS_STORAGE_ROOT`, retención de originales y papelera |
| Telegram | token del bot, secreto del webhook, API base, administradores y nombre público |
| Dispositivos | `NAISKOS_DEVICE_BOOTSTRAP_TOKEN` |
| Ubicación | ruta GeoLite2, clave de Google y límites de precisión/caché |
| Clima | URL de Open-Meteo, refresco, caducidad y cooldown |
| Red externa | timeout y cantidad de reintentos |
| Worker | timeout para recuperar locks abandonados |
| Telemetría | minutos para declarar offline y días de retención histórica |

Las migraciones incluyen `015_system_update_campaigns.sql`, que mantiene el
estado de las campañas del SO separado del catálogo de releases Naiskos, y
`017_system_update_maintenance_v2.sql`, que añade caducidad, identidad de
intento y los estados de reinicio y verificación.

Los valores `CHANGE_ME`, `example.com` y las credenciales vacías del ejemplo
no son válidos para producción. El token de bootstrap, el token del bot, el
secreto del webhook y las claves de terceros deben generarse por separado y
guardarse fuera del repositorio.

## Base de datos

`database/bootstrap.sql` crea una base y roles dedicados cuando se ejecuta con
un administrador PostgreSQL. Es una operación de una sola vez y aborta si el
estado esperado ya existe. Después deben usarse:

- un rol propietario para migraciones;
- un rol de aplicación con privilegios mínimos para API y worker;
- opcionalmente un rol de sólo lectura para diagnóstico.

Las migraciones numeradas en `database/migrations/` son acumulativas. Realiza
un respaldo comprobable antes de aplicarlas en producción y no mezcles tablas
de Naiskos con esquemas pertenecientes a otros servicios.

## Flujo de dispositivos y Telegram

1. El agente obtiene una identidad estable del hardware, genera su token y
   registra el marco vacío mediante el secreto de bootstrap.
2. Un usuario inicia el bot y un administrador aprueba o rechaza su acceso
   desde Telegram.
3. El usuario envía al bot el QR/código de vinculación mostrado por el marco.
4. Con un marco vinculado, las fotos y videos enviados se agregan a su cola; si
   tiene varios, el bot solicita el destino.
5. El worker procesa el contenido y sólo entonces incrementa el manifiesto.
6. Cada agente descarga y activa su nueva versión sin interrumpir el medio que
   está mostrando.

Los duplicados no publican otra versión. Los fallos definitivos y el bloqueo de
capacidad notifican al marco y por Telegram; los trabajos abandonados vuelven a
estar disponibles después del timeout configurado.

Los acuses de recepción y los resultados multimedia se guardan como trabajos
`telegram.notify` independientes. El worker los agrupa por destinatario y tipo,
de modo que una carga grande no envía un mensaje por archivo. Un fallo de
Telegram nunca modifica el resultado del procesamiento ni provoca que el
webhook vuelva a encolar el contenido. Ante un `429`, la entrega permanece
pendiente y respeta el `retry_after` comunicado por Telegram.

El contrato y las pruebas manuales están en
[`docs/aprovisionamiento-marcos.md`](docs/aprovisionamiento-marcos.md).

## Procesamiento multimedia

Fotografías:

- orientación incorporada;
- maestro WebP de calidad 88;
- resolución suficiente para alternar `contain` y `cover` en el marco;
- validación JPEG estricta y segundo intento limitado a advertencias
  recuperables; errores reales y datos truncados siguen rechazándose, y toda
  recuperación queda registrada en log estructurado y auditoría;
- nombre direccionado por SHA-256.

Galería:

- miniatura WebP 320×240, `cover` centrado y calidad 75;
- creada desde el display normalizado de una foto o el póster de un video;
- una por rotación, sin sustituir las variantes de presentación;
- backfill secuencial e idempotente con `npm run backfill:thumbnails -- --dry-run`
  y activación real con `npm run backfill:thumbnails`.

Videos:

- validación con FFprobe y límite predeterminado de 120 segundos;
- MP4/H.264, `yuv420p`, dimensiones pares y `faststart`;
- AAC estéreo a 48 kHz;
- póster JPEG coherente;
- generación explícita de timestamps, inicio temporal no negativo y escala de
  tiempo estable del track MP4;
- reinspección y decodificación completa de video y audio antes de publicarla.

Las omisiones de reproducción y los resultados de integridad llegan como
eventos idempotentes. El servidor conserva su traza, abre una alerta por medio
y la resuelve cuando el visor confirma progreso después de recuperarse.

Rotar crea una variante absoluta desde el maestro normalizado. Eliminar afecta
sólo la relación con el marco solicitante y conserva la retención configurada.
Las operaciones son idempotentes y se auditan con actor opcional.

## Ensayo completo aislado

Compila este proyecto y el agente, prepara una base PostgreSQL temporal ya
migrada y usa medios no sensibles:

```bash
npm run build
npm --prefix ../naiskos-agent run build
TEST_DATABASE_URL=postgresql://usuario:clave@127.0.0.1:55432/naiskos_test \
TEST_PHOTO_PATH=/ruta/foto.jpg \
TEST_VIDEO_PATH=/ruta/video.mp4 \
npm run test:full-pipeline
```

El ensayo crea identidades y almacenamiento temporales, procesa ambos medios,
verifica hashes y sincronización y limpia sus datos al finalizar.

## Releases y campañas

La consulta de software distingue ausencia de asignación (`204`, permite
retirar una preparación pendiente) de una operación en activación/observación
(`409`, `software_operation_in_progress`, conserva sus archivos). La consulta
recomprueba la operación después de buscar la asignación. Esto protege también
agentes anteriores al baseline 16: sus errores HTTP no eliminan la descarga.
Se debe desplegar esta compatibilidad central **antes** de la campaña 15→16.
No otorga autorización nueva ni prolonga campañas vencidas/canceladas: la
revalidación previa a activar mantiene sus condiciones originales. Los estados
terminales y el feedback por marco siguen siendo independientes de esta señal.

La migración `018_release_feedback.sql` agrega el seguimiento durable en
Telegram: fase por marco, causas, mensaje canónico y avisos con reintentos.
El agente con baseline 15 confirma salud durante la observación sin adelantar
su resultado. Véase [seguimiento de releases](docs/release-feedback.md).

La migración `014_software_releases.sql` agrega catálogo, campañas y
asignaciones por marco. Un artefacto se publica sólo después de verificar su
firma con la clave pública y comprobar tamaño y SHA-256:

```bash
npm run release-admin -- publish \
  --manifest /ruta/release.json \
  --signature /ruta/release.json.sig \
  --archive /ruta/naiskos-release-arm64.tar.gz

npm run release-admin -- campaign:create \
  --release-id 20260901-ejemplo-001 \
  --frames UUID_DEL_MARCO \
  --expires-hours 72

npm run release-admin -- campaign:approve --campaign-id UUID_DE_CAMPANA
```

`NAISKOS_RELEASE_PUBLIC_KEY` apunta a la clave pública; la privada nunca se
copia al servidor. La aprobación es por campaña y queda auditada. El CLI sirve
como recuperación administrativa; `/versiones` permite aprobar, pausar,
reanudar o cancelar. Después de una acción el bot edita únicamente la tarjeta
afectada y no vuelve a enviar el historial completo.

Cada campaña vence después de 72 horas de forma predeterminada. El plazo se
puede acotar entre 1 y 720 horas con `--expires-hours`; una campaña vencida
deja de autorizar descargas y nuevas activaciones. Si quedan pendientes, pasa
a `cancelled` y genera una traza `release.campaign.expired`. Las operaciones
ya iniciadas conservan su seguimiento; una campaña sólo en observación no se
cancela por vencimiento. Los botones y el cierre se calculan según toda la flota,
no sólo según el estado administrativo de la campaña.

## Despliegue

Para habilitar collage en bibliotecas antiguas, actualizar primero el agente
y el visor mediante su paquete firmado y después completar las dimensiones de
las variantes existentes. Un agente antiguo descarta esos campos y puede
conservar un ETag actualizado sin los metadatos nuevos. Las miniaturas tienen
recorte y **no** representan las proporciones del archivo mostrado:

```bash
npm run backfill:dimensions -- --frame-id <uuid>
npm run backfill:dimensions -- --frame-id <uuid> --apply
```

El primer comando sólo inspecciona. El segundo registra dimensiones y aumenta
la versión de los manifiestos afectados en una sola transacción, con auditoría.
No altera archivos, hashes, duración ni preferencias. Trabaja secuencialmente
en lotes de hasta 200 variantes activas con dimensiones ausentes; repetir si
quedan más. Una segunda ejecución sin pendientes no cambia versiones.
Los videos nuevos ya guardan las dimensiones al procesarse. En una instalación
compilada, usar `node dist/dimensions-backfill-main.js` con los mismos argumentos
y el entorno habitual del servicio. No se requiere migración de esquema.

`deploy/ecosystem.config.cjs` define API, worker y Bot API local para PM2. Sus
rutas públicas usan `/opt/naiskos-server` y `/var/lib/naiskos-server` como
ejemplos neutrales; pueden sustituirse mediante variables. Los archivos Nginx
usan `naiskos.example.com` y `127.0.0.1:8090`: reemplázalos y valida con
`nginx -t` antes de instalarlos.

Flujo recomendado:

1. Crear usuario/grupo dedicados y directorios de releases, secretos,
   almacenamiento y respaldos.
2. Publicar un artefacto compilado e inmutable y actualizar el enlace
   `current` sólo después de verificarlo.
3. Instalar secretos con modo `0600` y cargar migraciones con el rol
   propietario.
4. Arrancar API y worker con límites de memoria independientes.
5. Configurar TLS y proxy inverso; el webhook no debe exponerse como una ruta
   pública ordinaria cuando se usa Bot API local.
6. Verificar salud, webhook, cola, procesamiento, descarga autenticada y
   rollback.

El artefacto central debe construirse antes de copiarse y validarse sobre
`dist`, no sólo sobre `src`: para las acciones de campañas se comprueba que el
JavaScript compilado use `editMessageText` y no conserve el reenvío de la lista
completa. Así se evita desplegar un `dist` anterior aunque el código fuente y
las pruebas estén corregidos.

Fastify está fijado exactamente en `5.12.3`. El 5 de septiembre de 2026 se
actualizó desde 5.11.3 junto con sus dependencias transitivas corregidas;
`npm audit --omit=dev`, typecheck y las pruebas PostgreSQL 16 quedaron limpios.

`deploy/create-zfs-storage` exige indicar explícitamente el dataset padre y no
modifica sus propiedades. Los scripts abortan ante recursos ya existentes;
revísalos para la plataforma concreta antes de ejecutarlos.

`deploy/install-backup` prepara un repositorio Restic cifrado en un disco
distinto, snapshots ZFS con retención y una prueba de restauración que sólo
acepta rutas y bases desechables. El timer queda deshabilitado hasta validar el
primer recorrido. Consulta
[`docs/backup-and-restore.md`](docs/backup-and-restore.md).

## Seguridad y publicación

- `.env`, `storage/`, `dist/`, logs, bases GeoLite y respaldos están fuera de
  Git.
- No se registran tokens, contraseñas, BSSID completos ni contenido multimedia.
- Los manifiestos y archivos requieren autenticación del marco.
- El webhook valida `X-Telegram-Bot-Api-Secret-Token` y deduplica `update_id`.
- Las plantillas no contienen nombres de hosts, usuarios, IP internas,
  datasets ni rutas de la infraestructura real.
- Los informes históricos de producción se guardan fuera de este repositorio.

La política de privacidad publicable está en
[`docs/privacy-policy-es.md`](docs/privacy-policy-es.md) y el texto del perfil
del bot en [`docs/telegram-bot-profile-es.md`](docs/telegram-bot-profile-es.md).

## Licencia

Naiskos Server se distribuye bajo la
[GNU Affero General Public License v3.0](LICENSE), exclusivamente en su versión
3 (`AGPL-3.0-only`).
