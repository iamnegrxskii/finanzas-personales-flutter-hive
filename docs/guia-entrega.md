# Guía de entrega (pasos que solo tú puedes hacer)

## 1. Generar plataformas (este ZIP no incluye android/ ni ios/)
Desde la carpeta descomprimida:
```bash
flutter create --platforms=android,ios .
flutter pub get      # genera pubspec.lock (¡no lo borres ni lo ignores!)
```
`flutter create .` no sobrescribe lib/, test/ ni pubspec.yaml existentes, pero verifica con `git status` y, si cambió algo, restaura tus versiones. Si generó `test/widget_test.dart` del contador, reemplázalo por el de este proyecto.

## 2. Verificar
```bash
dart format lib test
flutter analyze
flutter test
flutter run
```
Pega los resultados reales en el README y `docs/entorno.md`.

## 3. Historial de Git con avances REALES
Haz un commit al terminar cada etapa (no fabriques commits retrospectivos):
1. `Configura proyecto Flutter y dependencias Hive`
2. `Implementa modelo y cálculos en centavos`
3. `Agrega repositorio Hive y persistencia local`
4. `Construye formulario y navegación principal`
5. `Completa historial filtros y categorías`
6. `Agrega presupuesto mensual y reportes por categoría`
7. `Verifica cálculos persistencia y flujo de movimientos`
8. `Documenta versión final y evidencias`

## 4. Pruebas manuales y capturas
Completa `docs/pruebas-manuales.md` (M01–M14) y guarda en `docs/capturas/`: inicio.png, formulario.png, filtros.png, presupuesto.png, reportes.png.

## 5. GitHub
```bash
git branch -M main
git remote add origin https://github.com/TU_USUARIO/finanzas-personales-flutter-hive.git
git push -u origin main
```
Tras grabar el video, añade su enlace al README, haz commit y push, y luego:
```bash
git tag -a v1.0.0 -m "Entrega del proyecto"
git push origin v1.0.0
```
Clona en otra carpeta y ejecuta `flutter pub get`, `flutter analyze`, `flutter test`, `flutter run`.

## 6. Entrega en la plataforma
Nombre · Curso y sección · Repositorio · Etiqueta v1.0.0 · Video · Plataforma y dispositivo probados.
