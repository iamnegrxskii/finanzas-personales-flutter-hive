# Mis finanzas (Flutter + Hive)

- **Autor:** Jaziel Arroyo Vélez
- **Curso y sección:** COMP 2850
- **Propósito:** aplicación móvil educativa y local para registrar ingresos y gastos, definir un presupuesto mensual y analizar gastos por categoría. Los datos se guardan en el dispositivo con Hive y funcionan sin red.

## Funciones implementadas
- **Inicio:** ingresos, gastos, balance del mes y últimos cinco movimientos.
- **Historial:** búsqueda por descripción/categoría, filtros por tipo y categoría, edición (tocar) y eliminación con confirmación.
- **Presupuesto:** límite por año y mes, gastado, disponible o exceso, barra de progreso (limitada visualmente a 100 %) y aviso al superarlo.
- **Reportes:** barras de gasto por categoría con porcentaje y comparación con el mes anterior.
- **Nuevo/editar movimiento:** tipo, cantidad, categoría, fecha y descripción opcional (máx. 120 caracteres).
- **Categorías:** se pueden añadir (sin duplicados, sin distinguir mayúsculas; «Todas» es nombre reservado).

## Reglas de negocio
- Una sola moneda: USD, sin conversiones.
- Cantidades positivas con hasta 2 decimales; coma o punto como separador decimal; sin separadores de miles.
- El dinero se guarda como **enteros en centavos** (`$12.35` → `1235`).
- El importe siempre es positivo; el tipo (`ingreso`/`gasto`) determina el efecto en el balance.
- Balance = ingresos − gastos **del mes** (no es saldo bancario acumulado).
- El presupuesto solo consume gastos. Si se supera, se avisa pero se permite seguir registrando.
- El selector de mes afecta las cuatro secciones; búsqueda, tipo y categoría solo afectan al historial.
- Editar conserva el identificador original. Un mes sin presupuesto muestra un mensaje, sin dividir entre cero.

## Versiones y plataforma probada
- Flutter: _(3.47.6)_ · Dart: _(3.13.5.)_
- Dispositivo / SO probado: _(ej. Pixel 7 emulador, Android 14)_
- Dependencias: `hive 2.2.3`, `hive_flutter 1.1.0` (ver `pubspec.lock`). Requiere Flutter 3.35 o posterior.

## Instalación desde un clon limpio
```bash
git clone https://github.com/TU_USUARIO/finanzas-personales-flutter-hive.git
cd finanzas-personales-flutter-hive
flutter pub get
flutter run
```

## Estructura
```
lib/
  main.dart           # inicia Hive, abre las cajas y lanza la app
  domain.dart         # Movement, parseCents, money, inMonth, total, expensesByCategory
  store.dart          # FinanceStore: repositorio sobre Hive (CRUD, categorías, presupuesto)
  home.dart           # navegación y secciones (Inicio, Historial, Presupuesto, Reportes)
  movement_form.dart  # formulario crear/editar
test/                 # domain_test, store_test, widget_test
docs/                 # entorno, pruebas manuales, reflexión, guion del video, capturas/
```

### Cajas Hive
| Caja | Claves → valores |
|---|---|
| `movements_v1` | claves enteras autogeneradas → mapas de movimiento (`type`, `cents`, `category`, `date` ISO, `note`) |
| `settings_v1` | `categories` → lista de texto; `budget:AAAA-MM` → centavos enteros |

Flujo: interfaz → `FinanceStore` → cajas Hive → notificación (`listenable`) → interfaz.

## Verificación
```bash
$ dart format lib test
Formatted 8 files (4 changed) in 0.03 seconds.

$ flutter analyze
Analyzing finanzas_personales...
No issues found! (ran in 1.1s)

$ flutter test
00:05 +6: All tests passed!
```
Resultados reales: _(pega aquí la salida de cada comando después de ejecutarlos)_

## Capturas
![Inicio](docs/capturas/inicio.png)
![Formulario](docs/capturas/formulario.png)
![Filtros](docs/capturas/filtros.png)
![Presupuesto](docs/capturas/presupuesto.png)
![Reportes](docs/capturas/reportes.png)

Registro de pruebas manuales: [docs/pruebas-manuales.md](docs/pruebas-manuales.md)

## Limitaciones y mejoras futuras
Sin sincronización, respaldo, cifrado ni renombrar/eliminar categorías. Mejoras: exportar CSV, gastos recurrentes, múltiples cuentas, respaldo.

## Créditos y fuentes
Basado en el tutorial «Tutorial de finanzas personales con Flutter y Hive» y su implementación de referencia. Documentación de Flutter, Hive y hive_flutter. _(Indica aquí cualquier ayuda adicional utilizada, incluida asistencia de IA.)_

## Entrega
- Video: _(enlace no listado)_
- Etiqueta: `v1.0.0`
