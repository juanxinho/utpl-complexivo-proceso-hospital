# AGENTS.md: UTPL Complexivo - Proceso Hospital

## Propósito

Aplicación de gestión hospitalaria para administración, médicos y pacientes:
usuarios, turnos, citas, triaje, historia clínica, diagnósticos, recetas e inventario.
Codex implementa; Claude revisa los cambios antes de integrarlos.

## Orden de lectura

1. Este archivo.
2. `README.md`: alcance funcional y preparación del proyecto.
3. `composer.json`, `package.json` y sus lockfiles: dependencias y scripts reales.
4. `phpunit.xml`, rutas y código del módulo afectado antes de modificarlo.

## Stack

- PHP `^8.2`; Composer fija la plataforma de resolución en `8.2.0`.
- Laravel 12 (`12.64.0` en el lockfile), con estructura moderna de bootstrap.
- Livewire 3, Jetstream 5/Fortify, Sanctum 4 y Spatie Permission 6.
- Blade, Tailwind CSS 3, Flowbite 2, JavaScript y Vite 6.
- Composer y npm; conservar `composer.lock` y `package-lock.json`.
- Node no tiene versión fijada en archivos versionados; verificado con Node 24/npm 11.
- MariaDB está documentada en README; la conexión predeterminada del código es SQLite.
- PHPUnit 11 usa SQLite en memoria; requiere las extensiones PDO/SQLite de PHP.

## Estructura

- `app/Http/`: controladores y Form Requests.
- `app/Livewire/`: interacción y formularios de gestión hospitalaria.
- `app/Models/`, `app/Services/`: Eloquent y operaciones de dominio existentes.
- `app/Actions/`, `app/Rules/`, `app/Helpers/`: autenticación y validaciones reutilizables.
- `resources/views/`, `resources/css/`, `resources/js/`: Blade y entradas de Vite.
- `lang/`: catálogos en español e inglés; idioma predeterminado `es`.
- `routes/`: rutas web, API y consola.
- `bootstrap/app.php`, `bootstrap/providers.php`, `config/`: arranque y configuración.
- `database/`: migraciones, factories y seeders.
- `tests/Feature/`, `tests/Unit/`: pruebas funcionales y unitarias.

## Comandos verificados

Ejecutar desde la raíz del proyecto y con dependencias de desarrollo instaladas.

- Instalar dependencias PHP sin hooks ni plugins: `composer install --no-interaction --prefer-dist --no-scripts --no-plugins`.
- Completar el descubrimiento de paquetes en un entorno aislado: `php artisan package:discover`.
- Instalar frontend desde el lockfile: `npm ci`.
- Servidor PHP de desarrollo: `php artisan serve` (puerto predeterminado 8000).
- Servidor de recursos: `npm run dev` (puerto predeterminado 5173; usar otra terminal).
- Validar manifiesto y lockfile PHP: `composer validate --strict`.
- Compilar recursos: `npm run build`; genera `public/build/`, ignorado por Git.
- Ejecutar pruebas después de compilar: `php artisan test`.
- Inspeccionar rutas de la aplicación: `php artisan route:list --except-vendor`.

No hay CI versionada ni scripts npm de lint, tipos o pruebas.
No hay análisis estático PHP configurado. Pint está instalado, pero su revisión
global encuentra deuda de formato previa; no aplicar un reformateo masivo.

## Aislamiento de pruebas y servicios

- `phpunit.xml` define SQLite `:memory:`, caché/sesiones/correo en `array` y cola `sync`.
- La mayoría de pruebas funcionales usa `RefreshDatabase`; la suite no requiere MariaDB ni Redis.
- Antes de probar, comprobar que variables heredadas (incluida `DB_URL`) y cachés
  de configuración no redirijan las pruebas a otra conexión o entorno.
- Para auditar sin leer secretos, usar una copia temporal del código sin archivos
  de entorno reales y crear allí un `.env` vacío sintético para las dependencias.
- Si esa copia comparte `vendor/`, definir `APP_BASE_PATH` con la raíz de la copia.
- Algunas pruebas se omiten según las funciones habilitadas de Jetstream/Fortify;
  no activar funciones ni debilitar pruebas solo para alterar ese resultado.
- Migraciones, seeders y flujos con MariaDB requieren un servicio externo aislado.
  SQLite no valida diferencias de SQL, restricciones o concurrencia de MariaDB.

## Gates antes de un PR

1. `git diff --check`.
2. `composer validate --strict`.
3. `npm run build` antes de las pruebas que renderizan vistas con Vite.
4. `php artisan test`, con el aislamiento descrito arriba.
5. Si cambian rutas o middleware: `php artisan route:list --except-vendor`.
6. `git status --short`: revisar que solo haya cambios de la tarea y ningún secreto.

Si cambian pantallas o flujos con datos, comprobarlos con aplicación y base aisladas:
autorización por rol, errores de validación, navegación por teclado y vista móvil.
Esta comprobación requiere el entorno de ejecución y los servicios del flujo.

## Reglas de trabajo y seguridad

- Rama base y destino de PR: `main`. El historial usa asuntos descriptivos breves
  en español o inglés, sin una convención obligatoria de Conventional Commits.
- No realizar operaciones Git de escritura ni cambios en servicios externos.
- Cambios quirúrgicos: buscar y reutilizar servicios, componentes Blade/Livewire,
  reglas de cédula/RUC y teléfono ecuatoriano antes de añadir alternativas.
- Añadir o actualizar pruebas positivas y negativas cuando cambie comportamiento.
- No incorporar dependencias ni actualizar lockfiles fuera del alcance autorizado.
- No leer, copiar ni modificar secretos: archivos de entorno reales, cuentas de
  servicio, claves, credenciales, dumps o datos reales de pacientes. `.env.example`
  sí se puede consultar; usar únicamente datos sintéticos en pruebas e informes.
- No versionar `vendor/`, `node_modules/`, recursos compilados, logs ni cachés.
- Mantener controladores centrados en HTTP; usar servicios/acciones existentes.
- Validar entradas con Form Requests o el validador ya usado por el módulo;
  comprobar permisos y pertenencia del recurso también en acciones Livewire/API.
- Escribir en Eloquent solo atributos validados y seleccionados; conservar
  `$fillable`/`$guarded` y asignar roles, propietarios y campos privilegiados en servidor.
- Usar transacciones para escrituras relacionadas y cargar relaciones necesarias
  para evitar consultas N+1; acotar listados cuando se modifiquen esas consultas.
- Cambios de esquema requieren migraciones; verificar conexión aislada antes de
  ejecutarlas. No recrear bases ni ejecutar seeders sobre conexiones no verificadas.
- Usar `config()` en ejecución y `env()` solo en archivos de configuración.
- Registrar middleware y proveedores según el bootstrap existente; no introducir
  un Kernel de una estructura antigua ni desactivar autenticación o CSRF.
- Mantener salida Blade escapada; HTML sin escape exige contenido confiable/saneado.
- Mantener textos de usuario en el sistema existente de traducciones (`__()` y
  catálogos `lang/`), respetando español e inglés y la zona `America/Guayaquil`.
- Seguir `.editorconfig`: UTF-8, LF, cuatro espacios y salto de línea final.
- No debilitar validaciones, seguridad, pruebas o herramientas para pasar un gate.
