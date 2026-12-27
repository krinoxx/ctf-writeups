# Pluck: 1 — VulnHub

<img src="../../img/writeups/vulnhub-pluck.svg" width="100%" alt="Pluck: 1">

**Dificultad:** Media | **SO:** Linux (Ubuntu 16.10 "Yakkety Yak") | **Fecha:** 2026-11-27 | **Autor:** krinoxx | **Plataforma:** [VulnHub (Ryan Oberto)](https://www.vulnhub.com/entry/pluck-1,178/)

## Índice
- [Reconocimiento](#reconocimiento)
- [Enumeración web](#enumeración-web)
- [Acceso inicial](#acceso-inicial)
- [Escalada de privilegios](#escalada-de-privilegios)
- [Lecciones aprendidas](#lecciones-aprendidas)

## Reconocimiento

Tras levantar la máquina en VMware, se confirma la IP objetivo (`192.168.1.69`) con un ping y se lanza un escaneo completo de puertos TCP con `nmap`.

#### Captura 01 — Escaneo de puertos con nmap

<img src="capturas/01.png" width="100%">

El escaneo revela cuatro puertos abiertos: **22** (SSH), **80** (HTTP), **3306** (MySQL) y **5355** (LLMNR).

## Enumeración web

El puerto 80 aloja un sitio bajo el CMS **Pluck**, con páginas `Home`, `About`, `Contact Us` y `Admin`.

#### Captura 02 — Página principal de Pluck

<img src="capturas/02.png" width="100%">

#### Captura 03 — Página "About" (identificación del contenido/CMS)

<img src="capturas/03.png" width="100%">

Las páginas se cargan mediante el parámetro `index.php?page=...`, un patrón clásico de inclusión de ficheros. Se prueba a envolver el parámetro con el wrapper `php://filter/convert.base64-encode` para volcar en base64 el código fuente de `admin.php` sin que el servidor lo ejecute.

#### Captura 04 — LFI con wrapper `php://filter` sobre `admin.php`

<img src="capturas/04.png" width="100%">

Confirmado el LFI, se apunta directamente a rutas del sistema. Primero `/etc/passwd`, para mapear usuarios del sistema:

#### Captura 05 — Lectura de `/etc/passwd` vía LFI (view-source)

<img src="capturas/05.png" width="100%">

Entre las cuentas aparece una muy significativa: `backup-user`, con el comentario *"Just to make backups easier"* y shell apuntando a `/usr/local/scripts/backup.sh`. Se lee ese script con el mismo LFI:

#### Captura 06 — Lectura de `backup.sh` vía LFI

<img src="capturas/06.png" width="100%">

El script comprime `/home` y `/var/www/html` en `/backups/backup.tar` y dice explícitamente que el archivo se recoge por **TFTP**, servicio que no había aparecido en el escaneo de nmap por ser UDP.

## Acceso inicial

Se descarga el backup por TFTP:

#### Captura 07 — Descarga de `backup.tar` por TFTP

<img src="capturas/07.png" width="100%">

Antes de extraerlo, se inspecciona el contenido del tar con `7z l` para ver qué incluye sin tener que descomprimirlo todavía:

#### Captura 08 — Listado del contenido de `backup.tar`

<img src="capturas/08.png" width="100%">

Se extrae el archivo y se explora la estructura resultante:

#### Captura 09 — Extracción del backup

<img src="capturas/09.png" width="100%">

#### Captura 10 — Árbol de directorios del backup (`home` y `var/www/html`)

<img src="capturas/10.png" width="100%">

Dentro de `home/paul/keys` aparecen seis pares de claves SSH (`id_key1` a `id_key6`, DSA). Se listan y se vuelcan con `bat`:

#### Captura 11 — Listado de las claves SSH de `paul`

<img src="capturas/11.png" width="100%">

#### Captura 12 — Contenido de las claves privadas/públicas

<img src="capturas/12.png" width="100%">

Se prueba a conectar por SSH como `paul` usando las claves recuperadas. La primera (`id_key1`) falla por permisos del fichero y cae al prompt de contraseña:

#### Captura 13 — Intento fallido con `id_key1` (permisos incorrectos)

<img src="capturas/13.png" width="100%">

Probando el resto de claves, `id_key4` permite autenticarse correctamente:

#### Captura 14 — Acceso SSH como `paul` con `id_key4`

<img src="capturas/14.png" width="100%">

Al conectar, la shell de `paul` no es una shell normal, sino **Pdmenu**, un menú restringido. Usando la opción **Edit file** sobre `/etc/passwd` y escapando del editor con `:shell`, se obtiene una shell interactiva real:

#### Captura 15 — Escape de Pdmenu a shell real (`:shell` en el editor)

<img src="capturas/15.png" width="100%">

## Escalada de privilegios

Con shell como `paul`, se confirma el usuario y se empieza la enumeración del sistema:

#### Captura 16 — Confirmación de usuario y exploración inicial

<img src="capturas/16.png" width="100%">

#### Captura 17 — Versión del sistema operativo

<img src="capturas/17.png" width="100%">

La máquina corre **Ubuntu 16.10 (Yakkety Yak)**. Se buscan binarios con bit SUID activo:

#### Captura 18 — Búsqueda de binarios SUID

<img src="capturas/18.png" width="100%">

Destaca `/usr/exim/bin/exim-4.84-7` con SUID, una versión de Exim con vulnerabilidades conocidas. Se busca en `searchsploit`:

#### Captura 19 — Búsqueda de exploits para Exim 4.84

<img src="capturas/19.png" width="100%">

Se identifica **CVE-2016-1531** (escalada de privilegios local en Exim ≤ 4.84-3) y se copia el exploit:

#### Captura 20 — Copia del exploit (39535.sh)

<img src="capturas/20.png" width="100%">

El script abusa de la variable de entorno `PERL5LIB`/`PERL5OPT` para forzar a Exim (ejecutado con SUID root) a cargar un módulo Perl malicioso que lanza una shell como root:

#### Captura 21 — Código del exploit CVE-2016-1531

<img src="capturas/21.png" width="100%">

Se levanta un servidor HTTP local para transferir el exploit a la máquina víctima:

#### Captura 22 — Servidor HTTP local para servir el exploit

<img src="capturas/22.png" width="100%">

En la máquina víctima se descarga con `wget` y se da permiso de ejecución:

#### Captura 23 — Descarga del exploit en la víctima

<img src="capturas/23.png" width="100%">

Al ejecutarlo, se obtiene una shell como **root** y se lee la flag final:

#### Captura 24 — Ejecución del exploit: shell de root y flag

<img src="capturas/24.png" width="100%">

Como complemento, también se documentó el mecanismo detrás del escape de Pdmenu consultando GTFOBins para el binario `vi`, que explica por qué comandos como `:shell` o `:set shell=/bin/bash` permiten salir del editor hacia una shell del sistema:

#### Captura 25 — Referencia de GTFOBins para `vi` (escape a shell)

<img src="capturas/25.png" width="100%">

#### Captura 26 — Variante del escape probada en la sesión SSH (`:set shell=/bin/bash`)

<img src="capturas/26.png" width="100%">

## Lecciones aprendidas

### Desde el punto de vista del atacante
- Un parámetro de tipo `?page=` que carga contenido dinámicamente es un candidato directo a probar **Local File Inclusion**, y el wrapper `php://filter/convert.base64-encode` es la forma estándar de leer código fuente PHP sin que se ejecute.
- `/etc/passwd` no solo da nombres de usuario: los comentarios GECOS y las shells asignadas (como `/usr/local/scripts/backup.sh`) pueden filtrar rutas de scripts internos con lógica de negocio sensible.
- Un script de backup que transfiere datos por protocolos sin cifrar ni autenticar (TFTP) es una vía de exfiltración trivial una vez se conoce su existencia.
- Las claves SSH recuperadas de un backup pueden tener permisos de fichero incorrectos (demasiado abiertos) que hacen que el propio cliente SSH las rechace; conviene ajustar permisos (`chmod 600`) o, si no es posible, probar igualmente cada clave del lote.
- Una shell restringida (Pdmenu, rbash, etc.) no es una barrera real si expone un editor de texto: herramientas como `vi`/`vim` tienen escapes de shell bien documentados en GTFOBins.
- Comprobar el bit SUID de binarios no estándar (como una versión concreta de Exim) y cruzarlo con bases de exploits (`searchsploit`) es un paso de enumeración post-explotación imprescindible.

### Desde el punto de vista del defensor
- Nunca servir código fuente de aplicaciones a través de parámetros que aceptan rutas arbitrarias; validar y restringir `page` a una lista blanca de valores permitidos.
- No desplegar servicios de transferencia de archivos sin autenticación (TFTP) para backups, y mucho menos accesibles desde la red donde corre el servicio web.
- Evitar incluir claves privadas SSH dentro de backups que puedan ser accedidos remotamente, y auditar periódicamente los permisos de esas claves.
- Las shells restringidas deben auditarse activamente contra escapes conocidos (GTFOBins); una shell "restringida" con acceso a un editor de texto no restringe nada.
- Mantener actualizado cualquier binario con bit SUID, especialmente servicios de correo como Exim, y eliminar el SUID si no es estrictamente necesario para su funcionamiento.
- Aplicar el principio de mínimo privilegio: un MTA (Exim) no debería requerir privilegios de root para su operación normal salvo en pasos muy concretos y auditables.

*Writeup educativo en entorno controlado.*
