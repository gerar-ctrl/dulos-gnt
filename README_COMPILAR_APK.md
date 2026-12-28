# Cómo obtener tu APK gratis con GitHub Actions

Este proyecto incluye el código Android (Kotlin + WebView), el lector offline, el corpus del Nuevo Testamento, el ícono y la automatización de GitHub Actions. La aplicación contiene los 27 libros y 260 capítulos.

## Corpus y derechos

- El texto griego y el análisis morfológico provienen de MorphGNT, edición SBLGNT v6.12: <https://github.com/morphgnt/sblgnt>. El proyecto indica que el texto SBLGNT está sujeto a sus condiciones de uso y que los análisis y lemas se distribuyen bajo CC BY-SA 3.0.
- La traducción es Santa Biblia Reina Valera Gómez, © 2004, 2010, 2023 Dr. Humberto Gómez Caballero. eBible permite reproducirla para distribución gratuita si el texto no se modifica: <https://ebible.org/details.php?id=spaRVG>.
- La APK se entrega para uso y distribución gratuita no comercial. Las diferencias de numeración entre ediciones se conservan y se señalan en la lectura.
- `app/corpus/nt_corpus.json` es la copia de datos legible para auditoría; `app/src/main/assets/nt_corpus.js` es el recurso offline cargado por la app. No se requieren fuentes descargadas ni conexión para leer.

El APK local actualizado queda en `NTGriegoInterlineal-NT-completo.apk` después de ejecutar la compilación indicada abajo.

## Pasos (2 minutos, sin instalar nada en tu PC)

1. Descomprimí este archivo `.zip` en una carpeta de tu PC.
2. Entrá a [github.com](https://github.com) y creá un **repositorio nuevo** (puede ser privado o público, por ejemplo `nt-griego-interlineal`).
3. Subí todos los archivos y carpetas de adentro (incluyendo la carpeta `.github`).
4. En el repositorio, entrá a la pestaña **Actions**.
5. Si no arranca solo, hacé clic en **Compilar APK Android** → **Run workflow**.
6. Esperá unos 2 minutos hasta que aparezca el tilde verde ✅.
7. Hacé clic en la ejecución y descargá el archivo **NTGriegoInterlineal-APK** (adentro viene `app-debug.apk`).
8. Pasalo a tu celular Android e instalalo.

*Nota:* Al tocar "Copiar y abrir Google Traductor" dentro de la app, se abre Google Traductor fuera del WebView y al presionar Atrás en Android volvés directo al pasaje donde estabas.

**Diseñado por Gerardo Velázquez 2026**
