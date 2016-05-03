# Acceso al servidor
Se tiene que contar con lo siguiente para acceder al servidor:

* Certificado pem (ver [card Web Server](https://trello.com/c/eAasH3RB/106-i-web-server)).
* Saber la dirección del servidor (54.201.89.242).
* Saber el username que tienen en Slack.

## Pasos para acceder al servidor.
a. Desde la [card Web Server](https://trello.com/c/eAasH3RB/106-i-web-server) localiza la llave que tiene tu nombre.

**Usuarios Windows**: Se recomienda guardar la llave en su directorio de usuario en un subdirectorio llamado .ssh (ejemplo *C:\user\{nombredeusuario}\.ssh\miKey.pem*).

**Usuarios Mac/Linux**: Se recomienda guardar la llave en el subdirectorio .ssh del directorio home. (ejemplo. *~/.ssh/miKey.pem*).

**Nota**: Si no recuerdas donde guardaste tu llave privada SSH (el archivo que tienes que descargar), no podrás conectarte al servidor web.

Los pasos siguientes varian un poco dependiendo el sistema operativo, por lo que haré un step by step divido en dos partes. 

## Mac/Linux
Tu computadora Mac o Linux generalmente incluye un cliente SSH por default. Puedes verificar si cuentes con el cliente escribiendo ssh en la línea de comandos. Si tu computadora no reconoce el comando, el proyecto OpenSSH provee una implementación gratis de una suite completa de herramientas de SSH que puedes descargar. 

b. **Usuarios Mac**: Abre la terminal presionando **Command + Espacio** y escribiendo **terminal** en la ventana de búsqueda. Seguidamente presiona **enter** para abrir la Terminal.

**Usuarios Linux**: Abre la terminal.


![Abrir terminal](https://d0.awsstatic.com/Getting%20Started/s3/s3-from-the-cli/Getting-Started-CLI-OSX1.png)

c. Usa el comando **chmod** para asegurarte que tu archivo de llave privada no puede ser visto públicamente ingresando el siguiente comando: **chmod 400 ~/.ssh/millaveprivada.pem** para restringir permisos a tu llava SSH privada.
Nota: No necesitas hacer esto cada vez que te conectes al sevidor, solo necesitas hacerlo una vez por cada llave SSH que tengas.


![Mover llave](https://d0.awsstatic.com/Getting%20Started/vm/Getting-Started-VM3.png)

d. Usa SSH para conectarte al servidor. En este caso el usuario es ec2-user, la llave SSH esta en el directorio donde se indicó en el paso 1 y la dirección IP es la que sale al inicio de este tutorial. El formato del comando para ingresar es *ssh -i {path completo al archivo .pem} nombredeusuario@{dirección IP}*.

**Usuarios Mac/Linux**: Ingresa **ssh -i ~/.ssh/miKey.pem usuario@{IP_Address}** (ex. *ssh -i ~/.ssh/MyKeyPair.pem ec2-user@52.27.212.125*)

Después de ingresar el comando, verás una respuesta similar a la siguiente:

*The authenticity of host 'ec2-198-51-100-1.compute-1.amazonaws.com (10.254.142.33)' can't be established. RSA key fingerprint is 1f:51:ae:28:df:63:e9:d8:cf:38:5d:87:2d:7b:b8:ca:9f:f5:b1:6f. Are you sure you want to continue connecting (yes/no)?*

Escribe **yes** y presiona **enter**.


![Acceso SSH](https://d0.awsstatic.com/Getting%20Started/vm/Getting-Started-VM4.png)

Verás una respuesta similar a la siguiente:

*Warning: Permanently added 'ec2-198-51-100-1.compute-1.amazonaws.com' (RSA) to the list of known hosts.*

Deberías entonces ver la pantalla de bienvenida al servidor y ahora estas conectado completamente al servidor en la nube.


![Conexión exitosa](https://d0.awsstatic.com/Getting%20Started/vm/Getting-Started-VM7.png)

## Windows

b. En caso de no tenerlo, descarga Git. Corre el instalador aceptando las opciones preestablecidas (esto instalará Git Bash como parte de Git).

![Descarga Git Bash](https://d0.awsstatic.com/Getting%20Started/vm/Getting-Started-VM1.png)


c. **Click derecho en tu escritorio (no sobre un ícono o archivo) y selecciona **Git Bash Here** para abrir el prompt de Git Bash.

![Git Bash Here](https://d0.awsstatic.com/Getting%20Started/vm/Getting-Started-VM2.png)


d. Usa SSH para conectarte al servidor. En este caso el usuario es ec2-user, la llave SSH esta en el directorio donde se indicó en el paso 1 y la dirección IP es la que sale al inicio de este tutorial. El formato del comando para ingresar es *ssh -i {path completo al archivo .pem} nombredeusuario@{dirección IP}*.

**Usuarios Windows**: Ingresa **ssh -i 'c:\Users\yourusername\.ssh\MyKeyPair.pem' ec2-user@{IP_Address}** (ejemplo *ssh -i 'c:\Users\adamglic\.ssh\miKey.pem' usuario1@52.27.212.125*)

Después de ingresar el comando, verás una respuesta similar a la siguiente:

*The authenticity of host 'ec2-198-51-100-1.compute-1.amazonaws.com (10.254.142.33)' can't be established. RSA key fingerprint is 1f:51:ae:28:df:63:e9:d8:cf:38:5d:87:2d:7b:b8:ca:9f:f5:b1:6f. Are you sure you want to continue connecting (yes/no)?*

Escribe **yes** y presiona **enter**.


![Acceso SSH](https://d0.awsstatic.com/Getting%20Started/vm/Getting-Started-VM4.png)

Verás una respuesta similar a la siguiente:

*Warning: Permanently added 'ec2-198-51-100-1.compute-1.amazonaws.com' (RSA) to the list of known hosts.*

Deberías entonces ver la pantalla de bienvenida al servidor y ahora estas conectado completamente al servidor en la nube.


![Conexión exitosa](https://d0.awsstatic.com/Getting%20Started/vm/Getting-Started-VM7.png)

**Nota**: La contraseña por default para uso administrativo es **swdp2016**.

## Recursos
[Cursos de Bash](http://www.genbeta.com/herramientas/nueve-webs-y-canales-de-youtube-para-aprender-a-utilizar-y-programar-scripts-en-bash)