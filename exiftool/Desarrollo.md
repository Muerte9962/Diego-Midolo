# Diego-Midolo
Desafio de ciberseguridad
## Paso a Paso
1. Se movio la imagen sobre el archivo .exe del exiftool y verifiqué el campo `Create Date`. El resultado fue `2026:10:06 14:39:10-03:00`, lo cual confirma que la fecha y hora indicadas en el nombre del archivo corresponden exactamente a la metadata EXIF, incluyendo el offset de la zona horaria.
2. En la salida de ExifTool identifiqué los siguientes datos de captura:
   * **Marca:** Samsung
   * **Modelo:** SM-S918B
   * **Lente:** Samsung Galaxy S23 Ultra Rear Main Camera
   * **Distancia Focal (Focal Length In 35mm Format):** 23 mm
   * **Distancia Focal Equivalente (Focal Length 35mm Equiv):** 6.3 mm (35 mm equivalent: 23.0 mm)
   * **Apertura (F Number):** 1.7
   * **ISO:** 64
   * **Tiempo de Exposición (Shutter Speed):** 1/500
3. Comprobé que la imagen no fue despojada de metadatos ademas encontré las coordenadas en el campo `GPS Position`: `29 deg 54' 9.72" S, 71 deg 15' 7.20" W`. Al convertirlas a formato decimal obtuve: `-29.9027, -71.2520` (Plaza de armas).
4. Al revisar los metadatos se descubrio que el archivo fue alterado; el campo `Software` indica que pasó por `Adobe Photoshop 25.0 (Windows)`. Además, en el campo `User Comment` encontré la flag oculta: `FLAG{reemplaza_con_tu_flag}`.

## Uso de IA
Se uso IA unicamente para convertir las coordenadas GPS.