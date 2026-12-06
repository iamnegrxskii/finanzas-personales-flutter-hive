# Registro de pruebas manuales

Pixel 8, Android 17 / macOS 15.6.1 / 3.47.6
**No marques «Aprobado» sin haber ejecutado el caso.** Datos ficticios únicamente.

| Caso | Acción | Resultado esperado | Resultado real | Fecha | Evidencia |
|---|---|---|---|---|---|
| M01 | Abrir instalación vacía | Ceros y mensajes claros; sin errores | Los totales aparecieron en $0.00 y el mensaje «Todavía no hay movimientos en este mes». Las cuatro pestañas abrieron sin errores.| 6/12/2026| capturas/app-emulador.png|
| M02 | Registrar ingreso y gasto | Historial y resumen se actualizan | Registré un ingreso de $1500.00 en Salario y un gasto de $85.00 en Alimentación. Ambos aparecieron en Historial y en Inicio: ingresos $1500.00, gastos $85.00, balance $1415.00.|6/12/2026 | capturas/inicio.png|
| M03 | Introducir vacío, 0, -5, abc y 2.345 | Rechaza cantidades inválidas | Con vacío, 0, -5, abc y 2.345 apareció «Escribe una cantidad positiva con hasta 2 decimales» y el formulario no se cerró.| 6/12/2026|capturas/formulario.png |
| M04 | Editar un gasto | Cambian importe y totales; no se duplica |Edité el gasto de Alimentación de $85.00 a $90.00. Sigue habiendo un solo registro y los gastos pasaron a $90.00 y el balance a $1410.00 |6/12/2026 |m04-editar.png |
| M05 | Cancelar y confirmar eliminación | Conserva al cancelar; borra al confirmar | Al presionar Cancelar el movimiento de $10.00 se conservó. Al presionar Eliminar desapareció y los gastos volvieron a $90.00|6/12/2026 | m05-eliminado.png|
| M06 | Filtrar por tipo, categoría y texto | Muestra solamente coincidencias del mes | |6/12/2026 |filtros1.png filtros2.png |
| M07 | Añadir categoría y repetir su nombre | Guarda la primera; rechaza el duplicado | | 6/12/2026|m07-categoria |
| M08 | Definir y superar presupuesto | Calcula disponible/exceso y avisa | | 6/12/2026| |
| M09 | Cambiar de mes y de año | No mezcla movimientos ni presupuestos | |6/12/2026 | |
| M10 | Cerrar proceso y volver a abrir | Conserva movimientos, categoría y presupuesto | |6/12/2026 | |
| M11 | Activar modo avión y usar la aplicación | Permite consultar, crear, editar y eliminar | | 6/12/2026| |
| M12 | Ver reportes sin gastos | Estado vacío; no divide entre cero | | 6/12/2026| |
| M13 | Abrir teclado en teléfono pequeño | Permite desplazarse hasta Guardar | | 6/12/2026| |
| M14 | Crear y editar con otra fecha | El registro aparece en el mes correspondiente | |6/12/2026 | |

## Datos de prueba reproducibles (mes elegido, instalación vacía)
| Tipo | Categoría | Cantidad | Periodo |
|---|---|---|---|
| Ingreso | Salario | 1500.00 | Mes elegido |
| Gasto | Alimentación | 85.00 | Mes elegido |
| Gasto | Transporte | 40.00 | Mes elegido |
| Gasto | Vivienda | 450.00 | Mes elegido |
| Gasto | Transporte | 30.00 | Mes anterior |

Resultados esperados: ingresos $1500.00; gastos $575.00; balance $925.00; presupuesto $600.00 → $25.00 disponibles, 95.8 %; Alimentación 14.8 %, Transporte 7.0 %, Vivienda 78.3 %; mes anterior $30.00, diferencia $545.00. Alimentación a $90.00 → gastos $580.00, balance $920.00. Al eliminarlo → gastos $490.00, balance $1010.00.

Nota: cierra el proceso desde el dispositivo para probar persistencia; no desinstales.
