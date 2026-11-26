# Diego-Midolo
Desafio de ciberseguridad
## Paso a Paso
1. Tras levantar el entorno local en Docker (`sh levantar.sh`) y verificar el objetivo en `http://localhost:8080`, realicé el reconocimiento inicial consultando `robots.txt` mediante `curl -s http://localhost:8080/robots.txt`, donde identifiqué el directorio restringido `/personal/`, y lancé una enumeración de rutas en la raíz con `gobuster dir -u http://localhost:8080 -w /usr/share/wordlists/dirb/common.txt -x txt,html,php,bak,old,zip,js`, descubriendo los directorios `/archive/`, `/css/`, `/personal/` y las páginas `403.html` y `404.html`.
2. Al inspeccionar el código fuente de `403.html` con `curl -s http://localhost:8080/403.html`, encontré una nota del operador K.V. indicando que los directorios no listan su contenido pero permiten acceder a archivos exactos, junto con el primer fragmento de la bandera (`fragmento 1/3`): `n4d4`.
3. Ejecuté un segundo escaneo con Gobuster sobre `/archive/` buscando extensiones de respaldo (`gobuster dir -u http://localhost:8080/archive/ -w /usr/share/wordlists/dirb/common.txt -x txt,html,bak,old,zip,json,log -t 20`), localizando el archivo `config.bak`. Al leerlo con `curl` y decodificar con `base64 -d` el campo `nota_operador`, obtuve el segundo fragmento (`fragmento 2/3: 3st4`) y la pista de que el sistema de control en `/core/` solo responde al agente `SENTINEL/2.1`.
4. Enumeré `/core/` enviando la cabecera personalizada en Gobuster (`gobuster dir -u http://localhost:8080/core/ -a "SENTINEL/2.1" -w /usr/share/wordlists/dirb/common.txt -x txt,html,php,bak,old,json,log -t 10`), detectando la ruta `/core/console/`. Finalmente, consulté `curl -i -s -A "SENTINEL/2.1" http://localhost:8080/core/console/`, recuperando el tercer fragmento (`fragmento 3/3`): `0cult0`.
5. Al unir los tres fragmentos descubiertos según la estructura solicitada, obtuve la bandera final: `FLAG{n4d4_3st4_0cult0}`.

## Uso de IA
Se uso IA unicamente para los pasos a pasos y comandos