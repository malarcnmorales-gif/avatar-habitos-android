# Mi avatar de hábitos (Android)

App de tareas diarias y hábitos con un avatar chibi de estilo shonen que evoluciona
cuando completas cosas y pierde energía cuando se quedan sin hacer.

- `www/index.html`: toda la app (HTML, CSS y JavaScript en un solo archivo).
- `android/`: proyecto Android generado con Capacitor.
- Recordatorios: `@capacitor/local-notifications`, programados para los próximos 14 días cada vez que abres o cambias algo.
- Datos: se guardan en el teléfono (`localStorage` + `@capacitor/preferences`).

## Cómo obtener el APK

Cada cambio en `main` compila la app en GitHub Actions y deja el APK en **Releases**.
Desde el teléfono: abre la última versión en Releases, descarga `mi-avatar-habitos.apk`
y ábrelo (Android pedirá permitir instalar apps de esta fuente).

## Firma

`android/app/avatar-dev.keystore` es una clave **solo de desarrollo**, para que cada
APK nuevo se instale encima del anterior sin perder datos. Para la Play Store hay que
crear una clave privada aparte y no subirla al repositorio.

## Desarrollo local

Requiere Node 24, JDK 21 y Android SDK.

```
npm install
npx cap sync android
cd android && ./gradlew assembleDebug
```
