# Reflexión individual (300–500 palabras)

# Reflexión individual

**1. Estado de interfaz y datos persistentes.**
En mi solución, el estado de interfaz es temporal: la pestaña activa, el mes seleccionado y los filtros de búsqueda, tipo y categoría. Se guarda con `setState` dentro de `HomePage` y se pierde al cerrar la aplicación. Los datos persistentes son los movimientos, las categorías y los presupuestos, que se guardan en Hive en las cajas `movements_v1` y `settings_v1`. Lo comprobé en la prueba M10: al cerrar el proceso y volver a abrir la app, los movimientos, la categoría Mascotas y el presupuesto seguían ahí, pero el mes y los filtros habían vuelto a sus valores iniciales.

**2. Prevención de errores en importes y duplicaciones.**
Para los importes, la función `parseCents` solo acepta números positivos con hasta dos decimales y devuelve el valor en centavos enteros, así evito los errores de aproximación de `double`. La validación ocurre en el formulario y otra vez en `FinanceStore.save`, por si algún dato llegara sin pasar por la pantalla. Para las duplicaciones al editar, el formulario conserva el `id` original y el repositorio usa `put` con esa misma clave en lugar de `add`, por lo que se actualiza el registro existente. Además, el botón Guardar se desactiva mientras se guarda, para evitar envíos repetidos. En M04 comprobé que al editar un gasto de $85.00 a $90.00 seguía existiendo un solo registro.

**3. Errores encontrados.**
La aplicación no me dio errores funcionales: los 14 casos manuales y las 6 pruebas automatizadas dieron el resultado esperado. Sí tuve dos problemas durante la preparación del entorno. El primero fue escribir mal el comando (`fluter --version`), lo que produjo «command not found»; lo reproduje al repetir el comando y lo corregí escribiendo `flutter --version`. El segundo fue que `flutter doctor` mostraba el Android toolchain en rojo por no tener el Android SDK. Instalé Android Studio, creé un emulador Pixel 8 y comprobé la corrección con `flutter doctor` y `flutter devices`, donde apareció el emulador.

**4. Respaldo o sincronización entre dispositivos.**
Ahora los datos viven solo en el dispositivo. Para permitir respaldo, primero agregaría una exportación a un archivo CSV o JSON. Para sincronizar entre dispositivos, cambiaría los identificadores numéricos autogenerados por identificadores únicos globales, guardaría la fecha de última modificación de cada registro y usaría un servicio externo con cuentas de usuario. También tendría que definir cómo resolver conflictos si el mismo movimiento se edita en dos dispositivos.
