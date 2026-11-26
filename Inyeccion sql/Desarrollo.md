# Diego-Midolo
Desafio de ciberseguridad
## Paso a Paso
1. En Kali, verifiqué que estuvieran instalados `python3` y `netcat-openbsd`, me desplacé hasta el directorio que contenía el archivo `servidor_ctf.py` comprobándolo con `ls`, e inicié el servicio local en una primera terminal ejecutando `python3 servidor_ctf.py --modo reto` (manteniendo esa ventana abierta y respetando la regla de no revisar el código fuente).
2. En una segunda terminal, utilicé Netcat en modo de escaneo (`-z`) sobre la dirección local `127.0.0.1` en el rango de puertos TCP permitido (`4644-4648`) mediante el comando `nc -nvz -w 1 127.0.0.1 4644-4648`, identificando que el servicio escuchaba en el puerto `4646`.
3. usando el comando `nc -n -w 15 127.0.0.1 4646`, recibiendo la respuesta del servidor: `Archivo CTF local. Escribe AYUDA para comenzar.`.
4. Dentro de la sesión TCP (reconectando cuando expiraba el tiempo de espera de 15 segundos por inactividad), envié el comando `AYUDA` en mayúsculas para listar las opciones disponibles (`AYUDA, INFO, LEER <nombre>, SALIR`). Como `LEER` sin argumentos arrojó error, consulté primero `INFO`, descubriendo que el recurso disponible en el sistema era `registro.txt`.
5. Finalmente, envié la instrucción `LEER registro.txt` a través de Netcat, obteniendo la bandera exacta del desafío: `FLAG{consulta_el_servicio_2026}`, y cerré el servidor en la primera terminal presionando `Ctrl+C`.
