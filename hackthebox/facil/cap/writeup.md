# Cap — HackTheBox

<img src="../../../img/writeups/hackthebox-facil-cap.svg" width="100%" alt="Cap">

**Dificultad:** Fácil | **SO:** Linux (Ubuntu 20.04) | **Fecha:** 26/12/2026 | **Autor:** krinoxx | **Plataforma:** [Cap (HackTheBox)](https://app.hackthebox.com/machines/Cap)

Máquina fácil de HackTheBox centrada en un fallo clásico de control de acceso (**IDOR**) en una aplicación web de monitorización de red hecha con Flask/Gunicorn. El panel permite a cualquier usuario autenticado capturar y descargar tráfico de red propio, pero no comprueba que el identificador de la captura pedida pertenezca al usuario que la solicita: pidiendo la captura `0` se obtiene la primerísima captura hecha en la máquina, realizada por un administrador, que contiene en texto claro una sesión FTP con las credenciales del usuario `nathan`. Con esas credenciales se entra por SSH y se obtiene la flag de usuario. La escalada a root se apoya en una capability de Linux (`cap_setuid`) mal asignada al binario `python3.8`, que permite invocar `setuid(0)` y obtener una shell como root directamente, sin necesidad de ningún exploit de kernel.

## Índice
- [Reconocimiento](#reconocimiento)
- [Enumeración web](#enumeración-web)
- [Acceso inicial](#acceso-inicial)
- [Escalada de privilegios](#escalada-de-privilegios)
- [Lecciones aprendidas](#lecciones-aprendidas)
  - [Desde el punto de vista del atacante](#desde-el-punto-de-vista-del-atacante)
  - [Desde el punto de vista del defensor](#desde-el-punto-de-vista-del-defensor)

---

## Reconocimiento

Se lanza un escaneo rápido de todos los puertos TCP con Nmap, sin resolución de DNS y con descubrimiento de host desactivado (`-Pn`), guardando la lista de puertos abiertos en `allPorts`.

#### Captura 01 — nmap -p- --open contra todos los puertos TCP

<img src="capturas/01-nmap.png" width="100%">

Aparecen abiertos los puertos 21 (FTP), 22 (SSH) y 80 (HTTP). Con ellos ya localizados se lanza un escaneo de versiones y scripts por defecto (`-sCV`) dirigido solo a esos tres puertos.

#### Captura 02 — nmap -sCV dirigido a los puertos 21, 22 y 80

<img src="capturas/02-nmap-scv.png" width="100%">

El resultado confirma **vsftpd 3.0.3** en el FTP, **OpenSSH 8.2p1** (Ubuntu) en el SSH y un servidor **Gunicorn** en el puerto 80 con el título "Security Dashboard", lo que indica una aplicación web Python (probablemente Flask) detrás.

Antes de seguir con la web se comprueba si esa versión concreta de vsftpd tiene algún exploit conocido.

#### Captura 03 — searchsploit buscando exploits de vsftpd 3.0.3

<img src="capturas/03-searchsploit.png" width="100%">

El único resultado es una denegación de servicio remota, sin utilidad para conseguir acceso, así que se descarta esa vía y se pasa a enumerar el servicio web.

## Enumeración web

Al entrar al puerto 80 aparece un **Security Dashboard** ya autenticado como el usuario `Nathan`, con un menú lateral que incluye "Dashboard", "Security Snapshot (5 Second PCAP + Analysis)", "IP Config" y "Network Status": la aplicación permite capturar tráfico de red de la propia máquina durante 5 segundos y luego analizarlo.

#### Captura 04 — Security Dashboard con el menú de Nathan (Security Snapshot, IP Config, Network Status)

<img src="capturas/04-dashboard.png" width="100%">

La sección de "Security Snapshot" hace referencia a capturas de tráfico almacenadas con un identificador numérico, accesibles en rutas como `/data/<id>`. Al probar directamente con el índice `0` (en vez de una captura propia, que tendría un número más alto) la aplicación no comprueba que esa captura pertenezca al usuario actual y la sirve igualmente: es un **IDOR** (Insecure Direct Object Reference) clásico, ya que al ser la máquina recién desplegada, la captura `0` es la primera que se hizo nunca en el sistema, generada por un administrador.

#### Captura 05 — http://10.129.178.14/data/0 mostrando los datos de la primera captura con opción de descarga

<img src="capturas/05-data0.png" width="100%">

Se descarga esa captura (`0.pcap`) para analizarla con Wireshark.

## Acceso inicial

Al abrir `0.pcap` en Wireshark y filtrar por `ftp` aparece una sesión FTP completa: un login con usuario y la típica negociación de modo pasivo/activo.

#### Captura 06 — Wireshark con el filtro `ftp` sobre 0.pcap, mostrando el login FTP

<img src="capturas/06-wireshark.png" width="100%">

Siguiendo el stream TCP completo (`Follow TCP Stream`) se ve la sesión en claro, ya que FTP no cifra las credenciales:

```
USER nathan
331 Please specify the password.
PASS Buck3tH4TF0RM3!
230 Login successful.
```

#### Captura 07 — Follow TCP Stream del puerto FTP con las credenciales `nathan` / `Buck3tH4TF0RM3!` en texto claro

<img src="capturas/07-ftp-stream.png" width="100%">

Con esas credenciales se inicia sesión por FTP para confirmar el acceso y listar el contenido del home.

#### Captura 08 — ftp 10.129.178.14 con login como nathan usando la contraseña obtenida del pcap

<img src="capturas/08-ftp-login.png" width="100%">

Un listado `ls -la` muestra el contenido típico del home de un usuario Linux, con un fichero `user.txt` que se descarga con `get`.

#### Captura 09 — ls -la por FTP y descarga de user.txt

<img src="capturas/09-ftp-ls.png" width="100%">

Como las mismas credenciales suelen reutilizarse para el acceso remoto por shell, se prueban directamente contra SSH.

#### Captura 10 — ssh nathan@10.129.178.14 con la contraseña del FTP, entrando a una shell Ubuntu 20.04

<img src="capturas/10-ssh.png" width="100%">

El login funciona. Ya en la shell se confirma la flag de usuario y se comprueba si `nathan` tiene algún privilegio de `sudo` configurado, sin resultado.

#### Captura 11 — cat user.txt y sudo -l mostrando que nathan no puede ejecutar nada con sudo

<img src="capturas/11-user-sudo.png" width="100%">

## Escalada de privilegios

Descartado el vector de `sudo`, se buscan binarios con **capabilities** de Linux asignadas (permisos de root granulares que se pueden dar a un ejecutable sin necesidad de `setuid` completo).

#### Captura 12 — getcap -r / mostrando las capabilities de los binarios del sistema

<img src="capturas/12-getcap.png" width="100%">

Entre los resultados destaca:

```
/usr/bin/python3.8 = cap_setuid,cap_net_bind_service+eip
```

El intérprete de Python tiene asignada la capability `cap_setuid`, que le permite invocar la syscall `setuid()` y cambiar su propio UID efectivo, incluido el de root. Se consulta GTFOBins para confirmar el payload exacto de abuso de esta capability sobre `python`.

#### Captura 13 — gtfobins.org/gtfobins/python mostrando el payload de escalada vía capability `cap_setuid`

<img src="capturas/13-gtfobins.png" width="100%">

Se ejecuta el payload indicado, que llama a `os.setuid(0)` antes de lanzar una shell, heredando así el UID 0 en el proceso resultante.

#### Captura 14 — python3 -c 'import os; os.setuid(0); os.execl("/bin/sh", "sh")' dando una shell como root y la flag root.txt

<img src="capturas/14-root.png" width="100%">

El `whoami` confirma `root`, y en `/root` se encuentra y se lee `root.txt`, completando la máquina.

## Lecciones aprendidas

### Desde el punto de vista del atacante

- Un escaneo de versiones bien dirigido (`-sCV` solo sobre los puertos abiertos) basta para identificar de un vistazo tanto la pila tecnológica web (Gunicorn/Python) como los servicios auxiliares (FTP, SSH) que luego resultan clave.
- Cuando una aplicación expone recursos propios de un usuario mediante un identificador numérico secuencial en la URL (`/data/<id>`), siempre merece la pena probar índices bajos o ajenos: es la firma de un IDOR, y aquí llevó directamente a datos de otro usuario (en este caso, de un administrador).
- Las capturas de tráfico de red (pcap) son una mina de credenciales cuando incluyen protocolos sin cifrar como FTP, Telnet o HTTP; analizarlas con Wireshark y revisar los streams TCP completos es un paso casi obligado si se consigue descargar una.
- Las credenciales obtenidas por un servicio (FTP) a menudo son válidas también para otros (SSH) por la reutilización de contraseñas entre usuarios.
- `getcap -r /` es el equivalente a `sudo -l`/SUID para capabilities de Linux: conviene lanzarlo siempre en la fase de escalada, y contrastar cualquier binario con capability inesperada contra GTFOBins.

### Desde el punto de vista del defensor

- Nunca confiar en el control de acceso solo a nivel de interfaz (ocultar enlaces a capturas ajenas); todo endpoint que reciba un identificador de recurso debe verificar en el backend que ese recurso pertenece al usuario autenticado antes de servirlo.
- Usar identificadores no predecibles (UUID) en vez de contadores secuenciales para recursos sensibles reduce el impacto de un fallo de autorización, aunque no lo sustituye.
- No usar FTP en texto claro para transferir nada que incluya credenciales o datos sensibles; usar SFTP/FTPS, y en general evitar que las credenciales de servicio viajen sin cifrar por la red.
- No reutilizar la misma contraseña entre distintos servicios (FTP y SSH) para el mismo usuario; así, aunque se filtre una, el resto de accesos quedan protegidos.
- Auditar periódicamente qué binarios tienen capabilities asignadas (`getcap -r /`) y retirar cualquiera que no sea estrictamente necesaria; dar `cap_setuid` a un intérprete de propósito general como `python3` equivale en la práctica a darle acceso completo de root al usuario que pueda ejecutarlo.

---

*Writeup educativo en entorno controlado.*
