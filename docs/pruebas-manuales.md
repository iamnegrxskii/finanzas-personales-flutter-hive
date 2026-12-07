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

| M06 | Filtrar por tipo, categoría y texto | Muestra solamente coincidencias del mes |Con tipo «ingreso» quedó solo Salario, y con tipo «gasto» quedaron los gastos. Con categoría «Transporte» apareció solo el gasto de $40.00, no el de $30.00 del mes anterior. Con tipo «gasto» y categoría «Vivienda» quedó solo el de $450.00. Al buscar «zzz» apareció «No hay movimientos que coincidan con los filtros» |6/12/2026 |filtros1.png filtros2.png |

| M07 | Añadir categoría y repetir su nombre | Guarda la primera; rechaza el duplicado |Añadí la categoría «Mascotas» y apareció el mensaje «Categoría añadida.». La categoría aparece en el formulario y en el filtro del Historial. Al repetir «mascotas» en minúsculas la rechazó con «La categoría ya existe.». «Todas» también fue rechazada por ser un nombre reservado. | 6/12/2026|m07-categoria.png |

| M08 | Definir y superar presupuesto | Calcula disponible/exceso y avisa |Sin presupuesto, la pestaña mostró «Aún no has definido un presupuesto para este mes.». Al definir $600.00 con gastos de $580.00 mostró Disponible $20.00 y 96.7% usado. Al añadir un gasto de $50.00 apareció Exceso de $30.00, 105.0%, el mensaje «Has superado el presupuesto.» y la barra se quedó al 100%. La app permitió guardar el gasto. | 6/12/2026|presupuesto.png  m08-exceso.png |

| M09 | Cambiar de mes y de año | No mezcla movimientos ni presupuestos |En 2026-11 apareció solo el gasto de Transporte de $30.00 (balance -$30.00) y Presupuesto dijo que no había presupuesto definido. En 2025-12 no aparecieron los movimientos de diciembre de 2026 ni su presupuesto. Un gasto de $10.00 creado en 2025-12 solo apareció en ese mes y no cambió los $580.00 de 2026-12. Al volver a 2026-12 todo estaba igual. |6/12/2026 |m09-mes-anterior.png |

| M10 | Cerrar proceso y volver a abrir | Conserva movimientos, categoría y presupuesto |Cerré el proceso desde las apps recientes del emulador, sin desinstalar, y volví a abrir la app. Se conservaron los movimientos de 2026-12 con los mismos totales, la categoría Mascotas y el presupuesto de $600.00. El mes y los filtros volvieron a sus valores iniciales. |6/12/2026 | m10-persistencia.png|

| M11 | Activar modo avión y usar la aplicación | Permite consultar, crear, editar y eliminar | Con el modo avión activado pude consultar las cuatro pestañas, crear un gasto de $5.00, editarlo a $6.00 y eliminarlo. La app funcionó igual que con conexión.| 6/12/2026|m11-avion |

| M12 | Ver reportes sin gastos | Estado vacío; no divide entre cero | En 2027-01 Reportes mostró «Registra un gasto para ver la gráfica.» sin errores. La comparación mostró gastos de $0.00 contra $580.00 del mes anterior, con una diferencia de -$580.00.| 6/12/2026| m12-sin-gastos.png|

| M13 | Abrir teclado en teléfono pequeño | Permite desplazarse hasta Guardar | Probé en el emulador Pixel 8 girado a horizontal para reducir el espacio vertical. Con el teclado abierto pude desplazar el formulario hasta el botón Guardar. No probé en un teléfono físico pequeño.| 6/12/2026| m13-teclado.png|

| M14 | Crear y editar con otra fecha | El registro aparece en el mes correspondiente | Creé un gasto de $20.00 con fecha 15/11/2026 y apareció solo en 2026-11. Al editar su fecha a un día de diciembre, pasó a 2026-12 sin duplicarse. Lo eliminé y los gastos de diciembre volvieron a $580.00.|6/12/2026 | |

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
