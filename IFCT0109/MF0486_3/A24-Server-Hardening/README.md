![Server Hardening](https://capsule-render.vercel.app/api?type=waving&color=0:FF7139,33:FF408D,66:8B5CF6,100:00B8FF&height=220&section=header&text=Server%20Hardening&fontSize=42&fontColor=F1F5F9&animation=fadeIn&fontAlignY=35&desc=A24%20%7C%20Cybersecurity%20Lab&descAlignY=58)

![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&pause=1100&color=00B8FF&center=true&width=750&lines=Linux+%26+Windows+Server+Hardening;Vulnerability+Remediation+%7C+Patch+Management;Access+Control+%7C+Security+Auditing;Defense+in+Depth+%7C+Cybersecurity+Lab)

# 🛡️ A24 — Server Hardening

![IFCT0109](https://img.shields.io/badge/IFCT0109-Seguridad_Informática-FF7139?style=for-the-badge)
![MF0486](https://img.shields.io/badge/MF0486__3-Seguridad-FF408D?style=for-the-badge)
![A24](https://img.shields.io/badge/LAB-A24-8B5CF6?style=for-the-badge)
![Status](https://img.shields.io/badge/STATUS-COMPLETED-2EA44F?style=flat-square)
![Environment](https://img.shields.io/badge/ENVIRONMENT-CONTROLLED_LAB-00B8FF?style=flat-square)
![Evidence](https://img.shields.io/badge/EVIDENCES-43-8B5CF6?style=flat-square)

**Sandra De Tena Gómez**

*Cybersecurity Portfolio · Hands-on Learning*

[![Portfolio](https://img.shields.io/badge/CYBERSECURITY_PORTFOLIO-0B1120?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SandraDeTena/cybersecurity-portfolio)

[![Evidence Repository](https://img.shields.io/badge/EXPLORE_EVIDENCE-8B5CF6?style=for-the-badge&logo=github&logoColor=white)](./evidencias/)

---

## 📑 Contents

- [01. Lab Overview](#01-lab-overview)
- [02. Security Objectives](#02-security-objectives)
- [03. Lab Environment](#03-lab-environment)
- [04. Patch Management and CVE Analysis](#04-patch-management-and-cve-analysis)
- [05. Web Authentication Hardening](#05-web-authentication-hardening)
- [06. Service Auditing and Telnet Removal](#06-service-auditing-and-telnet-removal)
- [07. MariaDB Network Isolation](#07-mariadb-network-isolation)
- [08. SSH and FTP Hardening](#08-ssh-and-ftp-hardening)
- [09. Microsoft Defender](#09-microsoft-defender)
- [10. Windows Patch Management and GPO](#10-windows-patch-management-and-gpo)
- [11. SMB and NTFS Access Control](#11-smb-and-ntfs-access-control)
- [12. Security Event Auditing](#12-security-event-auditing)
- [13. Print Spooler Hardening](#13-print-spooler-hardening)
- [14. Security Results and H10](#14-security-results-and-h10)
- [15. Evidence Repository](#15-evidence-repository)
- [16. Learning Outcomes and Conclusions](#16-learning-outcomes-and-conclusions)

---

## 01 Lab Overview

![Hardening](https://img.shields.io/badge/SECURITY-SERVER_HARDENING-FF7139?style=for-the-badge)

> From exposed services to hardened infrastructure.

Esta práctica forma parte del certificado profesional **IFCT0109 — Seguridad Informática**, correspondiente al módulo formativo **MF0486_3**.

El escenario reproduce la infraestructura informática de **Fisios**, una clínica ficticia de fisioterapia que dispone de un servidor de aplicaciones Linux y un controlador de dominio Windows Server.

En la actividad anterior, A23, se identificaron servicios expuestos, configuraciones inseguras y posibles riesgos asociados a la superficie de ataque.

En A24 se aplican medidas de bastionado destinadas a reducir esos riesgos, mantener la disponibilidad de los servicios necesarios y mejorar el control de acceso a los recursos corporativos.

| Área | Medidas aplicadas |
| :--- | :--- |
| Patch Management | Actualización de componentes vulnerables |
| Authentication | Sustitución de credenciales predeterminadas |
| Linux Hardening | Eliminación de servicios innecesarios |
| Database Security | Restricción de conexiones a MariaDB |
| Endpoint Security | Protección mediante Microsoft Defender |
| Active Directory | Gestión de grupos y directivas GPO |
| Access Control | Restricción de permisos SMB y NTFS |
| Security Auditing | Registro de accesos autorizados y denegados |
| Service Hardening | Desactivación de Print Spooler |

---

## 02 Security Objectives

Los principales objetivos de esta actividad son:

- Identificar actualizaciones de seguridad pendientes.
- Analizar vulnerabilidades mediante identificadores CVE.
- Aplicar parches de seguridad.
- Verificar las versiones de los componentes actualizados.
- Sustituir credenciales predeterminadas.
- Comprender el funcionamiento del hashing y la sal.
- Eliminar servicios y protocolos innecesarios.
- Reducir la exposición de la base de datos.
- Mantener la administración mediante SSH.
- Sustituir FTP por mecanismos de transferencia seguros.
- Comprobar la protección antimalware de Windows Server.
- Gestionar actualizaciones mediante directivas de grupo.
- Aplicar el principio de mínimo privilegio.
- Restringir el acceso a información confidencial.
- Registrar eventos de seguridad.
- Deshabilitar servicios innecesarios en el controlador de dominio.
- Verificar los resultados mediante evidencias técnicas.

---

## 03 Lab Environment

![Kali](https://img.shields.io/badge/Kali_Linux-00B8FF?style=for-the-badge&logo=kalilinux&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-FF408D?style=for-the-badge&logo=debian&logoColor=white)
![Windows](https://img.shields.io/badge/Windows_Server_2025-0078D4?style=for-the-badge)
![VirtualBox](https://img.shields.io/badge/VirtualBox-8B5CF6?style=for-the-badge&logo=virtualbox&logoColor=white)

### 3.1 Máquinas virtuales

| Máquina | Sistema operativo | IP | Función |
| :---: | :--- | :--- | :--- |
| V1 | Kali Linux | 192.168.10.100 | Auditoría y pruebas de seguridad |
| V2 | Debian — srv-fisios | 192.168.10.10 | Aplicación web y base de datos |
| V3 | Windows Server — dc-fisios | 192.168.10.20 | Controlador de dominio |

### 3.2 Arquitectura del laboratorio

```text
                    LABORATORIO FISIOS
                     192.168.10.0/24

                         V1
                      Kali Linux
                    192.168.10.100
                           |
              +------------+------------+
              |                         |
              v                         v
             V2                        V3
           Debian               Windows Server 2025
       192.168.10.10              192.168.10.20
         srv-fisios                 dc-fisios
              |                         |
        + Apache                   + Active Directory
        + MariaDB                  + DNS
        + OpenSSH                  + SMB / NTFS
        + Aplicación web           + Microsoft Defender
                                   + Group Policy
```

### 3.3 Tecnologías y herramientas

| Tecnología | Utilización |
| :--- | :--- |
| APT | Gestión de paquetes Linux |
| OpenSSL | Componentes y bibliotecas criptográficas |
| Apache | Servidor web |
| MariaDB | Base de datos |
| OpenSSH | Administración remota |
| Nmap | Auditoría de puertos |
| PowerShell | Administración de Windows |
| Active Directory | Gestión de identidades |
| Group Policy | Configuración centralizada |
| Microsoft Defender | Protección antimalware |
| Event Viewer | Auditoría de eventos |
| VirtualBox | Virtualización del laboratorio |

> Todas las pruebas se realizan en un entorno docente, controlado y autorizado. Los datos utilizados son ficticios.

---

## 04 Patch Management and CVE Analysis

![Patch Management](https://img.shields.io/badge/01-PATCH_MANAGEMENT-FF7139?style=for-the-badge)

### 4.1 Actualización del índice de paquetes

Desde Kali Linux se establece una conexión SSH con el servidor Debian utilizando la cuenta de administración técnica.

```bash
ssh tecnico@192.168.10.10
whoami
hostname
sudo apt update
```

![Evidencia 01 - Actualización del índice de paquetes](./evidencias/A24_01-actualizacion-indice-paquetes.png)

*Evidencia 01 — Actualización del índice de paquetes APT.*

El comando `apt update` actualiza la información disponible sobre paquetes y repositorios.

Resultado observado:

```text
Se pueden actualizar 51 paquetes.
```

Este comando no instala automáticamente las actualizaciones.

### 4.2 Identificación de paquetes

Para identificar los paquetes pendientes de actualización se utiliza:

```bash
apt list --upgradable
```

![Evidencia 02 - Auditoría de paquetes](./evidencias/A24_02-auditoria-paquetes-actualizables.png)

*Evidencia 02 — Consulta del listado de paquetes.*

La captura muestra un listado de paquetes disponibles. El número de actualizaciones pendientes queda acreditado en la evidencia anterior.

### 4.3 Identificación de vulnerabilidades CVE

Se consulta el historial de cambios del paquete OpenSSL.

```bash
apt changelog openssl
```

![Evidencia 03 - Identificación de CVE](./evidencias/A24_03-identificacion-cve-openssl.png)

*Evidencia 03 — Análisis del historial de cambios y vulnerabilidades de OpenSSL.*

Entre las vulnerabilidades recogidas en el historial consultado se encuentra la siguiente:

| Campo | Descripción |
| :--- | :--- |
| Identificador | CVE-2026-35190 |
| Componente | OpenSSL |
| Protocolo relacionado | TLS 1.3 |
| Tipo de vulnerabilidad | Lectura fuera de límites |
| Versión del changelog | 3.5.10-1~deb13u1 |

Un identificador CVE permite identificar públicamente una vulnerabilidad y relacionarla con las medidas correctivas correspondientes.

### 4.4 Instalación del parche de seguridad

Se realiza una actualización selectiva de OpenSSL.

```bash
sudo apt install openssl
```

![Evidencia 04 - Instalación del parche de OpenSSL](./evidencias/A24_04-instalacion-parche-openssl.png)

*Evidencia 04 — Instalación de la actualización de seguridad.*

Se actualizan los siguientes componentes:

- openssl
- libssl3t64
- openssl-provider-legacy

| Resultado | Cantidad |
| :--- | :---: |
| Paquetes actualizados | 3 |
| Paquetes nuevos | 0 |
| Paquetes eliminados | 0 |
| Actualizaciones restantes | 48 |

### 4.5 Verificación de la versión instalada

```bash
apt policy openssl
```

![Evidencia 05 - Verificación de la versión de OpenSSL](./evidencias/A24_05-verificacion-version-openssl.png)

*Evidencia 05 — Comprobación de la versión instalada.*

| Control | Antes | Después |
| :--- | :--- | :--- |
| OpenSSL | 3.5.7-1~deb13u2 | 3.5.10-1~deb13u1 |
| Actualización selectiva | Pendiente | Aplicada |
| Versión instalada y candidata | Diferentes | Coincidentes |

**Resultado:** la actualización selectiva de OpenSSL se ha completado correctamente.

---

## 05 Web Authentication Hardening

![Authentication](https://img.shields.io/badge/02-AUTHENTICATION-FF408D?style=for-the-badge)

### 5.1 Cambio de credenciales predeterminadas

La aplicación de gestión utiliza autenticación HTTP mediante Apache y un archivo de contraseñas.

Archivo de configuración:

```text
/etc/apache2/gestion.htpasswd
```

Se modifica la contraseña de la cuenta `admin`.

```bash
sudo htpasswd /etc/apache2/gestion.htpasswd admin
```

![Evidencia 06 - Cambio de contraseña](./evidencias/A24_06-cambio-contrasena-aplicacion-web.png)

*Evidencia 06 — Modificación de las credenciales de la aplicación web.*

Las contraseñas y sus verificadores deben mantenerse protegidos y no publicarse en el repositorio.

### 5.2 Rechazo de credenciales anteriores

Se comprueba que las credenciales anteriores dejan de permitir el acceso a la aplicación.

![Evidencia 07 - Rechazo de credenciales predeterminadas](./evidencias/A24_07-rechazo-credenciales-predeterminadas.png)

*Evidencia 07 — Respuesta HTTP 401 Unauthorized.*

Resultado:

```text
401 Unauthorized
```

La aplicación rechaza el acceso cuando las credenciales proporcionadas no son válidas.

### 5.3 Verificación de la autenticación correcta

Se accede nuevamente utilizando las credenciales actualizadas.

![Evidencia 08 - Autenticación correcta](./evidencias/A24_08-verificacion-autenticacion-web.png)

*Evidencia 08 — Acceso autorizado al programa de gestión.*

La aplicación muestra correctamente la agenda de la clínica con datos ficticios.

### 5.4 Verificación de hash y sal

```bash
sudo htpasswd -v /etc/apache2/gestion.htpasswd admin
```

![Evidencia 09 - Verificación de hash y sal](./evidencias/A24_09-verificacion-hash-salt.png)

*Evidencia 09 — Comprobación de la contraseña actualizada.*

Resultado observado:

```text
Password for user admin correct.
```

| Concepto | Descripción |
| :--- | :--- |
| Hash | Representación derivada de una contraseña mediante un algoritmo |
| Salt | Valor adicional utilizado al calcular el hash |
| Verificación | Comprobación de que la contraseña introducida coincide con el verificador almacenado |

### 5.5 Consideraciones de seguridad

Proteger las contraseñas almacenadas no equivale a proteger las comunicaciones entre cliente y servidor.

La aplicación todavía utiliza HTTP sobre el puerto 80. La implantación de HTTPS constituye una mejora de seguridad pendiente.

| Prueba | Resultado |
| :--- | :--- |
| Credenciales anteriores | Rechazadas |
| Credenciales actualizadas | Permitidas |
| Verificación mediante htpasswd | Correcta |
| Disponibilidad de la aplicación | Conservada |
| Cifrado HTTPS | No acreditado |

---

## 06 Service Auditing and Telnet Removal

![Linux Hardening](https://img.shields.io/badge/03-LINUX_HARDENING-8B5CF6?style=for-the-badge)

### 6.1 Auditoría inicial de servicios

Se identifican los servicios activos y los puertos en escucha.

```bash
sudo ss -tulpn
```

![Evidencia 10 - Auditoría inicial de puertos Linux](./evidencias/A24_10-auditoria-inicial-puertos-linux.png)

*Evidencia 10 — Inventario inicial de servicios en escucha.*

| Puerto TCP | Servicio | Función |
| :---: | :--- | :--- |
| 21 | FTP | Transferencia de archivos |
| 22 | SSH | Administración remota |
| 23 | Telnet | Administración remota sin cifrado |
| 80 | HTTP | Aplicación web |
| 3306 | MariaDB | Base de datos |

Telnet, FTP y la exposición de MariaDB amplían innecesariamente la superficie de ataque del servidor.

### 6.2 Desinstalación de Telnet

```bash
sudo apt purge --autoremove inetutils-telnetd
sudo ss -tulpn
```

![Evidencia 11 - Desinstalación del servicio Telnet](./evidencias/A24_11-desinstalacion-servicio-telnet.png)

*Evidencia 11 — Eliminación de Telnet y verificación de servicios.*

Componentes eliminados:

- inetutils-telnetd
- inetutils-inetd
- tcpd
- update-inetd

### 6.3 Resultado del bastionado

| Servicio | Antes | Después |
| :--- | :--- | :--- |
| Telnet TCP 23 | En escucha | Eliminado |
| SSH TCP 22 | En escucha | Disponible |

La eliminación de Telnet permite reducir la superficie de ataque manteniendo SSH como mecanismo de administración remota.

---

## 07 MariaDB Network Isolation

![Database Security](https://img.shields.io/badge/04-DATABASE_SECURITY-00B8FF?style=for-the-badge&logo=mariadb&logoColor=white)

### 7.1 Configuración inicial

Se revisa el archivo de configuración de MariaDB.

```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

Configuración inicial:

```ini
bind-address = 0.0.0.0
```

![Evidencia 12A - Configuración inicial de MariaDB](./evidencias/A24_12-configuracion-bind-address-mariadbA.png)

*Evidencia 12A — MariaDB configurada para escuchar en todas las interfaces IPv4.*

### 7.2 Restricción a localhost

Se modifica el parámetro `bind-address`.

```ini
bind-address = 127.0.0.1
```

![Evidencia 12B - Restricción de MariaDB](./evidencias/A24_12-configuracion-bind-address-mariadbB.png)

*Evidencia 12B — Configuración de MariaDB en la interfaz loopback.*

### 7.3 Reinicio y verificación

```bash
sudo systemctl restart mariadb
sudo ss -tulpn
```

![Evidencia 13 - Verificación de escucha local](./evidencias/A24_13-verificacion-escucha-local-mariadb.png)

*Evidencia 13 — MariaDB escucha únicamente en localhost.*

Resultado:

```text
127.0.0.1:3306
```

### 7.4 Verificación funcional de la base de datos

Se comprueba que la consulta funciona mediante la interfaz local.

```bash
mariadb -u gestion -p -h 127.0.0.1 -e "SELECT * FROM gestion.citas"
```

Se repite la prueba utilizando la dirección IP LAN del servidor.

```bash
mariadb -u gestion -p -h 192.168.10.10 -e "SELECT * FROM gestion.citas"
```

![Evidencia 14 - Verificación del acceso local a MariaDB](./evidencias/A24_14-verificacion-acceso-local-base-datos.png)

*Evidencia 14 — Acceso local permitido y conexión a la IP LAN rechazada.*

| Dirección | Resultado |
| :--- | :--- |
| 127.0.0.1 | Consulta SQL correcta |
| 192.168.10.10 | ERROR 2002 — conexión rechazada |

### 7.5 Arquitectura antes y después

```text
ANTES

Red del laboratorio
        |
        v
MariaDB 0.0.0.0:3306
        ^
        |
Aplicación web


DESPUÉS

Red del laboratorio
        |
        X
MariaDB 127.0.0.1:3306
        ^
        |
Aplicación web local
```

La base de datos continúa prestando servicio a la aplicación local sin necesidad de escuchar en las interfaces de red externas.

---

## 08 SSH and FTP Hardening

![SSH Hardening](https://img.shields.io/badge/05-SECURE_REMOTE_ACCESS-FF7139?style=for-the-badge&logo=linux&logoColor=white)

### 8.1 Auditoría inicial de SSH

Se comprueba el acceso de la cuenta Pablo al servidor Debian.

```bash
ssh pablo@192.168.10.10
whoami
hostname
exit
```

Se intenta consultar la configuración de SSH mediante sudo.

```bash
sudo sshd -T | grep -e permitrootlogin -e allowusers
```

![Evidencia 16 - Auditoría inicial de accesos SSH](./evidencias/A24_16-auditoria-inicial-accesos-ssh.png)

*Evidencia 16 — Comprobación de acceso SSH y privilegios de Pablo.*

La evidencia muestra que:

- Pablo puede iniciar una sesión SSH en la comprobación inicial.
- La cuenta no dispone de privilegios sudo.
- No se puede consultar la configuración efectiva de SSH mediante sudo desde esa cuenta.

### 8.2 Restricción de cuentas SSH

La configuración de bastionado prevista limita las cuentas autorizadas y deshabilita el acceso directo de root.

```text
PermitRootLogin no
AllowUsers tecnico soporte escaner
```

La verificación debe realizarse mediante la consulta de la configuración efectiva y pruebas positivas y negativas de autenticación.

La captura 16 acredita la auditoría inicial, no la aplicación definitiva de esta lista de acceso.

### 8.3 Eliminación de FTP

FTP transmite las comunicaciones sin el cifrado proporcionado por SSH.

La retirada del servicio se realiza mediante:

```bash
sudo apt purge vsftpd
sudo ss -tulpn
```

La eliminación de FTP se comprueba posteriormente durante la transición a la actividad A25.

SFTP constituye una alternativa para mantener la transferencia de archivos a través de SSH.

| Protocolo | Puerto | Situación |
| :--- | :---: | :--- |
| Telnet | 23 | Eliminado |
| FTP | 21 | Eliminado al pasar a A25 |
| SSH | 22 | Disponible |
| SFTP | 22 | Alternativa segura prevista |

La transferencia SFTP y la restricción definitiva de usuarios SSH requieren sus propias pruebas de verificación.

---

## 09 Microsoft Defender

![Defender](https://img.shields.io/badge/06-ENDPOINT_SECURITY-FF408D?style=for-the-badge&logo=microsoft&logoColor=white)

### 9.1 Verificación del perfil de red

En el controlador de dominio Windows Server se comprueba el perfil de red.

```powershell
Get-NetConnectionProfile
```

![Evidencia 17a - Perfil de red de dominio](./evidencias/A24_17a-verificacion-perfil-red-dominio.png)

*Evidencia 17a — Verificación del perfil de dominio autenticado.*

| Parámetro | Resultado |
| :--- | :--- |
| Name | fisios.internal |
| InterfaceAlias | Ethernet |
| InterfaceIndex | 6 |
| NetworkCategory | DomainAuthenticated |
| DomainAuthenticationKind | Ldap |

### 9.2 Estado de Microsoft Defender

```powershell
Get-MpComputerStatus | Select-Object AntivirusEnabled, RealTimeProtectionEnabled, AntivirusSignatureLastUpdated
```

![Evidencia 17b - Estado de Microsoft Defender](./evidencias/A24_17b-verificacion-estado-microsoft-defender.png)

*Evidencia 17b — Comprobación del estado del antivirus.*

| Parámetro | Resultado |
| :--- | :--- |
| AntivirusEnabled | True |
| RealTimeProtectionEnabled | True |
| AntivirusSignatureLastUpdated | 21/12/2026 02:38:12 |

La protección antivirus y la protección en tiempo real se encuentran habilitadas.

### 9.3 Prueba de detección EICAR

Se realiza una prueba controlada mediante EICAR, un archivo de comprobación inocuo diseñado para evaluar el funcionamiento de los antivirus.

Se crea una carpeta destinada a la prueba.

```powershell
New-Item C:\Prueba -ItemType Directory
```

![Evidencia 18a - Prueba de detección EICAR](./evidencias/A24_18a-prueba-deteccion-eicar.png)

*Evidencia 18a — Creación del archivo de prueba EICAR.*

### 9.4 Detección y cuarentena

Se accede al historial de protección.

```text
Windows Security
    > Virus & threat protection
    > Protection history
```

![Evidencia 18b - Detección y cuarentena EICAR](./evidencias/A24_18b-deteccion-eicar-cuarentena.png)

*Evidencia 18b — Detección y cuarentena del archivo EICAR.*

| Campo | Resultado |
| :--- | :--- |
| Detección | Virus:DOS/EICAR_Test_File |
| Estado | Quarantined |
| Severidad mostrada | Severe |
| Fecha | 21/12/2026 |
| Hora | 09:39 |
| Archivo afectado | C:\Prueba\eicar.txt |

La prueba confirma que Microsoft Defender detectó y puso en cuarentena el archivo de comprobación.

### 9.5 Auditoría de eventos de Defender

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Windows Defender/Operational" -MaxEvents 10
```

![Evidencia 19 - Registros de detección del antivirus](./evidencias/A24_19-registros-deteccion-antivirus.png)

*Evidencia 19 — Consulta del registro operativo de Microsoft Defender.*

| Event ID | Descripción |
| :---: | :--- |
| 1116 | Detección de una amenaza o archivo de prueba |
| 1117 | Acción de protección registrada |
| 5007 | Cambio en la configuración de Defender |
| 2000 | Actualización de información de seguridad |
| 1002 | Análisis detenido antes de completarse |

Los eventos 1116 y 1117 aparecen registrados a las 09:39:40 y 09:39:52, respectivamente.

### 9.6 Resultado de la prueba

| Control | Resultado |
| :--- | :--- |
| Antivirus activo | Correcto |
| Protección en tiempo real | Correcto |
| Detección de EICAR | Correcto |
| Cuarentena | Correcto |
| Registro de eventos | Correcto |

El historial también muestra advertencias relacionadas con Tamper Protection y el bloqueo de aplicaciones potencialmente no deseadas, cuya configuración debe revisarse por separado.

---

## 10 Windows Patch Management and GPO

![Group Policy](https://img.shields.io/badge/07-GROUP_POLICY-8B5CF6?style=for-the-badge)

### 10.1 Auditoría inicial de actualizaciones

```powershell
Get-HotFix
```

![Evidencia 20 - Auditoría de parches Windows](./evidencias/A24_20-auditoria-parches-windows.png)

*Evidencia 20 — Inventario de actualizaciones instaladas.*

| HotFixID | Tipo | Fecha de instalación |
| :--- | :--- | :--- |
| KB5042098 | Update | 06/09/2024 |
| KB5043080 | Security Update | 06/09/2024 |
| KB5043113 | Security Update | 06/09/2024 |

El comando permite consultar las actualizaciones enumeradas por el sistema.

La presencia de estos parches no acredita que el servidor esté completamente actualizado.

### 10.2 Creación de la GPO

Se crea una directiva de grupo denominada `Actualizaciones`.

Se vincula a la unidad organizativa:

```text
fisios.internal
    |
    +-- Domain Controllers
            |
            +-- Actualizaciones
```

![Evidencia 21a - Creación de la GPO de actualizaciones](./evidencias/A24_21a-creacion-gpo-actualizaciones.png)

*Evidencia 21a — Creación y vinculación de la GPO.*

### 10.3 Configuración de Windows Update

Ruta de configuración:

```text
Computer Configuration
    > Policies
    > Administrative Templates
    > Windows Components
    > Windows Update
    > Manage end user experience
    > Configure Automatic Updates
```

![Evidencia 21b - Configuración de la GPO](./evidencias/A24_21b-configuracion-gpo-actualizaciones.png)

*Evidencia 21b — Configuración de las actualizaciones automáticas.*

Se configura la directiva con los siguientes parámetros:

| Parámetro | Configuración |
| :--- | :--- |
| Configure Automatic Updates | Enabled |
| Opción | 2 — Notify for download and auto install |
| Ámbito | Domain Controllers |

### 10.4 Aplicación y verificación

```powershell
gpupdate /force
gpresult /r /scope computer
```

![Evidencia 22 - Verificación de aplicación de GPO](./evidencias/A24_22-verificacion-aplicacion-gpo-actualizaciones.png)

*Evidencia 22 — Comprobación de la aplicación de la directiva.*

Directivas aplicadas:

- Default Domain Controllers Policy.
- Actualizaciones.
- Default Domain Policy.

**Resultado:** la GPO `Actualizaciones` aparece entre las directivas aplicadas al controlador de dominio.

La instalación efectiva de nuevos parches deberá verificarse posteriormente. En esta fase se acredita la configuración y aplicación de la política.

---

## 11 SMB and NTFS Access Control

![Access Control](https://img.shields.io/badge/08-ACCESS_CONTROL-00B8FF?style=for-the-badge)

### 11.1 Auditoría inicial del recurso compartido

Se revisan los permisos del recurso SMB denominado `Todo`.

```powershell
Get-SmbShareAccess -Name Todo
Get-ADUser Guest | Select-Object Name, Enabled
```

![Evidencia 23 - Auditoría inicial de permisos SMB](./evidencias/A24_23-auditoria-inicial-permisos-smb.png)

*Evidencia 23 — Auditoría de permisos iniciales.*

| Elemento | Configuración inicial |
| :--- | :--- |
| Recurso SMB | Todo |
| Everyone | Full |
| Guest | Disabled |

Aunque la cuenta Guest está deshabilitada, existen permisos excesivamente amplios sobre el recurso compartido.

### 11.2 Verificación inicial del acceso del técnico

```powershell
net use T: \\localhost\Todo /user:FISIOS\tecnico *
dir T:\
net use * /delete /y
```

![Evidencia 24a - Acceso SMB inicial del técnico](./evidencias/A24_24a-verificacion-acceso-smb-tecnico-antes.png)

*Evidencia 24a — Acceso inicial del técnico al recurso compartido.*

El técnico puede enumerar los directorios:

- Administracion
- Direccion
- Fisioterapia
- Recepcion

### 11.3 Verificación inicial de acceso indebido a Nóminas

```powershell
net use T: \\localhost\Todo /user:FISIOS\lucia *
dir T:\
dir T:\Administracion\Nominas
```

![Evidencia 24b - Acceso indebido inicial a Nóminas](./evidencias/A24_24b-verificacion-acceso-indebido-nominas-antes.png)

*Evidencia 24b — Lucía puede listar el archivo de Nóminas antes del bastionado.*

Este acceso no se ajusta al principio de mínimo privilegio.

### 11.4 Identificación de grupos departamentales

```powershell
Get-ADGroup -Filter * | Where-Object Name -like "g-*" | Select-Object Name
```

![Evidencia 25 - Identificación de grupos para restringir SMB](./evidencias/A24_25-restriccion-permisos-recurso-smb.png)

*Evidencia 25 — Identificación de grupos de Active Directory.*

| Grupo | Departamento |
| :--- | :--- |
| g-direccion | Dirección |
| g-recepcion | Recepción |
| g-fisioterapia | Fisioterapia |
| g-administracion | Administración |

### 11.5 Restricción de permisos SMB

Se conceden permisos Change a los grupos departamentales autorizados.

```powershell
Grant-SmbShareAccess -Name Todo -AccountName "FISIOS\g-direccion" -AccessRight Change -Force

Grant-SmbShareAccess -Name Todo -AccountName "FISIOS\g-recepcion" -AccessRight Change -Force

Grant-SmbShareAccess -Name Todo -AccountName "FISIOS\g-fisioterapia" -AccessRight Change -Force

Grant-SmbShareAccess -Name Todo -AccountName "FISIOS\g-administracion" -AccessRight Change -Force

Revoke-SmbShareAccess -Name Todo -AccountName "Everyone" -Force
```

![Evidencia 25a - Restricción de grupos y permisos SMB](./evidencias/A24_25a-restriccion-grupos-permisos-smb.png)

*Evidencia 25a — Asignación de permisos departamentales y retirada de Everyone.*

### 11.6 Verificación final de permisos SMB

```powershell
Grant-SmbShareAccess -Name Todo -AccountName "BUILTIN\Administrators" -AccessRight Full -Force

Get-SmbShareAccess -Name Todo
```

![Evidencia 25b - Verificación final de permisos SMB](./evidencias/A24_25b-verificacion-final-permisos-smb.png)

*Evidencia 25b — Verificación de los permisos finales del recurso compartido.*

| Grupo | Permiso SMB |
| :--- | :--- |
| FISIOS\g-direccion | Change |
| FISIOS\g-recepcion | Change |
| FISIOS\g-fisioterapia | Change |
| FISIOS\g-administracion | Change |
| BUILTIN\Administrators | Full |
| Everyone | Eliminado |

### 11.7 Creación del grupo de seguridad Nóminas

Se crea un grupo global de seguridad específico para el acceso a información de Nóminas.

```powershell
New-ADGroup -Name "g-nominas" -GroupScope Global -GroupCategory Security -Path "OU=Administracion,DC=fisios,DC=internal"

Add-ADGroupMember -Identity "g-nominas" -Members marta,elena

Get-ADGroupMember -Identity "g-nominas" | Select-Object Name,SamAccountName
```

![Evidencia 26 - Creación del grupo de seguridad Nóminas](./evidencias/A24_26-creacion-grupo-seguridad-nominas.png)

*Evidencia 26 — Creación del grupo g-nominas y asignación de integrantes.*

| Usuario | Miembro de g-nominas |
| :--- | :---: |
| Marta | Sí |
| Elena | Sí |
| Lucía | No |
| Técnico | No |

### 11.8 Restricción de permisos NTFS

Se modifican los permisos de la carpeta confidencial.

```text
C:\Clinica\Administracion\Nominas
```

```powershell
icacls C:\Clinica\Administracion\Nominas /inheritance:r /grant "Administrators:(OI)(CI)F" /grant "SYSTEM:(OI)(CI)F" /grant "g-nominas:(OI)(CI)M"

icacls C:\Clinica\Administracion\Nominas
```

![Evidencia 27 - Restricción de permisos NTFS](./evidencias/A24_27-restriccion-permisos-ntfs-nominas.png)

*Evidencia 27 — Configuración de permisos NTFS de Nóminas.*

| Identidad | Permisos |
| :--- | :--- |
| Administrators | Full Control |
| SYSTEM | Full Control |
| g-nominas | Modify |

Significado de los parámetros:

| Parámetro | Significado |
| :--- | :--- |
| /inheritance:r | Elimina los permisos heredados |
| OI | Herencia sobre archivos |
| CI | Herencia sobre carpetas |
| F | Full Control |
| M | Modify |

### 11.9 Diferencias entre SMB y NTFS

| SMB | NTFS |
| :--- | :--- |
| Controla el acceso al recurso compartido | Controla el acceso a archivos y directorios |
| Se aplica en el acceso mediante red | Se aplica tanto localmente como mediante red |
| Permisos Read, Change y Full | Permisos detallados sobre el sistema de archivos |

En el acceso mediante red se deben satisfacer ambos conjuntos de permisos.

### 11.10 Verificación posterior del técnico

```powershell
net use T: \\localhost\Todo /user:FISIOS\tecnico *
dir T:\
net use * /delete /y
```

![Evidencia 29a - Acceso SMB del técnico denegado](./evidencias/A24_29a-verificacion-acceso-smb-tecnico-denegado.png)

*Evidencia 29a — Enumeración del recurso compartido denegada al técnico.*

Resultado:

```text
Access is denied
```

La conexión a la unidad puede establecerse, pero la enumeración de su contenido queda denegada.

### 11.11 Verificación posterior de Lucía

```powershell
net use T: \\localhost\Todo /user:FISIOS\lucia *
dir T:\Administracion
dir T:\Administracion\Nominas
```

![Evidencia 29b - Acceso a Nóminas denegado a Lucía](./evidencias/A24_29b-verificacion-acceso-nominas-lucia-denegado.png)

*Evidencia 29b — Acceso a Administración permitido y a Nóminas denegado.*

Lucía conserva acceso a los recursos de Administración, pero no puede acceder al contenido de Nóminas.

### 11.12 Verificación posterior de Elena

```powershell
net use T: \\localhost\Todo /user:FISIOS\elena *

dir T:\Administracion\Nominas

Get-Content T:\Administracion\Nominas\Nominas-de-septiembre.txt

net use * /delete /y
```

![Evidencia 29c - Acceso a Nóminas permitido a Elena](./evidencias/A24_29c-verificacion-acceso-nominas-elena-permitido.png)

*Evidencia 29c — Acceso autorizado al contenido de Nóminas.*

Elena, como integrante de `g-nominas`, puede listar y leer el archivo de prueba.

### 11.13 Matriz de resultados

| Usuario | Recurso | Antes | Después |
| :--- | :--- | :--- | :--- |
| Técnico | Todo | Permitido | Denegado al listar |
| Lucía | Administración | Permitido | Permitido |
| Lucía | Nóminas | Permitido | Denegado |
| Elena | Nóminas | No comprobado | Permitido |

La aplicación del principio de mínimo privilegio permite conservar los accesos legítimos y restringir los accesos innecesarios.

---

## 12 Security Event Auditing

![Auditing](https://img.shields.io/badge/09-SECURITY_AUDITING-FF7139?style=for-the-badge)

### 12.1 Activación de la auditoría de accesos NTFS

Se habilita la auditoría de éxito y fallo.

```powershell
auditpol /set /subcategory:"File System" /success:enable /failure:enable

auditpol /set /subcategory:"Handle Manipulation" /success:enable /failure:enable

auditpol /get /subcategory:"File System","Handle Manipulation"
```

![Evidencia 28a - Activación de auditoría de accesos NTFS](./evidencias/A24_28a-activacion-auditoria-accesos-ntfs.png)

*Evidencia 28a — Activación de auditoría de accesos correctos e incorrectos.*

| Subcategoría | Configuración |
| :--- | :--- |
| File System | Success and Failure |
| Handle Manipulation | Success and Failure |

### 12.2 Configuración de seguridad avanzada

Se revisa la configuración avanzada de seguridad de la carpeta Nóminas.

```text
Properties
    > Security
    > Advanced
```

![Evidencia 28b - Configuración avanzada de seguridad de Nóminas](./evidencias/A24_28b-configuracion-auditoria-sacl-nominas.png)

*Evidencia 28b — Comprobación de permisos avanzados de Nóminas.*

La captura muestra los permisos NTFS de Administrators, SYSTEM y g-nominas, sin permisos heredados.

La configuración de auditoría específica de objetos se administra desde la pestaña Auditing.

| Lista | Función |
| :--- | :--- |
| DACL | Determina los permisos de acceso |
| SACL | Determina las operaciones que se auditan |

Una SACL no concede permisos de acceso.

### 12.3 Consulta del registro de seguridad

Se utiliza el Visor de eventos.

```text
Event Viewer
    > Windows Logs
    > Security
    > Filter Current Log
```

Identificador seleccionado:

```text
Event ID: 4656
```

Este evento registra solicitudes de acceso a objetos que pueden ser auditadas.

### 12.4 Auditoría de acceso denegado

![Evidencia 30a - Evento 4656 de acceso denegado](./evidencias/A24_30a-auditoria-evento-4656-acceso-denegado.png)

*Evidencia 30a — Evento de auditoría de fallo asociado a Lucía.*

| Campo | Resultado |
| :--- | :--- |
| Event ID | 4656 |
| Security ID | FISIOS\lucia |
| Task Category | File System |
| Keywords | Audit Failure |
| Fecha | 21/12/2026 |
| Hora | 12:10:16 |
| Equipo | dc-fisios.fisios.internal |

### 12.5 Auditoría de acceso autorizado

![Evidencia 30b - Evento 4656 de acceso autorizado](./evidencias/A24_30b-auditoria-evento-4656-acceso-autorizado.png)

*Evidencia 30b — Evento de auditoría de éxito asociado a Elena.*

| Campo | Resultado |
| :--- | :--- |
| Event ID | 4656 |
| Security ID | FISIOS\elena |
| Account Name | elena |
| Account Domain | FISIOS |
| Object Type | File |
| Keywords | Audit Success |
| Fecha | 21/12/2026 |
| Hora | 11:26:20 |

### 12.6 Comparativa de eventos

| Usuario | Event ID | Resultado |
| :--- | :---: | :--- |
| Lucía | 4656 | Audit Failure |
| Elena | 4656 | Audit Success |

Los eventos acreditan el registro de solicitudes de acceso exitosas y fallidas asociadas a ambas cuentas.

La ruta completa del objeto no aparece en las capturas del Visor de eventos. Las evidencias 29b y 29c muestran directamente los resultados funcionales sobre Nóminas.

### 12.7 Importancia para la ciberseguridad

La auditoría permite:

- Identificar intentos de acceso.
- Relacionar eventos con cuentas de usuario.
- Detectar accesos no autorizados.
- Facilitar investigaciones de seguridad.
- Correlacionar eventos de distintos sistemas.
- Mejorar la trazabilidad y la respuesta a incidentes.

---

## 13 Print Spooler Hardening

![Service Hardening](https://img.shields.io/badge/10-SERVICE_HARDENING-FF408D?style=for-the-badge)

### 13.1 Auditoría inicial del servicio

Se comprueba el estado del servicio Print Spooler.

```powershell
Get-Service Spooler | Select-Object Name,Status,StartType

Get-Process spoolsv

Get-NetTCPConnection -OwningProcess (Get-Process spoolsv).Id -State Listen
```

![Evidencia 31 - Auditoría inicial de Print Spooler](./evidencias/A24_31-auditoria-inicial-servicio-print-spooler.png)

*Evidencia 31 — Identificación del servicio, proceso y puerto en escucha.*

| Parámetro | Resultado inicial |
| :--- | :--- |
| Servicio | Spooler |
| Estado | Running |
| Inicio | Automatic |
| Proceso | spoolsv |
| PID | 2740 |
| Puerto TCP dinámico observado | 49672 |
| Dirección IPv4 | 0.0.0.0 |
| Dirección IPv6 | :: |

### 13.2 Verificación externa desde Kali

```bash
nmap -p 49672 192.168.10.20
```

![Evidencia 31b - Escaneo inicial de Print Spooler](./evidencias/A24_31b-verificacion-nmap-print-spooler-antes.png)

*Evidencia 31b — Comprobación externa del puerto asociado al servicio de impresión.*

Resultado:

```text
PORT       STATE SERVICE
49672/tcp  open  unknown
```

El puerto se identifica como perteneciente al proceso spoolsv mediante la correlación con la información obtenida en Windows Server.

### 13.3 Desactivación de Print Spooler

El controlador de dominio del laboratorio no requiere funciones de servidor de impresión.

Se detiene el servicio y se deshabilita su inicio automático.

```powershell
Stop-Service Spooler

Set-Service Spooler -StartupType Disabled

Get-Service Spooler | Select-Object Name,Status,StartType
```

![Evidencia 32 - Desactivación de Print Spooler](./evidencias/A24_32-desactivacion-servicio-print-spooler.png)

*Evidencia 32 — Servicio Print Spooler detenido y deshabilitado.*

Resultado observado:

```text
Name     Status    StartType
----     ------    ---------
Spooler  Stopped   Disabled
```

### 13.4 Comparativa antes y después

| Control | Antes | Después |
| :--- | :--- | :--- |
| Estado del servicio | Running | Stopped |
| Tipo de inicio | Automatic | Disabled |
| Puerto 49672 desde Kali | Open | Pendiente de verificación externa |
| Servicio de impresión | Activo | Deshabilitado |

La desactivación de servicios innecesarios reduce la superficie de ataque del controlador de dominio.

---

## 14 Security Results and H10

![Results](https://img.shields.io/badge/SECURITY-RESULTS-8B5CF6?style=for-the-badge)

### 14.1 Resumen de medidas de seguridad

| Control | Estado inicial | Resultado documentado |
| :--- | :--- | :--- |
| OpenSSL | Versión anterior | Actualizado |
| Credenciales web | Predeterminadas | Sustituidas |
| Telnet | Activo | Eliminado |
| FTP | Activo | Eliminado al pasar a A25 |
| MariaDB | Todas las interfaces | Restringida a localhost |
| SSH | Acceso inicial de Pablo | Auditoría realizada |
| Microsoft Defender | Estado por comprobar | Protección activa |
| EICAR | Prueba pendiente | Detectado y en cuarentena |
| Windows Update | Inventario inicial | GPO aplicada |
| SMB | Everyone Full | Grupos autorizados |
| NTFS Nóminas | Accesos excesivos | Permisos restringidos |
| Auditoría | Configuración por comprobar | Éxitos y fallos registrados |
| Print Spooler | Running / Automatic | Stopped / Disabled |

### 14.2 Reducción de la superficie de ataque

```text
DEBIAN

Telnet   TCP 23    ---> Eliminado
FTP      TCP 21    ---> Eliminado
MariaDB  TCP 3306  ---> Solo localhost
SSH      TCP 22    ---> Disponible
HTTP     TCP 80    ---> Disponible


WINDOWS SERVER

SMB abierto a Everyone ---> Grupos autorizados
Nóminas accesibles     ---> Permisos restringidos
Antivirus              ---> Detección verificada
Auditoría              ---> Éxitos y fallos
Print Spooler          ---> Detenido y deshabilitado
```

### 14.3 Defensa en profundidad

Las medidas aplicadas actúan sobre diferentes capas de seguridad.

| Capa | Medida |
| :--- | :--- |
| Sistema operativo | Actualización de componentes |
| Servicios | Eliminación de servicios innecesarios |
| Aplicaciones | Protección de credenciales |
| Bases de datos | Restricción de interfaces |
| Identidad | Grupos de seguridad de Active Directory |
| Recursos | Permisos SMB y NTFS |
| Protección antimalware | Microsoft Defender |
| Monitorización | Auditoría y registros de seguridad |

### 14.4 Verificación final H10

La práctica permite comprobar la reducción de riesgos mediante pruebas locales, pruebas de autenticación, verificación de permisos y análisis de registros.

Como parte de la validación final, debe conservarse el resultado de:

- Inventario de servicios activos en Linux.
- Acceso funcional a la aplicación web.
- Acceso local a MariaDB.
- Ausencia de Telnet y FTP.
- Configuración efectiva de SSH.
- Transferencia de archivos mediante SFTP.
- Aplicación de la directiva de actualizaciones.
- Pruebas de acceso autorizado y denegado.
- Registro de eventos de seguridad.
- Estado final de Print Spooler.
- Escaneo externo posterior.
- Instantáneas finales de las máquinas virtuales.

### 14.5 Riesgos residuales

Aunque se han aplicado las principales medidas de bastionado, existen aspectos que requieren seguimiento:

- Actualización de los 48 paquetes restantes identificados durante la actualización selectiva.
- Implantación de HTTPS en la aplicación web.
- Verificación de la lista definitiva de usuarios SSH.
- Pruebas funcionales de transferencia SFTP.
- Revisión de Tamper Protection.
- Verificación de la instalación efectiva de parches Windows.
- Conservación de la evidencia específica de la configuración SACL.
- Escaneo posterior a la desactivación de Print Spooler.

Las medidas específicas sobre reglas de firewall se desarrollan en la actividad A25.

### 14.6 Estado de la actividad

![Activity](https://img.shields.io/badge/ACTIVITY-COMPLETED-2EA44F?style=for-the-badge)
![Documentation](https://img.shields.io/badge/DOCUMENTATION-43_EVIDENCES-8B5CF6?style=for-the-badge)

La ejecución de la práctica se ha dado por finalizada. El presente documento diferencia los resultados acreditados mediante capturas de las comprobaciones adicionales que no cuentan con evidencia gráfica específica.

---

## 15 Evidence Repository

![Evidence](https://img.shields.io/badge/EVIDENCE_REPOSITORY-43_IMAGES-00B8FF?style=for-the-badge)

La documentación gráfica de la actividad se encuentra en la carpeta `evidencias`.

### 15.1 Linux Server Hardening

| ID | Descripción | Evidencia |
| :---: | :--- | :---: |
| E01 | Actualización del índice de paquetes | [Ver imagen](./evidencias/A24_01-actualizacion-indice-paquetes.png) |
| E02 | Auditoría de paquetes | [Ver imagen](./evidencias/A24_02-auditoria-paquetes-actualizables.png) |
| E03 | Identificación de CVE | [Ver imagen](./evidencias/A24_03-identificacion-cve-openssl.png) |
| E04 | Instalación del parche OpenSSL | [Ver imagen](./evidencias/A24_04-instalacion-parche-openssl.png) |
| E05 | Verificación de versión OpenSSL | [Ver imagen](./evidencias/A24_05-verificacion-version-openssl.png) |
| E06 | Cambio de contraseña web | [Ver imagen](./evidencias/A24_06-cambio-contrasena-aplicacion-web.png) |
| E07 | Rechazo de credenciales | [Ver imagen](./evidencias/A24_07-rechazo-credenciales-predeterminadas.png) |
| E08 | Autenticación web correcta | [Ver imagen](./evidencias/A24_08-verificacion-autenticacion-web.png) |
| E09 | Verificación de hash y sal | [Ver imagen](./evidencias/A24_09-verificacion-hash-salt.png) |
| E10 | Auditoría inicial de puertos | [Ver imagen](./evidencias/A24_10-auditoria-inicial-puertos-linux.png) |
| E11 | Desinstalación de Telnet | [Ver imagen](./evidencias/A24_11-desinstalacion-servicio-telnet.png) |
| E12A | MariaDB antes del bastionado | [Ver imagen](./evidencias/A24_12-configuracion-bind-address-mariadbA.png) |
| E12B | MariaDB después del bastionado | [Ver imagen](./evidencias/A24_12-configuracion-bind-address-mariadbB.png) |
| E13 | Verificación de escucha local | [Ver imagen](./evidencias/A24_13-verificacion-escucha-local-mariadb.png) |
| E14 | Verificación de acceso a MariaDB | [Ver imagen](./evidencias/A24_14-verificacion-acceso-local-base-datos.png) |
| E16 | Auditoría inicial SSH | [Ver imagen](./evidencias/A24_16-auditoria-inicial-accesos-ssh.png) |

### 15.2 Windows Defender and Patch Management

| ID | Descripción | Evidencia |
| :---: | :--- | :---: |
| E17a | Perfil de red de dominio | [Ver imagen](./evidencias/A24_17a-verificacion-perfil-red-dominio.png) |
| E17b | Estado de Microsoft Defender | [Ver imagen](./evidencias/A24_17b-verificacion-estado-microsoft-defender.png) |
| E18a | Prueba de detección EICAR | [Ver imagen](./evidencias/A24_18a-prueba-deteccion-eicar.png) |
| E18b | Detección y cuarentena EICAR | [Ver imagen](./evidencias/A24_18b-deteccion-eicar-cuarentena.png) |
| E19 | Registros del antivirus | [Ver imagen](./evidencias/A24_19-registros-deteccion-antivirus.png) |
| E20 | Auditoría de parches Windows | [Ver imagen](./evidencias/A24_20-auditoria-parches-windows.png) |
| E21a | Creación de la GPO | [Ver imagen](./evidencias/A24_21a-creacion-gpo-actualizaciones.png) |
| E21b | Configuración de la GPO | [Ver imagen](./evidencias/A24_21b-configuracion-gpo-actualizaciones.png) |
| E22 | Verificación de aplicación de GPO | [Ver imagen](./evidencias/A24_22-verificacion-aplicacion-gpo-actualizaciones.png) |

### 15.3 SMB and NTFS Hardening

| ID | Descripción | Evidencia |
| :---: | :--- | :---: |
| E23 | Auditoría inicial de permisos SMB | [Ver imagen](./evidencias/A24_23-auditoria-inicial-permisos-smb.png) |
| E24a | Acceso inicial SMB del técnico | [Ver imagen](./evidencias/A24_24a-verificacion-acceso-smb-tecnico-antes.png) |
| E24b | Acceso indebido inicial a Nóminas | [Ver imagen](./evidencias/A24_24b-verificacion-acceso-indebido-nominas-antes.png) |
| E25 | Identificación de grupos SMB | [Ver imagen](./evidencias/A24_25-restriccion-permisos-recurso-smb.png) |
| E25a | Restricción de grupos y permisos | [Ver imagen](./evidencias/A24_25a-restriccion-grupos-permisos-smb.png) |
| E25b | Verificación final SMB | [Ver imagen](./evidencias/A24_25b-verificacion-final-permisos-smb.png) |
| E26 | Creación de g-nominas | [Ver imagen](./evidencias/A24_26-creacion-grupo-seguridad-nominas.png) |
| E27 | Restricción NTFS de Nóminas | [Ver imagen](./evidencias/A24_27-restriccion-permisos-ntfs-nominas.png) |
| E29a | Acceso SMB denegado al técnico | [Ver imagen](./evidencias/A24_29a-verificacion-acceso-smb-tecnico-denegado.png) |
| E29b | Acceso a Nóminas denegado a Lucía | [Ver imagen](./evidencias/A24_29b-verificacion-acceso-nominas-lucia-denegado.png) |
| E29c | Acceso a Nóminas permitido a Elena | [Ver imagen](./evidencias/A24_29c-verificacion-acceso-nominas-elena-permitido.png) |

### 15.4 Security Auditing

| ID | Descripción | Evidencia |
| :---: | :--- | :---: |
| E28a | Activación de auditoría NTFS | [Ver imagen](./evidencias/A24_28a-activacion-auditoria-accesos-ntfs.png) |
| E28b | Configuración avanzada de seguridad | [Ver imagen](./evidencias/A24_28b-configuracion-auditoria-sacl-nominas.png) |
| E30a | Evento 4656 Audit Failure | [Ver imagen](./evidencias/A24_30a-auditoria-evento-4656-acceso-denegado.png) |
| E30b | Evento 4656 Audit Success | [Ver imagen](./evidencias/A24_30b-auditoria-evento-4656-acceso-autorizado.png) |

### 15.5 Print Spooler Hardening

| ID | Descripción | Evidencia |
| :---: | :--- | :---: |
| E31 | Auditoría inicial de Print Spooler | [Ver imagen](./evidencias/A24_31-auditoria-inicial-servicio-print-spooler.png) |
| E31b | Escaneo inicial desde Kali | [Ver imagen](./evidencias/A24_31b-verificacion-nmap-print-spooler-antes.png) |
| E32 | Desactivación de Print Spooler | [Ver imagen](./evidencias/A24_32-desactivacion-servicio-print-spooler.png) |

**Total: 43 evidencias gráficas.**

La numeración conserva los identificadores originales de las capturas del laboratorio.

---

## 16 Learning Outcomes and Conclusions

![Learning](https://img.shields.io/badge/LEARNING-OUTCOMES-FF7139?style=for-the-badge)

### 16.1 Competencias adquiridas

- Administración segura de servidores Linux.
- Administración segura de Windows Server.
- Gestión de vulnerabilidades y actualizaciones.
- Análisis de identificadores CVE.
- Verificación de configuraciones de seguridad.
- Gestión de servicios y puertos.
- Protección de aplicaciones y bases de datos.
- Administración de Active Directory.
- Configuración de directivas GPO.
- Gestión de permisos SMB y NTFS.
- Aplicación del principio de mínimo privilegio.
- Protección antimalware.
- Auditoría de eventos de seguridad.
- Interpretación de resultados de Nmap.
- Documentación de procedimientos técnicos.
- Validación de controles de seguridad.

### 16.2 Relación con Blue Team

| Competencia | Aplicación |
| :--- | :--- |
| Vulnerability Management | Identificación y corrección de vulnerabilidades |
| System Hardening | Reducción de la superficie de ataque |
| Endpoint Security | Detección y respuesta mediante Defender |
| Identity and Access Management | Gestión de identidades y permisos |
| Security Monitoring | Análisis de registros y eventos |
| Risk Management | Identificación y tratamiento de riesgos |
| Incident Detection | Identificación de actividades no autorizadas |

### 16.3 Conclusiones

El bastionado de servidores constituye una medida fundamental dentro de una estrategia de defensa en profundidad.

En esta actividad se han aplicado medidas de seguridad sobre una infraestructura mixta formada por servidores Linux y Windows.

La actualización de OpenSSL, la eliminación de servicios inseguros, la restricción de MariaDB, la gestión de permisos mediante Active Directory y NTFS y la activación de controles de auditoría contribuyen a mejorar la seguridad de la infraestructura.

Las pruebas realizadas permiten comprobar que los usuarios autorizados conservan el acceso a los recursos necesarios, mientras que los usuarios sin permisos suficientes encuentran restricciones.

La desactivación de Print Spooler permite reducir la exposición del controlador de dominio a servicios innecesarios.

El objetivo del bastionado no consiste únicamente en deshabilitar servicios, sino en reducir los riesgos manteniendo la disponibilidad, integridad y confidencialidad de la información.

> Security is not a single action. It is a continuous process of auditing, hardening, monitoring and improvement.

---

## 🔐 Ethical Disclaimer

Esta actividad ha sido realizada exclusivamente con fines educativos dentro de un laboratorio virtualizado y autorizado.

Las direcciones IP, cuentas, recursos compartidos y datos de pacientes corresponden al escenario ficticio de la práctica.

No se han realizado pruebas sobre sistemas de terceros sin autorización.

---

## 👩‍💻 Author

**Sandra De Tena Gómez**

Front-End Developer | Cybersecurity | Blue Team | SOC

IFCT0109 — Seguridad Informática

MF0486_3 — Seguridad en equipos informáticos

[![GitHub](https://img.shields.io/badge/GitHub-SandraDeTena-181717?style=for-the-badge&logo=github)](https://github.com/SandraDeTena)

[![Portfolio](https://img.shields.io/badge/Cybersecurity-Portfolio-FF408D?style=for-the-badge&logo=github)](https://github.com/SandraDeTena/cybersecurity-portfolio)

---

**Del desarrollo a la defensa.**

*From Development to Defense.*

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:00B8FF,33:8B5CF6,66:FF408D,100:FF7139&height=120&section=footer)
