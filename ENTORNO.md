# Entorno de desarrollo

El proyecto se adapta a Node.js 24.16.0 y npm 11.13.0. La versión de referencia está en `.nvmrc`; este archivo no cambia Node automáticamente en Windows.

Frontend migrado mediante `ng update` en orden Angular 19 → 20 → 21. Versiones finales: Angular 21.2.28, Angular CLI/build 21.2.34 y TypeScript 5.9.3. Se aplicaron las migraciones oficiales, incluida la conversión de condicionales a `@if`. NestJS 11 y Prisma 6.19 se conservaron.

## Instalación reproducible

Desde la raíz, en PowerShell:

```powershell
node --version
npm.cmd --version
Set-Location Backend
npm.cmd ci
Set-Location ../Frontend
npm.cmd ci
```

Usar `npm ci` conserva las versiones de los archivos `package-lock.json`. No se necesita instalar las CLI de Nest o Angular globalmente.

## Backend y base de datos

### MySQL local con Docker Desktop

Desde la raiz, con Docker Desktop iniciado y `.env` configurado a partir de `.env.example`:

```powershell
docker compose up -d mysql
docker compose ps
```

El servicio usa la imagen oficial `mysql:8.4`, el volumen `mysql_data_case_insensitive` y publica el puerto 3306 exclusivamente en `127.0.0.1`. Se configura `lower_case_table_names=1` porque las migraciones existentes mezclan nombres como `User` y `user`; esta opcion se define al inicializar el volumen. Las contrasenas locales generadas estan en `.env`, excluido de Git. `Backend/.env` contiene la misma conexion para Prisma. No compartir esos archivos.

En DataGrip, crear un origen MySQL con host `127.0.0.1`, puerto `3306`, usuario `school_app` y base `school_payment`. Copiar como password el valor de `MYSQL_PASSWORD` del `.env` de la raiz. Descargar el driver si DataGrip lo solicita y ejecutar **Test Connection**.

Para detenerlo conservando los datos: `docker compose stop mysql`. Para volver a iniciarlo: `docker compose up -d mysql`. No usar `docker compose down -v`: elimina el volumen de datos. Un volumen conserva datos entre reinicios, pero no sustituye un respaldo.

Las variables de inicializacion solo se aplican cuando el volumen esta vacio. Editar la contrasena en `.env` no cambia la de un MySQL ya inicializado.

Entorno local verificado: contenedor healthy, tres migraciones aplicadas con `prisma migrate deploy` y estado actualizado con `prisma migrate status`. La base se inicializo vacia; no hay cuentas predefinidas. SMTP sigue pendiente.

El esquema y las migraciones existentes utilizan **MySQL**, no PostgreSQL. Clonar el repositorio no recupera los datos de la base anterior: se necesita su respaldo para restaurarlos.

En `Backend`, copiar `.env.example` a `.env` si todavía no existe y configurar `DATABASE_URL` con una conexión MySQL local. No subir `.env` a Git.

```powershell
npx.cmd prisma generate
npx.cmd prisma validate
npm.cmd run build
npm.cmd test -- --runInBand
```

Generar el cliente no crea tablas ni necesita conectarse a MySQL, pero la configuración de Prisma requiere `DATABASE_URL`.

Con la base local nueva disponible y la conexión comprobada:

```powershell
npx.cmd prisma migrate deploy
npm.cmd run start:dev
```

Las migraciones modifican la base indicada por `DATABASE_URL`: verificar el destino antes de ejecutarlas. Para una base restaurada, revisar primero `npx.cmd prisma migrate status`.

La API escucha por defecto en `http://localhost:3000` y Swagger en `http://localhost:3000/api/docs`.

## Frontend

En `Frontend`:

```powershell
npm.cmd run build
npm.cmd test -- --watch=false --browsers=ChromeHeadless
npm.cmd start
```

Las pruebas de navegador requieren Chrome instalado. La aplicación utiliza `http://localhost:4200` y llama a la API en el puerto 3000.

## Pendientes independientes de Node

- Preparar MySQL y recuperar un respaldo si existe.
- Configurar SMTP para probar recuperación de contraseñas.
- Sustituir la clave JWT fija del código por configuración antes de publicar. Actualmente `JWT_SECRET` del entorno no se utiliza en la firma ni validación.
- Revisar las pruebas generadas del proyecto: hay configuraciones de inyección incompletas y una expectativa de la pantalla inicial de Angular que ya no corresponde a la aplicación.

Compilar no confirma el funcionamiento del login ni de los pagos: esos flujos necesitan la API y MySQL disponibles.

## Validación del backend con Node 24.16.0

- `prisma generate`: correcto con Prisma 6.19.0.
- `prisma validate`: esquema válido.
- `npm run build`: correcto con NestJS 11.
- Comprobación de bcrypt: generación de hash y verificación correctas en Node 24.16.0.
- `npm test -- --runInBand`: 3 pruebas aprobadas y 8 fallidas (11 en total). Las fallidas no registran los providers o dobles necesarios en sus módulos de prueba. Se conservaron para abordar su corrección por separado.

Para generar y validar el esquema se utilizó una URL temporal en el proceso, sin conectar a MySQL ni ejecutar migraciones.

## Validación del frontend con Node 24.16.0

- `npm run build`: correcto en producción con Angular 21.
- `npm test -- --watch=false --browsers=ChromeHeadless`: 11 pruebas aprobadas y 2 fallidas (13 en total). `AppComponent` espera el título inicial eliminado; el test de `LoginComponent` no proporciona el router requerido por `RouterLink`. No se modificaron las pruebas durante la migración.
- `npm ls --depth=0`: dependencias directas instaladas sin errores en ambos proyectos.
- Los manifiestos y sus archivos de bloqueo están sincronizados.
