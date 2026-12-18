<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF7139,33:FF408D,66:8B5CF6,100:00B8FF&height=220&section=header&text=Server%20Hardening&fontSize=42&fontColor=F1F5F9&animation=fadeIn&fontAlignY=35&desc=A24%20%7C%20Cybersecurity%20Lab&descAlignY=58" width="100%" alt="Server Hardening"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&pause=1100&color=00B8FF&center=true&vCenter=true&width=620&lines=Patch+Management+%7C+Vulnerability+Remediation;Linux+Hardening+%7C+Secure+Authentication;Service+Reduction+%7C+Database+Isolation" alt="Server Hardening"/>

</div>

<p align="center">
  <img src="https://img.shields.io/badge/IFCT0109-Seguridad_Informática-FF7139?style=for-the-badge" alt="IFCT0109"/>
  <img src="https://img.shields.io/badge/MF0486__3-Seguridad-FF408D?style=for-the-badge" alt="MF0486"/>
  <img src="https://img.shields.io/badge/LAB-A24-8B5CF6?style=for-the-badge" alt="A24"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/STATUS-PARTIAL_SCOPE-DBAB09?style=flat-square"/>
  <img src="https://img.shields.io/badge/SCOPE-01--03-8B5CF6?style=flat-square"/>
  <img src="https://img.shields.io/badge/ENVIRONMENT-CONTROLLED_LAB-00B8FF?style=flat-square"/>
</p>

<div align="center">

**Sandra De Tena Gómez**

*Cybersecurity Portfolio · Hands-on Learning*

<a href="https://github.com/SandraDeTena/cybersecurity-portfolio"><img src="https://img.shields.io/badge/CYBERSECURITY_PORTFOLIO-0B1120?style=for-the-badge&logo=github&logoColor=white"/></a>
<a href="./evidencias/"><img src="https://img.shields.io/badge/EXPLORE_EVIDENCE-8B5CF6?style=for-the-badge&logo=github&logoColor=white"/></a>

</div>

---

## 📑 Contents

- [01 · Lab Overview](#section-01)
- [02 · Security Objectives](#section-02)
- [03 · Lab Environment](#section-03)
- [04 · Patch Management & CVE Analysis](#section-04)
- [05 · Web Authentication Hardening](#section-05)
- [06 · Service Auditing & Telnet Removal](#section-06)
- [07 · MariaDB Network Isolation](#section-07)
- [08 · Security Results](#section-08)
- [09 · Pending Controls & H10](#section-09)
- [10 · Technical Review](#section-10)
- [11 · Risk and Security Impact](#section-11)
- [12 · Evidence Repository](#section-12)
- [13 · Learning Outcomes](#section-13)
- [14 · Conclusions](#section-14)

---

<a name="section-01"></a>

## 🎯 01 · Lab Overview

> **From exposed services to a hardened server.**

Este laboratorio forma parte del certificado profesional IFCT0109 de Seguridad Informática.

La actividad simula el bastionado de los sistemas informáticos de Fisios, una clínica ficticia de fisioterapia.

En la actividad anterior, A23, identificamos los servicios expuestos, los protocolos inseguros y los riesgos asociados a la superficie de ataque del servidor.

En A24 pasamos de la fase de auditoría a la fase de tratamiento y corrección de los riesgos identificados.

El alcance documentado comprende los apartados 1, 2 y 3 del servidor Debian. Las fases restantes se incorporarán cuando dispongamos de sus respectivas evidencias.

| 🟠 Patch Management | 🩷 Authentication | 🟣 Service Hardening | 🔵 Network Isolation |
| :---: | :---: | :---: | :---: |
| Actualización de paquetes | Protección de credenciales | Eliminación de servicios | Restricción de MariaDB |
| Análisis de CVE | Hash y salt | Reducción de exposición | Control de conexiones |

---

<a name="section-02"></a>

## 🛡️ 02 · Security Objectives

Los principales objetivos de esta práctica son:

- Identificar actualizaciones de seguridad pendientes.
- Analizar vulnerabilidades mediante identificadores CVE.
- Actualizar componentes vulnerables.
- Verificar la versión instalada de OpenSSL.
- Eliminar credenciales predeterminadas.
- Comprender el funcionamiento del hashing y la sal.
- Identificar los servicios y puertos en escucha.
- Eliminar servicios innecesarios e inseguros.
- Restringir la exposición de la base de datos.
- Mantener la disponibilidad de los servicios necesarios.
- Documentar pruebas de acceso permitido y denegado.

---

<a name="section-03"></a>

## 🖥️ 03 · Lab Environment

<p align="center">
  <img src="https://img.shields.io/badge/Kali_Linux-00B8FF?style=for-the-badge&logo=kalilinux&logoColor=white"/>
  <img src="https://img.shields.io/badge/Debian-FF408D?style=for-the-badge&logo=debian&logoColor=white"/>
  <img src="https://img.shields.io/badge/OpenSSL-8B5CF6?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Apache-FF7139?style=for-the-badge&logo=apache&logoColor=white"/>
  <img src="https://img.shields.io/badge/MariaDB-00B8FF?style=for-the-badge&logo=mariadb&logoColor=white"/>
  <img src="https://img.shields.io/badge/VirtualBox-8B5CF6?style=for-the-badge&logo=virtualbox&logoColor=white"/>
</p>

| Máquina | Sistema | Dirección IP | Función |
| :---: | :--- | :--- | :--- |
| V1 | Kali Linux | 192.168.10.100 | Administración y pruebas de seguridad |
| V2 | Debian · srv-fisios | 192.168.10.10 | Servidor de gestión y base de datos |
| V3 | Windows Server · dc-fisios | 192.168.10.20 | Controlador de dominio |

### Architecture

```text
V1 · Kali Linux
192.168.10.100
        |
        | SSH / HTTP
        |
        v
V2 · srv-fisios
192.168.10.10
        |
        +-- SSH       :22   Administración
        +-- Apache    :80   Gestión de la clínica
        +-- FTP       :21   Pendiente de sustitución
        +-- Telnet    :23   Eliminado
        +-- MariaDB         127.0.0.1:3306
```

Las pruebas se realizan exclusivamente en un laboratorio docente virtualizado y autorizado.

Las direcciones IP son privadas y los datos de pacientes utilizados en las pruebas son ficticios.

---

<a name="section-04"></a>

## 🟠 04 · Patch Management & CVE Analysis

### 4.1 · Actualización del índice APT

Desde Kali accedemos al servidor Debian mediante SSH.

```bash
ssh tecnico@192.168.10.10
whoami
hostname
sudo apt update
```

| Comando | Función |
| :--- | :--- |
| ssh | Establecer una conexión remota cifrada |
| whoami | Identificar al usuario conectado |
| hostname | Identificar el servidor |
| apt update | Actualizar el índice de los repositorios |

<p align="center">
  <img src="./evidencias/A24_01-actualizacion-indice-paquetes%281%29.webp" width="850" alt="Actualización del índice APT"/>
</p>

<p align="center"><em>Evidence 01 · Package Index Refresh</em></p>

#### ¿Qué muestra la evidencia?

- Conexión SSH correcta al servidor srv-fisios.
- Identificación del usuario tecnico.
- Actualización de los repositorios Debian.
- Acceso al repositorio de seguridad trixie-security.
- Identificación de 51 paquetes actualizables.

#### Resultado

| Parámetro | Resultado observado |
| :--- | :--- |
| Sistema | Debian |
| Repositorio de seguridad | trixie-security |
| Paquetes actualizables | 51 |

El comando apt update actualiza los índices de paquetes, pero no instala las actualizaciones.

### 4.2 · Identificación de paquetes

```bash
apt list --upgradable
```

Este comando permite identificar los paquetes instalados que tienen una versión más reciente disponible.

<p align="center">
  <img src="./evidencias/A24_02-auditoria-paquetes-actualizables%281%29.webp" width="850" alt="Listado de paquetes APT"/>
</p>

<p align="center"><em>Evidence 02 · Package Listing</em></p>

La captura muestra un listado general de paquetes disponibles.

No permite acreditar por sí sola que todos los paquetes mostrados sean actualizables, ya que el comando original no aparece visible. La evidencia 01 confirma la existencia de 51 actualizaciones pendientes.

### 4.3 · Identificación de vulnerabilidades CVE

```bash
apt changelog openssl
```

El registro de cambios permite consultar las correcciones incorporadas en las distintas versiones de OpenSSL.

<p align="center">
  <img src="./evidencias/A24_03-identificacion-cve-openssl%281%29.webp" width="850" alt="Identificación de vulnerabilidades CVE de OpenSSL"/>
</p>

<p align="center"><em>Evidence 03 · CVE Identification</em></p>

#### Tabla 1.1 · CVE de OpenSSL

| Campo | Resultado observado |
| :--- | :--- |
| Código CVE | CVE-2026-35190 |
| Título del changelog | Out-of-Bounds Read in TLS 1.3 Key-Share Processing with Suite B Certificate Flag |
| Tipo de vulnerabilidad | Lectura fuera de los límites de memoria |
| Componente | OpenSSL / TLS 1.3 |
| CVSS | No consultado |
| Versión de la actualización | 3.5.10-1~deb13u1 |

Los identificadores y títulos se han obtenido del changelog mostrado en el laboratorio.

#### Conceptos importantes

| Concepto | Significado |
| :--- | :--- |
| CVE | Identificador de una vulnerabilidad conocida |
| CVSS | Sistema de puntuación de gravedad |
| Changelog | Registro de modificaciones de un software |
| Patch | Corrección de un fallo |
| OpenSSL | Biblioteca criptográfica |
| TLS | Protocolo de protección de las comunicaciones |

### 4.4 · Instalación del parche de seguridad

```bash
sudo apt install openssl
```

<p align="center">
  <img src="./evidencias/A24_04-instalacion-parche-openssl%281%29.webp" width="850" alt="Instalación del parche de OpenSSL"/>
</p>

<p align="center"><em>Evidence 04 · Security Patch Installation</em></p>

#### ¿Qué muestra la evidencia?

Se actualizan tres paquetes:

- openssl
- libssl3t64
- openssl-provider-legacy

| Parámetro | Resultado |
| :--- | :--- |
| Versión anterior | 3.5.7-1~deb13u2 |
| Versión nueva | 3.5.10-1~deb13u1 |
| Paquetes actualizados | 3 |
| Paquetes no actualizados | 48 |
| Repositorio | trixie-security |

No se realiza una actualización completa del sistema debido a las limitaciones del entorno docente.

### 4.5 · Verificación de la actualización

```bash
apt policy openssl
```

<p align="center">
  <img src="./evidencias/A24_05-verificacion-version-openssl%281%29.webp" width="850" alt="Verificación de versión OpenSSL"/>
</p>

<p align="center"><em>Evidence 05 · Patch Verification</em></p>

| Parámetro | Resultado observado |
| :--- | :--- |
| Versión instalada | 3.5.10-1~deb13u1 |
| Versión candidata | 3.5.10-1~deb13u1 |
| Repositorio | trixie-security |
| Verificación | Correcta |

La versión instalada coincide con la versión candidata en el momento de la comprobación.

Esto demuestra la actualización selectiva de OpenSSL, pero no significa que todo el sistema esté actualizado ni que los procesos hayan recargado las bibliotecas nuevas.

---

<a name="section-05"></a>

## 🩷 05 · Web Authentication Hardening

### 5.1 · Cambio de credenciales predeterminadas

La aplicación web de gestión utilizaba una cuenta administrativa con credenciales de fábrica.

Para reducir el riesgo, modificamos su contraseña.

```bash
sudo cat /etc/apache2/gestion.htpasswd

sudo htpasswd /etc/apache2/gestion.htpasswd admin
```

<p align="center">
  <img src="./evidencias/A24_06-cambio-contrasena-aplicacion-web%281%29.webp" width="850" alt="Cambio de contraseña de la aplicación web"/>
</p>

<p align="center"><em>Evidence 06 · Credential Rotation</em></p>

#### ¿Qué muestra la evidencia?

- Consulta del fichero de autenticación de Apache.
- Solicitud interactiva de la nueva contraseña.
- Confirmación de la contraseña.
- Modificación del usuario admin.
- Cambio del verificador almacenado.

```text
Updating password for user admin
```

Los valores sensibles del fichero de autenticación se han ocultado en las evidencias destinadas a publicación. No se incluyen las contraseñas.

### 5.2 · Rechazo de las credenciales anteriores

Se accede a la aplicación desde Firefox utilizando las credenciales de fábrica.

<p align="center">
  <img src="./evidencias/A24_07-rechazo-credenciales-predeterminadas%281%29.webp" width="850" alt="Error HTTP 401 Unauthorized"/>
</p>

<p align="center"><em>Evidence 07 · Authentication Denied</em></p>

#### Resultado obtenido

```text
401 Unauthorized
```

El servidor rechaza la autenticación no válida.

La respuesta demuestra que las credenciales anteriores ya no permiten acceder a la aplicación.

### 5.3 · Verificación de la nueva contraseña

<p align="center">
  <img src="./evidencias/A24_08-verificacion-autenticacion-web%281%29.webp" width="850" alt="Acceso autorizado al programa de gestión"/>
</p>

<p align="center"><em>Evidence 08 · Authorized Access</em></p>

#### ¿Qué muestra la evidencia?

- Autenticación correcta.
- Acceso al programa de gestión.
- Visualización de las tres citas ficticias.
- Conservación de la funcionalidad de la aplicación.

| Prueba | Resultado |
| :--- | :--- |
| Contraseña predeterminada | Denegado |
| Nueva contraseña | Permitido |
| Disponibilidad del programa | Correcta |

### 5.4 · Hashing & Salt

```bash
sudo htpasswd /etc/apache2/gestion.htpasswd admin

sudo htpasswd -v /etc/apache2/gestion.htpasswd admin
```

<p align="center">
  <img src="./evidencias/A24_09-verificacion-hash-salt%281%29.webp" width="850" alt="Verificación de contraseña, hash y sal"/>
</p>

<p align="center"><em>Evidence 09 · Hash and Salt Verification</em></p>

Al introducir la misma contraseña durante el ejercicio se obtiene un verificador diferente debido a la generación de una nueva sal aleatoria.

La contraseña continúa siendo válida.

```text
Password for user admin correct.
```

#### Formato observado

```text
$apr1$<salt>$<hash>
```

| Elemento | Función |
| :--- | :--- |
| Hash | Valor derivado de la contraseña |
| Salt | Valor aleatorio que modifica el resultado |
| htpasswd | Herramienta de gestión de credenciales Apache |
| htpasswd -v | Verificación de la contraseña |

El formato APR1 está basado en MD5 y corresponde a la configuración del laboratorio. No se recomienda como formato moderno para nuevas implantaciones.

**Importante:** hashing no es cifrado. La contraseña almacenada mediante un hash no protege las comunicaciones HTTP durante su transmisión. La migración a HTTPS permanece pendiente.

---

<a name="section-06"></a>

## 🟣 06 · Service Auditing & Telnet Removal

### 6.1 · Auditoría inicial de servicios

```bash
sudo ss -tulpn
```

| Opción | Función |
| :--- | :--- |
| -t | Conexiones TCP |
| -u | Conexiones UDP |
| -l | Sockets en escucha |
| -p | Procesos asociados |
| -n | Puertos y direcciones numéricas |

<p align="center">
  <img src="./evidencias/A24_10-auditoria-inicial-puertos-linux%281%29.webp" width="850" alt="Auditoría inicial de servicios Linux"/>
</p>

<p align="center"><em>Evidence 10 · Initial Service Auditing</em></p>

#### Servicios identificados

| Puerto | Protocolo | Proceso | Función |
| :---: | :--- | :--- | :--- |
| 21 | FTP | vsftpd | Transferencia de documentos |
| 22 | SSH | sshd | Administración remota |
| 23 | Telnet | inetutils-inetd | Administración sin cifrado |
| 80 | HTTP | apache2 | Programa de gestión |
| 3306 | MariaDB | mariadbd | Base de datos |

El servidor presenta cinco puertos TCP distintos en escucha.

### 6.2 · Eliminación del protocolo Telnet

Telnet es un protocolo inseguro porque no cifra las credenciales ni el contenido de la sesión.

Su función puede realizarse mediante SSH.

```bash
sudo apt purge --autoremove inetutils-telnetd

sudo ss -tulpn
```

<p align="center">
  <img src="./evidencias/A24_11-desinstalacion-servicio-telnet%281%29.webp" width="850" alt="Desinstalación del servicio Telnet"/>
</p>

<p align="center"><em>Evidence 11 · Telnet Removal</em></p>

#### Paquetes eliminados

- inetutils-telnetd
- inetutils-inetd
- tcpd
- update-inetd

#### Diferencia entre comandos

| Operación | Función |
| :--- | :--- |
| apt remove | Desinstala un paquete |
| apt purge | Elimina el paquete y su configuración gestionada |
| --autoremove | Retira dependencias consideradas innecesarias por APT |

#### Resultado

| Puerto | Antes | Después |
| :---: | :--- | :--- |
| 23/TCP | En escucha | Eliminado de sockets en escucha |
| 22/TCP | En escucha | En escucha |

Hemos reducido la superficie de ataque eliminando un servicio que no era necesario para la misión de la clínica.

---

<a name="section-07"></a>

## 🔵 07 · MariaDB Network Isolation

### 7.1 · Configuración inicial de MariaDB

La base de datos estaba configurada para escuchar en todas las interfaces IPv4 del servidor.

```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

<p align="center">
  <img src="./evidencias/A24_12-configuracion-bind-address-mariadbA%281%29.webp" width="850" alt="Configuración inicial de MariaDB"/>
</p>

<p align="center"><em>Evidence 12A · Before Hardening</em></p>

#### Configuración inicial

```ini
bind-address = 0.0.0.0
```

La dirección 0.0.0.0 permite escuchar en todas las interfaces IPv4 locales.

Esto aumenta la exposición de la base de datos.

### 7.2 · Restricción a localhost

Modificamos el parámetro bind-address.

```ini
bind-address = 127.0.0.1
```

<p align="center">
  <img src="./evidencias/A24_12-configuracion-bind-address-mariadbB%281%29.webp" width="850" alt="Configuración de MariaDB restringida a localhost"/>
</p>

<p align="center"><em>Evidence 12B · After Hardening</em></p>

| Dirección | Significado |
| :--- | :--- |
| 0.0.0.0 | Todas las interfaces IPv4 |
| 127.0.0.1 | Loopback o equipo local |
| 192.168.10.10 | Dirección LAN del servidor |

El programa de gestión y la base de datos se encuentran alojados en el mismo servidor.

Por esta razón, MariaDB no necesita escuchar en su interfaz de red.

### 7.3 · Reinicio y verificación del servicio

```bash
sudo systemctl restart mariadb

sudo ss -tulpn
```

<p align="center">
  <img src="./evidencias/A24_13-verificacion-escucha-local-mariadb%281%29.webp" width="850" alt="Verificación de escucha local de MariaDB"/>
</p>

<p align="center"><em>Evidence 13 · Local Listening Verification</em></p>

#### Resultado observado

```text
127.0.0.1:3306
```

| Antes | Después |
| :--- | :--- |
| 0.0.0.0:3306 | 127.0.0.1:3306 |
| Escucha en interfaces IPv4 | Escucha exclusivamente local |
| Mayor exposición | Exposición reducida |

### 7.4 · Verificación funcional de la base de datos

Primero se realiza una conexión local.

```bash
mariadb -u gestion -p -h 127.0.0.1 -e "SELECT * FROM gestion.citas"
```

Después se intenta conectar utilizando la dirección LAN del servidor.

```bash
mariadb -u gestion -p -h 192.168.10.10 -e "SELECT * FROM gestion.citas"
```

<p align="center">
  <img src="./evidencias/A24_14-verificacion-acceso-local-base-datos%281%29.webp" width="850" alt="Acceso local permitido y acceso mediante IP LAN denegado"/>
</p>

<p align="center"><em>Evidence 14 · Database Access Verification</em></p>

#### Parámetros del comando MariaDB

| Parámetro | Función |
| :--- | :--- |
| -u | Usuario |
| -p | Solicitar contraseña |
| -h | Dirección del servidor |
| -e | Ejecutar una consulta SQL |

#### Resultado observado

| Dirección | Resultado |
| :--- | :--- |
| 127.0.0.1 | Acceso correcto y tres citas ficticias |
| 192.168.10.10 | ERROR 2002 · Can't connect to server |

Las dos pruebas se realizan desde Debian.

La conexión mediante localhost funciona correctamente, mientras que la conexión a la IP LAN es rechazada.

Esto confirma el funcionamiento de la restricción local, aunque permanece pendiente el escaneo externo posterior desde Kali.

### Database Isolation

```text
ANTES

Red local
    |
    v
MariaDB 0.0.0.0:3306
    ^
    |
Aplicación web


DESPUÉS

Red local
    |
    X
    |
MariaDB 127.0.0.1:3306
    ^
    |
Aplicación web
```

La aplicación conserva el acceso a la base de datos sin necesidad de que MariaDB esté expuesto a la red.

---

<a name="section-08"></a>

## 📊 08 · Security Results

| Control | Antes | Después |
| :--- | :--- | :--- |
| OpenSSL | 3.5.7-1~deb13u2 | 3.5.10-1~deb13u1 |
| Credenciales web | Predeterminadas | Modificadas |
| Autenticación | Contraseña de fábrica | Nueva contraseña validada |
| Hash | Verificador inicial | Verificador modificado |
| Telnet | Activo | Eliminado |
| MariaDB | Escucha en todas las interfaces IPv4 | Escucha local |
| Programa de gestión | Disponible | Disponible |

### Port Exposure

| Puerto | Servicio | Estado observado después |
| :---: | :--- | :--- |
| 21 | FTP | En escucha, pendiente de sustitución |
| 22 | SSH | En escucha, pendiente de restricciones |
| 23 | Telnet | Eliminado |
| 80 | HTTP | En escucha, sin TLS |
| 3306 | MariaDB | Restringido a localhost |

```text
Initial listening TCP ports  : 5
Remaining TCP port numbers  : 4
Network-facing listen ports : 3
```

Estos resultados proceden del inventario local de sockets. La exposición desde otras máquinas deberá validarse mediante Nmap.

---

<a name="section-09"></a>

## ⏳ 09 · Pending Controls & H10

| Apartado | Actividad | Estado |
| :---: | :--- | :--- |
| 01 | Actualización de OpenSSL | ✅ Verificado |
| 02 | Cambio de contraseña web | ✅ Verificado |
| 03 | Eliminación de Telnet | ✅ Verificado |
| 03 | Restricción de MariaDB | ✅ Verificado |
| 04 | Bastionado de SSH | ⏳ Pendiente |
| 04 | Sustitución de FTP por SFTP | ⏳ Pendiente |
| 05 | Escaneo final Nmap | ⏳ Pendiente |
| 06 | Microsoft Defender | ⏳ Pendiente |
| 07 | Actualizaciones Windows y GPO | ⏳ Pendiente |
| 08 | Permisos SMB y NTFS | ⏳ Pendiente |
| 09 | Deshabilitación Print Spooler | ⏳ Pendiente |
| H10 | Comprobación final | ⏳ Pendiente |

Los apartados pendientes no se presentan como realizados porque todavía no se dispone de las correspondientes evidencias.

### Comprobaciones previstas

```bash
sudo sshd -T | grep -e permitrootlogin -e allowusers
```

```bash
nmap -p 21,22,23,80,3306 192.168.10.10
```

Estos comandos se utilizarán en la comprobación final de H10 cuando hayan concluido todas las medidas de seguridad de Debian.

---

<a name="section-10"></a>

## 🧰 10 · Technical Review

### Command Reference

| Comando | Para qué sirve |
| :--- | :--- |
| ssh | Conexión remota cifrada |
| whoami | Identificar al usuario |
| hostname | Identificar al equipo |
| apt update | Actualizar índices |
| apt list --upgradable | Listar actualizaciones pendientes |
| apt changelog | Consultar cambios y correcciones |
| apt install | Instalar o actualizar paquetes |
| apt policy | Consultar versiones de paquetes |
| htpasswd | Gestionar contraseñas Apache |
| htpasswd -v | Verificar contraseñas |
| ss -tulpn | Identificar servicios en escucha |
| apt purge | Desinstalar paquetes y configuración |
| nano | Editar archivos de configuración |
| systemctl restart | Reiniciar un servicio |
| mariadb | Conectar y consultar una base de datos |
| SELECT | Consultar información mediante SQL |

### Security Fundamentals

| Concepto | Definición |
| :--- | :--- |
| Hardening | Bastionado de un sistema |
| Attack Surface | Conjunto de puntos susceptibles de ataque |
| Patch Management | Gestión de actualizaciones y correcciones |
| Least Privilege | Conceder únicamente los permisos necesarios |
| Credential Rotation | Sustitución de credenciales |
| Hashing | Generación de un valor derivado mediante una función hash |
| Salt | Valor aleatorio añadido al proceso de hashing |
| Loopback | Interfaz de comunicación local del equipo |
| Service Reduction | Eliminación de servicios innecesarios |
| Defense in Depth | Aplicación de diferentes capas de protección |

---

<a name="section-11"></a>

## ⚠️ 11 · Risk and Security Impact

| Riesgo identificado | Medida aplicada | Situación residual |
| :--- | :--- | :--- |
| Vulnerabilidades en OpenSSL | Actualización selectiva | Resto de actualizaciones pendientes |
| Credenciales débiles | Cambio de contraseña | Mejorar almacenamiento y transporte |
| Telnet sin cifrado | Desinstalación | SSH pendiente de bastionado |
| Base de datos expuesta | Restricción a localhost | Escaneo externo pendiente |
| HTTP sin cifrado | Identificado | Migración a HTTPS pendiente |
| FTP sin cifrado | Identificado | Sustitución por SFTP pendiente |

### Relación con la tríada CIA

<p align="center">
  <img src="https://img.shields.io/badge/CONFIDENTIALITY-FF7139?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/INTEGRITY-FF408D?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/AVAILABILITY-8B5CF6?style=for-the-badge"/>
</p>

- **Confidencialidad:** reducción de la exposición de MariaDB y protección de credenciales.
- **Integridad:** corrección de vulnerabilidades y reducción de accesos no autorizados.
- **Disponibilidad:** mantenimiento del programa de gestión y de las consultas locales.

El bastionado debe reducir los riesgos sin impedir el funcionamiento legítimo de la organización.

---

<a name="section-12"></a>

## 📸 12 · Evidence Repository

| Evidencia | Descripción | Archivo |
| :---: | :--- | :---: |
| E01 | Actualización del índice APT | [View Evidence](./evidencias/A24_01-actualizacion-indice-paquetes%281%29.webp) |
| E02 | Listado de paquetes | [View Evidence](./evidencias/A24_02-auditoria-paquetes-actualizables%281%29.webp) |
| E03 | Identificación de CVE | [View Evidence](./evidencias/A24_03-identificacion-cve-openssl%281%29.webp) |
| E04 | Instalación del parche OpenSSL | [View Evidence](./evidencias/A24_04-instalacion-parche-openssl%281%29.webp) |
| E05 | Verificación de versión | [View Evidence](./evidencias/A24_05-verificacion-version-openssl%281%29.webp) |
| E06 | Cambio de contraseña | [View Evidence](./evidencias/A24_06-cambio-contrasena-aplicacion-web%281%29.webp) |
| E07 | Rechazo de credenciales | [View Evidence](./evidencias/A24_07-rechazo-credenciales-predeterminadas%281%29.webp) |
| E08 | Autenticación correcta | [View Evidence](./evidencias/A24_08-verificacion-autenticacion-web%281%29.webp) |
| E09 | Verificación de hash y sal | [View Evidence](./evidencias/A24_09-verificacion-hash-salt%281%29.webp) |
| E10 | Auditoría inicial de puertos | [View Evidence](./evidencias/A24_10-auditoria-inicial-puertos-linux%281%29.webp) |
| E11 | Eliminación de Telnet | [View Evidence](./evidencias/A24_11-desinstalacion-servicio-telnet%281%29.webp) |
| E12A | MariaDB antes del bastionado | [View Evidence](./evidencias/A24_12-configuracion-bind-address-mariadbA%281%29.webp) |
| E12B | MariaDB después del bastionado | [View Evidence](./evidencias/A24_12-configuracion-bind-address-mariadbB%281%29.webp) |
| E13 | Verificación de escucha local | [View Evidence](./evidencias/A24_13-verificacion-escucha-local-mariadb%281%29.webp) |
| E14 | Verificación de acceso a MariaDB | [View Evidence](./evidencias/A24_14-verificacion-acceso-local-base-datos%281%29.webp) |

Se conservan 15 evidencias gráficas correspondientes al alcance realizado en el laboratorio.

Las capturas utilizan datos ficticios. Los verificadores de contraseñas se han ocultado en las imágenes destinadas a publicación; antes de subirlas debe comprobarse que no quedan fragmentos sensibles legibles.

---

<a name="section-13"></a>

## 🎓 13 · Learning Outcomes

Durante esta práctica he aprendido a:

- Administrar un servidor Debian mediante SSH.
- Identificar y aplicar actualizaciones de seguridad.
- Interpretar registros de cambios de paquetes.
- Identificar vulnerabilidades mediante CVE.
- Comprender la diferencia entre CVE y CVSS.
- Verificar versiones instaladas y candidatas.
- Sustituir credenciales predeterminadas.
- Comprender el funcionamiento del hashing y la sal.
- Realizar pruebas positivas y negativas de autenticación.
- Identificar procesos y puertos en escucha.
- Desinstalar servicios innecesarios.
- Editar archivos de configuración Linux.
- Reiniciar y verificar servicios.
- Restringir MariaDB mediante bind-address.
- Comprobar la disponibilidad de una aplicación.
- Aplicar medidas de reducción de superficie de ataque.
- Documentar resultados y riesgos residuales.

---

<a name="section-14"></a>

## 🏁 14 · Conclusions

La actividad A24 permite transformar los resultados de una auditoría de seguridad en medidas concretas de protección.

Durante el alcance realizado se ha actualizado OpenSSL, modificado las credenciales predeterminadas, eliminado Telnet y restringido MariaDB al propio servidor.

La comprobación de la aplicación web y de la consulta local a la base de datos demuestra que las medidas aplicadas no han impedido el funcionamiento de los servicios necesarios.

Esta práctica refuerza conceptos de administración Linux, gestión de vulnerabilidades, bastionado, protección de credenciales y reducción de la superficie de ataque.

El alcance documentado es parcial. Las medidas restantes de SSH, SFTP, Windows Server y la comprobación final H10 se incorporarán posteriormente.

---

<div align="center">

**Sandra De Tena Gómez**

**Cybersecurity Portfolio**

*From Development to Defense*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF7139,33:FF408D,66:8B5CF6,100:00B8FF&height=110&section=footer" width="100%"/>

</div>
