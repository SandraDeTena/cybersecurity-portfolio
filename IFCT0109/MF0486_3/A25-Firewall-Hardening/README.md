![Firewall Hardening](https://capsule-render.vercel.app/api?type=waving&color=0:FF7139,33:FF408D,66:8B5CF6,100:00B8FF&height=220&section=header&text=Firewall%20Hardening&fontSize=42&fontColor=F1F5F9&animation=fadeIn&fontAlignY=35&desc=A25%20%7C%20Cybersecurity%20Lab&descAlignY=58)

![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&pause=1100&color=00B8FF&center=true&width=750&lines=Firewall+Hardening+%7C+Linux+%26+Windows;Network+Segmentation+%7C+Zero+Trust;Access+Control+%7C+Security+Monitoring;Defense+in+Depth+%7C+Cybersecurity+Lab)

# 🛡️ A25 — Firewall Hardening

![IFCT0109](https://img.shields.io/badge/IFCT0109-Seguridad_Informática-FF7139?style=for-the-badge)
![MF0486](https://img.shields.io/badge/MF0486__3-Seguridad-FF408D?style=for-the-badge)
![LAB](https://img.shields.io/badge/LAB-A25-8B5CF6?style=for-the-badge)

![Status](https://img.shields.io/badge/STATUS-H11_COMPLETED-2EA44F?style=flat-square)
![Environment](https://img.shields.io/badge/ENVIRONMENT-CONTROLLED_LAB-00B8FF?style=flat-square)
![Evidence](https://img.shields.io/badge/EVIDENCES-37-8B5CF6?style=flat-square)
![Date](https://img.shields.io/badge/DATE-21--22_DEC_2026-FF7139?style=flat-square)

**Sandra De Tena Gómez**

*Cybersecurity Portfolio · Hands-on Learning*

[![Portfolio](https://img.shields.io/badge/CYBERSECURITY_PORTFOLIO-0B1120?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SandraDeTena/cybersecurity-portfolio)

[![Evidence Repository](https://img.shields.io/badge/EXPLORE_EVIDENCE-8B5CF6?style=for-the-badge&logo=github&logoColor=white)](./evidencias/)

---

## 📑 Contents

- [01. Lab Overview](#01-lab-overview)
- [02. Security Objectives](#02-security-objectives)
- [03. Lab Environment](#03-lab-environment)
- [04. Firewall Types and VPN](#04-firewall-types-and-vpn)
- [05. Network Segmentation and DMZ](#05-network-segmentation-and-dmz)
- [06. Firewall Rules and Test Plan](#06-firewall-rules-and-test-plan)
- [07. Network Isolation and Initial Audit](#07-network-isolation-and-initial-audit)
- [08. Linux Firewall Hardening](#08-linux-firewall-hardening)
- [09. UFW Connectivity Testing](#09-ufw-connectivity-testing)
- [10. SSH Access Restriction](#10-ssh-access-restriction)
- [11. Linux Firewall Logging](#11-linux-firewall-logging)
- [12. Windows Firewall Initial Audit](#12-windows-firewall-initial-audit)
- [13. Windows Firewall Logging](#13-windows-firewall-logging)
- [14. Windows Remote Administration Hardening](#14-windows-remote-administration-hardening)
- [15. Windows Firewall Connectivity Testing](#15-windows-firewall-connectivity-testing)
- [16. Windows Firewall Log Analysis](#16-windows-firewall-log-analysis)
- [17. Firewall Review and Zero Trust](#17-firewall-review-and-zero-trust)
- [18. Final Verification H11](#18-final-verification-h11)
- [19. Security Results](#19-security-results)
- [20. Evidence Repository](#20-evidence-repository)
- [21. Learning Outcomes and Conclusions](#21-learning-outcomes-and-conclusions)

---

## 01 Lab Overview

![Firewall](https://img.shields.io/badge/SECURITY-FIREWALL_HARDENING-FF7139?style=for-the-badge)

> From unrestricted network access to controlled and monitored communications.

Esta actividad forma parte del certificado profesional **IFCT0109 — Seguridad Informática**, correspondiente al módulo formativo **MF0486_3**.

El escenario reproduce la infraestructura informática de Fisios, una clínica ficticia de fisioterapia.

En la actividad anterior, A24 — Server Hardening, se aplicaron medidas destinadas a reducir la superficie de ataque de los servidores Linux y Windows.

En A25 se incorporan controles de seguridad adicionales mediante la configuración de cortafuegos, restricciones de acceso, segmentación de red, registro de actividad y pruebas de conectividad.

### Áreas de trabajo

| Linux Security | Windows Security | Network Security | Security Monitoring |
| :---: | :---: | :---: | :---: |
| UFW | Windows Firewall | Segmentación | Logging |
| SSH Hardening | WinRM | DMZ | Análisis de trazas |
| Default Deny | ADWS | VPN | Auditoría de cambios |
| Access Control | Active Directory | Zero Trust | Verificación H11 |

### Contexto del caso

| Referencia | Medida |
| :---: | :---: |
| Situación 2 | Separación de la red de pacientes |
| Situación 14 | Implantación de cortafuegos en los servidores |
| M10 | Segmentación de la red |
| M13 | Protección mediante cortafuegos |
| M18 | Acceso remoto seguro mediante VPN |
| H11 | Comprobación final de cortafuegos |

La ejecución técnica de la actividad se desarrolla los días **21 y 22 de diciembre de 2026**.

---

## 02 Security Objectives

Los principales objetivos de esta práctica son:

- Comprender los tipos de cortafuegos.
- Diferenciar la protección perimetral de la protección de equipos.
- Diseñar una red segmentada.
- Comprender el funcionamiento de una DMZ.
- Analizar las ventajas y limitaciones de las VPN.
- Aplicar el principio de mínimo privilegio a las comunicaciones.
- Configurar políticas de denegación por defecto.
- Definir reglas de entrada mediante origen, destino, protocolo y puerto.
- Configurar UFW en Debian.
- Configurar Windows Defender Firewall.
- Restringir SSH, WinRM y ADWS.
- Mantener la conectividad de los servicios necesarios.
- Registrar paquetes permitidos y bloqueados.
- Auditar cambios de configuración.
- Realizar pruebas positivas y negativas.
- Comprender los principios de Zero Trust.
- Documentar la comprobación técnica final H11.

---

## 03 Lab Environment

![Kali](https://img.shields.io/badge/Kali_Linux-00B8FF?style=for-the-badge&logo=kalilinux&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-FF408D?style=for-the-badge&logo=debian&logoColor=white)
![Windows](https://img.shields.io/badge/Windows_Server_2025-0078D4?style=for-the-badge)
![VirtualBox](https://img.shields.io/badge/VirtualBox-8B5CF6?style=for-the-badge&logo=virtualbox&logoColor=white)

### 3.1 Máquinas virtuales

| Máquina | Sistema operativo | Dirección IP | Función |
| :---: | :---: | :---: | :---: |
| V1 | Kali Linux | 192.168.10.100 | Equipo del técnico y auditoría |
| V2 | Debian | 192.168.10.10 | Servidor de aplicaciones |
| V3 | Windows Server | 192.168.10.20 | Controlador de dominio |

### 3.2 Arquitectura del laboratorio

```text
                    LABORATORIO FISIOS
                     192.168.10.0/24
                           |
                        int-lan
                           |
             +-------------+-------------+
             |             |             |
             V             V             V
            V1            V2            V3
          Kali          Debian       Windows
      192.168.10.100 192.168.10.10 192.168.10.20
             |             |             |
           Nmap           UFW       Windows Firewall
          Netcat          SSH       Active Directory
           SSH           HTTP          LDAP
                                       SMB
                                      WinRM
                                       ADWS
```

### 3.3 Tecnologías y herramientas

| Tecnología | Utilización |
| :---: | :---: |
| UFW | Cortafuegos de Debian |
| Windows Defender Firewall | Cortafuegos de Windows Server |
| Nmap | Auditoría y verificación de puertos |
| Netcat | Comprobación de conectividad TCP |
| PowerShell | Administración de Windows |
| Journalctl | Consulta de registros Linux |
| OpenSSH | Administración remota |
| Active Directory | Servicios de directorio |
| VirtualBox | Virtualización |

Todas las pruebas se realizan en un entorno autorizado y controlado utilizando la red interna `int-lan`.

---

## 04 Firewall Types and VPN

![Firewall Types](https://img.shields.io/badge/01-FIREWALL_TYPES-FF7139?style=for-the-badge)

### 4.1 Clasificación según su ubicación

| Tipo | Ubicación | Función |
| :---: | :---: | :---: |
| Perimetral | Entre redes | Controlar comunicaciones entre zonas |
| Host Firewall | Servidor o estación | Proteger individualmente un equipo |

Un cortafuegos perimetral no sustituye al cortafuegos local de cada servidor.

El tráfico entre equipos de una misma red puede no atravesar el cortafuegos perimetral.

### 4.2 Clasificación según su funcionamiento

| Tipo | Información analizada |
| :---: | :---: |
| Packet Filtering | IP, puerto y protocolo |
| Stateful Firewall | Estado de las conexiones |
| Application Firewall | Información de la aplicación |
| NGFW | Aplicaciones, usuarios y controles avanzados |

UFW y Windows Defender Firewall permiten implementar controles de red con seguimiento del estado de las conexiones.

### 4.3 Análisis de la propuesta comercial

| Propuesta | Valoración | Justificación |
| :---: | :---: | :---: |
| Filtro de páginas web | Cierta | Puede restringir categorías de navegación |
| Ningún virus llegará al servidor | Falsa | No garantiza protección absoluta |
| VPN para teletrabajar | Cierta | Permite establecer comunicaciones cifradas |
| Publicación inmediata del puerto 80 | Desaconsejada | Expone la aplicación HTTP a Internet |
| Eliminar los cortafuegos locales | Falsa | Se perdería una capa de protección |

### 4.4 Evaluación económica del escenario

| Concepto | Importe |
| :---: | :---: |
| Instalación del dispositivo | 2.400 euros |
| Mantenimiento mensual | 90 euros |
| Mantenimiento anual | 1.080 euros |
| Coste del primer año | 3.480 euros |

No es necesario adquirir inmediatamente un dispositivo de nueva generación para aplicar las medidas básicas de protección disponibles en los servidores.

La clínica puede utilizar sus cortafuegos locales, configurar la segmentación y evaluar soluciones específicas para filtrado web y acceso remoto.

### 4.5 Virtual Private Network

Una VPN permite establecer un túnel cifrado entre el equipo remoto y la infraestructura de la organización.

```text
Equipo remoto de Elena
          |
          | Túnel VPN cifrado
          |
       Internet
          |
   Firewall perimetral
          |
    Recursos autorizados
```

| Tecnología | Función |
| :---: | :---: |
| IPsec | Protección de comunicaciones IP |
| OpenVPN | Túneles cifrados |
| WireGuard | VPN basada en criptografía moderna |
| MFA | Refuerzo de autenticación |

Una VPN protege las comunicaciones durante el tránsito, pero no garantiza que el equipo remoto esté libre de software malicioso.

La VPN se estudia como propuesta de diseño; no se implementa en las máquinas virtuales de esta actividad.

---

## 05 Network Segmentation and DMZ

![Segmentation](https://img.shields.io/badge/02-NETWORK_SEGMENTATION-FF408D?style=for-the-badge)

### 5.1 Situación inicial

La clínica dispone inicialmente de una red compartida por el personal, los servidores y los dispositivos de pacientes.

```text
                     INTERNET
                         |
                  Router del operador
                         |
                 192.168.10.0/24
                         |
       +-----------------+-----------------+
       |                 |                 |
   Servidores        PC del personal    WiFi pacientes
       |                 |                 |
     Debian          Administración      Invitados
     Windows         Recepción           Dispositivos
                     Fisioterapia
```

Esta arquitectura permite que equipos con diferentes niveles de confianza compartan una misma red.

### 5.2 Arquitectura propuesta

```text
                        INTERNET
                            |
                   FIREWALL PERIMETRAL
                            |
          +-----------------+-----------------+
          |                 |                 |
        LAN               DMZ             GUEST WIFI
 192.168.10.0/24   192.168.20.0/24   192.168.50.0/24
          |                 |                 |
     Personal          Portal de          Pacientes
     Servidores           citas            Invitados
     Impresoras
          |                 |                 |
    Host Firewall     Host Firewall      Solo Internet
```

| Zona | Subred | Función |
| :---: | :---: | :---: |
| LAN corporativa | 192.168.10.0/24 | Recursos internos |
| DMZ | 192.168.20.0/24 | Servicios públicos propuestos |
| WiFi de invitados | 192.168.50.0/24 | Navegación de pacientes |

### 5.3 Reglas propuestas entre zonas

| Origen | Destino | Servicio | Acción |
| :---: | :---: | :---: | :---: |
| Internet | DMZ | HTTPS 443 | Allow |
| Internet | LAN | Cualquiera | Deny |
| DMZ | LAN | Nuevas conexiones no autorizadas | Deny |
| LAN | DMZ | Administración autorizada | Allow restringido |
| WiFi invitados | LAN | Cualquiera | Deny |
| WiFi invitados | DMZ | Acceso interno directo | Deny |
| WiFi invitados | Internet | Navegación autorizada | Allow |

### 5.4 Importancia de una DMZ

Una DMZ separa los servicios públicos de los recursos internos.

Si el portal de citas estuviera comprometido, la separación de redes reduciría el riesgo de acceso directo a los servidores de gestión y a Active Directory.

Mientras el servicio web público se encuentre alojado externamente y no existan servicios publicados en la clínica, no resulta necesario implantar inmediatamente una DMZ local.

### 5.5 Control del tráfico saliente

| Origen | Comunicaciones necesarias propuestas |
| :---: | :---: |
| Personal | Navegación y servicios corporativos |
| srv-fisios | Actualizaciones y servicios autorizados |
| dc-fisios | Actualizaciones y servicios de infraestructura |
| WiFi invitados | Acceso a Internet |
| Servidor DMZ | Actualizaciones y comunicaciones justificadas |

La segmentación y la filtración del tráfico saliente pueden dificultar comunicaciones no autorizadas.

Estas zonas constituyen el diseño teórico de la clínica. No se afirma que la DMZ o la red de invitados hayan sido desplegadas en el laboratorio.

---

## 06 Firewall Rules and Test Plan

![Firewall Rules](https://img.shields.io/badge/03-FIREWALL_RULES-8B5CF6?style=for-the-badge)

### 6.1 Política general

Se establece una política de seguridad basada en la denegación de conexiones entrantes que no estén expresamente permitidas.

| Dirección | Política |
| :---: | :---: |
| Incoming | Deny |
| Outgoing | Allow |
| Excepciones | Reglas autorizadas |

### 6.2 Identificación de equipos

| Equipo | Dirección IP |
| :---: | :---: |
| Portátil del técnico | 192.168.10.100 |
| Multifunción | 192.168.10.60 |
| Equipo de recepción | 192.168.10.40 |
| Servidor Debian | 192.168.10.10 |
| Controlador de dominio | 192.168.10.20 |
| Red del personal | 192.168.10.0/24 |

### 6.3 Tabla 3.1 — Reglas de seguridad

| Regla | Origen | Destino | Protocolo | Puerto | Acción |
| :---: | :---: | :---: | :---: | :---: | :---: |
| R1 | 192.168.10.100 | Debian | TCP | 22 | Allow + Log |
| R2 | 192.168.10.60 | Debian | TCP | 22 | Allow |
| R3 | 192.168.10.0/24 | Debian | TCP | 80 | Allow |
| R4 | Red del personal | Windows Server | TCP/UDP | Directorio | Allow |
| R5 | 192.168.10.100 | Windows Server | TCP | 5985 y 9389 | Allow |

R4 representa el acceso previsto a los servicios de directorio. En esta práctica se conservan las reglas predefinidas de Windows correspondientes al directorio, DNS y recursos compartidos; no se restringen individualmente a la subred del personal.

### 6.4 Tabla 3.2 — Plan de pruebas

| Control | Origen | Destino | Esperado |
| :---: | :---: | :---: | :---: |
| R1 | Kali | Debian TCP 22 | Permitido |
| R2 | Multifunción | Debian TCP 22 | Permitido |
| R3 | Red corporativa | Debian TCP 80 | Permitido |
| R4 | Debian | Windows TCP 389 y 445 | Permitido |
| R5 | Kali | Windows TCP 5985 y 9389 | Permitido |
| Política por defecto | Windows | Debian TCP 22 | Bloqueado |
| Política por defecto | Kali | Debian TCP 21, 23 y 3306 | Bloqueado |
| Política por defecto | Debian | Windows TCP 5985 y 9389 | Bloqueado |
| Segmentación | WiFi pacientes | LAN corporativa | Bloqueado |

Las pruebas de la multifunción y de la WiFi de pacientes corresponden al diseño de la clínica; estos dispositivos no están presentes en el laboratorio.

### 6.5 Importancia del orden de las reglas

En UFW, el orden de las reglas influye en el resultado de la evaluación del tráfico.

```text
ORDEN INCORRECTO

1. Denegar tráfico desde 192.168.10.0/24
2. Permitir SSH desde 192.168.10.100

Resultado: el técnico puede quedar bloqueado.


ORDEN CORRECTO

1. Permitir SSH desde 192.168.10.100
2. Denegar el resto del tráfico de la red

Resultado: el técnico conserva su acceso.
```

Se deben definir primero las excepciones específicas necesarias y comprobar el comportamiento de las reglas efectivas.

---

## 07 Network Isolation and Initial Audit

![Network Audit](https://img.shields.io/badge/04-NETWORK_AUDIT-00B8FF?style=for-the-badge)

### 7.1 Verificación de conectividad interna

Desde Kali Linux se comprueba la conectividad con Debian.

```bash
ping -c 3 192.168.10.10
```

![Evidencia 01a - Conectividad Debian en int-lan](./evidencias/A25_01a-verificacion-conectividad-debian-int-lan.png)

*Evidencia 01a — Verificación de conectividad dentro de la red interna.*

| Parámetro | Resultado |
| :---: | :---: |
| Paquetes transmitidos | 3 |
| Paquetes recibidos | 3 |
| Pérdida | 0 % |
| Conectividad interna | Correcta |

### 7.2 Verificación de aislamiento

Se intenta acceder a un destino situado fuera de la red interna del laboratorio.

```bash
curl http://10.95.144.129
```

![Evidencia 01b - Aislamiento de red interna](./evidencias/A25_01b-verificacion-aislamiento-red-interna.png)

*Evidencia 01b — Prueba negativa de conectividad hacia un destino externo a int-lan.*

El intento de conexión no se completa.

Esta prueba acredita la falta de conectividad con el destino concreto comprobado.

### 7.3 Auditoría inicial de puertos

```bash
nmap -p 21,22,23,80,3306 192.168.10.10
```

![Evidencia 02 - Auditoría inicial de puertos](./evidencias/A25_02-auditoria-inicial-puertos-antes-firewall.png)

*Evidencia 02 — Escaneo inicial antes de activar UFW.*

| Puerto TCP | Servicio | Estado inicial |
| :---: | :---: | :---: |
| 21 | FTP | Open |
| 22 | SSH | Open |
| 23 | Telnet | Closed |
| 80 | HTTP | Open |
| 3306 | MariaDB | Closed |

Se observa que FTP todavía se encuentra accesible al comenzar esta actividad.

### 7.4 Retirada del servicio FTP

Como continuación del bastionado iniciado en A24, se elimina el servicio FTP innecesario.

```bash
sudo apt purge vsftpd
```

Se repite el escaneo:

```bash
nmap -p 21,22,23,80,3306 192.168.10.10
```

![Evidencia 02b - Auditoría tras retirar FTP](./evidencias/A25_02b-auditoria-puertos-tras-retirada-ftp.png)

*Evidencia 02b — Verificación posterior a la retirada del servicio FTP.*

| Puerto TCP | Antes | Después |
| :---: | :---: | :---: |
| 21 | Open | Closed |
| 22 | Open | Open |
| 23 | Closed | Closed |
| 80 | Open | Open |
| 3306 | Closed | Closed |

En este punto, únicamente SSH y HTTP aparecen abiertos entre los puertos examinados.

---

## 08 Linux Firewall Hardening

![UFW](https://img.shields.io/badge/05-LINUX_FIREWALL-FF7139?style=for-the-badge&logo=linux&logoColor=white)

### 8.1 Auditoría inicial de UFW

Desde Kali se establece una conexión SSH con Debian.

```bash
ssh tecnico@192.168.10.10
```

Se comprueba el estado del cortafuegos.

```bash
sudo ufw status
```

![Evidencia 03 - Estado inicial de UFW](./evidencias/A25_03-verificacion-estado-inicial-ufw.png)

*Evidencia 03 — UFW inicialmente desactivado.*

Resultado:

```text
Status: inactive
```

### 8.2 Configuración de la política por defecto

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

![Evidencia 04 - Política por defecto del firewall](./evidencias/A25_04-configuracion-politica-firewall-por-defecto.png)

*Evidencia 04 — Configuración de las políticas de entrada y salida.*

| Dirección | Política configurada |
| :---: | :---: |
| Incoming | Deny |
| Outgoing | Allow |

### 8.3 Configuración de reglas iniciales

Durante la configuración se añade temporalmente una regla general de SSH, seguida de las reglas específicas.

```bash
sudo ufw allow ssh

sudo ufw allow from 192.168.10.100 to any port 22 proto tcp

sudo ufw allow from 192.168.10.60 to any port 22 proto tcp

sudo ufw allow from 192.168.10.0/24 to any port 80 proto tcp
```

![Evidencia 05 - Configuración de reglas UFW](./evidencias/A25_05-configuracion-reglas-firewall-ufw.png)

*Evidencia 05 — Configuración inicial de las reglas de entrada.*

La regla general de SSH resulta demasiado permisiva. Posteriormente se detecta mediante las pruebas de conectividad y se elimina.

### 8.4 Activación del firewall y del registro

```bash
sudo ufw logging on
sudo ufw enable
sudo ufw status numbered
sudo ufw status verbose
```

La activación del cortafuegos y del registro queda corroborada posteriormente en el historial de comandos administrativos y en la comprobación final H11.

---

## 09 UFW Connectivity Testing

![Connectivity Testing](https://img.shields.io/badge/06-CONNECTIVITY_TESTING-FF408D?style=for-the-badge)

### 9.1 Verificación del acceso SSH desde Kali

```bash
ssh tecnico@192.168.10.10
whoami
hostname
```

![Evidencia 07a - Acceso SSH permitido](./evidencias/A25_07a-prueba-acceso-ssh-permitido.png)

*Evidencia 07a — Acceso autorizado al servidor Debian.*

Resultado:

```text
tecnico
srv-fisios
```

### 9.2 Verificación del acceso HTTP

Desde el navegador de Kali se accede a la aplicación de gestión.

```text
http://192.168.10.10
```

![Evidencia 07b - Acceso HTTP permitido](./evidencias/A25_07b-prueba-acceso-http-permitido.png)

*Evidencia 07b — Aplicación web disponible después de activar el firewall.*

Los datos mostrados corresponden a pacientes y citas ficticias.

### 9.3 Escaneo externo después de activar UFW

```bash
nmap -p 21,22,23,80,3306 192.168.10.10
```

![Evidencia 08 - Verificación Nmap de puertos filtrados](./evidencias/A25_08-verificacion-nmap-puertos-filtrados.png)

*Evidencia 08 — Escaneo de puertos después de aplicar el cortafuegos.*

| Puerto | Servicio | Antes de UFW | Después de UFW |
| :---: | :---: | :---: | :---: |
| 21 | FTP | Closed | Filtered |
| 22 | SSH | Open | Open |
| 23 | Telnet | Closed | Filtered |
| 80 | HTTP | Open | Open |
| 3306 | MariaDB | Closed | Filtered |

### 9.4 Interpretación de estados Nmap

| Estado | Significado |
| :---: | :---: |
| Open | El puerto acepta conexiones |
| Closed | El destino responde, pero el puerto no está en escucha |
| Filtered | El filtrado impide determinar directamente si el puerto está abierto |

La política de denegación por defecto filtra las conexiones a los puertos sin reglas autorizadas.

### 9.5 Identificación de una regla excesivamente permisiva

Desde Windows Server se comprueba la conectividad con Debian.

```powershell
Test-NetConnection 192.168.10.10 -Port 80 -InformationLevel Quiet

Test-NetConnection 192.168.10.10 -Port 22 -InformationLevel Quiet
```

![Evidencia 09 - Prueba HTTP y SSH desde Windows antes](./evidencias/A25_09-prueba-acceso-http-ssh-desde-windows-antes.png)

*Evidencia 09 — Detección de acceso SSH innecesario desde Windows Server.*

| Servicio | Esperado | Obtenido |
| :---: | :---: | :---: |
| HTTP | True | True |
| SSH | False | True |

La prueba SSH no cumple la política de seguridad prevista.

Se identifica la necesidad de retirar la regla general que permite conexiones SSH desde cualquier origen.

---

## 10 SSH Access Restriction

![SSH Security](https://img.shields.io/badge/07-SSH_ACCESS_CONTROL-8B5CF6?style=for-the-badge)

### 10.1 Eliminación de la regla general SSH

```bash
sudo ufw status numbered
sudo ufw delete allow ssh
```

![Evidencia 10 - Eliminación de regla SSH demasiado permisiva](./evidencias/A25_10-eliminacion-regla-ssh-demasiado-permisiva.png)

*Evidencia 10 — Eliminación de la regla general SSH para IPv4 e IPv6.*

### 10.2 Verificación de reglas restringidas

```bash
sudo ufw status numbered
```

![Evidencia 10b - Verificación de reglas UFW restringidas](./evidencias/A25_10b-verificacion-reglas-ufw-restringidas.png)

*Evidencia 10b — Reglas de entrada limitadas a los orígenes autorizados.*

| Regla | Puerto | Origen | Acción |
| :---: | :---: | :---: | :---: |
| R1 | 22/tcp | 192.168.10.100 | Allow |
| R2 | 22/tcp | 192.168.10.60 | Allow |
| R3 | 80/tcp | 192.168.10.0/24 | Allow |

### 10.3 Verificación negativa desde Windows

```powershell
Test-NetConnection 192.168.10.10 -Port 22 -InformationLevel Quiet
```

![Evidencia 11a - SSH bloqueado desde Windows](./evidencias/A25_11a-verificacion-ssh-bloqueado-desde-windows.png)

*Evidencia 11a — Acceso SSH bloqueado desde una dirección no autorizada.*

Resultado:

```text
WARNING: TCP connect to (192.168.10.10 : 22) failed
False
```

### 10.4 Verificación positiva desde Kali

```bash
ssh tecnico@192.168.10.10
whoami
hostname
```

![Evidencia 11b - SSH autorizado desde Kali](./evidencias/A25_11b-verificacion-ssh-autorizado-desde-kali.png)

*Evidencia 11b — El técnico conserva el acceso autorizado.*

### 10.5 Resultado del bastionado SSH

| Origen | Antes | Después |
| :---: | :---: | :---: |
| Kali 192.168.10.100 | Permitido | Permitido |
| Windows 192.168.10.20 | Permitido | Bloqueado |
| Multifunción 192.168.10.60 | Regla prevista | Regla específica |

La conectividad del equipo del técnico queda verificada. La multifunción no está presente en el laboratorio, por lo que su acceso no se prueba funcionalmente.

---

## 11 Linux Firewall Logging

![Logging](https://img.shields.io/badge/08-LINUX_SECURITY_LOGGING-00B8FF?style=for-the-badge)

### 11.1 Consulta de paquetes bloqueados

```bash
sudo journalctl -k --since today | grep "UFW BLOCK"
```

![Evidencia 12 - Análisis de registros UFW BLOCK](./evidencias/A25_12-analisis-registros-firewall-ufw-block.png)

*Evidencia 12 — Registro de conexiones bloqueadas por UFW.*

### 11.2 Tabla 4.3 — Interpretación de trazas

| Fecha | Hora | Origen | Destino | Puerto | Acción |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 21/12/2026 | 13:09:49 | 192.168.10.100 | 192.168.10.10 | 23 | BLOCK |
| 21/12/2026 | 13:09:49 | 192.168.10.100 | 192.168.10.10 | 3306 | BLOCK |
| 21/12/2026 | 13:15:33 | 192.168.10.20 | 192.168.10.10 | 22 | BLOCK |

Las trazas demuestran que los intentos dirigidos a puertos no autorizados quedan registrados.

### 11.3 Campos relevantes de UFW

| Campo | Significado |
| :---: | :---: |
| UFW BLOCK | Paquete bloqueado |
| UFW ALLOW | Paquete permitido |
| IN | Interfaz de entrada |
| SRC | Dirección IP de origen |
| DST | Dirección IP de destino |
| PROTO | Protocolo de transporte |
| SPT | Puerto de origen |
| DPT | Puerto de destino |
| SYN | Solicitud de inicio de conexión TCP |

### 11.4 Activación del registro específico para R1

```bash
sudo ufw allow log from 192.168.10.100 to any port 22 proto tcp

sudo ufw status numbered
```

![Evidencia 13 - Activación del logging de SSH](./evidencias/A25_13-activacion-logging-regla-ssh-tecnico.png)

*Evidencia 13 — Registro específico asociado al acceso SSH del técnico.*

### 11.5 Verificación de conexiones permitidas

Se establece una nueva conexión SSH desde el equipo autorizado.

```bash
ssh tecnico@192.168.10.10
```

Se consulta el registro:

```bash
sudo journalctl -k --since today | grep "UFW ALLOW"
```

![Evidencia 14 - Verificación del registro UFW ALLOW SSH](./evidencias/A25_14-verificacion-registro-ufw-allow-ssh.png)

*Evidencia 14 — Registro de una conexión permitida del técnico.*

| Campo | Resultado |
| :---: | :---: |
| Fecha | 21/12/2026 |
| Hora | 13:22:35 |
| Acción | UFW ALLOW |
| Origen | 192.168.10.100 |
| Destino | 192.168.10.10 |
| Protocolo | TCP |
| Puerto origen | 41868 |
| Puerto destino | 22 |
| TCP flag | SYN |

### 11.6 Auditoría de cambios administrativos

```bash
sudo journalctl | grep "COMMAND=/usr/sbin/ufw"
```

![Evidencia 15 - Auditoría de cambios de reglas UFW](./evidencias/A25_15-auditoria-cambios-reglas-firewall-ufw.png)

*Evidencia 15 — Historial de comandos administrativos relacionados con el cortafuegos.*

### 11.7 Tabla 4.4a — Cambios de reglas

| Fecha | Hora | Usuario | Modificación |
| :---: | :---: | :---: | :---: |
| 21/12/2026 | 12:56:23 | tecnico | Añadir regla general SSH |
| 21/12/2026 | 13:13:53 | tecnico | Eliminar regla general SSH |
| 21/12/2026 | 13:21:20 | tecnico | Activar logging específico SSH |

Los comandos privilegiados se ejecutan mediante sudo, mostrando `USER=root` como identidad efectiva y `tecnico` como cuenta que solicita la operación.

### 11.8 Auditoría después de un incidente

Para investigar una posible intrusión se necesitan diferentes fuentes de información:

- Registros de autenticación SSH.
- Registros de conexiones del firewall.
- Fecha y hora sincronizadas.
- Historial de comandos administrativos.
- Registros de acceso a recursos.
- Copias de registros protegidas o centralizadas.

El registro de un cortafuegos permite identificar comunicaciones de red, pero no demuestra por sí solo qué archivos ha utilizado una persona dentro del sistema.

---

## 12 Windows Firewall Initial Audit

![Windows Firewall](https://img.shields.io/badge/09-WINDOWS_FIREWALL-FF7139?style=for-the-badge&logo=microsoft&logoColor=white)

### 12.1 Verificación del perfil de red

En Windows Server se comprueba el perfil de red activo.

```powershell
Get-NetConnectionProfile
```

![Evidencia 16 - Verificación del perfil de dominio](./evidencias/A25_16-verificacion-perfil-red-dominio-windows.png)

*Evidencia 16 — Perfil DomainAuthenticated en Windows Server.*

| Parámetro | Resultado |
| :---: | :---: |
| Network Name | fisios.internal |
| InterfaceAlias | Ethernet |
| NetworkCategory | DomainAuthenticated |
| DomainAuthenticationKind | Ldap |

### 12.2 Política inicial de Windows Firewall

Se abre la consola de administración avanzada.

```text
wf.msc
```

![Evidencia 17a - Política inicial Windows Firewall](./evidencias/A25_17a-politica-inicial-firewall-windows.png)

*Evidencia 17a — Verificación de políticas de los perfiles de Windows Firewall.*

| Perfil | Estado | Política entrante | Política saliente |
| :---: | :---: | :---: | :---: |
| Domain | Enabled | Block | Allow |
| Private | Enabled | Block | Allow |
| Public | Enabled | Block | Allow |

El perfil activo en el laboratorio es Domain.

### 12.3 Inventario de reglas de entrada

```powershell
(Get-NetFirewallRule -Direction Inbound -Enabled True -Action Allow).Count
```

![Evidencia 17b - Inventario de reglas de entrada](./evidencias/A25_17b-inventario-reglas-entrada-firewall-windows.png)

*Evidencia 17b — Recuento de reglas de entrada habilitadas con acción Allow.*

Resultado:

```text
123
```

El recuento incluye las reglas habilitadas que permiten tráfico entrante, no únicamente las correspondientes al perfil activo.

La instalación de roles como Active Directory incorpora reglas predefinidas necesarias para su funcionamiento.

### 12.4 Auditoría de Active Directory Web Services

```text
Inbound Rules
    > Filter by Group
    > Active Directory Web Services
```

![Evidencia 18a - Auditoría inicial ADWS 9389](./evidencias/A25_18a-auditoria-inicial-regla-adws-9389.png)

*Evidencia 18a — Regla inicial de Active Directory Web Services.*

| Parámetro | Estado inicial |
| :---: | :---: |
| Name | Active Directory Web Services (TCP-In) |
| Profile | All |
| Enabled | Yes |
| Action | Allow |
| Remote Address | Any |
| Protocol | TCP |
| Local Port | 9389 |

### 12.5 Auditoría de Windows Remote Management

```text
Inbound Rules
    > Filter by Group
    > Windows Remote Management
```

![Evidencia 18b - Auditoría inicial WinRM 5985](./evidencias/A25_18b-auditoria-inicial-reglas-winrm-5985.png)

*Evidencia 18b — Reglas iniciales de administración remota.*

| Servicio | Perfil | Puerto | Remote Address |
| :---: | :---: | :---: | :---: |
| WinRM | Domain, Private | TCP 5985 | Any |
| WinRM | Public | TCP 5985 | Local subnet |

Las reglas iniciales permiten que otros equipos alcancen los puertos de administración remota.

---

## 13 Windows Firewall Logging

![Windows Logging](https://img.shields.io/badge/10-WINDOWS_FIREWALL_LOGGING-FF408D?style=for-the-badge)

### 13.1 Activación del registro del perfil Domain

Ruta de configuración:

```text
Windows Defender Firewall
    > Properties
    > Domain Profile
    > Logging
    > Customize
```

![Evidencia 19 - Activación del registro del firewall de dominio](./evidencias/A25_19-activacion-registro-firewall-dominio.png)

*Evidencia 19 — Activación del registro de paquetes descartados.*

| Parámetro | Configuración |
| :---: | :---: |
| Profile | Domain |
| Size limit | 4096 KB |
| Log dropped packets | Yes |
| Log successful connections | No |

Archivo de registro:

```text
C:\Windows\System32\LogFiles\Firewall\pfirewall.log
```

El registro se habilita en el perfil activo durante la práctica.

---

## 14 Windows Remote Administration Hardening

![Remote Administration](https://img.shields.io/badge/11-REMOTE_ADMINISTRATION-8B5CF6?style=for-the-badge)

### 14.1 Comprobación previa desde Debian

Desde V2 se comprueba el acceso al puerto de WinRM de Windows Server.

```bash
nc -nzv -w 3 192.168.10.20 5985
```

![Evidencia 20 - Acceso WinRM desde Debian antes](./evidencias/A25_20-verificacion-acceso-winrm-desde-debian-antes.png)

*Evidencia 20 — Acceso inicial de Debian al puerto TCP 5985.*

Resultado:

```text
(UNKNOWN) [192.168.10.20] 5985 (?) open
```

La prueba evidencia que V2 puede alcanzar el puerto de administración antes de aplicar la restricción R5.

### 14.2 Restricción de la regla ADWS

Ruta de configuración:

```text
Active Directory Web Services (TCP-In)
    > Properties
    > Scope
    > Remote IP address
    > These IP addresses
```

Se añade exclusivamente:

```text
192.168.10.100
```

![Evidencia 21a - Restricción de la regla ADWS 9389](./evidencias/A25_21a-restriccion-regla-adws-9389.png)

*Evidencia 21a — Restricción de Active Directory Web Services al origen autorizado.*

### 14.3 Restricción WinRM — Domain, Private

Se modifica el ámbito de la regla correspondiente a los perfiles Domain y Private.

![Evidencia 21b - Restricción WinRM Domain Private](./evidencias/A25_21b-restriccion-regla-winrm-5985-domain-private.png)

*Evidencia 21b — Restricción del puerto 5985 en Domain y Private.*

### 14.4 Restricción WinRM — Public

Se elimina `Local subnet` de los orígenes autorizados.

Se añade exclusivamente la dirección IP del técnico.

![Evidencia 21c - Restricción WinRM Public](./evidencias/A25_21c-restriccion-regla-winrm-5985-public.png)

*Evidencia 21c — Restricción del puerto 5985 en el perfil Public.*

### 14.5 Estado final de R5

| Servicio | Perfil | Puerto TCP | Antes | Después |
| :---: | :---: | :---: | :---: | :---: |
| ADWS | All | 9389 | Any | 192.168.10.100 |
| WinRM | Domain, Private | 5985 | Any | 192.168.10.100 |
| WinRM | Public | 5985 | Local subnet | 192.168.10.100 |

Solo se modifica el ámbito remoto de las reglas de administración.

Las reglas de entrada necesarias para el funcionamiento de Active Directory y SMB se conservan.

---

## 15 Windows Firewall Connectivity Testing

![Testing](https://img.shields.io/badge/12-POSITIVE_AND_NEGATIVE_TESTING-00B8FF?style=for-the-badge)

### 15.1 Verificación negativa de WinRM y ADWS

Desde Debian:

```bash
nc -nzv -w 3 192.168.10.20 5985

nc -nzv -w 3 192.168.10.20 9389
```

![Evidencia 22a - WinRM y ADWS bloqueados desde Debian](./evidencias/A25_22a-verificacion-winrm-adws-bloqueados-desde-debian.png)

*Evidencia 22a — Accesos de administración bloqueados desde V2.*

Resultado:

```text
(UNKNOWN) [192.168.10.20] 5985 (?) : Connection timed out

(UNKNOWN) [192.168.10.20] 9389 (?) : Connection timed out
```

| Puerto | Servicio | Resultado |
| :---: | :---: | :---: |
| TCP 5985 | WinRM | Bloqueado |
| TCP 9389 | ADWS | Bloqueado |

### 15.2 Verificación de LDAP y SMB

Desde Debian se comprueba que los servicios necesarios continúan accesibles.

```bash
nc -nzv -w 3 192.168.10.20 389

nc -nzv -w 3 192.168.10.20 445
```

![Evidencia 22b - LDAP y SMB permitidos desde Debian](./evidencias/A25_22b-verificacion-ldap-smb-permitidos-desde-debian.png)

*Evidencia 22b — Los puertos de directorio y recursos compartidos permanecen accesibles.*

| Puerto | Servicio | Resultado |
| :---: | :---: | :---: |
| TCP 389 | LDAP | Open |
| TCP 445 | SMB | Open |

La prueba acredita conectividad TCP con ambos servicios.

### 15.3 Verificación positiva desde Kali

Desde la terminal local del equipo Kali:

```bash
nmap -p 5985,9389 192.168.10.20
```

![Evidencia 22c - WinRM y ADWS permitidos desde Kali](./evidencias/A25_22c-verificacion-winrm-adws-permitidos-desde-kali.png)

*Evidencia 22c — Verificación del acceso al equipo autorizado del técnico.*

Resultado:

```text
PORT      STATE SERVICE
5985/tcp  open  wsman
9389/tcp  open  adws
```

### 15.4 Matriz de resultados

| Control | Origen | Servicio | Esperado | Obtenido |
| :---: | :---: | :---: | :---: | :---: |
| R5 | Debian | WinRM | Bloqueado | Bloqueado |
| R5 | Debian | ADWS | Bloqueado | Bloqueado |
| R4 | Debian | LDAP | Permitido | Permitido |
| R4 | Debian | SMB | Permitido | Permitido |
| R5 | Kali | WinRM | Permitido | Permitido |
| R5 | Kali | ADWS | Permitido | Permitido |

La conectividad de los puertos de administración queda limitada al origen previsto en las reglas modificadas.

El acceso a los puertos no implica por sí mismo una autenticación administrativa exitosa.

---

## 16 Windows Firewall Log Analysis

![Log Analysis](https://img.shields.io/badge/13-SECURITY_LOG_ANALYSIS-FF7139?style=for-the-badge)

### 16.1 Consulta del archivo de registro

```powershell
Get-Content C:\Windows\System32\LogFiles\Firewall\pfirewall.log -Tail 10
```

![Evidencia 23 - Análisis de registros DROP de Windows Firewall](./evidencias/A25_23-analisis-registros-firewall-windows-drop.png)

*Evidencia 23 — Registros de paquetes descartados procedentes de Debian.*

### 16.2 Registros obtenidos

| Fecha | Hora | Acción | Protocolo | Origen | Destino | Puerto |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 22/12/2026 | 09:56:49 | DROP | TCP | 192.168.10.10 | 192.168.10.20 | 5985 |
| 22/12/2026 | 09:56:50 | DROP | TCP | 192.168.10.10 | 192.168.10.20 | 5985 |
| 22/12/2026 | 09:56:51 | DROP | TCP | 192.168.10.10 | 192.168.10.20 | 5985 |
| 22/12/2026 | 09:56:57 | DROP | TCP | 192.168.10.10 | 192.168.10.20 | 9389 |
| 22/12/2026 | 09:56:58 | DROP | TCP | 192.168.10.10 | 192.168.10.20 | 9389 |
| 22/12/2026 | 09:57:00 | DROP | TCP | 192.168.10.10 | 192.168.10.20 | 9389 |

### 16.3 Tabla 5.4 — Interpretación de una traza

Registro real obtenido:

```text
2026-12-22 09:56:49 DROP TCP 192.168.10.10 192.168.10.20 55946 5985 60 S 2993002777 0 64240 - - - RECEIVE 4
```

| Campo | Valor | Interpretación |
| :---: | :---: | :---: |
| Date | 2026-12-22 | Fecha |
| Time | 09:56:49 | Hora local |
| Action | DROP | Paquete descartado |
| Protocol | TCP | Protocolo |
| Source IP | 192.168.10.10 | Servidor Debian |
| Destination IP | 192.168.10.20 | Windows Server |
| Source Port | 55946 | Puerto temporal de origen |
| Destination Port | 5985 | WinRM |
| Size | 60 | Tamaño del paquete |
| TCP Flags | S | SYN |
| Path | RECEIVE | Tráfico de entrada |
| PID | 4 | Identificador registrado |

### 16.4 Distribución de paquetes bloqueados

```text
WinRM  TCP 5985   ███   3 paquetes

ADWS   TCP 9389   ███   3 paquetes

TOTAL                   6 paquetes
```

Los seis registros corresponden a las solicitudes de conexión y retransmisiones durante las pruebas controladas.

No se clasifican como seis incidentes de seguridad independientes.

### 16.5 Correlación de resultados

| Fuente | Información |
| :---: | :---: |
| Netcat | Las conexiones agotan el tiempo de espera |
| Windows Firewall | Los paquetes quedan registrados como DROP |
| Reglas R5 | El origen Debian no está autorizado |
| Nmap desde Kali | Los puertos permanecen accesibles al técnico |

La correlación entre reglas, pruebas y registros permite documentar el funcionamiento del control de seguridad.

---

## 17 Firewall Review and Zero Trust

![Zero Trust](https://img.shields.io/badge/14-ZERO_TRUST_AND_GOVERNANCE-FF408D?style=for-the-badge)

### 17.1 Tabla 6.1a — Revisión periódica

| Elemento | Comprobación |
| :---: | :---: |
| Estado | Cortafuegos habilitado |
| Política por defecto | Denegación de tráfico entrante no autorizado |
| Reglas | Solo servicios y orígenes necesarios |
| Registros | Logging activo y trazabilidad |
| Cambios | Modificaciones autorizadas y documentadas |
| Pruebas | Accesos legítimos permitidos y resto bloqueado |

### 17.2 Tabla 6.1b — Plan de mantenimiento

| Elemento | Propuesta |
| :---: | :---: |
| Frecuencia | Revisión mensual |
| Responsable | Personal técnico autorizado |
| Seguimiento de registros | Revisiones más frecuentes |
| Revisión extraordinaria | Incidentes y cambios de infraestructura |
| Documentación | Registro de mantenimiento y seguridad |
| Comunicación | Información a la dirección |

### 17.3 Tabla 6.2 — Zero Trust

El modelo de confianza cero evita conceder confianza implícita únicamente por la ubicación de un usuario o dispositivo dentro de una red.

```text
Modelo tradicional

Pertenencia a la red
          |
          V
Acceso según la zona


Modelo Zero Trust

Usuario + Dispositivo + Recurso
          |
          V
Verificación y autorización explícita
          |
          V
Acceso mínimo necesario
```

### 17.4 Comparación con la regla R5

| Control | Regla R5 |
| :---: | :---: |
| Origen de la conexión | Sí |
| Dirección IP | Sí |
| Puerto de destino | Sí |
| Identidad real del usuario | No |
| Identidad verificada del dispositivo | No |
| Estado de seguridad del dispositivo | No |
| MFA | No |
| Autorización individual sobre recursos | No |

La restricción por dirección IP es una medida de reducción de exposición, pero no constituye una implementación completa de Zero Trust.

Se requieren controles de identidad, autenticación, autorización y evaluación del dispositivo.

---

## 18 Final Verification H11

![H11](https://img.shields.io/badge/H11-TECHNICAL_VERIFICATION_COMPLETED-2EA44F?style=for-the-badge)

### 18.1 Verificación final del firewall de Debian

```bash
sudo ufw status verbose
```

![Evidencia 24 - Verificación final UFW H11](./evidencias/A25_24-verificacion-final-firewall-ufw-h11.png)

*Evidencia 24 — Configuración definitiva del cortafuegos de Debian.*

Resultado observado:

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To       Action     From
--       ------     ----
22/tcp   ALLOW IN   192.168.10.100 (log)
22/tcp   ALLOW IN   192.168.10.60
80/tcp   ALLOW IN   192.168.10.0/24
```

### 18.2 Verificación final del registro de Windows

```powershell
Get-Content C:\Windows\System32\LogFiles\Firewall\pfirewall.log -Tail 10
```

![Evidencia 25 - Verificación final del registro Windows H11](./evidencias/A25_25-verificacion-final-registro-firewall-windows-h11.png)

*Evidencia 25 — Comprobación final de las trazas de Windows Firewall.*

Se conservan los registros DROP correspondientes a las pruebas realizadas desde Debian hacia los puertos 5985 y 9389.

### 18.3 Verificación final de WinRM

![Evidencia 26a - Verificación final de reglas WinRM H11](./evidencias/A25_26a-verificacion-final-reglas-winrm-5985-h11.png)

*Evidencia 26a — Verificación de las dos reglas WinRM restringidas.*

| Perfil | Enabled | Action | Remote Address | Puerto |
| :---: | :---: | :---: | :---: | :---: |
| Domain, Private | Yes | Allow | 192.168.10.100 | 5985 |
| Public | Yes | Allow | 192.168.10.100 | 5985 |

### 18.4 Verificación final de ADWS

![Evidencia 26b - Verificación final ADWS H11](./evidencias/A25_26b-verificacion-final-regla-adws-9389-h11.png)

*Evidencia 26b — Verificación de la regla final de Active Directory Web Services.*

| Perfil | Enabled | Action | Remote Address | Puerto |
| :---: | :---: | :---: | :---: | :---: |
| All | Yes | Allow | 192.168.10.100 | 9389 |

### 18.5 Checklist de comprobación

- [x] Conectividad interna comprobada.
- [x] Auditoría inicial de puertos realizada.
- [x] FTP retirado.
- [x] UFW habilitado.
- [x] Política de entrada por defecto configurada.
- [x] Reglas R1, R2 y R3 configuradas.
- [x] Regla general SSH eliminada.
- [x] Acceso SSH autorizado comprobado.
- [x] Acceso SSH no autorizado bloqueado.
- [x] Registro UFW BLOCK comprobado.
- [x] Registro UFW ALLOW comprobado.
- [x] Auditoría de cambios administrativos realizada.
- [x] Perfil de dominio verificado.
- [x] Inventario inicial de reglas Windows realizado.
- [x] Registro de paquetes descartados habilitado.
- [x] Reglas WinRM y ADWS restringidas.
- [x] Accesos no autorizados bloqueados.
- [x] Conectividad LDAP y SMB conservada.
- [x] Accesos desde Kali verificados.
- [x] Trazas Windows Firewall analizadas.
- [x] Evidencias técnicas finales H11 recopiladas.
- [ ] Restauración de nat-curso al finalizar el laboratorio.
- [ ] Instantáneas finales A25-hecha de V2 y V3.

### 18.6 Instantáneas y continuidad del laboratorio

Las máquinas virtuales se mantienen operativas para continuar con las siguientes actividades.

El apagado, la restauración de la red `nat-curso` y la creación de las instantáneas finales `A25-hecha` quedan pendientes en el momento de redactar esta documentación.

---

## 19 Security Results

![Results](https://img.shields.io/badge/SECURITY-RESULTS-8B5CF6?style=for-the-badge)

### 19.1 Resultados en Debian

| Control | Antes | Después |
| :---: | :---: | :---: |
| UFW | Inactive | Active |
| Política de entrada | Sin UFW activo | Deny |
| Registro | No activo mediante UFW | On |
| FTP | Open | Filtered |
| Telnet | Closed | Filtered |
| MariaDB | Closed | Filtered |
| SSH desde Kali | Permitido | Permitido |
| SSH desde Windows | Permitido | Bloqueado |
| HTTP desde Kali | Permitido | Permitido |

### 19.2 Resultados en Windows Server

| Control | Antes | Después |
| :---: | :---: | :---: |
| Firewall | Active | Active |
| WinRM Domain, Private | Any | 192.168.10.100 |
| WinRM Public | Local subnet | 192.168.10.100 |
| ADWS | Any | 192.168.10.100 |
| WinRM desde Debian | Permitido | Bloqueado |
| ADWS desde Debian | No probado | Bloqueado |
| WinRM desde Kali | No probado | Permitido |
| ADWS desde Kali | No probado | Permitido |
| LDAP desde Debian | No probado | Permitido |
| SMB desde Debian | No probado | Permitido |
| Logging DROP | Por activar | Activo |

### 19.3 Arquitectura final de comunicaciones

```text
V1 - KALI LINUX
192.168.10.100
        |
        +---- TCP 22 -------> Debian   ALLOW + LOG
        |
        +---- TCP 80 -------> Debian   ALLOW
        |
        +---- TCP 5985 -----> Windows  ALLOW
        |
        +---- TCP 9389 -----> Windows  ALLOW


V2 - DEBIAN
192.168.10.10
        |
        +---- TCP 389 ------> Windows  ALLOW
        |
        +---- TCP 445 ------> Windows  ALLOW
        |
        +---- TCP 5985 --X--> Windows  DROP
        |
        +---- TCP 9389 --X--> Windows  DROP


V3 - WINDOWS SERVER
192.168.10.20
        |
        +---- TCP 22 ----X--> Debian   BLOCK
```

### 19.4 Defensa en profundidad

| Capa | Medida |
| :---: | :---: |
| Red | Segmentación propuesta |
| Perímetro | Control de comunicaciones entre zonas |
| Servidores | UFW y Windows Firewall |
| Servicios | Restricciones SSH, ADWS y WinRM |
| Identidad | Autenticación y autorización |
| Monitorización | Logging y auditoría |
| Validación | Pruebas positivas y negativas |

### 19.5 Riesgos residuales

- HTTP sigue disponible sin cifrado HTTPS.
- Una dirección IP autorizada no acredita por sí sola la identidad de un dispositivo.
- La política saliente general permite tráfico que podría requerir restricciones adicionales.
- Las reglas de directorio de Windows conservan sus ámbitos predefinidos.
- La red de invitados y DMZ pertenecen al diseño teórico.
- La VPN requiere una implantación y verificación independiente.
- La multifunción no está disponible para pruebas funcionales.
- Se recomienda centralizar y proteger los registros de seguridad.
- Se debe completar el cierre de VirtualBox y guardar las instantáneas finales.

---

## 20 Evidence Repository

![Evidence](https://img.shields.io/badge/EVIDENCE_REPOSITORY-37_IMAGES-00B8FF?style=for-the-badge)

### 20.1 Network Audit and Linux Firewall

| ID | Descripción | Archivo |
| :---: | :---: | :---: |
| E01a | Conectividad interna Debian | [Ver evidencia](./evidencias/A25_01a-verificacion-conectividad-debian-int-lan.png) |
| E01b | Aislamiento de red interna | [Ver evidencia](./evidencias/A25_01b-verificacion-aislamiento-red-interna.png) |
| E02 | Auditoría inicial de puertos | [Ver evidencia](./evidencias/A25_02-auditoria-inicial-puertos-antes-firewall.png) |
| E02b | Auditoría tras retirada de FTP | [Ver evidencia](./evidencias/A25_02b-auditoria-puertos-tras-retirada-ftp.png) |
| E03 | Estado inicial UFW | [Ver evidencia](./evidencias/A25_03-verificacion-estado-inicial-ufw.png) |
| E04 | Política por defecto | [Ver evidencia](./evidencias/A25_04-configuracion-politica-firewall-por-defecto.png) |
| E05 | Configuración de reglas UFW | [Ver evidencia](./evidencias/A25_05-configuracion-reglas-firewall-ufw.png) |
| E07a | Acceso SSH permitido | [Ver evidencia](./evidencias/A25_07a-prueba-acceso-ssh-permitido.png) |
| E07b | Acceso HTTP permitido | [Ver evidencia](./evidencias/A25_07b-prueba-acceso-http-permitido.png) |
| E08 | Escaneo de puertos filtrados | [Ver evidencia](./evidencias/A25_08-verificacion-nmap-puertos-filtrados.png) |
| E09 | Pruebas iniciales desde Windows | [Ver evidencia](./evidencias/A25_09-prueba-acceso-http-ssh-desde-windows-antes.png) |
| E10 | Eliminación de regla general SSH | [Ver evidencia](./evidencias/A25_10-eliminacion-regla-ssh-demasiado-permisiva.png) |
| E10b | Reglas UFW restringidas | [Ver evidencia](./evidencias/A25_10b-verificacion-reglas-ufw-restringidas.png) |
| E11a | SSH bloqueado desde Windows | [Ver evidencia](./evidencias/A25_11a-verificacion-ssh-bloqueado-desde-windows.png) |
| E11b | SSH autorizado desde Kali | [Ver evidencia](./evidencias/A25_11b-verificacion-ssh-autorizado-desde-kali.png) |

### 20.2 Linux Firewall Logging

| ID | Descripción | Archivo |
| :---: | :---: | :---: |
| E12 | Registros UFW BLOCK | [Ver evidencia](./evidencias/A25_12-analisis-registros-firewall-ufw-block.png) |
| E13 | Activación logging SSH | [Ver evidencia](./evidencias/A25_13-activacion-logging-regla-ssh-tecnico.png) |
| E14 | Registro UFW ALLOW SSH | [Ver evidencia](./evidencias/A25_14-verificacion-registro-ufw-allow-ssh.png) |
| E15 | Auditoría de cambios UFW | [Ver evidencia](./evidencias/A25_15-auditoria-cambios-reglas-firewall-ufw.png) |

### 20.3 Windows Firewall Hardening

| ID | Descripción | Archivo |
| :---: | :---: | :---: |
| E16 | Perfil de red de dominio | [Ver evidencia](./evidencias/A25_16-verificacion-perfil-red-dominio-windows.png) |
| E17a | Política inicial Windows Firewall | [Ver evidencia](./evidencias/A25_17a-politica-inicial-firewall-windows.png) |
| E17b | Inventario de reglas de entrada | [Ver evidencia](./evidencias/A25_17b-inventario-reglas-entrada-firewall-windows.png) |
| E18a | Auditoría inicial ADWS | [Ver evidencia](./evidencias/A25_18a-auditoria-inicial-regla-adws-9389.png) |
| E18b | Auditoría inicial WinRM | [Ver evidencia](./evidencias/A25_18b-auditoria-inicial-reglas-winrm-5985.png) |
| E19 | Activación del registro Domain | [Ver evidencia](./evidencias/A25_19-activacion-registro-firewall-dominio.png) |
| E20 | Acceso inicial WinRM desde Debian | [Ver evidencia](./evidencias/A25_20-verificacion-acceso-winrm-desde-debian-antes.png) |
| E21a | Restricción ADWS 9389 | [Ver evidencia](./evidencias/A25_21a-restriccion-regla-adws-9389.png) |
| E21b | Restricción WinRM Domain Private | [Ver evidencia](./evidencias/A25_21b-restriccion-regla-winrm-5985-domain-private.png) |
| E21c | Restricción WinRM Public | [Ver evidencia](./evidencias/A25_21c-restriccion-regla-winrm-5985-public.png) |
| E22a | WinRM y ADWS bloqueados | [Ver evidencia](./evidencias/A25_22a-verificacion-winrm-adws-bloqueados-desde-debian.png) |
| E22b | LDAP y SMB permitidos | [Ver evidencia](./evidencias/A25_22b-verificacion-ldap-smb-permitidos-desde-debian.png) |
| E22c | WinRM y ADWS permitidos desde Kali | [Ver evidencia](./evidencias/A25_22c-verificacion-winrm-adws-permitidos-desde-kali.png) |
| E23 | Análisis de registros Windows DROP | [Ver evidencia](./evidencias/A25_23-analisis-registros-firewall-windows-drop.png) |

### 20.4 Final Verification H11

| ID | Descripción | Archivo |
| :---: | :---: | :---: |
| E24 | Verificación final UFW | [Ver evidencia](./evidencias/A25_24-verificacion-final-firewall-ufw-h11.png) |
| E25 | Registro final Windows Firewall | [Ver evidencia](./evidencias/A25_25-verificacion-final-registro-firewall-windows-h11.png) |
| E26a | Reglas finales WinRM | [Ver evidencia](./evidencias/A25_26a-verificacion-final-reglas-winrm-5985-h11.png) |
| E26b | Regla final ADWS | [Ver evidencia](./evidencias/A25_26b-verificacion-final-regla-adws-9389-h11.png) |

### Resumen del repositorio

| Categoría | Evidencias |
| :---: | :---: |
| Network Audit and Linux Firewall | 15 |
| Linux Firewall Logging | 4 |
| Windows Firewall Hardening | 14 |
| Final Verification H11 | 4 |
| **Total** | **37** |

Se conserva la numeración original de las evidencias del laboratorio.

---

## 21 Learning Outcomes and Conclusions

![Learning](https://img.shields.io/badge/LEARNING-OUTCOMES-FF7139?style=for-the-badge)

### 21.1 Competencias adquiridas

- Administración de cortafuegos Linux y Windows.
- Configuración de políticas de seguridad por defecto.
- Diseño y evaluación de reglas de filtrado.
- Aplicación del principio de mínimo privilegio.
- Auditoría de puertos y servicios.
- Uso de Nmap y Netcat.
- Administración segura mediante SSH.
- Restricción de servicios de administración remota.
- Análisis de registros UFW y Windows Firewall.
- Correlación de eventos de red.
- Auditoría de cambios administrativos.
- Segmentación de redes.
- Diseño conceptual de una DMZ.
- Comprensión de VPN y Zero Trust.
- Verificación de disponibilidad de servicios.
- Documentación de procedimientos técnicos.

### 21.2 Relación con Blue Team y SOC

| Competencia | Aplicación profesional |
| :---: | :---: |
| Network Security | Protección de comunicaciones |
| System Hardening | Reducción de superficie de ataque |
| Access Control | Restricción de orígenes y servicios |
| Security Monitoring | Análisis de registros de red |
| Incident Detection | Identificación de comunicaciones no autorizadas |
| Change Auditing | Trazabilidad de configuraciones |
| Risk Management | Evaluación de exposición y riesgos |
| Security Validation | Pruebas de controles de seguridad |

### 21.3 Conclusiones

La configuración de cortafuegos constituye una parte fundamental de la defensa en profundidad de una infraestructura informática.

Durante esta actividad se han aplicado medidas de filtrado tanto en Debian como en Windows Server, partiendo de una auditoría inicial y un plan de pruebas.

La configuración de UFW permite denegar conexiones entrantes no autorizadas y definir excepciones para los servicios necesarios.

La detección de una regla SSH excesivamente permisiva y su posterior eliminación demuestra la importancia de verificar los controles mediante pruebas negativas.

En Windows Server, la restricción de WinRM y Active Directory Web Services reduce la exposición de los servicios de administración, manteniendo la conectividad necesaria de LDAP y SMB.

El análisis de registros permite correlacionar las pruebas realizadas con las decisiones adoptadas por los cortafuegos.

La comprobación técnica H11 acredita que ambos sistemas aplican las medidas de filtrado documentadas.

El objetivo de un cortafuegos no consiste simplemente en bloquear comunicaciones, sino en permitir exclusivamente aquellas que resultan necesarias y autorizadas.

> Security is not about blocking everything. It is about allowing only what is necessary.

---

## 🔐 Ethical Disclaimer

Esta actividad ha sido realizada exclusivamente con fines educativos dentro de un laboratorio virtualizado, controlado y autorizado.

Las direcciones IP, nombres de máquinas, cuentas y datos utilizados corresponden al escenario ficticio de la clínica Fisios.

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
