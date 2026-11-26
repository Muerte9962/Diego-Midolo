# Diego-Midolo
Desafio de ciberseguridad
## Paso a Paso desafio 1
1. Ingresé en el panel Input la cadena interceptada `BA4DBTkhOyBxMB0hKnEkHS92MTZxMD8=`. Al observar el carácter de relleno `=` al final del texto, identifiqué que se encontraba codificada en Base64.
2. Arrastré la operación From Base64 al panel Recipe, obteniendo una secuencia de bytes no legibles que confirmaba la existencia de una segunda capa de cifrado.
3. Siguiendo la pista sobre operaciones lógicas y sabiendo que todas las respuestas comienzan con el formato estándar `FLAG{...}`, añadí la operación XOR Brute Force configurando `FLAG{` en el campo Crib (con longitud de clave de 1 byte), lo que permitió descubrir la clave hexadecimal `0x42` (equivalente al carácter ASCII `B`).
4. Finalmente, apliqué la operación XOR con la clave `42` en formato Hexadecimal (o `B` en UTF-8), recuperando en el panel Output la bandera exacta del desafío: `FLAG{cyb3r_ch3f_m4st3r}`.
## Paso a Paso desafio 2
1. Ingresé en el panel Input la cadena interceptada `SEpCS3ttMWkzbDNzM19xNGp2M3B9`.
2. Arrastré la operación From Base64 al panel Recipe, obteniendo en la salida el texto cifrado intermedio `HJBK{m1i3l3s3_q4jv3p}`.
3. Posteriormente, añadí la operación Vigenère Decode ingresando `CYBER` en el campo *Key*, lo que permitió descifrar el mensaje y obtener en el panel **Output** la bandera exacta del desafío: `FLAG{v1g3n3r3_m4st3r}`.
## Paso a Paso desafio 3
En la herramienta web **CyberChef**, ingresé en el panel **Input** la secuencia capturada `44516B4B416A416F50696B2F64425170667A78344E78517466795967646A6B34`. Al notar que estaba compuesta exclusivamente por caracteres del alfabeto hexadecimal (`0-9` y `A-F`), añadí la operación **From Hex**, obteniendo la cadena intermedia `DQkKAjAoPik/dBQpfzx4NxQtfyYgdjk4`.
2. Al identificar la estructura de caracteres propia de Base64 en la salida anterior, agregué como segunda capa la operación **From Base64**, lo que produjo una secuencia de bytes ilegibles que confirmaba una capa adicional de cifrado lógico.
3. Siguiendo la pista sobre romper una clave corta y utilizando el prefijo estándar `FLAG{` como texto conocido (*Crib*), apliqué **XOR Brute Force** configurando una longitud de clave de `2` bytes, logrando identificar la bandera final del desafío: `FLAG{mult1_l4y3r_h4ck3r}`.