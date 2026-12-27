<h1 align="center">
  <img src="assets/logo/novadx_1024.png" width="160" alt="Logo de NovaDX"><br>
  NovaDX
</h1>

> **Descargador de videos de X (Twitter) con estilo terminal** — Pega el link, se resuelve solo y descarga el MP4 a `Movies/NovaDX` visible en galería. Stack: Flutter + Android DownloadManager + `api.fxtwitter.com` (con fallback a `api.vxtwitter.com`).

---

## Tabla de contenidos

1. [Descripción general](#descripción-general)
2. [Arquitectura del proyecto](#arquitectura-del-proyecto)
3. [Tecnologías utilizadas](#tecnologías-utilizadas)
4. [Instalación y configuración](#instalación-y-configuración)
5. [Firma de release (key.properties)](#firma-de-release-keyproperties)
6. [Comandos del proyecto](#comandos-del-proyecto)
7. [Uso de la app](#uso-de-la-app)
8. [Cómo funciona (resolución y descarga)](#cómo-funciona-resolución-y-descarga)
9. [Canal nativo Android](#canal-nativo-android)
10. [Permisos Android](#permisos-android)
11. [Distribución del APK](#distribución-del-apk)
12. [Seguridad](#seguridad)
13. [Changelog](#changelog)
14. [Troubleshooting](#troubleshooting)

---

## Descripción general

NovaDX (`downloader_x`, v`0.2.5+7`) resuelve todos los MP4 de un post de X sin API keys y los descarga en segundo plano aunque salgas de la app.

Capacidades verificadas en código:

- *Auto-resolve con debounce 700 ms*: al detectar `x.com/.../status/<id>` o `twitter.com/.../status/<id>` inicia la búsqueda sin pulsar nada (`lib/screens/home_screen.dart`).
- *Pegar dispara búsqueda inmediata*: el botón Pegar llama a `_start()` directo tras poner el texto, sin depender del debounce ni pulsar Enter.
- *Limpieza de parámetros en URL pegada*: al pegar, autocompletar o compartir un enlace de X, se limpian todos los parámetros de consulta (`?p=`, `?s=`, etc.) y fragmentos para usar la URL canónica del post (`XVideoResolver.cleanUrl()`).
- *Limpiar resetea la card*: la tachita llama a `_cancelPreview()` (estado `idle`, `_items` vacío), así el siguiente link siempre busca de cero.
- *Error con mínimo 2 s de "Buscando..."*: `_quedarBienDelay()` garantiza 2 s de spinner antes de mostrar el error (sin espera extra si la red ya tardó más).
- *Barras del sistema en negro*: `SystemChrome.setSystemUIOverlayStyle` en `main.dart` (status + navigation en `AppColors.background`, iconos claros, `systemNavigationBarContrastEnforced: false`) para modo oscuro/HyperOS.
- *Autofill desde portapapeles* y *texto compartido* desde X u otra app (`Intent.ACTION_SEND`, `getSharedText`).
- *Mejor variante por bitrate*: filtra `content_type` con `mp4` y elige el mayor `bitrate`, con fallback a `video.url`.
- *Fallback para posts sensibles/NSFW*: si `api.fxtwitter.com` falla (X bloquea esos posts para cuentas sin sesión), se reintenta con `api.vxtwitter.com` leyendo `media_extended` (`video`/`gif`) y limpiando la URL igual que en el caso principal (`lib/services/x_video_resolver.dart`).
- *Posts con varios videos*: `XVideoResolver.resolveAll()` devuelve **todos** los mp4 del post (X permite hasta 4), con la mejor variante de cada uno. La UI muestra una card completa por video (misma distribución que el caso individual) con su propia descarga y botones globales **Descargar todos** / **Cancelar todos**: las descargas corren en paralelo, cada una con su id de `DownloadManager` y su progreso. `resolve()` queda como atajo al primero.
- *Limpieza total de parámetros en descarga*: X y extractores agregan parámetros (`?tag=NN`, `?p=...`, etc.) a los mp4 y el CDN responde `403 Unauthorized` o rechaza la URL. `TwimgUrl.clean()` remueve todos los parámetros de consulta antes de descargar (`lib/services/twimg_url.dart`).
- *Descarga en segundo plano* con `DownloadManager` del sistema, notificación `VISIBILITY_VISIBLE_NOTIFY_COMPLETED`, destino `Movies/NovaDX/x_<id>.mp4` (o `x_<id>_<n>.mp4` si el post trae varios videos).
- *Acciones post-descarga*: abrir con visor, compartir vía `Intent`, cancelar, consultar progreso.
- *UI estilo terminal*: fondo negro, monoespaciada, logo `NOVADX` con fuente `ArchivoBlack`.
- *Soporte web/desktop*: descarga vía navegador o disco según plataforma (`saver_web.dart` / `saver_native.dart`).

> [!NOTE]
> El APK release (`build/app/outputs/flutter-apk/app-release.apk`) **no se versiona**. Está ignorado en `.gitignore` vía `/build/`.

---

## Arquitectura del proyecto

```text
mobile-novadx-app/
├── lib/
│   ├── main.dart                 # SystemUI negro + MaterialApp 'NovaDX', theme oscuro, home: HomeScreen
│   ├── theme.dart                # Paleta terminal (AppColors), fuente mono, ThemeData dark
│   ├── screens/
│   │   └── home_screen.dart      # Input link, debounce, estados globales + descarga por video (idle/downloading/done/error)
│   ├── services/
│   │   ├── x_video_resolver.dart # looksLikeXUrl(), cleanUrl(), resolveAll()/resolve() vía api.fxtwitter.com + fallback api.vxtwitter.com
│   │   ├── twimg_url.dart        # Quita todos los parámetros/fragmentos de URLs twimg (evita 403)
│   │   ├── video_downloader.dart # Descarga http con progreso (uso web/fallback), saveBytes por plataforma
│   │   ├── gallery_downloader.dart # MethodChannel novadx/gallery: enqueue/query/cancel/open/share
│   │   ├── saver_native.dart     # Temporal + MediaStore Movies/NovaDX (Android Q+) o dir externo
│   │   ├── saver_web.dart        # Descarga vía navegador
│   │   └── saver_stub.dart       # Selector condicional dart.library.io / js_interop
│   └── widgets/
│       └── block_logo.dart       # Texto NOVADX con ArchivoBlack, 52pt
├── android/
│   ├── app/build.gradle.kts      # applicationId com.novasystemsmx.novadx, firma release opcional
│   ├── app/src/main/AndroidManifest.xml # INTERNET, SEND text/plain, launchMode singleTop
│   └── app/src/main/kotlin/.../MainActivity.kt # DownloadManager + MediaStore + share intent
├── assets/
│   ├── fonts/ArchivoBlack-Regular.ttf
│   └── logo/novadx_1024.png, novadx_logo.svg, apk_qr.png
├── tool/
│   ├── apk_server.py             # Sirve app-release.apk en :8000 con MIME correcto
│   ├── gen_icons.py
│   └── make_qr.py
├── test/widget_test.dart
├── pubspec.yaml
└── analysis_options.yaml         # flutter_lints, excluye build/, android/, web/
```

---

## Tecnologías utilizadas

| Categoría | Tecnología | Versión |
| :--- | :--- | :--- |
| **Lenguaje** | Dart | SDK `^3.13.4` |
| **Framework** | Flutter | `flutter.sdk` (Material 3, `useMaterial3: true`) |
| **HTTP** | `http` | `^1.2.2` |
| **Filesystem** | `path_provider` | `^2.1.4` |
| **Web** | `web` | `^1.1.0` |
| **Lints** | `flutter_lints` | `^6.0.0` |
| **Test** | `flutter_test` | SDK |
| **Android** | Gradle + Kotlin, `compileSdk`/`targetSdk` de Flutter, Java/Kotlin 17 | ver `android/app/build.gradle.kts` |
| **Extractor** | `api.fxtwitter.com` (principal) + `api.vxtwitter.com` (fallback NSFW), JSON público sin keys | externo |
| **Fuente** | ArchivoBlack | `assets/fonts/ArchivoBlack-Regular.ttf` |

---

## Instalación y configuración

Prerrequisitos:

- Flutter SDK (canal estable, con Dart `>=3.13`)
- Android SDK + JDK 17 para `flutter build apk`
- Python 3 solo para `tool/apk_server.py` (distribución local)

```bash
flutter pub get
flutter analyze
flutter test
flutter run
```

Build release local:

```bash
flutter build apk --release
```

Salida (no versionada):

```text
build/app/outputs/flutter-apk/app-release.apk
```

> [!TIP]
> Si R8 rompe la instalación, el proyecto ya trae `isMinifyEnabled = false` e `isShrinkResources = false` en el `buildType release`. No los actives sin probar instalación limpia.

---

## Firma de release (key.properties)

El `build.gradle.kts` carga `android/key.properties` si existe; si no, firma con `debug` para no romper builds locales.

`android/key.properties` (no crear por defecto, ejemplo):

```properties
storeFile=/ruta/absoluta/a/novadx.jks
storePassword=*****
keyAlias=novadx
keyPassword=*****
```

> [!WARNING]
> Nunca subas `key.properties`, `*.jks`, `*.keystore`, `*.p12` ni `*.pepk`. Ya están ignorados en `.gitignore`.

---

## Comandos del proyecto

| Comando | Descripción |
| :--- | :--- |
| `flutter pub get` | Instala dependencias (`http`, `path_provider`, `web`) |
| `flutter run` | Ejecuta en debug en dispositivo/emulador |
| `flutter analyze` | Lints (`flutter_lints`) |
| `flutter test` | Tests (`test/widget_test.dart`) |
| `flutter build apk --release` | Genera `app-release.apk` |
| `flutter build appbundle --release` | Genera AAB para Play Store |
| `python tool/apk_server.py` | Sirve el APK en `http://<ip>:8000` con `Content-Type: application/vnd.android.package-archive` |

---

## Uso de la app

1. Copia un link tipo `https://x.com/usuario/status/123...`.
2. Abre NovaDX: si el portapapeles trae el link, se autorellena. Con el botón Pegar la búsqueda arranca de inmediato, sin pulsar Enter.
3. O comparte desde X con **Compartir → NovaDX**.
4. Espera a que aparezca el preview: con un solo video, la card de siempre (`x_<id>.mp4` + peso estimado vía `HEAD`); con varios, una card por video idéntica a la de uno solo: miniatura 16:9, nombre, chips y botones propios. Si el link falla, verás ~2 s de "Buscando..." antes del error.
5. Pulsa **Descargar** en el video que quieras o **Descargar todos** para encolarlos de una vez. Android muestra una notificación del sistema por cada descarga, con su progreso. Cada card se puede cancelar o reintentar de forma independiente.
6. Al terminar: **Abrir** o **Compartir** desde la app o la notificación.

Nombre de archivo: `x_<statusId>.mp4` para un solo video; `x_<statusId>_1.mp4`, `x_<statusId>_2.mp4`, ... cuando el post trae varios. Si existe, `DownloadManager` lo reemplaza (borra previo + `scanFile`).

---

## Cómo funciona (resolución y descarga)

```text
input link
  -> XVideoResolver.looksLikeXUrl()  // https?://(www.|mobile.)?(twitter|x).com/<usuario|i/web>/status/\d+
  -> GET https://api.fxtwitter.com/<usuario>/status/<id>  (timeout 20s, UA: downloader_x/1.0)
  -> si falla: GET https://api.vxtwitter.com/<usuario>/status/<id>
     -> media_extended[type=video|gif].url  // una sola variante mp4 por video
  -> tweet.media.videos[*].variants  // por CADA video: filtra mp4, max bitrate
  -> TwimgUrl.clean(url)             // quita todos los parametros (?tag, ?p, etc. Si no, CDN responde 403)
  -> List<ResolvedVideo>(downloadUrl, index, thumbnailUrl, width, height, bitrate)
  -> HEAD de todas las URLs en paralelo -> etiqueta "Aprox X.X MB" por video
  -> DownloadManager.enqueue por video -> Movies/NovaDX/x_<id>_<n>.mp4
```

Ejemplo real:

```bash
curl https://api.fxtwitter.com/nasa/status/1234567890
```

```json
{
  "tweet": {
    "media": {
      "videos": [
        {
          "url": "https://video.twimg.com/...mp4",
          "thumbnail_url": "https://pbs.twimg.com/...jpg",
          "width": 1280,
          "height": 720,
          "variants": [
            {"content_type": "video/mp4", "bitrate": 2176000, "url": "https://.../720.mp4"},
            {"content_type": "video/mp4", "bitrate": 832000, "url": "https://.../480.mp4"}
          ]
        }
      ]
    }
  }
}
```

La app elige `720.mp4` (mayor bitrate) para cada video del array. Cada entrada con una URL mp4 válida genera una card; las entradas sin mp4 se ignoran y, si ninguna sirve, se muestra `No encontre una URL de video descargable.`. Con el fallback de vxtwitter se usa `media_extended` (`video`/`gif`) y su único mp4 por entrada.

Errores conocidos (mensajes en español en UI):

- `El enlace no parece un post de X...`
- `No pude identificar el id del post...`
- `El post no existe o fue eliminado.` (404 en ambos extractores)
- `Este post no contiene ningun video.`
- `No pude conectar con el servicio de extraccion.` (timeout/red)
- `El servicio respondio con estado <N>.` / `La respuesta del servicio no fue valida.`
- `El post no contiene datos utilizables.`

---

## Canal nativo Android

`MethodChannel('novadx/gallery')` en `MainActivity.kt`:

| Método | Args | Descripción |
| :--- | :--- | :--- |
| `enqueueDownload` | `url`, `fileName` | `DownloadManager.enqueue` a `Movies/NovaDX`, retorna `id: Long` |
| `queryProgress` | `id` | `{received, total, status, fileName}` desde `DownloadManager.Query` |
| `cancelDownload` | `id` | `dm.remove(id)` |
| `openDownload` | `id` | `ACTION_VIEW` `video/*` con `FLAG_GRANT_READ_URI_PERMISSION` |
| `shareDownload` | `id` | `ACTION_SEND` `video/mp4` con chooser |
| `getSharedText` | — | Retorna y consume `Intent.EXTRA_TEXT` de `ACTION_SEND` |
| `saveVideo` | `path`, `fileName` | Mueve temporal a MediaStore (`RELATIVE_PATH Movies/NovaDX`, `IS_PENDING`) en Q+, o `Movies/NovaDX` legacy + `scanFile` |

---

## Permisos Android

| Permiso | Alcance | Descripción |
| :--- | :--- | :--- |
| `INTERNET` | siempre | Descargar JSON + MP4 |
| `WRITE_EXTERNAL_STORAGE` | `maxSdkVersion=28` | Solo Android 9 y anteriores; en 10+ usa MediaStore |

`launchMode="singleTop"` + `taskAffinity=""` para recibir `ACTION_SEND text/plain` sin duplicar activity.

---

## Distribución del APK

El APK no va a Git. Para pasarla a un dispositivo en red local:

```bash
flutter build apk --release
python tool/apk_server.py
# en el móvil: http://<ip-pc>:8000 -> descarga app-release.apk
```

> [!TIP]
> No uses `python -m http.server` para esto: no envía `application/vnd.android.package-archive` y algunos instaladores lo rechazan. Usa `tool/apk_server.py`.

---

## Seguridad

- Sin API keys en cliente; extractor público vía HTTPS.
- `User-Agent: downloader_x/1.0` fijo en `GET` y `HEAD` de Dart; en `DownloadManager` se envía User-Agent de navegador móvil + `Referer: https://x.com/`.
- Las URLs de hosts `twimg.com` pasan por `TwimgUrl.clean()` (sin ningún parámetro de consulta ni fragmento) tanto en el resolver como en los downloaders; las URLs de otros hosts se dejan intactas.
- Firma: `storeFile`, `storePassword`, `keyAlias`, `keyPassword` solo en `android/key.properties` local.
- Ignorados: `/build/`, `android/key.properties`, `**/key.properties`, `**/*.jks`, `**/*.keystore`, `**/*.p12`, `**/*.pepk`, `app.*.symbols`, `app.*.map.json`.

---

## Changelog

El historial de cambios vive en [`CHANGELOG.md`](CHANGELOG.md), con las versiones publicadas identificadas por tag y los cambios en curso bajo `Unreleased`.

---

## Troubleshooting

- **No resuelve**: verifica formato `.../status/<solo-dígitos>`. Los links `x.com/i/status` o con formato inválido no matchean el regex. Los parámetros normales (`?p=...`, `?s=...`) se limpian automáticamente.
- **404 del extractor**: post eliminado/privado o `api.fxtwitter.com` caído; la app reintenta automáticamente con `api.vxtwitter.com` (útil en posts sensibles/NSFW). Si ambos fallan, reintenta más tarde.
- **La descarga falla con 403 / "Unauthorized"**: X rechaza los mp4 que llevan parámetros (`?tag=NN`, `?p=...`). La app ya los limpia por completo con `TwimgUrl.clean()`; si vuelve a pasar, revisa que la URL final no incluya parámetros de consulta.
- **El post no resuelve pero el enlace es válido**: los extractores públicos pueden rate-limitar o no tener acceso a posts NSFW sin sesión; espera un momento o prueba otro post.
- **APK no instala tras activar R8**: deja `isMinifyEnabled=false`, `isShrinkResources=false` (estado actual).
- **`key.properties` ausente**: el build firma con `debug`; es intencional para pruebas locales.
- **No aparece en galería (Android <10)**: la ruta principal usa `DownloadManager.setDestinationInExternalPublicDir` y la de bytes usa `MediaScannerConnection.scanFile` en `saveVideoToGallery` (legacy).
- **Clipboard vacío al abrir**: en desktop/web `Clipboard.getData` puede lanzar; la app lo ignora por diseño.

---

Hecho con ♥ por [Ivan Madera](https://github.com/IvanMadera), desde [NovaSystemsMx](https://github.com/NovaSystemsMx).
