# Diego-Midolo
Desafio de ciberseguridad
## Paso a Paso
1. Se inicio el archivo dado "Codigo_levantar_http_local.py" en host local para simular trafico
2. Se inicio Wireshark y se comenzo a capturar paquetes, al simular poner contrasena y usuario en la pagina levantada por el archivo .py
3. se aplico un filtro `http.request.method == "POST"` para aislar específicamente la petición de envío del formulario.
4. Selecciono el paquete filtrado e identifiqué la IP de origen y la IP de destino. ademas al hacer clic derecho sobre el paquete POST t seleccionar Follow > HTTP Stream relevo las credenciales de texto plano que viajaron por la red.

## Complicaciones
* Había demasiado ruido de tráfico de fondo muchas lineas de codigos que al no filtar seria muy complicado encontrar el paquete.
* se aplicaron filtro anteriores los cuales en este caso no sirvieron

## Uso de Ia
* Se utilizo para conseguir el filtro necesario.