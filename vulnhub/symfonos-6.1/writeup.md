# Symfonos: 6.1 — VulnHub

<img src="../../img/writeups/vulnhub-symfonos-6-1.svg" width="100%" alt="Symfonos: 6.1">

**Dificultad:** Media/Difícil | **SO:** Linux (CentOS) | **Fecha:** 01/12/2026 | **Autor:** krinoxx | **Plataforma:** [Symfonos: 6.1 (VulnHub)](https://www.vulnhub.com/entry/symfonos-61,458/)

Última de la serie Symfonos de Zayotic. La propia máquina avisa de que hay que encontrar el "talón de Aquiles" del atacante, y el hilo conductor es justo ese: un usuario llamado `achilles`. La cadena empieza en un gestor de tareas **Flyspray** desactualizado, donde una **XSS almacenada en el perfil** se encadena con un **CSRF** para crear una cuenta de administrador sin credenciales. Como admin aparece un ticket con las credenciales de **Gitea**, y dentro de los repos privados de `achilles` está el código fuente de un blog PHP con un `preg_replace()` con el modificador `/e` (ejecución de código como `eval`) y el de una **API en Go** que escribe esos mismos datos en la base de datos. Combinando ambos se consigue **RCE** subiendo una webshell, se obtiene una shell como `apache` y, tras acceder como `achilles`, un `sudo` mal configurado sobre `go run` (técnica de GTFOBins) da la escalada final a root.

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

Al arrancar la VM aparece la pantalla de login local con la IP ya asignada por DHCP.

#### 01. Pantalla de arranque de symfonos6 con su IP

![01](capturas/01-banner-login-symfonos6.png)

Se comprueba la conectividad con un ping simple.

#### 02. ping contra 192.168.1.84

![02](capturas/02-ping.png)

Un script propio (`whichSystem.py`) confirma por el TTL de respuesta que el objetivo es Linux.

#### 03. whichSystem.py detectando Linux por el TTL

![03](capturas/03-whichsystem-linux.png)

Se lanza un escaneo rápido de todos los puertos TCP con Nmap.

#### 04. nmap -p- --open contra todos los puertos

![04](capturas/04-nmap-todos-puertos.png)

Aparecen abiertos los puertos 22, 80, 3000, 3306 y 5000. Un script propio (`extractPorts`) extrae la lista de puertos del fichero de salida y la deja copiada en el portapapeles, lista para pegarla en el siguiente escaneo.

#### 05. extractPorts procesando la salida de Nmap

![05](capturas/05-extractports.png)

Con los puertos ya localizados, se lanza un escaneo de versiones (`-sCV`) sobre ellos.

#### 06. Arranque del escaneo nmap -sCV dirigido

![06](capturas/06-nmap-sCV-inicio.png)

El resultado confirma OpenSSH 7.4, Apache 2.4.6 sobre CentOS con PHP 5.6.40 en el puerto 80, y un servidor `Golang net/http` en el 3000 que, por las cookies que devuelve (`i_like_gitea`), ya delata que se trata de una instancia de **Gitea**.

#### 07. Resultado del escaneo de versiones (OpenSSH, Apache/PHP, Golang+Gitea)

![07](capturas/07-nmap-sCV-resultado.png)

Antes de seguir con la web, se comprueba si el SSH es vulnerable a enumeración de usuarios (CVE-2018-15473).

#### 08. searchsploit buscando exploits de enumeración de usuarios SSH

![08](capturas/08-searchsploit-ssh-user-enum.png)

`whatweb` confirma la misma pila tecnológica vista en el escaneo de Nmap.

#### 09. whatweb contra el puerto 80

![09](capturas/09-whatweb.png)

Un script `http-enum` de Nmap encuentra un directorio `/icons/` con listado habilitado (poco relevante, propio de Apache por defecto).

#### 10. nmap --script http-enum sobre el puerto 80

![10](capturas/10-nmap-http-enum-icons.png)

## Enumeración web

La raíz del sitio solo muestra una imagen de fondo sin más contenido visible.

#### 11. Página raíz del puerto 80 con una imagen de fondo

![11](capturas/11-web-raiz-imagen.png)

El código fuente de esa página deja un comentario sarcástico que descarta la esteganografía como vía de entrada.

#### 12. view-source con el comentario "Don't waste your time checking for steg"

![12](capturas/12-view-source-comentario-steg.png)

Un `gobuster` contra la raíz descubre el directorio `/posts/`.

#### 13. gobuster dir sobre la raíz, descubre /posts/

![13](capturas/13-gobuster-raiz-posts.png)

Esa ruta resulta ser un blog ("Symfonos Blog") con una entrada sobre Aquiles y su talón vulnerable — la pista central de la máquina.

#### 14. Symfonos Blog en /posts/ con el texto sobre Aquiles

![14](capturas/14-symfonos-blog-posts.png)

Se descarga el script de enumeración de usuarios SSH (exploit-db 45939) para probar nombres de usuario.

#### 15. Descarga del exploit 45939.py y su ayuda de uso

![15](capturas/15-exploit-ssh-user-enum-script.png)

Se prueba `root` como usuario, y el script lo confirma como válido.

#### 16. root es un usuario válido por SSH

![16](capturas/16-ssh-enum-root-valido.png)

Como control, se prueba una variante incorrecta (`roots`), que el script marca como inválida.

#### 17. roots, usuario inválido (control negativo)

![17](capturas/17-ssh-enum-roots-invalido.png)

Tirando del hilo del blog, se prueba `achilles`, que también resulta ser un usuario válido del sistema.

#### 18. achilles es un usuario válido por SSH

![18](capturas/18-ssh-enum-achilles-valido.png)

La extensión Wappalyzer confirma de nuevo Apache 2.4.6, PHP 5.6.40 y CentOS sobre `/posts/`.

#### 19. Wappalyzer sobre /posts/

![19](capturas/19-wappalyzer-posts.png)

Un `gobuster` con extensión `.php` sobre `/posts` revela `index.php` (con error 500) y los directorios `css/` e `includes/`.

#### 20. gobuster sobre /posts con extensión php

![20](capturas/20-gobuster-posts-php.png)

El directorio `/posts/includes/` tiene listado abierto y expone dos ficheros de interés: `db.php` y `dbconfig.php`.

#### 21. Index of /posts/includes con db.php y dbconfig.php

![21](capturas/21-index-posts-includes-db.png)

Un `gobuster` más amplio (wordlist grande) sobre la raíz descubre además el directorio `/flyspray/`.

#### 22. gobuster con wordlist grande, descubre /flyspray/

![22](capturas/22-gobuster-raiz-big-flyspray.png)

`/flyspray/` resulta ser una instalación del gestor de incidencias **Flyspray** para el proyecto "symfonos bugs".

#### 23. Página principal de Flyspray (symfonos bugs)

![23](capturas/23-flyspray-home.png)

Se comprueba también el puerto 5000, que de momento responde con un 404 genérico (más adelante se identifica como la API en Go).

#### 24. Puerto 5000 devolviendo 404 page not found

![24](capturas/24-puerto-5000-404.png)

Se prueba igualmente el usuario `zayotic` (el autor de la máquina) contra el enumerador SSH, que lo marca como inválido.

#### 25. zayotic, usuario inválido por SSH

![25](capturas/25-ssh-enum-zayotic-invalido.png)

Se busca en searchsploit si Flyspray tiene vulnerabilidades conocidas.

#### 26. searchsploit flyspray

![26](capturas/26-searchsploit-flyspray.png)

El directorio `/flyspray/docs/` también tiene listado abierto.

#### 27. Index of /flyspray/docs

![27](capturas/27-flyspray-docs-index.png)

El fichero `UPGRADING.txt` de esa carpeta de documentación confirma la versión aproximada de Flyspray instalada, acotando el exploit a buscar.

#### 28. UPGRADING.txt con el histórico de versiones de Flyspray

![28](capturas/28-flyspray-upgrading-txt.png)

## Acceso inicial

Entre los resultados de searchsploit aparece un exploit de **XSRF Stored** para Flyspray 1.0-rc4: una XSS almacenada en el campo `real_name` del perfil que se puede encadenar con una petición CSRF para crear una cuenta de administrador, robando el token CSRF de la propia víctima con JavaScript.

#### 29. Texto del exploit de XSS almacenada + CSRF para crear un admin

![29](capturas/29-exploit-xsrf-flyspray-texto.png)

Para poder editar el propio perfil hace falta una cuenta, así que se registra un usuario normal (`krinoxx`) en Flyspray.

#### 30. Registro de una cuenta normal en Flyspray

![30](capturas/30-flyspray-registro-krinoxx.png)

La página de permisos confirma que esa cuenta es básica, sin ningún privilegio de administración.

#### 31. Permisos del usuario básico recién creado

![31](capturas/31-flyspray-permisos-basico.png)

El único ticket visible públicamente ("Bug report") invita expresamente a reportar fallos de seguridad, así que cualquier admin que lo revise es una víctima potencial del ataque.

#### 32. Ticket FS#1 - Bug report, pidiendo reportar bugs de seguridad

![32](capturas/32-flyspray-fs1-bug-report.png)

Se comprueba primero que el campo `real_name` del perfil es vulnerable a XSS, inyectando un `<script>alert("XSS")</script>` que se ejecuta al guardar los datos.

#### 33. XSS confirmada en el campo Real Name (alert ejecutado)

![33](capturas/33-flyspray-xss-real-name-alert.png)

Se cambia el payload por uno que carga un script externo (`pwned.js`) desde un servidor propio, para poder alojar el código del ataque CSRF sin las limitaciones de una alerta.

#### 34. Payload con <script src="http://.../pwned.js">

![34](capturas/34-flyspray-xss-payload-pwnedjs.png)

Se levanta un servidor HTTP simple para servir ese `pwned.js`; las primeras peticiones fallan con 404 porque el fichero aún no existe en el servidor.

#### 35. Servidor HTTP propio recibiendo peticiones 404 de pwned.js

![35](capturas/35-servidor-http-log-404-pwnedjs.png)

Se escribe el contenido de `pwned.js` siguiendo el exploit de searchsploit: lee el token CSRF de la página, construye un formulario oculto que da de alta a un usuario `hacker` como administrador y lo envía automáticamente.

#### 36. Contenido de pwned.js (formulario oculto para crear admin)

![36](capturas/36-script-pwnedjs-contenido.png)

Tras ajustar el script, el servidor ya devuelve un 200 al servir `pwned.js`, señal de que el fichero se carga correctamente cuando alguien visita la página con la XSS.

#### 37. pwned.js servido con código 200

![37](capturas/37-pwnedjs-editado-log-200.png)

Se comprueba que el comentario con el payload queda almacenado y se ejecutaría en el navegador de quien lo visualice (como el administrador revisando los tickets).

#### 38. Comentario con el payload XSS almacenado

![38](capturas/38-comentario-payload-xss-ejecutado.png)

Se afina de nuevo el script antes de esperar a que el administrador lo dispare.

#### 39. Última edición de pwned.js antes de esperar al admin

![39](capturas/39-pwnedjs-edicion-final.png)

Con el usuario `hacker` ya creado como administrador por el CSRF, se rellena el formulario de login con esas credenciales.

#### 40. Formulario de login con el usuario hacker

![40](capturas/40-login-hacker-password.png)

El login se completa con éxito: la cuenta `hacker` ya tiene acceso como administrador a Flyspray.

#### 41. Login correcto, ya como administrador

![41](capturas/41-login-successful-admin.png)

Como administrador aparece un segundo ticket, "self hosted git service", que antes no era visible para una cuenta básica.

#### 42. Ticket FS#2 - self hosted git service

![42](capturas/42-fs2-self-hosted-git-service.png)

El contenido del ticket filtra directamente las credenciales de Gitea del usuario `achilles`: `achilles:h2sBr9gryBunKdF9`.

#### 43. Credenciales de Gitea filtradas en el ticket FS#2

![43](capturas/43-fs2-credenciales-gitea.png)

Con esas credenciales se inicia sesión en la instancia de Gitea (puerto 3000) como `achilles`.

#### 44. Login en Gitea como achilles

![44](capturas/44-gitea-login-achilles.png)

Ya autenticado, aparecen dos repositorios privados de `achilles`: `symfonos-blog` (el blog PHP) y `symfonos-api` (una API en Go).

#### 45. Repositorios privados symfonos-blog y symfonos-api

![45](capturas/45-gitea-explore-repos.png)

Se explora primero `symfonos-blog`, con su estructura de carpetas (`css/`, `includes/`) y su `index.php`.

#### 46. Archivos del repositorio symfonos-blog

![46](capturas/46-gitea-symfonos-blog-archivos.png)

El código de `index.php` muestra cómo se pintan los posts: cada texto pasa por `preg_replace('/.*/e', $content, "Win")`. El modificador **`/e`**, obsoleto e inseguro, hace que `preg_replace` **evalúe como código PHP** la cadena de reemplazo — en este caso, el propio contenido del post. Cualquier texto que se guarde como "post" se ejecuta como PHP al visitar la página.

#### 47. index.php con el preg_replace("/.*/e", ...) vulnerable

![47](capturas/47-indexphp-preg-replace-vulnerable.png)

Se clona el repositorio con las credenciales de `achilles` para revisarlo con calma en local.

#### 48. git clone de symfonos-blog con las credenciales de achilles

![48](capturas/48-git-clone-symfonos-blog.png)

Dentro de `includes/dbconfig.php` aparecen las credenciales de la base de datos MySQL: `root:password`, base de datos `api`.

#### 49. dbconfig.php con las credenciales de la base de datos

![49](capturas/49-dbconfigphp-credenciales.png)

Antes de atacar la máquina real, se comprueba en local con un PHP interactivo cómo se comporta `preg_replace` con el modificador `/e` para entender bien la sintaxis del payload.

#### 50. Pruebas locales de preg_replace en PHP interactivo (1)

![50](capturas/50-php-interactive-preg-replace-test1.png)

#### 51. Pruebas locales de preg_replace en PHP interactivo (2)

![51](capturas/51-php-interactive-preg-replace-test2.png)

Se clona también el segundo repositorio, `symfonos-api`, la API en Go que alimenta los datos del blog.

#### 52. git clone de symfonos-api

![52](capturas/52-git-clone-symfonos-api.png)

El código de `main.go` muestra que es una API hecha con el framework **Gin**, con autenticación JWT y conexión a la misma base de datos del blog.

#### 53. main.go de la API en Go (Gin + JWT)

![53](capturas/53-maingo-codigo-api.png)

El fichero `.env` confirma que la API escucha en el puerto `5000`, el mismo que antes devolvía 404 por falta de ruta.

#### 54. .env con PORT=5000

![54](capturas/54-env-puerto-5000.png)

Con la cuenta `achilles` se obtiene un token JWT autenticándose contra la API.

#### 55. Login en la API, token JWT obtenido

![55](capturas/55-curl-login-achilles-token.png)

Se repite la petición formateando la respuesta con `jq` para verla más cómodamente.

#### 56. Login contra la API con salida formateada (jq)

![56](capturas/56-curl-login-token-jq.png)

Se listan los posts disponibles vía API, confirmando que es la misma tabla que lee el blog en PHP.

#### 57. GET /posts de la API, lista los posts existentes

![57](capturas/57-curl-get-posts.png)

Se modifica el texto del post 1 a través de la API (`PATCH`), usando el token JWT como autenticación.

#### 58. PATCH de un post vía API, texto cambiado a "Probando"

![58](capturas/58-curl-patch-post-probando.png)

El blog en PHP refleja inmediatamente el cambio, confirmando que ambos (API y blog) comparten la misma base de datos.

#### 59. El blog muestra el texto "Probando" actualizado por la API

![59](capturas/59-blog-muestra-probando.png)

Se combina la escritura vía API con la vulnerabilidad de `preg_replace("/e")` del blog: se envía como texto del post una llamada PHP a `file_put_contents()` para escribir un fichero de prueba en el servidor.

#### 60. PATCH con el payload file_put_contents('prueba.txt', ...)

![60](capturas/60-curl-patch-file-put-contents-prueba.png)

Al visitar `/posts/prueba.txt` en el navegador, el fichero existe con el contenido esperado: la API permite controlar el "post" y el blog lo ejecuta como PHP, confirmando la **RCE**.

#### 61. prueba.txt accesible en el servidor, RCE confirmada

![61](capturas/61-blog-pruebatxt-confirmacion-rce.png)

Se prepara el contenido de una webshell mínima (`system($_GET['cmd']);`) para codificarla en base64 y poder inyectarla sin problemas de comillas ni caracteres especiales.

#### 62. Contenido de la webshell (system($_GET['cmd']))

![62](capturas/62-webshell-cmd-contenido.png)

Se envía un nuevo payload que escribe esa webshell codificada en base64 en `cmd.php`, dentro del directorio del blog.

#### 63. PATCH que escribe cmd.php con base64_decode()

![63](capturas/63-curl-patch-cmdphp-base64.png)

La webshell queda operativa: `cmd.php?cmd=whoami` confirma ejecución de comandos como el usuario `apache`.

#### 64. cmd.php?cmd=whoami devuelve apache

![64](capturas/64-cmdphp-whoami-apache.png)

Con un listener de netcat preparado, se lanza desde la webshell una reverse shell completa hacia la máquina atacante.

#### 65. cmd.php lanzando la reverse shell por netcat

![65](capturas/65-cmdphp-reverse-shell-trigger.png)

El listener recibe la conexión y confirma de nuevo el usuario `apache`.

#### 66. Shell recibida en el listener de netcat, como apache

![66](capturas/66-nc-shell-recibida-apache.png)

Se estabiliza la shell con las técnicas habituales (`script /dev/null -c bash`, `stty raw -echo`) para poder trabajar cómodamente.

#### 67. Estabilización de la shell (stty raw -echo)

![67](capturas/67-estabilizar-shell-stty.png)

Se ajusta el tamaño del terminal para que coincida con el de la consola local.

#### 68. stty size, terminal ya estabilizado

![68](capturas/68-stty-size.png)

Ya dentro del sistema, y con el usuario `achilles` confirmado antes por la enumeración SSH y por las credenciales de Gitea, se llega a una sesión como `achilles` y se revisa su carpeta `.ssh`, ajustando los permisos de `authorized_keys`.

#### 69. Dentro de la cuenta achilles, ajustando permisos de authorized_keys

![69](capturas/69-achilles-ssh-authorized-keys.png)

## Escalada de privilegios

Un `sudo -l` como `achilles` muestra que puede ejecutar `/usr/local/go/bin/go` como root sin contraseña.

#### 70. sudo -l: achilles puede ejecutar /usr/local/go/bin/go como root

![70](capturas/70-sudo-l-go-nopasswd.png)

Siguiendo la técnica documentada en GTFOBins para `go`, se escribe un pequeño programa en Go (`exploit.go`) que ejecuta `chmod u+s /bin/bash` al correrlo.

#### 71. Contenido de exploit.go (chmod u+s /bin/bash)

![71](capturas/71-exploitgo-contenido.png)

Se ejecuta ese programa con `sudo go run exploit.go`: como `go run` corre con privilegios de root, el `chmod` se aplica como root y deja `/bin/bash` con el bit SUID activado. Lanzando `bash -p` se obtiene una shell con el EUID de root, confirmado con `whoami` y con el fichero `proof.txt` de la carpeta de root.

#### 72. sudo go run exploit.go, bash -p como root y proof.txt

![72](capturas/72-sudo-go-run-root-proof.png)

## Lecciones aprendidas

### Desde el punto de vista del atacante

- Una XSS almacenada en un campo de perfil (`real_name`) tan inofensivo en apariencia, combinada con el token CSRF leído por el propio script inyectado, permitió crear una cuenta de administrador sin conocer ninguna contraseña: solo hacía falta que un admin visitara una página con el payload.
- Un ticket de soporte pensado para "reportar bugs de seguridad" terminó siendo el que filtró las credenciales reales de otro servicio (Gitea) — información sensible que nunca debería vivir en texto plano en un sistema de tickets.
- Tener el código fuente en un repositorio Git accesible con las credenciales filtradas permitió leer con calma una vulnerabilidad que, en una caja negra, habría costado mucho más detectar: un `preg_replace()` con el modificador `/e`, obsoleto desde hace años, que ejecuta como PHP cualquier texto guardado como "post".
- Una API en Go que escribe en la misma base de datos que consume una aplicación PHP vulnerable amplía la superficie de ataque: aunque la API en sí no tuviera ningún fallo, sirvió como vía de escritura para alcanzar el verdadero punto débil, que estaba en el consumidor (el blog).
- Un permiso de `sudo` pensado para facilitar tareas de desarrollo (`go run` sin contraseña) es, en la práctica, equivalente a dar acceso total de root, tal y como recoge GTFOBins para el binario `go`.

### Desde el punto de vista del defensor

- Sanitizar y escapar siempre la entrada del usuario antes de reflejarla en HTML (`htmlspecialchars` también en los campos de perfil, no solo en el contenido principal), y añadir cabeceras `Content-Security-Policy` que impidan cargar scripts de dominios externos.
- Proteger las acciones administrativas sensibles (como crear usuarios) con tokens CSRF que no se puedan leer con JavaScript desde el mismo origen vulnerable a XSS, y revisar manualmente — o con una cuenta de prueba aislada — cualquier contenido generado por usuarios antes de que lo visualice una cuenta con privilegios.
- No guardar credenciales de otros sistemas en texto plano en tickets, comentarios o cualquier sistema de uso general; usar un gestor de secretos y rotarlas si llegan a filtrarse.
- Eliminar cualquier uso del modificador `/e` de `preg_replace()` (eliminado del propio lenguaje en PHP 7+) y, en general, nunca construir código ejecutable a partir de datos controlados por el usuario.
- Revisar con `sudo -l` qué binarios pueden ejecutar los usuarios sin contraseña y contrastarlos contra GTFOBins; herramientas de desarrollo como compiladores e intérpretes (`go`, `python`, `perl`, etc.) casi nunca deberían estar en esa lista en un sistema en producción.

---

*Writeup educativo en entorno controlado.*
