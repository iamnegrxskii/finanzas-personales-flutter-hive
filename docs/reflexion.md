# Reflexión individual (300–500 palabras)

> BORRADOR-GUÍA: reescribe cada punto con tu propia experiencia. Esta reflexión es personal y debe describir un error REAL que tú encontraste.

**1. Estado de interfaz vs. datos persistentes.** En mi solución, el mes seleccionado, la pestaña y los filtros viven en `setState` dentro de `HomePage`; vuelven a sus valores iniciales al cerrar la app. Los movimientos, categorías y presupuestos viven en Hive (`movements_v1`, `settings_v1`) y sobreviven al reinicio. _(Amplía con un ejemplo que hayas visto.)_

**2. Prevención de errores en importes y duplicaciones.** _(Explica `parseCents`, centavos enteros, doble validación en formulario y repositorio, `put` con el mismo id al editar en vez de `add`, botón desactivado mientras guarda.)_

**3. Un error que encontré.** _(Describe qué falló, cómo lo reprodujiste, qué cambiaste y cómo comprobaste la corrección.)_

**4. Respaldo o sincronización.** _(Ej.: exportar a JSON/CSV, identificadores globales en lugar de claves autoincrementales, marca de tiempo de modificación, resolución de conflictos, backend con autenticación.)_
