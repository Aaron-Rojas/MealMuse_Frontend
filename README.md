# MealMuse — Frontend móvil

Aplicación móvil de MealMuse construida con React Native y Expo. Consume la API REST del [backend](https://github.com/LauraGomezLinares/LunchMunchAI-V2) para gestionar la despensa y ofrecer recetas según el inventario, las alergias y la ubicación del usuario.

## Funcionalidad

- Registro e inicio de sesión con Firebase Authentication.
- Gestión de ingredientes de despensa y visualización de vencimientos.
- Sugerencias de recetas con información nutricional, filtro de alérgenos e ingredientes faltantes.
- Guardado, consulta y eliminación de recetas favoritas.
- Configuración de ubicación y consulta de comercios cercanos, con rutas referenciales.
- Almacenamiento seguro del token y caché local para datos de la aplicación.

## Tecnologías

- React Native, Expo SDK 57 y React.
- React Navigation y Zustand.
- Firebase Authentication y Expo SecureStore.
- Expo Location y React Native Maps.
- TypeScript y JavaScript.
- Node.js Test Runner, Jest y React Native Testing Library.

## Requisitos

- Node.js y npm.
- El repositorio backend disponible y configurado.
- Expo Go o un emulador/simulador para ejecutar la aplicación en un dispositivo.

## Instalación y configuración

Desde la carpeta del frontend:

```bash
npm ci
```

Copia `.env.example` como `.env` y configura la URL accesible del backend y los valores de Firebase para el entorno:

```env
EXPO_PUBLIC_API_BASE_URL=http://<HOST_BACKEND>:8000
```

No agregues secretos ni credenciales reales al repositorio. La aplicación toma la URL de la API desde `EXPO_PUBLIC_API_BASE_URL`.

## Ejecutar

```bash
npm start
```

Usa el QR con Expo Go o elige el emulador disponible. También puedes iniciar directamente:

```bash
npm run android
npm run ios
npm run web
```

## Validar

```bash
npm run typecheck
npm test
npm run test:components
npx expo-doctor
```

`npm test` ejecuta las pruebas de utilidades con Node; `npm run test:components` ejecuta las suites de componentes y servicios con Jest.
