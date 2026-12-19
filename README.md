# Frontend-TG

Aplicación móvil en Ionic y Angular con el registro y el ingreso de usuarios de un prototipo que recomienda rutinas de ejercicio cardiovascular.

| Dato | Detalle |
|---|---|
| Trabajo de grado | Desarrollo de prototipo de sistema de recomendación para rutina de ejercicio cardiovascular |
| Autor | Paola Andrea Lenis Franco |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2021 |
| Repositorios del trabajo | [C15-Backend](https://github.com/cardel-trabajos-de-grado/C15-Backend): servicios en Django<br>[C15-Frontend-TG](https://github.com/cardel-trabajos-de-grado/C15-Frontend-TG): aplicación móvil en Ionic |
| Repositorio original | [PaolaLenis/Frontend-TG](https://github.com/PaolaLenis/Frontend-TG) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C15-activelife-web/ |

## De qué trata

El trabajo desarrolla un prototipo de sistema de recomendación que sugiere rutinas de ejercicio a personas con problemas cardiovasculares. Los resultados están en [C15-Backend](https://github.com/cardel-trabajos-de-grado/C15-Backend).

Este repositorio cubre la autenticación del cliente móvil. No contiene pantallas de rutinas ni de recomendaciones, y no llama a los servicios del backend: se comunica solo con Firebase.

## Cómo funciona

| Ruta | Pantalla |
|---|---|
| `/home` | Inicio |
| `/register` | Registro con correo y contraseña |
| `/verify-email` | Aviso para verificar el correo |
| `/login` | Ingreso con correo o con cuenta de Google |
| `/forgot-password` | Recuperación de la contraseña |
| `/admin` | Página protegida, para usuarios que ingresaron |

Después del ingreso, quien ya verificó su correo pasa a `/admin` y los demás a `/verify-email`. Los datos del usuario se leen de la colección `users` de Firestore. Las páginas `home` y `admin` conservan el texto de la plantilla de Ionic.

## Tecnologías

Ionic 5, Angular 10, TypeScript 3.9, Capacitor 2.4 para Android y Firebase (autenticación y Firestore) con AngularFire 6.

## Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `src/app/` | Una carpeta por pantalla |
| `src/app/services/auth.service.ts` | Operaciones de autenticación |
| `src/app/shared/` | Protección de rutas e interfaz de usuario |
| `src/environments/` | Configuración de Firebase |
| `android/` | Proyecto de Android generado por Capacitor |
| `e2e/` | Pruebas de extremo a extremo de Angular |

## Cómo ejecutarlo

Los pasos salen del código y no se volvieron a probar. Hacen falta Node.js, en una versión compatible con Angular 10, y un proyecto de Firebase con autenticación y Firestore, configurado en `src/environments/`.

```bash
npm install
npm start
```

Para Android, después de `npm run build`:

```bash
npx cap sync android
npx cap open android
```

## Limitaciones

- El documento del trabajo describe una aplicación web y deja la versión móvil como trabajo futuro, de modo que esta aplicación no es la que se evaluó.
- Las páginas `home` y `admin` no tienen contenido propio.

## Licencia

El repositorio no declara licencia.
