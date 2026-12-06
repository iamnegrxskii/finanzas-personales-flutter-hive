# Registro de pruebas manuales

Dispositivo / SO / versión de Flutter: ________
**No marques «Aprobado» sin haber ejecutado el caso.** Datos ficticios únicamente.

| Caso | Acción | Resultado esperado | Resultado real | Fecha | Evidencia |
|---|---|---|---|---|---|
| M01 | Abrir instalación vacía | Ceros y mensajes claros; sin errores | | | |
| M02 | Registrar ingreso y gasto | Historial y resumen se actualizan | | | |
| M03 | Introducir vacío, 0, -5, abc y 2.345 | Rechaza cantidades inválidas | | | |
| M04 | Editar un gasto | Cambian importe y totales; no se duplica | | | |
| M05 | Cancelar y confirmar eliminación | Conserva al cancelar; borra al confirmar | | | |
| M06 | Filtrar por tipo, categoría y texto | Muestra solamente coincidencias del mes | | | |
| M07 | Añadir categoría y repetir su nombre | Guarda la primera; rechaza el duplicado | | | |
| M08 | Definir y superar presupuesto | Calcula disponible/exceso y avisa | | | |
| M09 | Cambiar de mes y de año | No mezcla movimientos ni presupuestos | | | |
| M10 | Cerrar proceso y volver a abrir | Conserva movimientos, categoría y presupuesto | | | |
| M11 | Activar modo avión y usar la aplicación | Permite consultar, crear, editar y eliminar | | | |
| M12 | Ver reportes sin gastos | Estado vacío; no divide entre cero | | | |
| M13 | Abrir teclado en teléfono pequeño | Permite desplazarse hasta Guardar | | | |
| M14 | Crear y editar con otra fecha | El registro aparece en el mes correspondiente | | | |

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
