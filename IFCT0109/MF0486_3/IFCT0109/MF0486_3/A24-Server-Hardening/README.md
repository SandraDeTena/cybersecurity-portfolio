<div align="center"><img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF7139,33:FF408D,66:8B5CF6,100:00B8FF&height=220&section=header&text=Server%20Hardening&fontSize=42&fontColor=F1F5F9&animation=fadeIn&fontAlignY=35&desc=A24%20%7C%20Cybersecurity%20Lab&descAlignY=58" width="100%" alt="Server Hardening · A24"/><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&pause=1100&color=00B8FF&center=true&vCenter=true&width=620&lines=Patch+Management+%7C+Vulnerability+Remediation;Linux+Hardening+%7C+Secure+Authentication;Service+Reduction+%7C+Database+Isolation" alt="Patch Management · Linux Hardening · Database Isolation"/>





Sandra De Tena Gómez

Cybersecurity Portfolio · Hands-on Learning


[!\[Evidence\]\(https://img.shields.io/badge/EXPLORE_EVIDENCE-8B5CF6?style=for-the-badge&logo=github&logoColor=white)](./evidencias/)
</div>📑 Contents
- 01 · Lab Overview
- 02 · Security Objectives
- 03 · Lab Environment
- 04 · Patch Management & CVE Analysis
- 05 · Web Authentication Hardening
- 06 · Service Auditing & Telnet Removal
- 07 · MariaDB Network Isolation
- 08 · Security Results
- 09 · Pending Controls & H10
- 10 · Technical Review
- 11 · Risk and Security Impact
- 12 · Evidence Repository
- 13 · Learning Outcomes
- 14 · Conclusions
🎯 01 · Lab Overview
From exposed services to a hardened server.

Este laboratorio pertenece al certificado profesional IFCT0109 de Seguridad Informática. Continúa el análisis de servicios de A23 en el escenario ficticio de una clínica de fisioterapia, Fisios.

En A23 identifiqué cinco puertos TCP accesibles desde Kali. En A24 paso de detectar riesgos a aplicar medidas de seguridad: actualizar componentes, sustituir credenciales de fábrica, retirar servicios innecesarios y limitar la exposición de la base de datos sin impedir su funcionamiento local.

El alcance acreditado comprende los apartados 1, 2 y 3 en Debian. La configuración de SSH/SFTP, la retirada de FTP, la comprobación global H10 y el bastionado de Windows Server se mantienen pendientes de documentación. No se afirma que toda la A24 esté completada.
<div align="center">🟠 Patch Management	🩷 Authentication	🟣 Service Hardening	🔵 Network Isolation
Actualizar OpenSSL	Sustituir contraseña de fábrica	Retirar Telnet	MariaDB solo en loopback
</div>🛡️ 02 · Security Objectives
- Reducir la superficie de ataque preservando la disponibilidad de la aplicación.
- Identificar actualizaciones y relacionarlas con vulnerabilidades CVE.
- Comprobar la versión instalada de OpenSSL después del parche.
- Invalidar credenciales web predeterminadas y verificar la nueva autenticación.
- Comprender hashing, sal y verificación de contraseñas.
- Inventariar sockets de escucha y desinstalar Telnet.
- Restringir MariaDB al propio servidor y verificar accesibilidad y funcionalidad.
🖥️ 03 · Lab Environment
<div align="center">





</div>VM	Sistema	Dirección	Función
V1	Kali Linux	192.168.10.100	Estación de administración y pruebas
V2	Debian · srv-fisios	192.168.10.10	Apache, MariaDB y servicios Linux
V3	Windows Server · dc-fisios	192.168.10.20	Controlador de dominio; fuera del alcance acreditado
Entorno docente virtualizado y autorizado. Las direcciones son privadas. La agenda del ejercicio contiene datos ficticios. El acceso a V2 se realizó desde V1 mediante SSH con la cuenta técnica.
V1 · Kali Linux (192.168.10.100)
       │ SSH / HTTP
       ▼
V2 · srv-fisios (192.168.10.10)
       ├── SSH :22       → Administración
       ├── Apache :80    → Aplicación de gestión
       ├── FTP :21       → Pendiente de sustitución
       ├── Telnet :23    → Eliminado
       └── MariaDB       → 127.0.0.1:3306
🟠 04 · Patch Management & CVE Analysis
4.1 · Actualización del índice APT
ssh tecnico@192.168.10.10
whoami
hostname
sudo apt update
whoami identifica la cuenta activa y hostname el servidor. apt update actualiza los metadatos de los repositorios; no instala ni actualiza paquetes por sí mismo.
<div align="center">
<img src="./evidencias/A24_01-actualizacion-indice-paquetes.webp" width="850" alt="Actualización del índice APT con 51 paquetes actualizables"/>
Evidence 01 · Package Index Refresh
</div>
Resultado: se consultaron los repositorios Debian trixie, trixie-updates y trixie-security; APT informó de 51 paquetes actualizables.
4.2 · Inventario de paquetes
apt list --upgradable
Este comando es el apropiado para identificar paquetes instalados con una nueva versión disponible. Una lista genérica de paquetes no es equivalente.
<div align="center">
<img src="./evidencias/A24_02-auditoria-paquetes-actualizables.webp" width="850" alt="Listado de paquetes APT observado en el laboratorio"/>
Evidence 02 · APT Package Listing
</div>
Limitación de la evidencia: la captura 02 muestra una lista amplia de paquetes y no permite identificar la orden original ni acredita que todos sean actualizables. La cifra de 51 se obtiene de la evidencia 01. Conviene conservar una captura específica de apt list --upgradable con su comando visible.
4.3 · Identificación de vulnerabilidades de OpenSSL
apt changelog openssl
El changelog permite revisar los cambios del paquete y los identificadores CVE asociados a sus correcciones.
<div align="center">
<img src="./evidencias/A24_03-identificacion-cve-openssl.webp" width="850" alt="Changelog de OpenSSL y correcciones CVE"/>
Evidence 03 · CVE Identification
</div>Campo	Resultado observado
Versión del changelog	3.5.10-1~deb13u1
Repositorio	trixie-security
Primer CVE de la lista	CVE-2026-35190
Título mostrado	Out-of-Bounds Read in TLS 1.3 Key-Share Processing with Suite B Certificate Flag
Interpretación	Lectura fuera de límites durante el procesamiento de elementos del intercambio de claves de TLS 1.3.
CVSS	No comprobado; no se atribuye una puntuación sin consultar la ficha del CVE.
Los identificadores y títulos de esta sección se documentan tal como aparecen en el changelog del laboratorio; no constituyen una validación independiente de su ficha pública. CVE identifica la vulnerabilidad; CVSS puntúa su gravedad cuando existe una evaluación publicada. La urgencia del paquete no es una puntuación CVSS.
4.4 · Instalación selectiva del parche
sudo apt install openssl
<div align="center">
<img src="./evidencias/A24_04-instalacion-parche-openssl.webp" width="850" alt="Actualización selectiva de OpenSSL y sus bibliotecas"/>Evidence 04 · Security Patch Installation
</div>Paquete actualizado	Versión anterior	Versión nueva
openssl	3.5.7-1~deb13u2	3.5.10-1~deb13u1
libssl3t64	3.5.7-1~deb13u2	3.5.10-1~deb13u1
openssl-provider-legacy	3.5.7-1~deb13u2	3.5.10-1~deb13u1
Se actualizaron 3 paquetes, con una descarga de 4.322 kB según APT. El resumen indicó 48 paquetes no actualizados. No se ejecutó una actualización general del sistema en clase.
4.5 · Verificación de versión instalada
apt policy openssl
<div align="center">
<img src="./evidencias/A24_05-verificacion-version-openssl.webp" width="850" alt="Versión instalada y candidata de OpenSSL coincidentes"/>Evidence 05 · Patch Verification
</div>Parámetro	Resultado
Instalada	3.5.10-1~deb13u1
Candidata	3.5.10-1~deb13u1
Origen	trixie-security
Resultado verificado: el paquete instalado coincide con la versión candidata en el momento de la captura. Esto no demuestra que todos los paquetes estén al día ni que todos los procesos en ejecución hayan recargado las bibliotecas actualizadas. La actualización general y el reinicio o recarga de servicios deben planificarse.
🩷 05 · Web Authentication Hardening
5.1 · Sustitución de credenciales de fábrica
sudo cat /etc/apache2/gestion.htpasswd
sudo htpasswd /etc/apache2/gestion.htpasswd admin
htpasswd modifica el fichero de credenciales utilizado por Apache. La contraseña se solicita de forma interactiva en lugar de incluirla en la orden.
<div align="center">
<img src="./evidencias/A24_06-cambio-contrasena-aplicacion-web.webp" width="850" alt="Cambio de contraseña de la cuenta web admin"/>
Evidence 06 · Credential Rotation (redacted)
</div>
La respuesta Updating password for user admin confirma la modificación. Las contraseñas y los verificadores completos (hash y sal) deben quedar ocultos en las capturas públicas.
5.2 · Verificación negativa: contraseña de fábrica rechazada
<div align="center">
<img src="./evidencias/A24_07-rechazo-credenciales-predeterminadas.webp" width="850" alt="Respuesta HTTP 401 Unauthorized de Apache"/>Evidence 07 · Authentication Denied
</div>
Tras probar las credenciales de fábrica, la aplicación responde 401 Unauthorized. Esta respuesta indica que no se ha proporcionado una autenticación válida; no equivale a un fallo de disponibilidad del servidor.
5.3 · Verificación positiva: acceso autorizado
<div align="center">
<img src="./evidencias/A24_08-verificacion-autenticacion-web.webp" width="850" alt="Agenda ficticia accesible tras la autenticación"/>Evidence 08 · Authorized Application Access
</div>
Con la nueva contraseña se recupera el acceso a la agenda ficticia del programa de gestión. El servidor Apache y la función de negocio siguen disponibles. La captura identifica expresamente los datos como ficticios.
5.4 · Hashing & Salt
sudo htpasswd /etc/apache2/gestion.htpasswd admin
sudo htpasswd -v /etc/apache2/gestion.htpasswd admin
<div align="center">
<img src="./evidencias/A24_09-verificacion-hash-salt.webp" width="850" alt="Hash diferente y comprobación positiva de contraseña con htpasswd"/>Evidence 09 · Salt & Password Verification (redacted)
</div>
Al volver a introducir la misma contraseña en el ejercicio, htpasswd genera otro verificador. La comprobación devuelve Password for user admin correct.
Formato observado: $apr1$<salt>$<hash>
Contraseña + sal aleatoria → función de hash → verificador
Concepto	Qué significa
Hash	Valor derivado de una contraseña mediante una función de transformación no reversible directamente.
Salt	Valor aleatorio que hace que contraseñas iguales puedan generar verificadores diferentes.
Verificación	Calcular el verificador con la sal almacenada y comparar el resultado.
$apr1$	Formato Apache basado en MD5; se observa en el laboratorio, no se recomienda como formato moderno para nuevas implantaciones.
Riesgo residual: la web permanece en HTTP en el puerto 80. Cambiar la contraseña y almacenarla como hash no cifra su tránsito. HTTPS/TLS sigue siendo una mejora pendiente.
🟣 06 · Service Auditing & Telnet Removal
6.1 · Inventario inicial de servicios
sudo ss -tulpn
Opción	Función
-t	TCP
-u	UDP
-l	Sockets en escucha
-p	Procesos asociados
-n	Direcciones y puertos numéricos
<div align="center">
<img src="./evidencias/A24_10-auditoria-inicial-puertos-linux.webp" width="850" alt="Cinco servicios TCP escuchando antes del bastionado"/>Evidence 10 · Initial Listening Services
</div>Puerto	Servicio / proceso	Estado inicial
21	FTP / vsftpd	Escucha en red
22	SSH / sshd	Escucha IPv4 / IPv6
23	Telnet / inetutils-inetd	Escucha en 0.0.0.0
80	HTTP / apache2	Escucha en red
3306	MariaDB / mariadbd	Escucha en 0.0.0.0
Una dirección de escucha no implica por sí sola que un puerto sea accesible desde cualquier red: también influyen el enrutamiento y el cortafuegos. A23 aportó el escaneo externo inicial.
6.2 · Eliminación del servicio Telnet
sudo apt purge --autoremove inetutils-telnetd
sudo ss -tulpn
<div align="center">
<img src="./evidencias/A24_11-desinstalacion-servicio-telnet.webp" width="850" alt="Desinstalación de Telnet y ausencia del puerto 23 en ss"/>Evidence 11 · Telnet Removal & Verification
</div>
Se retiraron cuatro paquetes: inetutils-telnetd, inetutils-inetd, tcpd y update-inetd. purge elimina también la configuración gestionada por los paquetes y --autoremove elimina dependencias que APT considera innecesarias.

Resultado: el puerto 23 desaparece de la lista de sockets en escucha. SSH continúa disponible en el puerto 22. Telnet transmite la sesión sin cifrado; retirarlo elimina una superficie innecesaria en este escenario.
🔵 07 · MariaDB Network Isolation
7.1 · Configuración inicial y cambio de bind-address
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
<div align="center">
<img src="./evidencias/A24_12-configuracion-bind-address-mariadbA.webp" width="850" alt="Configuración inicial bind-address 0.0.0.0"/>Evidence 12A · Before: All IPv4 Interfaces
<img src="./evidencias/A24_12-configuracion-bind-address-mariadbB.webp" width="850" alt="Configuración modificada bind-address 127.0.0.1"/>
Evidence 12B · After: Localhost Only
</div># Antes
bind-address = 0.0.0.0

# Después
bind-address = 127.0.0.1
- 0.0.0.0: escucha en todas las interfaces IPv4 locales.
- 127.0.0.1: dirección de loopback, accesible desde el propio servidor.
El programa de gestión utiliza la base de datos alojada en V2. Por ello no necesita que MariaDB acepte conexiones TCP por la dirección de red del servidor.
7.2 · Aplicación y verificación del cambio
sudo systemctl restart mariadb
sudo ss -tulpn
<div align="center">
<img src="./evidencias/A24_13-verificacion-escucha-local-mariadb.webp" width="850" alt="MariaDB en escucha exclusivamente en 127.0.0.1:3306"/>Evidence 13 · Local Listening Socket Verification
</div>
systemctl restart reinicia MariaDB para que aplique el nuevo valor. ss comprueba la dirección efectiva de escucha, no solo el contenido del fichero.

Resultado: 127.0.0.1:3306 sustituye a 0.0.0.0:3306. El servicio sigue activo y no escucha en la IP LAN.
7.3 · Verificación funcional y negativa
mariadb -u gestion -p -h 127.0.0.1 -e "SELECT * FROM gestion.citas"
mariadb -u gestion -p -h 192.168.10.10 -e "SELECT * FROM gestion.citas"
<div align="center">
<img src="./evidencias/A24_14-verificacion-acceso-local-base-datos.webp" width="850" alt="Consulta local correcta y conexión a IP de red rechazada por MariaDB"/>Evidence 14 · Local Access Allowed / LAN Address Denied
</div>Parámetro	Función
-u gestion	Usuario de la base de datos
-p	Solicita contraseña de manera interactiva
-h	Dirección de conexión
-e	Ejecuta la sentencia SQL indicada
Prueba	Resultado real
127.0.0.1	Consulta correcta; se muestran 3 citas ficticias.
192.168.10.10	ERROR 2002 (HY000): Can't connect to server ... (115)
La evidencia contiene ambos resultados en una misma imagen, por lo que no se necesita duplicar la captura como E15. Las dos órdenes se ejecutaron desde V2: el segundo resultado prueba la imposibilidad de conectarse a MariaDB mediante su IP LAN desde ese mismo equipo. No sustituye a un escaneo externo posterior desde V1.
📊 08 · Security Results
Control	Antes	Resultado observado
OpenSSL	3.5.7-1~deb13u2	3.5.10-1~deb13u1
Web	Credenciales de fábrica	Cambio y autenticación verificados
Hash	Formato APR1 con sal	Verificador distinto y contraseña válida
FTP · 21	Escucha en red	Sigue en escucha; pendiente
SSH · 22	Escucha en red	Sigue en escucha; configuración pendiente
Telnet · 23	Escucha en red	Eliminado de sockets locales
HTTP · 80	Escucha en red	Disponible; sin HTTPS
MariaDB · 3306	0.0.0.0	Solo 127.0.0.1; consulta local correcta
El inventario local pasa de cinco puertos TCP distintos a cuatro, de los que tres escuchan en direcciones distintas de loopback (21, 22 y 80). La accesibilidad externa posterior debe verificarse desde V1. No se afirma que solo estén abiertos 22 y 80 en este punto.
⏳ 09 · Pending Controls & H10
Fase	Estado de documentación
01 · Parches de seguridad	Verificada actualización selectiva de OpenSSL
02 · Contraseña web	Verificada
03 · Telnet y MariaDB	Verificada
04 · SSH / SFTP y retirada de FTP	Pendiente
05 · Nmap posterior y H10 Linux	Pendiente
06–10 · Defender, GPO, SMB, NTFS, Spooler y H10 Windows	Pendiente
Pruebas previstas, no presentadas como ejecutadas:
# V2: después de configurar SSH
sudo sshd -t
sudo sshd -T | grep -e permitrootlogin -e allowusers

# V1: cuando FTP haya sido sustituido y se haya confirmado SFTP
nmap -p 21,22,23,80,3306 192.168.10.10
La meta de la primera mitad de H10 incluye SSH limitado a las cuentas autorizadas, puerto 22 y web 80 accesibles desde la red de pruebas, y 21, 23 y 3306 no accesibles. Se documentará con las salidas reales al completar el alcance.
🧰 10 · Technical Review
Comando	Para qué sirve
ssh usuario@IP	Acceso remoto cifrado al servidor.
whoami / hostname	Confirmar identidad y equipo.
sudo apt update	Renovar índices de repositorios.
apt list --upgradable	Listar actualizaciones de paquetes instalados.
apt changelog openssl	Consultar cambios y correcciones del paquete.
sudo apt install openssl	Instalar o actualizar el paquete seleccionado y dependencias requeridas.
apt policy openssl	Mostrar versiones instalada y candidata.
htpasswd / htpasswd -v	Actualizar o verificar credenciales del fichero Apache.
sudo ss -tulpn	Identificar sockets en escucha y procesos.
sudo apt purge --autoremove inetutils-telnetd	Eliminar Telnet, configuración asociada y dependencias innecesarias.
sudo nano	Editar un fichero de configuración con privilegios autorizados.
sudo systemctl restart mariadb	Reiniciar el servicio para aplicar la configuración.
mariadb -u ... -p -h ... -e ...	Ejecutar una consulta autenticada contra una dirección concreta.
⚠️ 11 · Risk and Security Impact
Riesgo	Medida aplicada	Situación residual
Vulnerabilidades en OpenSSL	Parche selectivo	Resto de actualizaciones y recarga de procesos pendientes
Credenciales de fábrica	Sustitución y validación	HTTP sin TLS; APR1 no es el formato preferido para nuevas implantaciones
Administración por Telnet	Desinstalación	SSH pendiente de restricciones específicas
Exposición de la base de datos	Escucha solo en loopback	Falta comprobar desde otra máquina y revisar permisos de cuentas SQL
Transferencia FTP sin cifrar	Sustitución planificada	FTP continúa activo en las capturas
La seguridad incluye confidencialidad, integridad y disponibilidad. La verificación positiva de la consulta SQL y de la interfaz web es importante: reducir exposición no debe romper los procesos necesarios de la clínica.
📸 12 · Evidence Repository
Evidencia	Descripción	Archivo
E01	Actualización del índice APT	[View Evidence](./evidencias/A24_01-actualizacion-indice-paquetes.webp)
E02	Listado de paquetes (alcance limitado)	[View Evidence](./evidencias/A24_02-auditoria-paquetes-actualizables.webp)
E03	Identificación de CVE de OpenSSL	[View Evidence](./evidencias/A24_03-identificacion-cve-openssl.webp)
E04	Instalación del parche	[View Evidence](./evidencias/A24_04-instalacion-parche-openssl.webp)
E05	Verificación de versión	[View Evidence](./evidencias/A24_05-verificacion-version-openssl.webp)
E06	Cambio de contraseña (redactada)	[View Evidence](./evidencias/A24_06-cambio-contrasena-aplicacion-web.webp)
E07	Rechazo de credenciales	[View Evidence](./evidencias/A24_07-rechazo-credenciales-predeterminadas.webp)
E08	Autenticación correcta	[View Evidence](./evidencias/A24_08-verificacion-autenticacion-web.webp)
E09	Hash y sal (redactada)	[View Evidence](./evidencias/A24_09-verificacion-hash-salt.webp)
E10	Auditoría de puertos inicial	[View Evidence](./evidencias/A24_10-auditoria-inicial-puertos-linux.webp)
E11	Desinstalación de Telnet	[View Evidence](./evidencias/A24_11-desinstalacion-servicio-telnet.webp)
E12A	MariaDB antes del cambio	[View Evidence](./evidencias/A24_12-configuracion-bind-address-mariadbA.webp)
E12B	MariaDB después del cambio	[View Evidence](./evidencias/A24_12-configuracion-bind-address-mariadbB.webp)
E13	Verificación de escucha local	[View Evidence](./evidencias/A24_13-verificacion-escucha-local-mariadb.webp)
E14	Consulta local correcta y rechazo de IP LAN	[View Evidence](./evidencias/A24_14-verificacion-acceso-local-base-datos.webp)
Las 15 capturas corresponden al alcance docente documentado. Antes de publicar, ocultar los verificadores completos de contraseña de las evidencias 06 y 09 y cualquier dato no ficticio presente en las imágenes. Conservar los comandos y resultados visibles. Los nombres respetan los archivos originales, incluida su extensión .webp.

🎓 13 · Learning Outcomes
- Diferenciar actualizar índices, instalar parches y verificar versiones.
- Relacionar CVE y gestión de vulnerabilidades con el mantenimiento de sistemas.
- Distinguir autenticación, hashing, sal y cifrado de las comunicaciones.
- Interpretar sockets, puertos, procesos y direcciones de escucha.
- Aplicar reducción de superficie de ataque eliminando servicios innecesarios.
- Restringir un servicio al ámbito local manteniendo su funcionalidad.
- Documentar pruebas positivas, negativas y limitaciones de alcance.
🏁 14 · Conclusions
Este laboratorio transforma las observaciones iniciales de A23 en cambios verificables en Debian. Se actualizó OpenSSL, se rechazaron las credenciales web de fábrica, se eliminó Telnet y se restringió MariaDB a loopback. La consulta legítima sobre datos ficticios sigue funcionando y la conexión a la IP LAN falla.

El estado del laboratorio es parcial: quedan pendientes de documentar el endurecimiento de SSH/SFTP, la retirada de FTP, la comprobación externa final y los controles de Windows Server. HTTP sigue siendo un riesgo residual. Las capturas no se utilizan para afirmar resultados que no demuestran.
<div align="center">Sandra De Tena Gómez · Cybersecurity Portfolio

From Development to Defense
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF7139,33:FF408D,66:8B5CF6,100:00B8FF&height=110&section=footer" width="100%" alt="Portfolio footer"/></div>
