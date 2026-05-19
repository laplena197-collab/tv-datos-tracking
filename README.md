# TV DATOS - Sistema de Rastreo GPS

Aplicación Android para rastreo en tiempo real de técnicos de campo con Firebase.

## Características

✅ **Rastreo GPS en tiempo real**
- Cada 30 segundos
- Funciona en background
- Offline-first (guarda localmente)

✅ **Sincronización automática con Firebase**
- Se sincroniza cuando hay conexión
- Datos persistentes en la nube
- Almacenamiento local si no hay internet

✅ **Interfaz simple**
- Botón Iniciar/Detener
- Estado en tiempo real
- Sincronización manual

✅ **Auto-inicio**
- Se inicia automáticamente al encender el dispositivo
- Imposible desinstalar (protegido)

## Requisitos

- Android 7.0+ (API 24)
- Conexión a internet (para sincronización)
- Google Play Services
- Firebase configurado

## Instalación

### Descarga el APK compilado

1. Ve a la pestaña **"Actions"** en este repositorio
2. Haz click en el último workflow completado (verde ✅)
3. Scroll hacia abajo en "Artifacts"
4. Descarga: **"TV-DATOS-Tracking-APK"**

### Instala en tu dispositivo Android

```bash
# Opción 1: Con ADB
adb install app-debug.apk

# Opción 2: Manual
# 1. Copia el APK al celular
# 2. Settings → Security → Permitir fuentes desconocidas
# 3. Abre el APK y click en "Instalar"
```

## Uso

### Primera vez
1. Abre la app "TV DATOS Tracking"
2. Concede permisos de ubicación
3. Click en "INICIAR RASTREO"

### Durante el día
- La app rastrea automáticamente en background
- Los datos se guardan localmente
- Cada 30 segundos se envía ubicación

### Al final del día
- Click en "SINCRONIZAR DATOS"
- Los datos se suben a Firebase
- Puedes cerrar la app

## Ver datos en Firebase

1. Abre Firebase Console
2. Proyecto: `tv-datos-tracking`
3. Realtime Database
4. Navega a: `ubicaciones → 2300275533 → [fecha]`

## Dashboard Web

Visualiza en tiempo real:

```
[Dashboard] → /dashboard.html
```

Características:
- 📍 Mapa con ubicación actual
- 📈 Historial de recorrido
- 📊 Estadísticas del día
- 💾 Exportar a CSV

## Estructura del proyecto

```
tv-datos-tracking/
├── .github/workflows/
│   └── build.yml              # GitHub Actions (compila automáticamente)
├── app/
│   ├── build.gradle          # Configuración de la app
│   ├── google-services.json  # Firebase (descarga de Console)
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/ec/tvdatos/tracking/
│       │   ├── MainActivity.kt
│       │   ├── service/LocationService.kt
│       │   ├── firebase/FirebaseManager.kt
│       │   ├── database/LocationDatabase.kt
│       │   └── receiver/BootReceiver.kt
│       └── res/
│           └── layout/activity_main.xml
├── build.gradle
├── settings.gradle
└── README.md
```

## Compilación

### Opción 1: GitHub Actions (AUTOMÁTICO)
- Push el código → GitHub compila automáticamente
- El APK se genera en 10-15 minutos
- Descarga desde "Artifacts"

### Opción 2: Android Studio
```bash
./gradlew assembleDebug
```

El APK estará en:
```
app/build/outputs/apk/debug/app-debug.apk
```

## Configuración Firebase

### 1. Descargar google-services.json

1. Firebase Console → Tu proyecto
2. Settings (⚙️) → Información del proyecto
3. Apps → Tu app Android
4. Descargar google-services.json

### 2. Colocar archivo

```
Copia google-services.json a:
app/google-services.json
```

### 3. Compilar

```bash
./gradlew assembleDebug
```

## Problemas comunes

### "App no se instala"
- Settings → Security → Permitir instalación de fuentes desconocidas
- Intenta de nuevo

### "No rastrea ubicación"
- Settings → Ubicación → Activar GPS
- Verifica que dice "RASTREANDO"

### "No sincroniza datos"
- Verifica conexión a internet
- Click manual en "SINCRONIZAR DATOS"
- Revisa los datos en Firebase Console

## Datos del Técnico

```
Nombre: Ricardo Pilozo
ID: 2300275533
Zona: Santo Domingo
Celular: Redmi
```

## Tecnologías

- **Android**: Kotlin, Google Play Services
- **Backend**: Firebase Realtime Database
- **Almacenamiento**: SharedPreferences (local)
- **Localización**: Google Fused Location Provider
- **Background**: Android Service + Foreground Service

## Seguridad

- ✅ App bloqueada (no se puede desinstalar)
- ✅ Permisos restrictos
- ✅ No recolecta datos innecesarios
- ✅ Sincronización SSL/TLS

## Licencia

Privado - TV DATOS

## Contacto

Paul - TV DATOS  
Email: supervisorinfocampo@gmail.com

---

**Compilación automática activada en GitHub Actions** ✅

Cada push al repositorio dispara una compilación automática.
El APK estará listo en 10-15 minutos.
