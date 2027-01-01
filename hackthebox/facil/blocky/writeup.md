# Blocky — HackTheBox

<img src="../../../img/writeups/hackthebox-facil-blocky.svg" width="100%" alt="Blocky">

**Dificultad:** Fácil | **SO:** Linux | **Fecha:** 01/01/2027 | **Autor:** krinoxx | **Plataforma:** [Blocky (HackTheBox)](https://app.hackthebox.com/machines/Blocky)

Máquina fácil de HackTheBox con un **WordPress** de un servidor de Minecraft. Un directorio `/plugins/` accesible publica un `.jar` que, al descompilarlo, revela una **contraseña escrita en el código**. Esa contraseña está **reutilizada** en la cuenta SSH del usuario `notch`, que además tiene permisos completos de `sudo`, por lo que la escalada a `root` es directa.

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

Se empieza con un escaneo SYN de todos los puertos TCP, sin descubrimiento de host (`-Pn`) ni resolución DNS (`-n`) y a ritmo alto (`--min-rate 5000`) para no perder tiempo. La salida se guarda en formato "grepable" para extraer después los puertos.

#### Captura 01 — Escaneo de todos los puertos TCP con Nmap

<img src="capturas/01-nmap-allports.png" width="100%">

```
nmap -p- --open -sS --min-rate 5000 -vvv -n -Pn 10.129.10.37 -oG allPorts
```

Aparecen abiertos **21 (ftp)**, **22 (ssh)**, **80 (http)** y **25565 (minecraft)**. Sobre esos cuatro se lanza un escaneo de versiones y scripts por defecto para saber qué hay detrás de cada uno.

#### Captura 02 — Escaneo de versiones de los puertos abiertos

<img src="capturas/02-nmap-targeted.png" width="100%">

```
nmap -sCV -p21,22,80,25565 10.129.10.37 -oN targeted
```

Se identifican **OpenSSH 7.2p2 (Ubuntu)**, **Apache 2.4.18** y un servidor **Minecraft 1.11.2**. El servidor web redirige a `http://blocky.htb`, así que a partir de aquí se trabaja con ese nombre de dominio.

## Enumeración web

La página principal es la de **BlockyCraft**, marcada como en construcción.

#### Captura 03 — Página principal de blocky.htb

<img src="capturas/03-web-blockycraft.png" width="100%">

Conviene saber con qué está hecha antes de atacarla. Wappalyzer identifica **WordPress 4.8** con PHP y MySQL. La entrada del blog, además, adelanta que están desarrollando una wiki y un plugin propio para el servidor.

#### Captura 04 — Entrada del blog y tecnologías detectadas por Wappalyzer

<img src="capturas/04-wappalyzer.png" width="100%">

Al ser un WordPress, se usa `wpscan` para enumerar usuarios, plugins vulnerables y temas vulnerables. El token de la API (aquí oculto) permite cruzar los resultados con su base de datos de vulnerabilidades.

#### Captura 05 — wpscan contra blocky.htb (token de la API oculto)

<img src="capturas/05-wpscan-comando.png" width="100%">

```
wpscan --url http://blocky.htb/ --enumerate u,vp,vt --api-token <API_TOKEN>
```

La versión del núcleo acumula muchas vulnerabilidades conocidas, aunque ninguna de ellas hace falta para resolver la máquina.

#### Captura 06 — Vulnerabilidades del núcleo de WordPress que lista wpscan

<img src="capturas/06-wpscan-vulnerabilidades.png" width="100%">

No encuentra plugins ni temas vulnerables, pero sí lo más útil: el usuario **notch**.

#### Captura 07 — Enumeración de usuarios: notch

<img src="capturas/07-wpscan-usuarios.png" width="100%">

En paralelo se hace fuzzing de directorios y ficheros con `ffuf`, porque `wpscan` solo mira lo propio de WordPress y puede haber contenido fuera de él.

#### Captura 08 — Fuzzing de la raíz del sitio con ffuf

<img src="capturas/08-ffuf.png" width="100%">

```
ffuf -u http://blocky.htb/FUZZ -w /usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-2.3-medium.txt -e .php,.txt,.html -ic -c -t 1
```

Además de las rutas habituales de WordPress destacan dos: `/wiki/` y `/plugins/`.

La wiki está sin publicar, pero confirma que el nuevo plugin principal guardará información de los jugadores en una base de datos. Es decir, ese plugin tendrá que conectarse a ella de alguna forma.

#### Captura 09 — /wiki/ en construcción, con la pista del plugin y la base de datos

<img src="capturas/09-wiki.png" width="100%">

En `/plugins/` hay dos ficheros `.jar` descargables. **BlockyCore.jar** tiene un nombre propio del sitio y ocupa solo 883 bytes, así que es el primero que merece la pena revisar.

#### Captura 10 — /plugins/ con BlockyCore.jar y griefprevention

<img src="capturas/10-plugins.png" width="100%">

## Acceso inicial

Un `.jar` es un archivo comprimido con clases Java compiladas, que se pueden descompilar para recuperar un código muy parecido al original. Al abrir `BlockyCore.jar` con Java Decompiler aparecen las credenciales de la base de datos escritas en la propia clase.

#### Captura 11 — BlockyCore.class descompilado con las credenciales de la base de datos

<img src="capturas/11-jar-credenciales.png" width="100%">

```
sqlUser = "root"
sqlPass = "8YsqfCTnvxAUeduzjNSXe22"
```

Las contraseñas suelen reutilizarse, y ya se conoce un usuario válido del sitio (`notch`) y hay un SSH abierto. Se prueba esa contraseña con él.

```
ssh notch@10.129.10.37
```

El acceso funciona y en su directorio personal está la flag de usuario, `user.txt`.

#### Captura 12 — Acceso por SSH como notch y flag de usuario

<img src="capturas/12-ssh-notch.png" width="100%">

## Escalada de privilegios

Con una shell y la contraseña del usuario, lo primero es comprobar qué puede ejecutar con `sudo`.

```
sudo -l
```

#### Captura 13 — sudo -l: notch puede ejecutar cualquier comando

<img src="capturas/13-sudo-l.png" width="100%">

La regla `(ALL : ALL) ALL` permite ejecutar cualquier comando como cualquier usuario. No hace falta ningún exploit: basta con abrir una shell de `root` y leer `root.txt`.

```
sudo su
```

#### Captura 14 — Shell de root y flag final

<img src="capturas/14-root.png" width="100%">

## Lecciones aprendidas

### Desde el punto de vista del atacante

- Los ficheros compilados que publica un sitio (`.jar` y similares) hay que descompilarlos: suelen esconder credenciales.
- Una contraseña encontrada en un sitio se prueba con los usuarios ya enumerados en los demás servicios.
- Una versión con muchas vulnerabilidades no significa que ese sea el camino; aquí bastaba con enumerar bien el contenido.
- `sudo -l` es el primer paso tras obtener una shell.

### Desde el punto de vista del defensor

- No dejar credenciales escritas en el código; usar ficheros de configuración protegidos o un gestor de secretos.
- No publicar en la web plugins ni binarios internos.
- No reutilizar contraseñas entre la base de datos y las cuentas del sistema.
- Limitar `sudo` a los comandos estrictamente necesarios.
- Actualizar WordPress y dificultar la enumeración de usuarios.

---

*Writeup educativo en entorno controlado.*
