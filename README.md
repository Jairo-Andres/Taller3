# Mapa de usuarios disponibles

![Kotlin](https://img.shields.io/badge/Kotlin-Android-7F52FF?logo=kotlin&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%7C%20Realtime%20DB%20%7C%20Storage-DD2C00?logo=firebase&logoColor=white)
![Google Maps](https://img.shields.io/badge/Google%20Maps-SDK%20Android-4285F4?logo=googlemaps&logoColor=white)

**App Android donde cada persona se registra con foto y ubicación, aparece en el mapa y avisa si está disponible.**

[Video de la app](https://youtu.be/bBD9LSQUEB8) · [Compilarla](#compilarla) · [Autoría](#autoría) · [English](#english)

## Qué hace

- **Registro e inicio de sesión** con correo, contraseña, foto de perfil, número de identificación y ubicación.
- **Mapa** con tu posición y cinco lugares de interés de Bogotá, leídos de un archivo JSON.
- **Estado:** cambias entre *Disponible* y *No disponible* desde el menú.
- **Lista de personas disponibles** con su foto, que se actualiza cuando alguien cambia de estado.

```mermaid
flowchart LR
    A[Registro o inicio de sesión] -->|Firebase Auth| B[Mapa]
    B -->|posición y estado| D[(Realtime Database)]
    A -->|foto de perfil| E[(Storage)]
    D --> C[Lista de disponibles]
    E --> C
```

## Compilarla

1. Abre el proyecto en Android Studio con JDK 17. Requiere Android 8.0 (API 26) o superior.
2. Para usar tus propios servicios, crea un proyecto en Firebase con Authentication, Realtime Database y Storage, y reemplaza `app/google-services.json`.
3. Pon tu clave de Google Maps en `app/src/main/AndroidManifest.xml`.
4. Ejecuta la app en un emulador o en un celular.

Desde la terminal: `sh gradlew assembleDebug`, con la ruta del SDK de Android en `local.properties`.

## Estructura

```
app/src/main/java/co/taller3/
  MainActivity.kt       Inicio de sesión
  RegisterActivity.kt   Registro con foto y ubicación
  MapasActivity.kt      Mapa principal y estado
  UserListActivity.kt   Personas disponibles
  MapaUserActivity.kt   Mapa que se abre desde la lista
app/src/main/res/raw/locations.json   Lugares de interés
```

## Autoría

Taller en equipo, mayo de 2024. Grupo Kamerco:

- Juan Diego Palacios
- Javier Emilio Useche
- Nicolas Quintana
- Jairo Andrés Sierra

## Límites conocidos

- Al abrir el mapa desde la lista se muestra un punto fijo, no la posición de la persona elegida.
- No tiene pruebas automáticas, aparte de las de ejemplo que genera Android Studio.

## English

Android app where people sign up with a photo and location, see themselves on a map and share whether they are available.

- **Stack:** Kotlin, Firebase (Authentication, Realtime Database and Storage), Google Maps and Glide.
- **Team project, May 2024:** Juan Diego Palacios, Javier Emilio Useche, Nicolas Quintana and Jairo Andrés Sierra.
