# CTF Writeups ⚔️

Writeups de las máquinas y laboratorios que voy resolviendo en distintas plataformas de hacking ético.

Cada writeup documenta el proceso completo: reconocimiento, enumeración, explotación, escalada de privilegios (cuando aplica) y lecciones aprendidas.
El objetivo no es solo llegar a root — es entender el *por qué* de cada paso.

---

## 📊 Progreso

| Plataforma | Resueltas |
|------------|-----------|
| DockerLabs | 3 |
| The Hacker Labs | 0 |
| HackTheBox | 3 |
| VulnHub | 9 |
| Otras | 15 |
| **Total** | **30** |

---

## 📁 Índice de máquinas

Cajas y entornos completos: reconocimiento, enumeración y una cadena de varios pasos/vulnerabilidades hasta el objetivo final.

| Máquina | Plataforma | Dificultad | Técnicas | Writeup |
|---------|------------|------------|----------|---------|
| Firsthacking | DockerLabs | 🟢 Muy fácil | FTP · CVE-2011-2523 · Backdoor vsftpd 2.3.4 · netcat | [writeup](./dockerlabs/muy-facil/firsthacking/writeup.md) |
| BreakMySSH | DockerLabs | 🟢 Muy fácil | Fuerza bruta SSH · Hydra · Metasploit ssh_login | [writeup](./dockerlabs/muy-facil/breakmyssh/writeup.md) |
| Trust | DockerLabs | 🟢 Muy fácil | Gobuster · Fuerza bruta SSH · sudo misconfiguration · GTFOBins (vim) | [writeup](./dockerlabs/muy-facil/trust/writeup.md) |
| SickOs 1.1 | VulnHub | 🟡 Media | Pivoting vía Squid Proxy · Gobuster · Descubrimiento de puertos internos vía proxy · ShellShock (CVE-2014-6271) · Reverse shell | [writeup](./vulnhub/sickos-1.1/writeup.md) |
| IA: Tornado | VulnHub | 🟡 Media | Gobuster · Info disclosure (listado de directorio Apache + comentario HTML) · SQL Truncation Attack · OS Command Injection · Reverse shell | [writeup](./vulnhub/tornado/writeup.md) |
| Pluck: 1 | VulnHub | 🟡 Media | LFI (php://filter) · Info disclosure en /etc/passwd · Exfiltración vía TFTP · Claves SSH filtradas · Escape de Pdmenu (GTFOBins vi) · CVE-2016-1531 (Exim SUID) | [writeup](./vulnhub/pluck/writeup.md) |
| IMF: 1 | VulnHub | 🟡 Media | Decodificación en cadena (JS/base64/QR) · Bypass de login (array en password) · Blind SQLi automatizada · Bypass de WAF (ofuscación hex) · xinetd como root · Buffer overflow (gets) · Shellcode con msfvenom | [writeup](./vulnhub/imf/writeup.md) |
| Casino Royale: 1 | VulnHub | 🟡 Media | Insecure Cookie Handling · Blind SQLi time-based (pwntools) · Dominio virtual · CSRF (Snowfox CMS) vía ingeniería social por SMTP · XXE (/etc/passwd) · Fuerza bruta FTP (Hydra) · Bypass de subida (.php3) · Webshell · Reutilización de credenciales · SUID con ruta relativa (run.sh) | [writeup](./vulnhub/casino-royale/writeup.md) |
| File Upload Abuse | File Upload Vulnerability Scenarios | 🟡 Medio | Blacklist de extensión (.php5/.pht) · Bypass Content-Type · MAX_FILE_SIZE · Magic bytes (GIF/JPEG) · Subida de .htaccess · Doble extensión · Gobuster | [writeup](./file-upload-abuse/writeup.md) |
| crAPI | OWASP crAPI | 🟡 Medio | OTP brute force · Mass Assignment · Business Logic Flaw · NoSQL Injection · BOLA/IDOR | [writeup](./owasp-crapi/writeup.md) |
| Infovore | VulnHub | 🟡 Media | LFI (parámetro `filename`) · Race condition LFI + phpinfo · Reverse shell · Crackeo de passphrase de clave DSA (ssh2john + John) · Reutilización de credenciales · SSH con clave privada · Escape de contenedor vía grupo docker (SUID bash) | [writeup](./vulnhub/infovore/writeup.md) |
| Presidential | VulnHub | 🟠 Media/Difícil | gobuster con extensiones de backup · Filtrado de credenciales (config.php.bak) · phpMyAdmin 4.8.1 LFI (CVE-2018-12613) · Envenenamiento de sesión PHP (RCE) · Reverse shell · Crackeo de hash bcrypt (John) · SSH · Abuso de capability cap_dac_read_search (tarS) · Clave SSH privada | [writeup](./vulnhub/presidential/writeup.md) |
| Symfonos: 6.1 | VulnHub | 🟠 Media/Difícil | Enumeración de usuarios SSH (CVE-2018-15473) · gobuster · XSS almacenada + CSRF (creación de admin) en Flyspray · Filtrado de credenciales de Gitea en ticket · Repos Git privados · preg_replace con modificador /e (RCE) · API en Go (JWT) para inyectar el payload · Webshell · Reverse shell · sudo misconfiguration (go run, GTFOBins) | [writeup](./vulnhub/symfonos-6.1/writeup.md) |
| Cap | HackTheBox | 🟢 Fácil | IDOR · Credenciales en PCAP · Linux Capabilities | [writeup](./hackthebox/facil/cap/writeup.md) |
| Lame | HackTheBox | 🟢 Fácil | Samba usermap_script (CVE-2007-2447) · RCE no autenticada · Metasploit | [writeup](./hackthebox/facil/lame/writeup.md) |
| Blue | HackTheBox | 🟢 Fácil | MS17-010 · EternalBlue · SMBv1 RCE | [writeup](./hackthebox/facil/blue/writeup.md) |

---

## 📚 Laboratorios de vulnerabilidades específicas

Ejercicios centrados en una técnica o familia de vulnerabilidad concreta, sin una cadena de explotación completa tipo "caja".

| Laboratorio | Plataforma | Dificultad | Técnicas | Writeup |
|---------|------------|------------|----------|---------|
| Prototype Pollution | Skf-labs | 🟢 Fácil | Prototype Pollution · Burp Suite · Node.js `_.merge` inseguro | [writeup](./prototype-pollution/writeup.md) |
| DNS Zone Transfer | Vulhub | 🟢 Muy fácil | Transferencia de zona DNS (AXFR) · dig · Enumeración DNS · BIND sin allow-transfer | [writeup](./transferencia-zona-dns/writeup.md) |
| Mass Assignment | OWASP Juice Shop | 🟢 Fácil | Mass Assignment · Burp Repeater · API abuse (campo `role` no filtrado) | [writeup](./mass-assignment-juice-shop/writeup.md) |
| Open Redirect | Skf-labs | 🟡 Media | Open Redirect (CWE-601) · Bypass de filtros "." y "/" · WHATWG URL parsing · Burp Repeater | [writeup](./open-redirect-skf-labs/writeup.md) |
| WebDAV Auth Bypass | bytemark/webdav (BytemarkHosting) | 🟢 Fácil | WebDAV · Digest Auth · Fuerza bruta (davtest + rockyou) · cadaver · Escritura arbitraria de ficheros | [writeup](./webdav-enum-explotacion/writeup.md) |
| XVWA — XPATH Injection | VulnHub | 🟢 Fácil | XPath Injection · Burp Suite · Extracción ciega de datos (blind) · Automatización en Python (requests) | [writeup](./vulnhub/xvwa-xpath-injection/writeup.md) |
| CORS Hijacking | Skf-labs | 🟢 Fácil | CORS misconfiguration · Access-Control-Allow-Origin: * + Credentials: true · Burp Repeater · Exfiltración vía XHR withCredentials | [writeup](./cors-hijacking/writeup.md) |
| Session Puzzling | Skf-labs | 🟡 Media | Session Puzzling · JWT (decodificación de claims) · Burp Suite · Reutilización de cookie de sesión entre flujos (forgot-password → dashboard) | [writeup](./session-puzzling-skf-labs/writeup.md) |
| JWT | Skf-labs | 🟢 Fácil | JWT · alg NONE/NULL cipher bypass · Forja manual de token sin firma · Fuerza bruta de secreto débil HS256 · jwt.io | [writeup](./jwt-skf-labs/writeup.md) |
| Race Condition | Skf-labs | 🟡 Media | TOCTOU race condition · OS Command Injection · Reverse shell · Condición de carrera en escritura/lectura de fichero compartido · Burp Repeater | [writeup](./race-condition-skf-labs/writeup.md) |
| CSS Injection (CSSI) | Skf-labs | 🟢 Fácil | CSS Injection · Escape de bloque `<style>` (`}</style>`) · XSS reflejado · view-source | [writeup](./css-injection-skf-labs/writeup.md) |
| Deserialización YAML (RCE) | Skf-labs | 🟢 Fácil | Deserialización insegura de YAML (PyYAML `yaml.load()` sin SafeLoader) · Payload `!!python/object/apply:subprocess.check_output` · Decodificación de parámetro Base64 · RCE | [writeup](./yaml-deserialization-skf-labs/writeup.md) |
| Deserialización Pickle (RCE) | Skf-labs | 🟢 Fácil | Deserialización insegura de Pickle (`pickle.load()`) · Payload con `__reduce__` + `os.system` · Codificación hexadecimal · Reverse shell | [writeup](./des-pickle-skf-labs/writeup.md) |
| GraphQL — IDOR, Introspection & Mutations | Skf-labs | 🟡 Media | GraphQL IDOR · Introspección de schema (`__schema`) · GraphQL Voyager · Abuso de mutación (`author_id` no validado) · Burp Suite · gobuster | [writeup](./graphql-skf-labs/writeup.md) |

---
 
## 📝 Estructura de writeups
 
Todos los writeups siguen esta plantilla:
 
```
## Reconocimiento
## Enumeración web      ← solo si aplica
## Acceso inicial
## Escalada de privilegios
## Lecciones aprendidas
### Desde el punto de vista del atacante
### Desde el punto de vista del defensor
```
 
---
 
## 🛠️ Herramientas habituales
 
`nmap` `gobuster` `hydra` `netcat` `Metasploit` `Burp Suite` `searchsploit`  
`sudo -l` `linpeas` `GTFOBins` `John the Ripper` `Impacket`
 
---
 
## 📚 Recursos útiles
 
- [GTFOBins](https://gtfobins.github.io) — escalada de privilegios Linux
- [HackTricks](https://book.hacktricks.xyz) — referencia general de pentesting
- [RevShells](https://www.revshells.com) — generador de reverse shells
- [ExploitDB](https://www.exploit-db.com) — base de datos de exploits
