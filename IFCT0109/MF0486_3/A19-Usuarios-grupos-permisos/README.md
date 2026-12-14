
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF7139,33:FF408D,66:8B5CF6,100:00B8FF&height=220&section=header&text=Linux%20Access%20Control&fontSize=38&fontColor=F1F5F9&animation=fadeIn&fontAlignY=35&desc=A19%20%7C%20Cybersecurity%20Lab&descAlignY=58" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&pause=1000&color=00B8FF&center=true&vCenter=true&width=600&lines=Users+%7C+Groups+%7C+Permissions;Access+Control+Lists+%7C+ACL;Least+Privilege+Principle;Linux+Security+%7C+Hardening" />

<br>

![IFCT0109](https://img.shields.io/badge/IFCT0109-Seguridad_Informática-FF7139?style=for-the-badge)
![MF0486](https://img.shields.io/badge/MF0486__3-Seguridad-FF408D?style=for-the-badge)
![A19](https://img.shields.io/badge/LAB-A19-8B5CF6?style=for-the-badge)

![Debian](https://img.shields.io/badge/Debian-FF408D?style=for-the-badge&logo=debian&logoColor=white)
![Kali](https://img.shields.io/badge/Kali_Linux-00B8FF?style=for-the-badge&logo=kalilinux&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-8B5CF6?style=for-the-badge&logo=virtualbox&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FF7139?style=for-the-badge&logo=linux&logoColor=white)

![Status](https://img.shields.io/badge/STATUS-IN_PROGRESS-FF7139?style=flat-square)

**Sandra De Tena Gómez**

*Cybersecurity Portfolio · Hands-on Learning*

</div>

---

## 🎯 01 · Lab Overview

Práctica de administración y securización de accesos en Linux, desarrollada sobre un entorno virtualizado que simula el servidor de una clínica de fisioterapia.

El objetivo principal es aplicar el principio de mínimo privilegio y proteger la información mediante una gestión adecuada de usuarios, grupos y permisos.

## 🛡️ 02 · Security Objectives

| Área | Objetivo |
|:---:|:---|
| Identity Management | Gestión de usuarios y grupos |
| Access Control | Restricción de accesos |
| Linux Permissions | Configuración de permisos |
| ACL | Gestión de permisos específicos |
| Least Privilege | Reducción de privilegios |
| Hardening | Securización del servidor |
| Verification | Comprobación de accesos |

## 🖥️ 03 · Lab Environment

<div align="center">

| V1 | V2 |
|:---:|:---:|
| 🐉 Kali Linux | 🌀 Debian |
| Equipo de administración | Servidor de la clínica |
| SSH Client | SSH Server |

</div>

```mermaid
flowchart LR
    A["V1 · Kali Linux"] -->|SSH · TCP 22| B["V2 · Debian"]
    B --> C["Users & Groups"]
    B --> D["Permissions & ACL"]
    B --> E["Sudo & Hardening"]

    style A fill:#00B8FF,color:#0B1120
    style B fill:#8B5CF6,color:#FFFFFF
    style C fill:#FF7139,color:#FFFFFF
    style D fill:#FF408D,color:#FFFFFF
    style E fill:#0B1120,color:#F1F5F9
```

## 📚 04 · Security Fundamentals

### Least Privilege

Conceder a cada usuario únicamente los permisos necesarios para realizar sus funciones.

### Role-Based Access Control — RBAC

Asignar permisos en función de las responsabilidades de cada usuario.

### Access Control List — ACL

Definir permisos específicos adicionales para usuarios y grupos.

### Linux Permissions

| Permission | Description | Value |
|:---:|:---:|:---:|
| r | Read | 4 |
| w | Write | 2 |
| x | Execute | 1 |
| - | No permission | 0 |

## ⚙️ 05 · Lab Implementation

| Fase | Actividad | Estado |
|:---:|:---|:---:|
| 01 | Preparación del entorno | Pendiente |
| 02 | Auditoría inicial | Pendiente |
| 03 | Usuarios y grupos | Pendiente |
| 04 | Permisos Linux | Pendiente |
| 05 | ACL | Pendiente |
| 06 | FAT32 | Pendiente |
| 07 | Gestión de identidades | Pendiente |
| 08 | Privilegios sudo | Pendiente |
| 09 | Restauración de permisos | Pendiente |
| 10 | Verificación final | Pendiente |

## 📸 06 · Lab Evidence

---

## 📸 Evidencias del laboratorio

### 01 · Preparación del entorno virtual

Creación de la instantánea `A19-antes` en VirtualBox antes
de realizar modificaciones en el servidor Debian.

Esta medida permite recuperar el estado anterior del sistema
en caso de error durante la práctica.

![Preparación del laboratorio](./evidencias/A19-Evidencia%2001.png)

### 02 · Conexión SSH y verificación de identidad

Acceso remoto al servidor Debian y comprobación del usuario
autenticado y del nombre del equipo.

| Comando | Resultado | Finalidad |
|---|---|---|
| `whoami` | `tecnico` | Identificar al usuario actual |
| `hostname` | `srv-fisios` | Identificar el servidor |

![Verificación SSH](./evidencias/A-19_02-conexion-ssh-servidor.png)

---


## 💻 07 · Commands & Technical Notes

### SSH — Remote Administration

```bash
ssh tecnico@192.168.10.10
```

### User Identity Verification

```bash
whoami
```

Permite identificar el usuario con el que se está trabajando.

### Hostname Verification

```bash
hostname
```

Permite identificar el equipo en el que se están ejecutando los comandos.

## 🔐 08 · Security Impact

| Dimension | Security objective |
|:---:|:---|
| Confidentiality | Evitar accesos no autorizados |
| Integrity | Evitar modificaciones indebidas |
| Availability | Mantener los recursos accesibles para usuarios autorizados |

## 📝 09 · Conclusions

Pendiente de finalizar y verificar la práctica.

---

<div align="center">

**Sandra De Tena Gómez**

Cybersecurity · Linux Security · Continuous Learning

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF7139,33:FF408D,66:8B5CF6,100:00B8FF&height=100&section=footer" width="100%"/>

</div>
