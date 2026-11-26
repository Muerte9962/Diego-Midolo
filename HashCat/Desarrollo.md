# Diego-Midolo
Desafio de ciberseguridad
## Paso a Paso desafio 1
1. En la terminal de Kali, me desplacé hasta el directorio con `cd Desktop` y utilicé la herramienta `zip2john` mediante el comando `zip2john secreto.zip > hash.txt` para extraer el hash PKZIP del archivo comprimido protegido y guardarlo en un archivo de texto.
2. Verifiqué la ubicación del diccionario `rockyou` en `/usr/share/wordlists/` y, al encontrarse comprimido como `rockyou.txt.gz`, lo descomprimí ejecutando `sudo gzip -d /usr/share/wordlists/rockyou.txt.gz`.
3. Lancé un ataque de diccionario con John the Ripper usando `john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt` (dejando que la herramienta detectara automáticamente el tipo de hash) y visualicé la clave en texto claro con `john --show hash.txt`, recuperando la contraseña: `Panda123`.
## Paso a Paso desafio 2
1.Se inspecciono el contenido de `h2.txt` mediante `cat h2.txt`. Al observar el prefijo `$6$`, identifiqué que el hash corresponde al algoritmo SHA-512 crypt, cuyo código de modo en Hashcat es `-m 1800`.
2. Se instalo el paquete `pocl-opencl-icd` mediante `sudo apt update && sudo apt install -y pocl-opencl-icd` y verifiqué el reconocimiento del procesador con `hashcat -I`.
3. Traduje la política de contraseñas (1 mayúscula, 5 minúsculas y 2 dígitos) a la máscara `'?u?l?l?l?l?l?d?d'` y lancé un ataque de máscara sin diccionario (`-a 3`) ejecutando `hashcat -m 1800 -a 3 h2.txt '?u?l?l?l?l?l?d?d' --force`.
4. Sin embargo no se pudo terminar el proceso debido a un error de memoria del pc 'Device #1: Not enough allocatable device memory or free host memory for mapping.' y no se pudo recuperar la contraseña.

## Uso de IA
Se uso IA unicamente para conocer los comandos y paso a paso