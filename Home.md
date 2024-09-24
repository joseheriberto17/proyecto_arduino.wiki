Welcome to the proyecto_arduino wiki!

# Prueba de evaluacion_13521352

# Preparación del entorno con WSL de Windows

dependencias no instalados por defecto

```bash
sudo apt update
sudo apt install ethtool
sudo apt install net-tools

```

## Configure la interfaz de red local con una IP en la misma red de la IP 172.16.128.101/20

Determinar las funciones que reconoce la conexiones por cable ethernet

[Análisis de la información de la interfaz `eth#` (ip address):](https://www.notion.so/An-lisis-de-la-informaci-n-de-la-interfaz-eth-ip-address-91c85a2382fb470cb3fa80e2246ffe6a?pvs=21)

[Análisis de la información de la interfaz `eth#` (sudo ethtool eth0):](https://www.notion.so/An-lisis-de-la-informaci-n-de-la-interfaz-eth-sudo-ethtool-eth0-2c9c6a6023af41e99afe20a259fc7c2f?pvs=21)

Asignación temporal de direcciones IP

```bash
sudo ip addr add 172.16.128.101/20 dev eth0
```

Verificar si la IP asignada esta activa

```bash
ip link show eth0
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 00:15:5d:d0:41:35 brd ff:ff:ff:ff:ff:ff
```

habilitar e inhabilitar la red asignada 

```bash
sudo ip link set eth0 up
```

descargar en la red local

```bash
curl http://172.16.128.101:8081/peliculas.json -o peliculas.json

wget http://172.16.128.101:8081/peliculas.json -O peliculas.json
```

- Desglose del comando
    - `curl` es una herramienta de línea de comandos utilizada para transferir datos desde o hacia un servidor. Soporta varios protocolos, incluyendo HTTP, HTTPS, FTP, y más.
    1. **`http://172.16.128.101:8081/peliculas.json`**:
        - Esta es la **URL** desde la cual estás solicitando el archivo.
        - **`172.16.128.101`** es la dirección IP del servidor al que estás accediendo.
        - **`8081`** es el número de puerto en el que el servidor está escuchando. Los servidores web suelen usar el puerto 80 para HTTP y el puerto 443 para HTTPS, pero el puerto 8081 es un puerto alternativo que se puede utilizar para aplicaciones específicas.
        - **`/peliculas.json`** es la ruta al recurso que deseas descargar en el servidor. En este caso, se está solicitando un archivo llamado `peliculas.json`.
    2. **`o peliculas.json`**:
        - La opción `o` (o `-output`) se utiliza para especificar el nombre del archivo donde se guardará la respuesta del servidor.
        - **`peliculas.json`** es el nombre del archivo local donde se guardará el contenido descargado. Si el archivo ya existe, `curl` lo sobrescribirá sin preguntar.

## creación de importación del archivo película

manual

https://hub.docker.com/_/mongo

https://www.mongodb.com/docs/manual/reference/operator/query/

ejecucion de un contenedor en la direccion de interes y actual

```bash
docker run -d --name mongo-container -p 27017:27017 -v C:/Users/joseh/OneDrive/misDocumentos/trabajo_laboral/contenedores:/data mongo:latest
```

ejecucion de un comando dentro de contenedor para la importacion de archivo de interes

```bash
docker exec -i mongo-container mongoimport --db movies_db --collection peliculas --file /data/peliculas.json --jsonArray
```

### Ejecucion de mongosh dentro de contenedor

```bash
docker exec -it mongo-container mongosh
```

condicion: a cantidad de películas del género "comedy".

```bash
db.peliculas.countDocuments({ nominations: { $gte: 1 } })
```

condicion: La cantidad de películas con al menos una nominación a un premio.

```bash
db.peliculas.countDocuments({ genre: "comedy" })
```

condicion:  La cantidad de películas con más de un director.

```bash
 db.peliculas.countDocuments({ $expr: { $gt: [{ $size: "$directors" }, 1] } })
```

## consultas o filtros similares a
través del comando "jq" desde la CLI.

manual:

https://jqlang.github.io/jq/

```bash
docker exec -it mongo-container bash
cd data
```

condicion: a cantidad de películas del género "comedy".

```bash
jq '[.[] | select(.genre | index("comedy"))] | length' peliculas.json
```

condicion:  La cantidad de películas con más de un director.

```bash
 jq '[.[] | select(.directors | length > 1)] | length' peliculas.json
```

- **`jq`**: Herramienta para procesar JSON.
- **`[.[]`**: Itera sobre cada película en el archivo `peliculas.json`.
- **`select(.directors | length > 1)`**: Filtra las películas que tienen más de un director.
- **`| length`**: Cuenta cuántas películas cumplen la condición anterior.

condicion:. La cantidad de películas con al menos una nominación a un premio.

```bash
jq '[.[] | select(.nominations >= 1)] | length' peliculas.json
```

- **`[.[] | select(condition)]`**: Crea un array de los elementos que cumplen la condición dada.
- **`| length`**: Cuenta cuántos elementos hay en el array resultante.
- **`index("comedy")`**: Busca si el género "comedy" está en la lista de géneros.

## Enviar un serial con un scripts

permisos para que Python pueda ejecutar un comando

```jsx
chmod +x script
```

permisos para usar un puerto usb

```bash
sudo usermod -aG dialout tu_usuario
```

verificar si esta en el grupo

```bash
ls -l /dev/ttyACM0  # Cambia ttyACM0 por tu dispositivo correspondiente
```

codigo para el envio de datos por python

```bash
import serial
import time

# Configura el puerto serie
port = 'COM3'  # Cambia esto si tu dispositivo está en otro puerto
baud_rate = 115200       # Ajusta la tasa de baudios según tu dispositivo

with serial.Serial(port, baud_rate, timeout=5) as ser:
    time.sleep(4)  # Espera que se establezca la conexión

    valor_hex = 0x21
    bytes_escritos = ser.write(valor_hex.to_bytes(1, 'big'))  # Convertir a bytes

    # Lee la respuesta
    response = ser.read(100)
    data = response.decode('utf-8').strip()
    print(data)
```