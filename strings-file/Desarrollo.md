# Diego-Midolo
Desafio de ciberseguridad
## Paso a Paso
## Paso a Paso
1. En la terminal de Kali me desplacé hasta el directorio donde se encontraba almacenado el archivo `evidence.bin` utilizando el comando `cd`, respetando la regla principal del desafío de no ejecutar el archivo en ningún momento para realizar únicamente análisis estático.
2. Dado que la pista advertía que la extensión `.bin` podía ser engañosa, ejecuté el comando `file evidence.bin` para inspeccionar su firma interna (*magic bytes*). El resultado confirmó que el archivo correspondía realmente a un ejecutable binario de Linux en formato ELF, revelando la primera flag de la Fase 1: `FLAG{ELF_DESCUBIERTO}`.
3. Sin ejecutar el binario, utilicé el comando `strings evidence.bin` (junto con filtrado mediante `grep`) para extraer las secuencias de texto legible almacenadas dentro del ejecutable compilado.
4. Al revisar las cadenas extraídas en texto claro de la Fase 2, encontré la segunda flag oculta dentro del archivo: `FLAG_FINAL=FLAG{STRINGS_ENCONTRO_LA_EVIDENCIA}`.

## Uso de IA
Se uso IA unicamente para conocer los comandos