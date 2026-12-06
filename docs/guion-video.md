# Guion del video (6–8 min) — «Mis finanzas»

Lo que va entre **[CORCHETES]** son acciones en pantalla; el resto es lo que debes decir (con tus palabras, no lo leas de forma rígida). Habla despacio: ~130 palabras/minuto.

## Antes de grabar
- App recién instalada (o datos borrados con anterioridad) en el emulador/teléfono; solo datos ficticios.
- Mes actual seleccionado. Ten abiertos: VS Code (lib/ y test/), GitHub (repo y commits), terminal.
- Prueba el modo avión y cómo cerrar el proceso (deslizar la app en recientes → cerrar). **No desinstales.**
- Graba pantalla del dispositivo + micrófono. Sube como NO LISTADO y abre el enlace en una sesión sin iniciar.

---
## 0:00–0:40 · Presentación
**[Pantalla de Inicio vacía]**
«Hola, soy TU_NOMBRE, del curso TU_CURSO. Les presento *Mis finanzas*, una aplicación móvil hecha con Flutter y Hive. Resuelve un problema común: saber cuánto ingresa, cuánto gasta y en qué gasta una persona cada mes. Está pensada para cualquier usuario general, funciona sin internet, sin cuentas y usa una sola moneda, dólares. Los datos se guardan en el propio teléfono. Voy a mostrar la app funcionando y después explicaré cómo está construida.»

## 0:40–1:50 · Registrar ingreso y gasto + validación
**[Señala ceros y mensaje «Todavía no hay movimientos»]** «La instalación vacía muestra ceros y mensajes claros.»
**[Toca +]** «Abro Nuevo movimiento. Primero pruebo la validación.» **[Deja la cantidad vacía → Guardar]** «Vacía: rechaza.» **[Escribe 0, -5, abc, 2.345 y guarda cada vez]** «Cero, negativo, texto y tres decimales: el formulario no se cierra y muestra el error. Solo acepta cantidades positivas con hasta dos decimales.» **[Escribe 12,50 y luego 12.50]** «Acepta coma o punto decimal.»
**[Tipo Ingreso, Salario, 1500.00, Guardar]** «Registro un ingreso de 1500 en Salario.»
**[+ → Gasto, Alimentación, 85.00, descripción «Supermercado», Guardar]** «Y un gasto de 85 en Alimentación.»
**[Inicio]** «Inicio muestra ingresos 1500, gastos 85, balance 1415 y los últimos movimientos. Este balance es del mes, ingresos menos gastos, no un saldo bancario.»
(Opcional: añade Transporte 40.00 y Vivienda 450.00 para tener los datos de prueba.)

## 1:50–3:00 · Historial: buscar, filtrar, editar, eliminar
**[Historial]** «Aquí están todos los movimientos del mes.» **[Escribe «super»]** «Busco por descripción.» **[Borra, escribe «Alim»]** «O por categoría.» **[Filtro Tipo: gasto; Categoría: Transporte]** «Los filtros se combinan; afectan solo al historial.» **[Una búsqueda sin resultados]** «Si nada coincide, aparece un mensaje.»
**[Añadir categoría con el icono de carpeta: «Mascotas»; luego intenta repetir «mascotas»]** «Puedo crear categorías; si repito el nombre, aunque cambie mayúsculas, lo rechaza.»
**[Toca el gasto de Alimentación → cambia a 90.00 → Guardar]** «Edito el gasto a 90. Sigue habiendo un solo registro: al editar se conserva el identificador y se actualiza, no se crea otro.»
**[Eliminar → Cancelar]** «Pide confirmación; si cancelo, se conserva.» **[Eliminar → Eliminar]** «Si confirmo, se borra, y los totales cambian al instante.»
(Si eliminaste algo que necesitas para reportes, vuelve a registrarlo y dilo.)

## 3:00–4:10 · Presupuesto
**[Presupuesto]** «Este mes aún no tiene presupuesto y la app lo dice, sin dividir entre cero.» **[Definir presupuesto: 600.00]** «Defino 600 dólares. Muestra límite, gastado, disponible y un porcentaje con barra. Con gastos de 575 quedarían 25 disponibles y 95.8 % usado.»
**[Registra un gasto grande, p. ej. 100 en Otros]** «Ahora supero el límite: aparece "Exceso", el aviso, y la barra se queda al 100 % aunque el texto pueda decir más. La app avisa pero no bloquea el registro.» **[Elimina ese gasto]**
«Los ingresos no consumen presupuesto: el presupuesto solo mide gastos.»

## 4:10–5:10 · Reportes y cambio de mes
**[Reportes]** «Aquí cada categoría muestra monto y porcentaje con una barra. Alimentación, Transporte y Vivienda suman el total de gastos. Abajo comparo con el mes anterior: gastos de este mes, del mes pasado y la diferencia; negativa significa que gasté menos.»
**[Flecha ‹ mes anterior]** «El selector de mes afecta las cuatro secciones.» **[Flecha › dos veces al mes siguiente]** «El presupuesto del mes anterior no se reutiliza: cada año-mes guarda el suyo. En un mes sin gastos, Reportes muestra un estado vacío.»

## 5:10–6:10 · Persistencia y modo avión
**[Activa modo avión]** «Activo el modo avión para demostrar que no necesita red.» **[Crea un movimiento, edítalo]** «Puedo crear y editar normalmente.»
**[Abre recientes y CIERRA el proceso de la app; vuelve a abrirla]** «Acabo de cerrar completamente el proceso de la aplicación, no solo cambiar de pantalla. Al abrirla otra vez, siguen los movimientos, la categoría Mascotas y el presupuesto.» **[Muestra cada uno]**

## 6:10–7:10 · Código y arquitectura
**[VS Code: lib/]** «La app tiene cinco archivos. `domain.dart` contiene las reglas puras: la clase Movement, `parseCents`, que convierte texto a centavos enteros separando parte entera y decimal como texto, para evitar errores de coma flotante; y funciones como `inMonth`, `total` y `expensesByCategory`, que filtran por año y mes para no mezclar noviembres de años distintos.»
**[store.dart]** «`FinanceStore` es el repositorio: las pantallas nunca escriben directamente en Hive. Usa `add` para crear, que genera la clave; `put` con la misma clave para editar; `delete` para eliminar. También valida otra vez tipo, importe y categoría.»
**[main.dart]** «En `main` se inicia Hive y se abren dos cajas: `movements_v1`, con claves enteras y mapas de movimiento; y `settings_v1`, con la lista de categorías y los presupuestos con clave `budget:AAAA-MM`. Guardo mapas, así no necesito adaptadores.»
**[home.dart]** «Un `ListenableBuilder` escucha las dos cajas y reconstruye la pantalla cuando algo cambia. `setState` lo uso solo para estado temporal: pestaña, mes y filtros. Lo persistente vive en Hive. `movement_form.dart` es el formulario, que sirve para crear y editar.»
**[Terminal: `flutter test` y `flutter analyze`]** «Las pruebas automatizadas cubren los cálculos, el CRUD, reabrir Hive y un flujo de interfaz; todas pasan.» (Muestra el resultado real.)
**[GitHub]** «El repositorio tiene el historial de commits por etapas, README, capturas, pruebas manuales y la etiqueta v1.0.0.»

## 7:10–8:00 · Cierre
«Aprendí a separar reglas de negocio, almacenamiento e interfaz; a trabajar el dinero en centavos enteros; y la diferencia entre estado de interfaz y datos persistentes. Una limitación es que los datos viven solo en el dispositivo: no hay respaldo, sincronización ni cifrado, y las categorías no se pueden renombrar ni eliminar. Como mejora, agregaría exportación a CSV y respaldo. Gracias por ver el video.»

---
## Checklist final
- [ ] Mostré: validación, ingreso, gasto, búsqueda, filtros, edición, eliminación confirmada, presupuesto con exceso, reportes, cambio de mes, modo avión, cierre de proceso, código, pruebas y GitHub.
- [ ] Ruta completa: Inicio → Nuevo movimiento → Guardar → Historial → Editar → Presupuesto → Reportes.
- [ ] Duración 6–8 min · datos ficticios · enlace probado sin sesión · enlace añadido al README.
