# IMF: 1 — VulnHub

<img src="../../img/writeups/vulnhub-imf.svg" width="100%" alt="IMF: 1">

**Dificultad:** Beginner/Moderate | **SO:** Linux | **Fecha:** 27/11/2026 | **Autor:** krinoxx | **Plataforma:** [VulnHub (Geckom)](https://www.vulnhub.com/entry/imf-1,162/)

## Índice
- [Reconocimiento](#reconocimiento)
- [Enumeración web](#enumeración-web)
- [Acceso inicial](#acceso-inicial)
- [Escalada de privilegios](#escalada-de-privilegios)
- [Lecciones aprendidas](#lecciones-aprendidas)

## Reconocimiento

Lo primero fue descubrir el host objetivo en la red local con `arp-scan`, identificando la máquina IMF en `192.168.1.79`.

<img src="capturas/01.png" width="100%">

#### Captura 01 — Descubrimiento del host con arp-scan

Con el host localizado, se lanzó un escaneo de puertos y servicios con `nmap`, que reveló un único puerto abierto: el 80/tcp, sirviendo Apache httpd 2.4.18 sobre Ubuntu, con el título de página "IMF Homepage".

<img src="capturas/02.png" width="100%">

#### Captura 02 — Escaneo de puertos y servicios con nmap

## Enumeración web

Revisando el código fuente de `contact.php` aparecieron varias referencias a scripts `.js` con nombres que no eran rutas normales, sino cadenas en base64.

<img src="capturas/03.png" width="100%">

#### Captura 03 — Código fuente de contact.php con nombres de script ofuscados

Extrayendo esos nombres desde `index.php` con `curl` y encadenando la decodificación en base64 se obtuvo la primera flag del recorrido:

<img src="capturas/04.png" width="100%">

#### Captura 04 — Extracción y decodificación de los nombres de script → **flag2**

El contenido de `flag2` era a su vez una cadena en base64 que, al decodificarla, reveló el nombre de un directorio administrativo oculto: `imfadministrator`.

<img src="capturas/05.png" width="100%">

#### Captura 05 — Decodificación en base64 → directorio /imfadministrator/

## Acceso inicial

Al navegar a `/imfadministrator/` apareció un formulario de login, con el usuario `rmichaels` ya precargado.

<img src="capturas/06.png" width="100%">

#### Captura 06 — Formulario de login en /imfadministrator/

Se probaron varios payloads de inyección SQL sobre el campo de usuario, sin éxito directo (el formulario seguía devolviendo errores de usuario/contraseña inválidos), lo que llevó a buscar otra vía de bypass.

<img src="capturas/07.png" width="100%">

#### Captura 07 — Intento de inyección SQL en el login (sin éxito)

Interceptando la petición con Burp Suite se consiguió saltar la verificación de la contraseña enviando el parámetro `pass` como array (`pass[]=test`), un fallo clásico de comparación de tipos en PHP.

<img src="capturas/08.png" width="100%">

#### Captura 08 — Bypass de autenticación con Burp Suite (array en el parámetro pass)

El bypass funcionó, concediendo acceso como `rmichaels` y revelando **flag3**.

<img src="capturas/09.png" width="100%">

#### Captura 09 — Acceso concedido → **flag3**

Ya autenticado, se probó el parámetro `pagename` del CMS (`cms.php?pagename=`) con un wrapper `php://filter`, confirmando que era un punto de entrada interesante para seguir investigando.

<img src="capturas/10.png" width="100%">

#### Captura 10 — Prueba de LFI con php://filter sobre el parámetro pagename

Probando una condición booleana sobre ese mismo parámetro (`pagename=home' or '1'='1`) se confirmó que era vulnerable a inyección SQL ciega (booleana): la página responde distinto según si la condición es verdadera o falsa.

<img src="capturas/11.png" width="100%">

#### Captura 11 — Confirmación de inyección SQL ciega booleana en pagename

Para agilizar la extracción de datos se automatizó el proceso con un script en Python que, carácter a carácter, comprueba si la respuesta del servidor cambia según la condición inyectada. Primero se extrajo el nombre de la base de datos:

<img src="capturas/12.png" width="100%">

#### Captura 12 — Script en Python para extraer database() carácter a carácter

<img src="capturas/13.png" width="100%">

#### Captura 13 — Nombre de la base de datos extraído: admin

Escalando la misma técnica a `information_schema`, se extrajeron las columnas de la tabla `pages`:

<img src="capturas/14.png" width="100%">

#### Captura 14 — Script extendido para extraer las columnas de la tabla pages

<img src="capturas/15.png" width="100%">

#### Captura 15 — Columnas extraídas: id, pagename, pagedata

Y finalmente el listado de páginas disponibles, entre las que destacaba `tutorials-incomplete`:

<img src="capturas/16.png" width="100%">

#### Captura 16 — Listado de pagenames extraído, incluyendo tutorials-incomplete

Visitando `cms.php?pagename=tutorials-incomplete` apareció la foto de un aula con un código QR visible en la pizarra.

<img src="capturas/17.png" width="100%">

#### Captura 17 — Página tutorials-incomplete con un código QR en la imagen

Recortando y decodificando el QR se obtuvo **flag4**, que a su vez era una cadena en base64:

<img src="capturas/18.png" width="100%">
<img src="capturas/19.png" width="100%">

#### Captura 18/19 — Código QR y su decodificación → **flag4**

Decodificando el contenido de la flag en base64 se obtuvo el nombre de un script de subida de archivos: `uploadr942.php`.

<img src="capturas/20.png" width="100%">

#### Captura 20 — Decodificación en base64 → uploadr942.php

Ese script resultó ser un formulario de subida de archivos sin más protección visible que la comprobación del contenido.

<img src="capturas/21.png" width="100%">

#### Captura 21 — Formulario de subida de archivos (Intelligence Upload Form)

Se preparó una primera webshell en PHP usando `system()`:

<img src="capturas/22.png" width="100%">

#### Captura 22 — Primera webshell en PHP (system($_GET['cmd']))

El primer intento de subida con extensión `.php` fue rechazado por tipo de archivo inválido:

<img src="capturas/23.png" width="100%">

#### Captura 23 — Error: tipo de archivo inválido

Renombrando el fichero a `.gif` con cabecera mágica `GIF8;` se superó esa validación, pero un WAF ("CrappyWAF") detectó la firma de la función `system`:

<img src="capturas/24.png" width="100%">

#### Captura 24 — El WAF detecta la firma de la función system

Ofuscando la llamada a `system()` como cadena hexadecimal (`"\x73\x79\x73\x74\x65\x6d"($_GET['cmd']);`) se evitó la firma del WAF y la subida se completó correctamente.

<img src="capturas/25.png" width="100%">

#### Captura 25 — Bypass del WAF ofuscando system() en hexadecimal → subida correcta

Con la webshell ya operativa se leyó el `.htaccess` de la carpeta de subidas, que explica por qué un `.gif` se ejecuta como PHP en ese directorio.

<img src="capturas/26.png" width="100%">

#### Captura 26 — Lectura de .htaccess: por qué .gif se ejecuta como PHP

Desde la propia webshell se lanzó una reverse shell hacia la máquina atacante:

<img src="capturas/27.png" width="100%">

#### Captura 27 — URL para disparar una reverse shell

La shell llegó correctamente como el usuario `www-data`:

<img src="capturas/28.png" width="100%">

#### Captura 28 — Recepción de la reverse shell como www-data

Se estabilizó la TTY con la técnica habitual de `script`/`stty`:

<img src="capturas/29.png" width="100%">

#### Captura 29 — Estabilización de la TTY

En la carpeta de subidas se encontró otra flag:

<img src="capturas/30.png" width="100%">

#### Captura 30 — **flag5** y decodificación → agentservices

## Escalada de privilegios

Buscando por el sistema con el nombre obtenido (`agentservices` apuntaba a un servicio llamado `agent`), se localizó un binario de 32 bits en `/usr/local/bin/agent`.

<img src="capturas/31.png" width="100%">

#### Captura 31 — Localización del binario /usr/local/bin/agent

Revisando la configuración de `xinetd` se confirmó que ese binario se ejecuta como **root** cada vez que alguien se conecta al puerto 7788.

<img src="capturas/32.png" width="100%">

#### Captura 32 — El servicio agent corre como root en el puerto 7788 (xinetd)

El puerto aparece efectivamente a la escucha, y el proceso en ejecución pertenece a root:

<img src="capturas/33.png" width="100%">

#### Captura 33 — netstat confirma el puerto 7788 a la escucha

<img src="capturas/34.png" width="100%">

#### Captura 34 — Proceso agent corriendo como root

El binario se transfirió a la máquina atacante por netcat para poder analizarlo con calma:

<img src="capturas/35.png" width="100%">

#### Captura 35 — Transferencia del binario por netcat

Ya en local, se cargó en Ghidra para decompilar su lógica. La función `main()` muestra un menú (Extraction Points / Request Extraction / Submit Report) tras validar un ID de agente.

<img src="capturas/36.png" width="100%">

#### Captura 36 — Decompilación de main() en Ghidra

Analizando las funciones del menú, la opción de "Submit Report" (`report()`) usa `gets()` sobre un buffer de solo 164 bytes, sin ningún control de tamaño: un buffer overflow clásico.

<img src="capturas/37.png" width="100%">

#### Captura 37 — report() usa gets() sobre un buffer de 164 bytes sin control de tamaño

Confirmando la vulnerabilidad enviando 200 caracteres 'A' como informe, el binario crashea con segmentation fault:

<img src="capturas/38.png" width="100%">

#### Captura 38 — Envío de 200 'A' como informe → segmentation fault

Analizando el crash con GEF se comprobó el control total de EIP con el patrón de 'A':

<img src="capturas/39.png" width="100%">

#### Captura 39 — Análisis del crash con GEF: EIP sobrescrito

Usando un patrón cíclico (`pattern create`/`pattern offset`) se calculó el offset exacto hasta EIP: 168 bytes.

<img src="capturas/40.png" width="100%">

#### Captura 40 — Cálculo del offset exacto hasta EIP con pattern offset (168)

Confirmando con `"A"*168 + "B"*4`, EIP queda controlado exactamente con las 4 'B' (0x42424242):

<img src="capturas/41.png" width="100%">

#### Captura 41 — Confirmación del offset: control total de EIP

Comprobando las protecciones del binario con `checksec`, no tiene canary, NX ni PIE, lo que facilita la explotación clásica con shellcode en la pila:

<img src="capturas/42.png" width="100%">

#### Captura 42 — checksec: binario sin canary, sin NX y sin PIE

Con esto se generó un shellcode de reverse shell para x86 con `msfvenom`, excluyendo los bytes problemáticos (`\x00\x0a\x0d`):

<img src="capturas/43.png" width="100%">

#### Captura 43 — Generación del shellcode con msfvenom

Para redirigir la ejecución hacia la pila se buscó un gadget `call eax` dentro del propio binario con `objdump`:

<img src="capturas/44.png" width="100%">

#### Captura 44 — Localización del gadget call *%eax en el binario

Con el shellcode, el padding hasta el offset y la dirección del gadget, se completó el script de explotación, que se conecta al servicio agent (localmente en el puerto 7788, ya con shell en la máquina), pasa la validación del agente y entrega el payload en el campo vulnerable del informe:

<img src="capturas/45.png" width="100%">

#### Captura 45 — Script de explotación final

Ejecutando el exploit contra el servicio (que corre como root vía xinetd), se obtuvo una shell como **root**:

<img src="capturas/46.png" width="100%">

#### Captura 46 — Ejecución del exploit → shell como root

Y en `/root` se encontró la flag final, junto con el mensaje de fin del CTF:

<img src="capturas/47.png" width="100%">

#### Captura 47 — **flag6** y mensaje final de la máquina

> **Nota:** no se llegó a encontrar ninguna flag1 a lo largo del recorrido; las flags documentadas en este writeup van de flag2 a flag6.

## Lecciones aprendidas

### Desde el punto de vista del atacante

- Revisar siempre el código fuente HTML/JS en busca de cadenas ofuscadas (base64, nombres de fichero sospechosos): a menudo esconden pistas o credenciales.
- Probar bypasses de tipo (arrays en parámetros PHP) además de la inyección SQL clásica cuando un login no cede a lo primero.
- Un parámetro como `pagename` que carga contenido dinámico es candidato habitual a LFI/SQLi; merece la pena automatizar la extracción con un script cuando se confirma ciega.
- Los WAFs basados en firmas de cadenas (como "system") se evaden fácilmente con ofuscación (hex, backticks, concatenación), por lo que no sustituyen a una validación robusta de entrada.
- Analizar binarios con herramientas de red (netstat, xinetd) para detectar servicios privilegiados expuestos en puertos no estándar, y decompilarlos con Ghidra antes de fuzzear a ciegas.

### Desde el punto de vista del defensor

- No exponer directorios administrativos mediante "seguridad por oscuridad" (nombres ofuscados en JS): deben protegerse con autenticación real y no depender de que nadie mire el código fuente.
- Usar comparaciones estrictas (`===` en PHP) y tipado de parámetros para evitar bypasses de autenticación por arrays.
- Sanear y parametrizar todas las consultas SQL (prepared statements) en lugar de confiar en filtros de entrada.
- Sustituir los WAFs basados en firmas de texto por validaciones reales de contenido y extensión, y nunca ejecutar código subido por el usuario en el mismo directorio de uploads.
- No ejecutar servicios internos como root por xinetd si no es estrictamente necesario, y compilar los binarios con protecciones modernas (canary, NX, PIE, RELRO completo) y usar funciones seguras (`fgets` en vez de `gets`).

*Writeup educativo en entorno controlado.*
