
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF7139,33:FF408D,66:8B5CF6,100:00B8FF&height=220&section=header&text=Network%20Security&fontSize=42&fontColor=F1F5F9&fontAlignY=35&desc=A23%20%7C%20Cybersecurity%20Lab&descAlignY=58" width="100%" alt="Network Security - A23"/>

# 🛡️ Network Security & Service Enumeration

### A23 · Qué escucha el servidor y qué sobra

**Network Discovery · Traffic Analysis · Service Auditing · Hardening**

![IFCT0109](https://img.shields.io/badge/IFCT0109-Seguridad_Informática-FF7139?style=for-the-badge)
![MF0486](https://img.shields.io/badge/MF0486__3-Seguridad-FF408D?style=for-the-badge)
![A23](https://img.shields.io/badge/LAB-A23-8B5CF6?style=for-the-badge)

![Kali](https://img.shields.io/badge/Kali_Linux-00B8FF?style=for-the-badge&logo=kalilinux&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-FF408D?style=for-the-badge&logo=debian&logoColor=white)
![Windows](https://img.shields.io/badge/Windows_Server-8B5CF6?style=for-the-badge)
![VirtualBox](https://img.shields.io/badge/VirtualBox-FF7139?style=for-the-badge&logo=virtualbox&logoColor=white)

![Nmap](https://img.shields.io/badge/Network_Scanner-Nmap-FF7139?style=flat-square)
![Wireshark](https://img.shields.io/badge/Packet_Analyzer-Wireshark-00B8FF?style=flat-square&logo=wireshark&logoColor=white)
![PowerShell](https://img.shields.io/badge/CLI-PowerShell-8B5CF6?style=flat-square)
![Bash](https://img.shields.io/badge/Shell-Bash-FF408D?style=flat-square&logo=gnubash&logoColor=white)

![Status](https://img.shields.io/badge/STATUS-AUDIT_DOCUMENTED-00B8FF?style=for-the-badge)
![Evidence](https://img.shields.io/badge/EVIDENCE-4_SCREENSHOTS-8B5CF6?style=for-the-badge)

**Sandra De Tena Gómez**

*Cybersecurity Portfolio · Hands-on Learning*

**18 de diciembre de 2026**

</div>

---

## 📑 Table of Contents

- [01 · Lab Overview](#-01--lab-overview)
- [02 · Security Objectives](#-02--security-objectives)
- [03 · Lab Environment](#-03--lab-environment)
- [04 · Network Connectivity](#-04--network-connectivity)
- [05 · Internal Service Auditing](#-05--internal-service-auditing)
- [06 · Service Enumeration with Nmap](#-06--service-enumeration-with-nmap)
- [07 · Services and Business Requirements](#-07--services-and-business-requirements)
- [08 · Traffic Analysis with Wireshark](#-08--traffic-analysis-with-wireshark)
- [09 · Security Decisions and Hardening](#-09--security-decisions-and-hardening)
- [10 · Technical Review](#-10--technical-review)
- [11 · Risk and Security Impact](#-11--risk-and-security-impact)
- [12 · Evidence Repository](#-12--evidence-repository)
- [13 · Learning Outcomes](#-13--learning-outcomes)
- [14 · Conclusions](#-14--conclusions)

---

## 🎯 01 · Lab Overview

Práctica del módulo MF0486_3 del certificado profesional IFCT0109 — Seguridad Informática.

El laboratorio reproduce la infraestructura informática de una clínica de fisioterapia denominada Fisios.

El objetivo es realizar una auditoría de los servicios activos de los servidores, identificar qué puertos están expuestos a la red, estudiar los protocolos de comunicación y decidir qué servicios deben mantenerse, protegerse, sustituirse o eliminarse.

### Initial Security Situation

El escenario presenta diferentes problemas de seguridad:

- Utilización de FTP para recibir documentos escaneados.
- Presencia de Telnet como servicio de administración remota.
- Base de datos accesible desde la red.
- Aplicación web mediante HTTP.
- Servicio de impresión innecesario en el controlador de dominio.

### Audit Methodology

```mermaid
flowchart TD
    A["Interna · Procesos y puertos"]
    B["Externa · Escaneo Nmap"]
    C["Red · Análisis de tráfico"]
    D["Identificación de riesgos"]
    E["Decisiones de seguridad"]
    F["Hardening posterior"]

    A --> D
    B --> D
    C --> D
    D --> E --> F

    style A fill:#00B8FF,color:#0B1120
    style B fill:#8B5CF6,color:#FFFFFF
    style C fill:#FF408D,color:#FFFFFF
    style D fill:#FF7139,color:#FFFFFF
    style E fill:#8B5CF6,color:#FFFFFF
    style F fill:#0B1120,color:#F1F5F9,stroke:#00B8FF
```

Esta práctica corresponde a la fase de auditoría y planificación previa al bastionado de los servidores.

---

## 🛡️ 02 · Security Objectives

| Área | Objetivo |
|:---|:---|
| Network Discovery | Verificar la conectividad entre los equipos |
| Service Auditing | Identificar procesos y puertos en escucha |
| Service Enumeration | Descubrir servicios accesibles desde la red |
| Version Detection | Identificar versiones de software |
| Traffic Analysis | Observar el tráfico y sus protocolos |
| Risk Assessment | Identificar riesgos relacionados con la exposición de servicios |
| Least Functionality | Mantener únicamente las funciones necesarias |
| Hardening | Diseñar medidas de securización |

La práctica aplica especialmente el principio de mínima funcionalidad.

> Un servicio innecesario constituye una exposición adicional que debe evaluarse, aunque no se haya identificado una vulnerabilidad concreta.

---

## 🖥️ 03 · Lab Environment

<div align="center">

| V1 | V2 | V3 |
|:---:|:---:|:---:|
| 🐉 Kali Linux | 🌀 Debian | 🪟 Windows Server |
| Equipo auditor | Servidor de aplicaciones | Controlador de dominio |
| 192.168.10.100 | 192.168.10.10 | 192.168.10.20 |

</div>

| Parámetro | Configuración |
|:---|:---|
| Virtualización | Oracle VirtualBox |
| Tipo de red | Red interna del laboratorio |
| Nombre de red | int-lan |
| Subred | 192.168.10.0/24 |
| Máscara | 255.255.255.0 |
| Servidor Linux | srv-fisios |
| Controlador de dominio | dc-fisios |
| Dominio | fisios.internal |

### Network Architecture

```mermaid
flowchart TD
    A["V1 · Kali Linux<br/>192.168.10.100"]
    R["VirtualBox · int-lan<br/>192.168.10.0/24"]
    B["V2 · Debian<br/>192.168.10.10"]
    C["V3 · Windows Server<br/>192.168.10.20"]
    D["FTP · SSH · Telnet<br/>HTTP · MariaDB"]
    E["Active Directory<br/>DNS · Kerberos · LDAP · SMB"]
    F["Print Spooler"]

    A --- R
    R --- B
    R --- C
    B --- D
    C --- E
    C --- F

    style A fill:#00B8FF,color:#0B1120
    style R fill:#0B1120,color:#F1F5F9,stroke:#8B5CF6
    style B fill:#FF408D,color:#FFFFFF
    style C fill:#8B5CF6,color:#FFFFFF
    style D fill:#FF7139,color:#FFFFFF
    style E fill:#00B8FF,color:#0B1120
    style F fill:#FF408D,color:#FFFFFF
```

### Tools

| Herramienta | Función |
|:---|:---|
| Kali Linux | Sistema utilizado para la auditoría |
| Nmap | Descubrimiento de servicios y versiones |
| Wireshark | Captura y análisis de paquetes |
| PowerShell | Administración y auditoría de Windows |
| Bash | Ejecución de comandos en Linux |
| VirtualBox | Virtualización del entorno |

Todas las pruebas están limitadas a las máquinas virtuales autorizadas del laboratorio.

---

## 🌐 04 · Network Connectivity

![Phase](https://img.shields.io/badge/PHASE_01-NETWORK_CONNECTIVITY-00B8FF?style=for-the-badge)

### ¿Qué he hecho?

He comprobado la configuración de red de Kali Linux y la comunicación con los servidores Debian y Windows Server.

Antes de realizar un escaneo de servicios es necesario verificar que existe conectividad con los equipos objetivos.

### Commands

```bash
ip -br a
ping -c 3 192.168.10.10
ping -c 3 192.168.10.20
```

### Technical Explanation

| Comando | Significado |
|:---|:---|
| ip | Consultar la configuración de red |
| -br | Mostrar información en formato resumido |
| a | Mostrar interfaces y direcciones IP |
| ping | Comprobar conectividad mediante ICMP |
| -c 3 | Limitar el envío a tres solicitudes |

### Evidence 01 · Connectivity Verification

<div align="center">

<img src="./evidencias/A23_01-verificacion-conectividad-red.webp" width="850" alt="Configuración de interfaces y verificación de conectividad mediante ping"/>

*Evidence 01 · Network Connectivity & ICMP*

</div>

### ¿Qué muestra la evidencia?

- La interfaz eth0 de Kali está activa.
- Tiene asignada la dirección 192.168.10.100/24.
- La interfaz eth1 está desactivada.
- La interfaz lo corresponde al loopback.
- Ambos servidores responden a las solicitudes ICMP.
- No existe pérdida de paquetes en las pruebas realizadas.

### Results

| Parámetro | Debian · V2 | Windows · V3 |
|:---|:---:|:---:|
| Dirección IP | 192.168.10.10 | 192.168.10.20 |
| Paquetes enviados | 3 | 3 |
| Paquetes recibidos | 3 | 3 |
| Pérdida | 0 % | 0 % |
| TTL recibido | 64 | 128 |
| Latencia media | 0,389 ms | 0,456 ms |

### TTL — Time To Live

TTL significa tiempo de vida.

Es un campo de los paquetes IPv4 que limita su recorrido por la red. Cada router que reenvía un paquete reduce su valor.

| Valor inicial habitual | Sistema |
|:---:|:---|
| 64 | Linux |
| 128 | Windows |
| 255 | Algunos dispositivos de red |

Los TTL observados son compatibles con Linux y Windows, pero no permiten identificar de forma definitiva un sistema operativo.

### ICMP — Internet Control Message Protocol

Protocolo utilizado para mensajes de control y diagnóstico de red.

El comando ping utiliza normalmente:

- ICMP Echo Request: solicitud.
- ICMP Echo Reply: respuesta.

ICMP no utiliza puertos TCP ni UDP.

### Security Learning

La conectividad confirma que existe comunicación entre las máquinas. No garantiza que todos los servicios sean accesibles ni que los equipos estén correctamente securizados.

La comprobación de ausencia de acceso a Internet forma parte del procedimiento del laboratorio, aunque no aparece en esta evidencia.

---

## 🖥️ 05 · Internal Service Auditing

![Phase](https://img.shields.io/badge/PHASE_02-INTERNAL_SERVICE_AUDIT-8B5CF6?style=for-the-badge)

Una auditoría interna permite conocer qué procesos se encuentran activos dentro de un servidor y qué puertos utilizan.

### 5.1 · Linux Service Auditing

El procedimiento del ejercicio utiliza el siguiente comando en Debian:

```bash
sudo ss -tulpn
```

| Parámetro | Función |
|:---:|:---|
| -t | Mostrar conexiones TCP |
| -u | Mostrar sockets UDP |
| -l | Mostrar sockets en escucha |
| -p | Mostrar los procesos asociados |
| -n | Mostrar direcciones y puertos numéricos |

También se pueden consultar los servicios activos:

```bash
systemctl list-units --type=service --state=running --no-pager
```

Y comprobar las asociaciones entre nombres de servicios y puertos:

```bash
grep -w -e 21/tcp -e 23/tcp -e 80/tcp -e 3306/tcp /etc/services
```

Estas órdenes son referencias técnicas del procedimiento de clase. No se conserva una captura específica de su ejecución en Debian.

Los puertos de V2 se verifican externamente en la evidencia de Nmap.

### Listening Addresses

| Dirección | Significado |
|:---|:---|
| 0.0.0.0 | Todas las interfaces IPv4 |
| :: | Todas las interfaces IPv6 |
| 127.0.0.1 | Loopback IPv4: acceso local |
| ::1 | Loopback IPv6: acceso local |
| 192.168.10.10 | Dirección específica del servidor |

Escuchar en una dirección no significa necesariamente que el servicio sea accesible desde la red. El cortafuegos también interviene.

### 5.2 · Windows Print Spooler

#### ¿Qué he hecho?

He identificado el proceso encargado de gestionar la cola de impresión de Windows Server y he comprobado qué puerto TCP tiene abierto en escucha.

### Commands

```powershell
Get-Process spoolsv
```

Este comando identifica el proceso de impresión y su PID.

```powershell
Get-NetTCPConnection -State Listen -OwningProcess (Get-Process spoolsv).Id
```

Permite filtrar las conexiones TCP en escucha pertenecientes al proceso spoolsv.

| Elemento | Función |
|:---|:---|
| Get-Process | Consultar procesos activos |
| spoolsv | Proceso de la cola de impresión |
| Get-NetTCPConnection | Consultar conexiones TCP |
| -State Listen | Filtrar puertos en escucha |
| -OwningProcess | Filtrar por PID |
| .Id | Obtener el identificador del proceso |

### Evidence 02 · Print Spooler Audit

<div align="center">

<img src="./evidencias/A23-auditoria-puerto-cola-impresion-windows.webp" width="950" alt="Identificación del PID y puerto TCP del servicio de impresión mediante PowerShell"/>

*Evidence 02 · Windows Service and Listening Port Auditing*

</div>

### Results — Table 2.2

| Parámetro | Resultado observado |
|:---|:---|
| Servidor | dc-fisios |
| Servicio | Print Spooler |
| Proceso | spoolsv.exe |
| PID | 2784 |
| Puerto | 49672/TCP |
| Estado | Listen |
| Dirección IPv4 | 0.0.0.0 |
| Dirección IPv6 | :: |

### ¿Qué significa el resultado?

El proceso de impresión está activo y escucha en todas las interfaces IPv4 e IPv6 mediante el puerto TCP 49672.

Se trata de un puerto dinámico que puede cambiar al reiniciar el servidor o el servicio.

La evidencia demuestra su escucha local, pero no prueba por sí sola su accesibilidad desde otros equipos.

### Security Finding

![Finding](https://img.shields.io/badge/SECURITY_FINDING-UNNECESSARY_SERVICE-FF408D?style=for-the-badge)

La misión de dc-fisios es gestionar el dominio y los recursos compartidos. No necesita actuar como servidor de impresión en este escenario.

Mantener Print Spooler activo aumenta innecesariamente la superficie de ataque.

Se propone detener y deshabilitar el servicio en una fase posterior, una vez comprobado que no existen dependencias necesarias.

---

## 🔎 06 · Service Enumeration with Nmap

![Phase](https://img.shields.io/badge/PHASE_03-SERVICE_ENUMERATION-FF7139?style=for-the-badge)

### What is Nmap?

Nmap — Network Mapper — es una herramienta de descubrimiento y auditoría de redes.

Permite:

- Identificar equipos activos.
- Descubrir puertos accesibles.
- Reconocer servicios.
- Obtener información sobre versiones.
- Analizar la superficie de ataque.

### ¿Qué he hecho?

Desde Kali Linux he realizado un escaneo de servicios y versiones contra el servidor Debian.

### Command

```bash
nmap -sV 192.168.10.10
```

| Elemento | Función |
|:---|:---|
| nmap | Herramienta de escaneo |
| -sV | Detección de servicios y versiones |
| 192.168.10.10 | Servidor Debian del laboratorio |

### Evidence 03 · Nmap Service Detection

<div align="center">

<img src="./evidencias/A23-auditoria-nmap-servicios-versiones-v2.png" width="950" alt="Resultados del escaneo Nmap de servicios y versiones contra Debian"/>

*Evidence 03 · Nmap Service and Version Detection*

</div>

### Results — Table 3.1

| Puerto TCP | Estado | Servicio | Versión o software |
|:---:|:---:|:---|:---|
| 21 | Open | FTP | vsftpd 3.0.5 |
| 22 | Open | SSH | OpenSSH 10.0p2 Debian 7+deb13u4 |
| 23 | Open | Telnet | Versión no identificada |
| 80 | Open | HTTP | Apache httpd 2.4.72 |
| 3306 | Open | MySQL/MariaDB | MariaDB 11.8.9, visible en la huella |

| Indicador | Resultado |
|:---|:---:|
| Versión de Nmap | 7.99 |
| Equipo activo | Sí |
| Puertos TCP examinados | 1.000 |
| Puertos abiertos | 5 |
| Puertos cerrados | 995 |
| Tiempo de escaneo | 150,08 segundos |

### ¿Qué muestra la evidencia?

El servidor responde desde la red y presenta cinco servicios accesibles entre los 1.000 puertos TCP habituales examinados.

Nmap reconoce las versiones de FTP, SSH y HTTP.

En Telnet no identifica la versión concreta. En el puerto 3306 propone MySQL, aunque la respuesta contiene referencias a MariaDB.

El signo de interrogación indica que la identificación del servicio no es concluyente.

### Nmap Port States

| Estado | Interpretación |
|:---|:---|
| Open | Existe un servicio aceptando conexiones |
| Closed | El puerto es alcanzable, pero no hay un servicio aceptando conexiones |
| Filtered | Nmap no puede determinar su estado debido a filtrado u otro obstáculo |

### Commands for Review

| Comando | Función |
|:---|:---|
| nmap 192.168.10.10 | Escanear los 1.000 puertos TCP más habituales |
| nmap -sV 192.168.10.10 | Identificar servicios y versiones |
| nmap -p- 192.168.10.10 | Escanear los 65.535 puertos TCP |

La evidencia conservada corresponde al escaneo con -sV. Los otros comandos se incluyen como referencia de estudio.

### Internal vs External Audit

| Desde dentro | Desde fuera |
|:---|:---|
| ss en Linux | Nmap desde Kali |
| Get-NetTCPConnection en Windows | Escaneo mediante la red |
| Identifica procesos locales | Identifica servicios accesibles |
| Muestra puertos en escucha | Permite analizar la exposición |

Un puerto puede estar en escucha dentro del servidor y no aparecer como abierto desde fuera si existe una regla de cortafuegos que lo bloquea.

### CVE and CVSS

| Concepto | Significado |
|:---|:---|
| CVE | Common Vulnerabilities and Exposures |
| CVSS | Common Vulnerability Scoring System |

CVE identifica vulnerabilidades conocidas.

CVSS permite expresar su gravedad mediante una puntuación.

Identificar una versión de software facilita la investigación de posibles vulnerabilidades asociadas. Sin embargo, un escaneo de versiones no demuestra automáticamente que el sistema sea vulnerable.

---

## 🧩 07 · Services and Business Requirements

### 7.1 · Debian Services — Table 4.1

La misión de srv-fisios es proporcionar el programa de gestión de la clínica y recibir los documentos escaneados.

| Puerto | Servicio y programa | Función | Quién se conecta | ¿Necesario? |
|:---:|:---|:---|:---|:---|
| 22 | SSH · sshd | Administración remota | Técnico | Sí |
| 21 | FTP · vsftpd | Recibir documentos escaneados | Multifunción | La función sí; sustituir FTP por SFTP |
| 23 | Telnet · inetutils-inetd | Administración sin cifrado | No tiene usuarios necesarios | No |
| 80 | HTTP · apache2 | Programa de gestión | PC del personal | Sí |
| 3306 | MariaDB · mariadbd | Base de datos de la aplicación | Aplicación local | Sí, solo localmente |

### 7.2 · Windows Server Services — Table 4.2

La misión de dc-fisios es gestionar las identidades del personal, el dominio y los recursos compartidos.

| Puerto | Servicio | Función | ¿Necesario? |
|:---|:---|:---|:---:|
| 53 | DNS | Resolver nombres | Sí |
| 88 y 464 | Kerberos | Autenticación y cambio de contraseña | Sí |
| 389 y 636 | LDAP / LDAPS | Consultar el directorio | Sí |
| 3268 y 3269 | Global Catalog | Consultar el catálogo global | Sí |
| 139 y 445 | SMB | Compartir recursos y directivas | Sí, según dependencias |
| 135, 593 y dinámicos | RPC | Comunicación entre servicios | Sí, según dependencias |
| 5985 | WinRM | Administración remota | Sí, solo técnico |
| 9389 | AD Web Services | Administración del directorio | Sí, solo técnico |
| 49672 observado | Print Spooler / RPC | Cola de impresión | No |

Los servicios del directorio se documentan a partir de las necesidades indicadas en el escenario. No se conserva un escaneo completo de V3 que confirme individualmente su accesibilidad.

### 7.3 · Communication Matrix — Table 4.3a

| Origen | Destino | Puerto | Finalidad |
|:---|:---|:---|:---|
| PC del personal | srv-fisios | 80 | Programa de gestión |
| Multifunción | srv-fisios | 21, futuro 22 | Enviar documentos |
| Portátil del técnico | srv-fisios | 22 | Administración remota |
| Aplicación local | srv-fisios | 3306 | Acceder a su base de datos |
| PC del personal y dirección | dc-fisios | Servicios del dominio | Autenticación y recursos |
| Portátil del técnico | dc-fisios | 5985, 9389 y servicios necesarios del dominio | Administración |
| WiFi de pacientes | Ninguno | Ninguno | No necesita acceso a servidores |

### Authorized Communications — Target Design

```mermaid
flowchart LR
    A["PC del personal"]
    B["Multifunción"]
    C["Técnico"]
    D["WiFi pacientes"]
    E["srv-fisios"]
    F["dc-fisios"]
    G["MariaDB · Loopback"]

    A -->|"HTTP 80"| E
    A -->|"Servicios del dominio"| F
    B -->|"SFTP 22 · Propuesto"| E
    C -->|"SSH 22"| E
    C -->|"Administración 5985 y 9389"| F
    E -->|"127.0.0.1:3306"| G
    D -->|"Sin acceso autorizado"| H["Red separada"]

    style A fill:#00B8FF,color:#0B1120
    style B fill:#FF7139,color:#FFFFFF
    style C fill:#8B5CF6,color:#FFFFFF
    style D fill:#FF408D,color:#FFFFFF
    style E fill:#8B5CF6,color:#FFFFFF
    style F fill:#00B8FF,color:#0B1120
    style G fill:#0B1120,color:#F1F5F9
    style H fill:#0B1120,color:#F1F5F9,stroke:#FF408D
```

Este diagrama representa las comunicaciones necesarias y el diseño de protección propuesto, no reglas de cortafuegos ya implantadas.

### Table 4.3b

**¿Quién necesita llegar desde la red al puerto 3306?**

Nadie. Solo lo necesita el programa de gestión que se ejecuta dentro del propio servidor.

**¿Quién necesita llegar al puerto 23?**

Nadie. La administración remota puede realizarse mediante SSH.

---

## 📡 08 · Traffic Analysis with Wireshark

![Phase](https://img.shields.io/badge/PHASE_04-TRAFFIC_ANALYSIS-FF408D?style=for-the-badge)

### What is Wireshark?

Wireshark es una herramienta de captura y análisis de paquetes de red.

Permite estudiar protocolos, comunicaciones, direcciones IP, direcciones MAC, puertos y contenido de los paquetes cuando este resulta visible.

### ¿Qué he hecho?

He iniciado una captura de tráfico mediante Wireshark en la interfaz eth0 de Kali Linux.

A continuación, he establecido una conexión FTP con el servidor Debian.

### Commands

```bash
ftp 192.168.10.10
```

Dentro de la sesión:

```bash
ls
```

Para finalizar una sesión FTP se utiliza:

```bash
bye
```

### Evidence 04 · FTP Traffic Capture

<div align="center">

<img src="./evidencias/A23_02-captura-trafico-conexion-ftp.webp" width="950" alt="Conexión FTP correcta al servidor Debian con Wireshark capturando tráfico"/>

*Evidence 04 · FTP Connection and Live Network Capture*

</div>

### ¿Qué muestra la evidencia?

- Wireshark está capturando desde eth0.
- La conexión FTP hacia Debian se establece correctamente.
- El servidor utiliza vsftpd 3.0.5.
- Se realiza una autenticación con la cuenta del escenario.
- El servidor devuelve 230 Login successful.
- El listado devuelve tres directorios: consentimientos, facturas e informes.
- Existe tráfico ARP visible en la ventana de Wireshark.

### FTP Response Codes

| Código | Significado |
|:---:|:---|
| 220 | Servicio preparado |
| 331 | Se requiere contraseña |
| 230 | Autenticación correcta |
| 229 | Entrada en modo pasivo extendido |
| 150 | Preparación de la transferencia |
| 226 | Transferencia finalizada correctamente |

FTP utiliza una conexión de control, normalmente TCP 21, y conexiones adicionales para la transferencia de datos.

En esta prueba se observa el uso del modo pasivo extendido.

### ARP — Address Resolution Protocol

ARP permite descubrir la dirección MAC asociada a una dirección IPv4 dentro de la red local.

En la evidencia aparecen solicitudes y respuestas ARP entre las máquinas virtuales.

### Security Finding · Unencrypted Protocols

![Finding](https://img.shields.io/badge/SECURITY_FINDING-CLEAR_TEXT_PROTOCOL-FF7139?style=for-the-badge)

FTP tradicional transmite credenciales y datos sin cifrado.

Que la contraseña no aparezca escrita en la terminal no significa que viaje protegida por la red.

La alternativa propuesta es SFTP, que utiliza el canal cifrado de SSH.

```mermaid
flowchart LR
    A["FTP Client"] -->|"TCP 21 · Sin cifrado"| B["FTP Server"]
    C["SFTP Client"] -->|"TCP 22 · Cifrado SSH"| D["SSH Server"]

    style A fill:#FF7139,color:#FFFFFF
    style B fill:#FF408D,color:#FFFFFF
    style C fill:#00B8FF,color:#0B1120
    style D fill:#8B5CF6,color:#FFFFFF
```

### Protocol Comparison

| Función | Protocolo en claro | Puerto | Alternativa cifrada | Puerto |
|:---|:---|:---:|:---|:---:|
| Transferencia de archivos | FTP | 21 | SFTP | 22 |
| Administración remota | Telnet | 23 | SSH | 22 |
| Comunicación web | HTTP | 80 | HTTPS | 443 |

SFTP significa SSH File Transfer Protocol y no debe confundirse con FTPS, que utiliza FTP protegido mediante TLS.

### Basic Authentication and Base64

La autenticación HTTP Basic utiliza Base64 para representar las credenciales.

Base64 es una codificación reversible, no un sistema de cifrado.

Si se utiliza HTTP Basic sin HTTPS, las credenciales pueden quedar expuestas a quien tenga acceso autorizado al análisis del tráfico o a un atacante situado en su recorrido.

Esta explicación es contenido de repaso del ejercicio. No se conserva una evidencia específica del paquete HTTP de autenticación.

### OSI Model — Table 5.2

| Capa | Elemento | FTP | SSH cifrado |
|:---:|:---|:---|:---|
| 2 · Enlace | Ethernet II | Direcciones MAC | Direcciones MAC |
| 3 · Red | IPv4 | IP de origen y destino | IP de origen y destino |
| 4 · Transporte | TCP | Puerto 21 de control | Puerto 22 |
| 7 · Aplicación | Protocolo | Contenido en claro | Contenido protegido mediante cifrado |

```mermaid
flowchart TD
    A["Capa 7 · Aplicación<br/>FTP o SSH"]
    B["Capa 4 · Transporte<br/>TCP y puertos"]
    C["Capa 3 · Red<br/>Direcciones IP"]
    D["Capa 2 · Enlace<br/>Direcciones MAC"]

    A --- B --- C --- D

    style A fill:#FF408D,color:#FFFFFF
    style B fill:#FF7139,color:#FFFFFF
    style C fill:#8B5CF6,color:#FFFFFF
    style D fill:#00B8FF,color:#0B1120
```

El cifrado protege el contenido de la comunicación, pero normalmente siguen siendo visibles metadatos como las direcciones IP, los puertos, los tiempos y el volumen del tráfico.

La tabla anterior explica el comportamiento esperado de los protocolos. Las capturas comparativas de FTP y SSH no forman parte de las cuatro evidencias conservadas.

---

## 🔐 09 · Security Decisions and Hardening

![Phase](https://img.shields.io/badge/PHASE_05-HARDENING_PLANNING-8B5CF6?style=for-the-badge)

La auditoría permite decidir si cada servicio resulta necesario para la misión de la clínica.

### Table 6.1 · Security Decisions

| Servidor | Puerto y servicio | Decisión | Justificación y protección | Dónde |
|:---|:---|:---|:---|:---|
| srv-fisios | 21 · FTP | Sustituir | Migrar a SFTP para proteger documentos y credenciales | Servidor y cortafuegos |
| srv-fisios | 22 · SSH | Se queda | Restringir al técnico y a la multifunción autorizada; impedir el acceso directo de root | Servidor y cortafuegos |
| srv-fisios | 23 · Telnet | Cerrar | Innecesario; SSH realiza su función de forma cifrada | Servidor |
| srv-fisios | 80 · HTTP | Se queda | Cambiar credenciales débiles y restringir a la red del personal | Servidor y cortafuegos |
| srv-fisios | 3306 · MariaDB | Se queda | Configurar escucha local en 127.0.0.1 y bloquear el acceso externo | Servidor y cortafuegos |
| dc-fisios | DNS, Kerberos, LDAP, SMB y RPC | Se queda | Mantener las comunicaciones necesarias del dominio | Cortafuegos |
| dc-fisios | 5985 y 9389 | Se queda | Restringir la administración remota al técnico | Cortafuegos |
| dc-fisios | 49672 · Print Spooler | Cerrar | Detener y deshabilitar el servicio innecesario | Servidor |

En el escenario actual no se puede implantar HTTPS todavía. Se propone proteger el acceso HTTP mientras se planifica su sustitución por HTTPS en la fase correspondiente.

### Decision Flow

```mermaid
flowchart TD
    A["Servicio identificado"]
    B{"¿Lo necesita la misión?"}
    C["Cerrar"]
    D{"¿Utiliza un mecanismo seguro?"}
    E["Sustituir"]
    F["Mantener y proteger"]
    G["Verificar funcionamiento"]

    A --> B
    B -->|No| C
    B -->|Sí| D
    D -->|No, existe alternativa viable| E
    D -->|Sí o limitación temporal| F
    C --> G
    E --> G
    F --> G

    style A fill:#0B1120,color:#F1F5F9,stroke:#8B5CF6
    style B fill:#8B5CF6,color:#FFFFFF
    style C fill:#FF408D,color:#FFFFFF
    style D fill:#FF7139,color:#FFFFFF
    style E fill:#FF7139,color:#FFFFFF
    style F fill:#00B8FF,color:#0B1120
    style G fill:#0B1120,color:#F1F5F9,stroke:#00B8FF
```

### Table 6.2 · Security Reasoning

#### 1. ¿Por qué no basta con cerrar FTP?

La multifunción necesita enviar documentos escaneados al servidor.

Cerrar FTP sin implantar una alternativa interrumpiría una función necesaria de la clínica.

Debe sustituirse por SFTP tras comprobar la compatibilidad y el funcionamiento de la multifunción.

#### 2. ¿Basta con bloquear el puerto 3306 en el cortafuegos?

No es la solución más completa.

Si la base de datos continúa escuchando en 0.0.0.0, seguirá expuesta a las interfaces de red aunque el cortafuegos limite su accesibilidad.

Como solo la necesita la aplicación local, debe configurarse para escuchar en 127.0.0.1 y complementar esa medida con el filtrado de red.

Esto aplica el principio de defensa en profundidad.

#### 3. ¿Por qué eliminar Telnet en lugar de protegerlo?

No existe una necesidad funcional de mantenerlo.

SSH proporciona administración remota cifrada.

Eliminar el servicio innecesario reduce la superficie de ataque y evita mantener dos mecanismos para una misma función.

#### 4. ¿Qué es más grave: una contraseña predeterminada débil o su captura?

En el escenario, la contraseña predeterminada constituye un problema especialmente grave porque puede adivinarse sin interceptar ninguna comunicación.

Sin embargo, una contraseña robusta también puede quedar comprometida si se transmite mediante HTTP sin cifrado.

Por tanto, es necesario cambiar las credenciales débiles, restringir el acceso y posteriormente proteger las comunicaciones mediante HTTPS.

#### 5. ¿Se puede ver todo el tráfico conectándose a una toma libre del switch?

No necesariamente.

Un switch normalmente reenvía el tráfico unicast hacia el puerto correspondiente a su destino, en lugar de enviarlo a todos los equipos.

Para una auditoría autorizada existen dos opciones:

| Ubicación | Requisitos |
|:---|:---|
| En el propio servidor | Permisos administrativos, herramienta de captura y espacio de almacenamiento |
| En un puerto espejo | Switch gestionable, configuración de port mirroring y equipo auditor |

El puerto espejo también se conoce como SPAN o port mirroring.

### Hardening Status

Las decisiones anteriores constituyen una propuesta de securización.

No se presentan como cambios ya aplicados ni como resultados de una auditoría posterior al hardening.

---

## 📚 10 · Technical Review

### Essential Ports

| Puerto | Protocolo | Nombre |
|:---:|:---|:---|
| 21 | TCP | FTP |
| 22 | TCP | SSH / SFTP |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP |
| 53 | TCP / UDP | DNS |
| 67 y 68 | UDP | DHCP |
| 80 | TCP | HTTP |
| 88 | TCP / UDP | Kerberos |
| 110 | TCP | POP3 |
| 123 | UDP | NTP |
| 135 | TCP | RPC Endpoint Mapper |
| 143 | TCP | IMAP |
| 161 y 162 | UDP habitual | SNMP |
| 389 | TCP / UDP | LDAP / CLDAP |
| 443 | TCP habitual | HTTPS |
| 445 | TCP | SMB |
| 464 | TCP / UDP | Cambio de contraseña Kerberos |
| 636 | TCP | LDAPS |
| 3268 y 3269 | TCP | Global Catalog |
| 3306 | TCP | MySQL / MariaDB |
| 3389 | TCP / UDP | RDP |
| 5985 | TCP | WinRM HTTP |
| 5986 | TCP | WinRM HTTPS |
| 9389 | TCP | Active Directory Web Services |

Los puertos anteriores son referencias habituales de estudio, no todos fueron detectados en el escaneo realizado.

### TCP vs UDP

| Característica | TCP | UDP |
|:---|:---|:---|
| Conexión | Orientado a conexión | Sin conexión |
| Entrega | Fiabilidad y orden | Sin garantía propia de entrega |
| Confirmación | Sí | No |
| Sobrecarga | Mayor | Menor |
| Ejemplos | SSH, FTP, HTTP tradicional | DHCP, NTP |

### Essential Commands

| Comando | Sistema | Finalidad |
|:---|:---|:---|
| ip -br a | Linux | Ver interfaces e IP |
| ping | Linux / Windows | Comprobar conectividad |
| ss | Linux | Consultar sockets |
| systemctl | Linux | Gestionar y consultar servicios |
| grep | Linux | Buscar patrones en texto |
| nmap | Linux | Auditoría de red |
| ftp | Linux | Conexión FTP |
| ssh | Linux | Administración remota segura |
| sftp | Linux | Transferencia segura |
| Get-Process | Windows | Consultar procesos |
| Get-NetTCPConnection | Windows | Consultar conexiones TCP |

### Security Glossary

| Concepto | Significado |
|:---|:---|
| Reconnaissance | Reconocimiento y recopilación de información |
| Enumeration | Identificación detallada de servicios y recursos |
| Fingerprinting | Identificación mediante características técnicas |
| Packet Sniffing | Captura y observación de tráfico |
| Attack Surface | Superficie de ataque |
| Hardening | Bastionado o securización |
| Least Functionality | Mínima funcionalidad |
| Least Privilege | Mínimo privilegio |
| Defense in Depth | Defensa en profundidad |
| Network Segmentation | Separación de redes según sus necesidades |
| Firewall | Control de comunicaciones mediante reglas |
| Encryption | Protección del contenido mediante cifrado |
| Encoding | Representación de datos mediante codificación |
| CVE | Identificador de vulnerabilidad conocida |
| CVSS | Sistema de puntuación de gravedad |
| PID | Identificador de proceso |
| TTL | Tiempo de vida de un paquete |
| ARP | Resolución de direcciones IPv4 a MAC |
| ICMP | Mensajes de control y diagnóstico de red |

---

## ⚠️ 11 · Risk and Security Impact

| Elemento | Aplicación práctica |
|:---|:---|
| Activos | Servidores, cuentas y documentos de la clínica |
| Amenazas | Interceptación de tráfico y acceso no autorizado |
| Vulnerabilidades o debilidades | Protocolos sin cifrado, exposición excesiva y servicios innecesarios |
| Riesgos | Divulgación de información y compromiso del sistema |
| Salvaguardas | Cifrado, control de accesos, cortafuegos y hardening |

### Preventive and Detective Controls

| Medida | Tipo | Función |
|:---|:---:|:---|
| Auditoría con Nmap | Detectiva | Identificar exposición |
| Análisis con Wireshark | Detectiva | Analizar comunicaciones |
| Auditoría de procesos | Detectiva | Identificar servicios activos |
| Migración a SFTP | Preventiva | Proteger las transferencias |
| Deshabilitar Telnet | Preventiva | Reducir la exposición |
| Restringir MariaDB | Preventiva | Limitar el acceso |
| Segmentar la red | Preventiva | Separar comunicaciones |
| Deshabilitar Print Spooler | Preventiva | Eliminar funcionalidad innecesaria |

### CIA Triad — CID

```mermaid
flowchart TD
    A["Information Security"]
    B["Confidentiality<br/>Confidencialidad"]
    C["Integrity<br/>Integridad"]
    D["Availability<br/>Disponibilidad"]

    A --- B
    A --- C
    A --- D

    style A fill:#0B1120,color:#F1F5F9,stroke:#8B5CF6
    style B fill:#FF408D,color:#FFFFFF
    style C fill:#8B5CF6,color:#FFFFFF
    style D fill:#00B8FF,color:#0B1120
```

| Dimensión | Objetivo |
|:---|:---|
| Confidencialidad | Evitar la exposición de documentos y credenciales |
| Integridad | Evitar modificaciones no autorizadas |
| Disponibilidad | Mantener operativos los servicios imprescindibles |

---

## 📸 12 · Evidence Repository

| Evidencia | Descripción | Archivo |
|:---:|:---|:---:|
| E01 | Verificación de interfaces y conectividad | [View Evidence](./evidencias/A23_01-verificacion-conectividad-red.webp) |
| E02 | Auditoría de Print Spooler mediante PowerShell | [View Evidence](./evidencias/A23-auditoria-puerto-cola-impresion-windows.webp) |
| E03 | Escaneo de servicios y versiones con Nmap | [View Evidence](./evidencias/A23-auditoria-nmap-servicios-versiones-v2.png) |
| E04 | Conexión FTP y captura de tráfico | [View Evidence](./evidencias/A23_02-captura-trafico-conexion-ftp.webp) |

Se conservan cuatro evidencias gráficas reales del laboratorio.

La numeración de esta galería sigue el orden de exposición del README y no modifica los nombres originales de los archivos.

---

## 🎓 13 · Learning Outcomes

| Competencia | Resultado documentado |
|:---|:---:|
| Configuración y comprobación de red | ✅ |
| Interpretación de ICMP y TTL | ✅ |
| Enumeración de puertos y versiones | ✅ |
| Auditoría de procesos Windows | ✅ |
| Identificación de puertos en escucha | ✅ |
| Conexión a un servidor FTP | ✅ |
| Inicio de captura con Wireshark | ✅ |
| Identificación de riesgos de exposición | ✅ |
| Planificación de medidas de hardening | ✅ |

### Evidence Scope

La documentación de esta práctica incluye las cuatro capturas disponibles y el análisis teórico de las actividades del cuaderno.

No se conservan evidencias independientes de:

- Escaneo completo de todos los puertos de ambos servidores.
- Comprobación de paquetes FTP y Telnet con credenciales en claro.
- Inspección de la autenticación HTTP.
- Comparación de paquetes cifrados SSH y SFTP.
- Aplicación y verificación posterior de las medidas de hardening.

Estas limitaciones se indican expresamente para diferenciar los resultados demostrados de los conocimientos teóricos adquiridos.

---

## 📝 14 · Conclusions

Durante esta práctica he aprendido a analizar la seguridad de una infraestructura desde diferentes perspectivas: dentro del servidor, desde otro equipo de la red y mediante la observación de las comunicaciones.

He utilizado Nmap para identificar servicios accesibles, PowerShell para relacionar procesos con puertos en escucha y Wireshark para iniciar el análisis del tráfico de red.

También he comprendido la importancia de identificar la finalidad de cada servicio antes de decidir si debe mantenerse, protegerse, sustituirse o eliminarse.

La seguridad no consiste en cerrar todos los puertos, sino en permitir exclusivamente las comunicaciones necesarias, protegerlas y reducir los riesgos sin interrumpir el funcionamiento de la organización.

La auditoría realizada constituye una base para futuras actividades de hardening, segmentación de red y defensa de sistemas.

### Key Takeaway

> Identificar, analizar, reducir, proteger y verificar.

---

## ⚖️ Ethical & Defensive Security

Todas las pruebas pertenecen a un entorno virtualizado y autorizado con fines educativos.

No se realizan escaneos sobre infraestructuras externas ni se publican credenciales o capturas de tráfico que contengan información sensible.

La documentación tiene una finalidad estrictamente formativa y defensiva.

---

<div align="center">

## 🛡️ Sandra De Tena Gómez

**From Development to Defense**

*Cybersecurity · Network Security · Blue Team · Secure Development*

[![GitHub](https://img.shields.io/badge/GitHub-SandraDeTena-FF408D?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SandraDeTena)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sandra_De_Tena-00B8FF?style=for-the-badge)](https://www.linkedin.com/in/sandradetena/)

![Learning](https://img.shields.io/badge/Continuous-Learning-8B5CF6?style=flat-square)
![Security](https://img.shields.io/badge/Security-First-FF7139?style=flat-square)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF7139,33:FF408D,66:8B5CF6,100:00B8FF&height=100&section=footer" width="100%" alt="Cybersecurity Portfolio Footer"/>

</div>
