
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF7139,33:FF408D,66:8B5CF6,100:00B8FF&height=220&section=header&text=Active%20Directory%20Security&fontSize=35&fontColor=F1F5F9&animation=fadeIn&fontAlignY=35&desc=A20%20%7C%20Cybersecurity%20Lab&descAlignY=58" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&pause=1000&color=00B8FF&center=true&vCenter=true&width=600&lines=Identity+%26+Access+Management;Active+Directory+%7C+Group+Policy;Password+Security+%7C+Account+Lockout;NTFS+Permissions+%7C+Least+Privilege" />

<br>

![IFCT0109](https://img.shields.io/badge/IFCT0109-Seguridad_Informática-FF7139?style=for-the-badge)
![MF0486](https://img.shields.io/badge/MF0486__3-Seguridad-FF408D?style=for-the-badge)
![A20](https://img.shields.io/badge/LAB-A20-8B5CF6?style=for-the-badge)

![Windows Server](https://img.shields.io/badge/Windows_Server-00B8FF?style=for-the-badge)
![Active Directory](https://img.shields.io/badge/Active_Directory-FF408D?style=for-the-badge)
![PowerShell](https://img.shields.io/badge/PowerShell-8B5CF6?style=for-the-badge)
![VirtualBox](https://img.shields.io/badge/VirtualBox-FF7139?style=for-the-badge&logo=virtualbox&logoColor=white)

![Status](https://img.shields.io/badge/STATUS-IN_PROGRESS-FF7139?style=flat-square)
![Environment](https://img.shields.io/badge/ENVIRONMENT-CONTROLLED_LAB-8B5CF6?style=flat-square)
![Security](https://img.shields.io/badge/FOCUS-DEFENSIVE_SECURITY-00B8FF?style=flat-square)

**Sandra De Tena Gómez**

*Cybersecurity Portfolio · Hands-on Learning*

</div>

---

## 🎯 01 · Lab Overview

> Identity management is the foundation of secure access.

Práctica de administración de identidades, políticas de seguridad y control de acceso mediante Active Directory en Windows Server.

El laboratorio reproduce la infraestructura informática de una clínica de fisioterapia, donde se identifican y analizan problemas relacionados con contraseñas débiles, permisos excesivos y accesos no autorizados a información confidencial.

Esta actividad continúa el trabajo desarrollado en A19, trasladando los conceptos de usuarios, grupos y permisos de Linux a un entorno Windows.

### 🔎 Security Challenges

- Contraseñas insuficientemente robustas.
- Intentos repetidos de autenticación.
- Permisos excesivos sobre carpetas compartidas.
- Acceso indebido a información confidencial.
- Riesgos derivados de la herencia de permisos.
- Necesidad de administrar las identidades de forma centralizada.

---

## 🛡️ 02 · Security Objectives

| Security Domain | Objective |
|:---|:---|
| 👤 Identity Management | Administración centralizada de identidades |
| 🏢 Active Directory | Organización de usuarios y grupos |
| ⚙️ Group Policy | Aplicación de políticas de seguridad |
| 🔑 Password Security | Protección de credenciales |
| 🔒 Account Lockout | Limitación de intentos fallidos |
| 📂 NTFS Permissions | Control de acceso a recursos |
| 🛡️ Least Privilege | Reducción de privilegios innecesarios |
| 📋 Data Classification | Clasificación de información |
| 🔍 Security Verification | Validación de las medidas aplicadas |

---

## 🖥️ 03 · Lab Environment

<div align="center">

![Server](https://img.shields.io/badge/SERVER-DC--FISIOS-8B5CF6?style=for-the-badge)
![Domain](https://img.shields.io/badge/DOMAIN-FISIOS.INTERNAL-00B8FF?style=for-the-badge)

</div>

| Elemento | Configuración |
|:---|:---|
| Máquina virtual | V3 |
| Sistema operativo | Windows Server |
| Servidor | dc-fisios |
| Dominio | fisios.internal |
| NetBIOS | FISIOS |
| Servicio | Active Directory Domain Services |
| Administración | PowerShell y herramientas gráficas |
| Virtualización | VirtualBox |

### 🏗️ Active Directory Architecture

```text
                    DC-FISIOS
                        │
                 Active Directory
                        │
                 fisios.internal
                        │
    ┌───────────────────┴───────────────────┐
    │                                       │
Organizational Units                  Group Policies
    │                                       │
    ├── Direccion                     ├── Password Policy
    ├── Recepcion                     └── Account Lockout
    ├── Fisioterapia
    ├── Administracion
    ├── Sistemas
    └── Bajas
```

### 👥 Organizational Structure

| Organizational Unit | Security Group | Members |
|:---|:---|:---|
| Direccion | g-direccion | Marta |
| Recepcion | g-recepcion | Lucía, Pablo |
| Fisioterapia | g-fisioterapia | Jorge, Sara, Andrés, Nuria, Iván, Raquel, Tomás |
| Administracion | g-administracion | Elena |
| Sistemas | — | Unidad organizativa |
| Bajas | — | Unidad organizativa |

Los nombres utilizados pertenecen al escenario ficticio del laboratorio.

---

## 📚 04 · Security Fundamentals

### Active Directory — AD

Servicio de directorio que permite administrar de forma centralizada usuarios, equipos, grupos y recursos dentro de un dominio.

### Organizational Units — OU

Contenedores que permiten organizar los objetos de Active Directory y facilitar su administración.

### Group Policy Object — GPO

Conjunto de configuraciones que permite aplicar políticas de seguridad y administración a los equipos y usuarios correspondientes.

### Identity & Access Management — IAM

| Concept | Description |
|:---|:---|
| Identification | Identificar al usuario |
| Authentication | Comprobar su identidad |
| Authorization | Determinar los recursos a los que puede acceder |
| Auditing | Registrar y revisar su actividad |

### Least Privilege

Conceder únicamente los permisos imprescindibles para realizar las funciones asignadas.

### Need to Know

Limitar el acceso a la información que cada persona necesita para desempeñar su trabajo.

### Role-Based Access Control — RBAC

Asignar permisos mediante grupos asociados a las responsabilidades de los usuarios.

### NTFS & Access Control Lists

| Permission | Description |
|:---:|:---|
| F | Full Control |
| M | Modify |
| RX | Read & Execute |
| R | Read |
| W | Write |
| OI | Object Inherit |
| CI | Container Inherit |
| I | Inherited Permission |

### Linux vs. Windows Access Control

| Linux — A19 | Windows — A20 |
|:---|:---|
| chmod | icacls |
| chown | icacls /setowner |
| getfacl | icacls |
| setfacl | icacls /grant |
| ls | dir |
| rm | del |
| Linux Groups | Active Directory Groups |
| ext4 Permissions | NTFS Permissions |

---

## ⚙️ 05 · Lab Implementation

### 5.1 · Organizational Units & Security Groups

![Status](https://img.shields.io/badge/STATUS-COMPLETED-2EA043?style=flat-square)

Creación de unidades organizativas, grupos de seguridad y asignación de usuarios según sus funciones dentro de la clínica.

La pertenencia a los grupos se ha comprobado mediante PowerShell.

### 5.2 · Domain Password Policy

![Status](https://img.shields.io/badge/STATUS-COMPLETED-2EA043?style=flat-square)

Configuración de la política de contraseñas mediante Default Domain Policy.

```text
Group Policy Management
└── Default Domain Policy
    └── Computer Configuration
        └── Policies
            └── Windows Settings
                └── Security Settings
                    └── Account Policies
                        ├── Password Policy
                        └── Account Lockout Policy
```

| Security Setting | Configured Value |
|:---|:---:|
| Minimum password length | 14 characters |
| Maximum password age | 0 days |
| Account lockout threshold | 5 attempts |
| Account lockout duration | 10 minutes |
| Reset account lockout counter | 10 minutes |
| Administrator account lockout | Enabled |

La configuración pretende reducir el riesgo asociado a contraseñas débiles y ataques de fuerza bruta.

La ausencia de caducidad periódica no elimina la necesidad de cambiar las credenciales cuando existe sospecha de compromiso.

### 5.3 · Password Policy Enforcement

![Status](https://img.shields.io/badge/STATUS-VERIFIED-2EA043?style=flat-square)

Se ha comprobado que Active Directory rechaza una contraseña que no cumple los requisitos establecidos en la política del dominio.

**Result:** Password policy enforcement verified.

### 5.4 · Account Lockout Verification

![Status](https://img.shields.io/badge/STATUS-VERIFIED-2EA043?style=flat-square)

Prueba controlada de autenticación con credenciales incorrectas sobre una cuenta ficticia del laboratorio.

| Attempt | System Result | Interpretation |
|:---:|:---:|:---|
| 01 | Error 86 | Incorrect password |
| 02 | Error 86 | Incorrect password |
| 03 | Error 86 | Incorrect password |
| 04 | Error 86 | Incorrect password |
| 05 | Error 86 | Incorrect password |
| 06 | Error 1909 | Account locked |

### 🔐 Authentication Security Flow

```text
          Authentication Request
                    │
                    ▼
            Password Validation
                    │
             Invalid Password
                    │
                    ▼
           Failed Attempt Counter
                    │
              5 Failed Attempts
                    │
                    ▼
              Account Lockout
                    │
                    ▼
       Temporary or Manual Recovery
```

### Verification Results

| Security Test | Result |
|:---|:---:|
| Password policy rejection | Verified |
| Invalid authentication attempts | Verified |
| Account lockout | Verified |
| System error 1909 | Verified |
| LockedOut = True | Verified |
| badPwdCount = 5 | Verified |
| LockedOut = False | Observed |
| Manual unlock and successful access | Pending confirmation |

### 5.5 · Information Classification

![Status](https://img.shields.io/badge/STATUS-ANALYZED-00B8FF?style=flat-square)

Clasificación de la información según su sensibilidad, presencia de datos personales y necesidad de acceso.

| Information | Classification | Personal Data |
|:---|:---:|:---:|
| Website services and schedules | Public | No |
| Treatment protocols | Internal | No |
| Patient appointments | Confidential | Yes |
| Patient invoices | Confidential | Yes |
| Payroll documents | Confidential | Yes |
| Investment plan | Confidential | No |
| Medical records | Confidential | Yes |
| Signed consent forms | Confidential | Yes |

No toda la información confidencial contiene datos personales y no todos los datos personales tienen necesariamente carácter confidencial.

### 5.6 · NTFS Access Control

![Status](https://img.shields.io/badge/STATUS-IN_PROGRESS-FF7139?style=flat-square)

Modelo de permisos previsto para las carpetas departamentales.

```text
C:\Clinica
│
├── Direccion
├── Recepcion
├── Fisioterapia
└── Administracion
    └── Nominas
```

| Folder | Modify — M | Read & Execute — RX |
|:---|:---|:---|
| Direccion | g-direccion | — |
| Recepcion | g-recepcion | g-fisioterapia, g-direccion |
| Fisioterapia | g-fisioterapia | g-direccion |
| Administracion | g-administracion | g-direccion |

La implementación y las pruebas de acceso continúan en desarrollo.

### 5.7 · Permission Inheritance Risk

La herencia de permisos puede provocar accesos a información que no está justificada por las funciones de un usuario.

```text
Administracion
│
├── g-administracion → Modify
├── g-direccion      → Read & Execute
│
└── Nominas
    └── Inherited Permissions
        ├── g-administracion → Modify
        └── g-direccion      → Read & Execute
```

> Security finding: disponer de acceso técnico a un recurso no significa necesariamente estar autorizado a conocer su contenido.

Se propone revisar los permisos específicos de las nóminas aplicando el principio de necesidad de conocer.

### 📊 Implementation Progress

- [x] Creación de unidades organizativas.
- [x] Creación de grupos de seguridad.
- [x] Asignación de usuarios.
- [x] Verificación de pertenencia a grupos.
- [x] Configuración de políticas de contraseñas.
- [x] Configuración de bloqueo de cuentas.
- [x] Prueba de rechazo de contraseña.
- [x] Verificación del bloqueo de cuentas.
- [x] Clasificación de información.
- [ ] Confirmación de recuperación de acceso.
- [ ] Auditoría inicial de permisos NTFS.
- [ ] Configuración de permisos departamentales.
- [ ] Verificación de lectura y escritura.
- [ ] Revisión de permisos heredados.
- [ ] Resto de actividades del laboratorio.
- [ ] Verificación final y conclusiones.

---


## 📸 06 · Lab Evidence

<div align="center">

![Evidence](https://img.shields.io/badge/LAB-TECHNICAL_EVIDENCE-8B5CF6?style=for-the-badge)
![Verification](https://img.shields.io/badge/SECURITY-VERIFICATION-00B8FF?style=for-the-badge)
![Progress](https://img.shields.io/badge/STATUS-IN_PROGRESS-FF7139?style=for-the-badge)

</div>

Evidencias técnicas obtenidas durante la configuración y securización del dominio fisios.internal.

### 👥 6.1 · Identity & Access Management

<details>
<summary><b>🟠 Evidence 01 · Organizational Units</b></summary>

<br>

![Creación de unidades organizativas](evidencias/A20_01-creacion-unidades-organizativas.png)

**Actividad:** creación de unidades organizativas mediante PowerShell.

**Objetivo:** estructurar Active Directory según los departamentos de la clínica.

**Security concept:** Identity Management.

</details>

<details>
<summary><b>🟣 Evidence 02 · Security Groups</b></summary>

<br>

![Creación de grupos de seguridad](evidencias/A20_02-creacion-grupos-seguridad.png)

**Actividad:** creación de grupos de seguridad departamentales.

**Objetivo:** facilitar la administración centralizada de permisos.

**Security concept:** Role-Based Access Control — RBAC.

</details>

<details>
<summary><b>🩷 Evidence 03 · Group Membership Assignment</b></summary>

<br>

![Asignación de usuarios a grupos](evidencias/A20_03-asignacion-usuarios-grupos.png)

**Actividad:** asignación de usuarios a sus correspondientes grupos de seguridad.

**Objetivo:** conceder permisos según las responsabilidades de cada trabajador.

**Security concept:** Least Privilege.

</details>

<details>
<summary><b>🔵 Evidence 04 · Group Membership Verification</b></summary>

<br>

![Verificación de pertenencia a grupos](evidencias/A20_04-verificacion-pertenencia-grupos.png)

**Actividad:** comprobación de los miembros de los grupos mediante PowerShell.

**Resultado:** verificación de la pertenencia de los usuarios a sus correspondientes departamentos.

**Security concept:** Access Control Verification.

</details>

---

### 🔑 6.2 · Group Policy & Password Security

| Evidence | Technical Activity |
|:---:|:---|
| 05 | Auditoría inicial de la política de contraseñas |
| 06 | Configuración de la política de contraseñas |
| 07 | Configuración del bloqueo de cuentas |
| 08 | Verificación de la política de seguridad del dominio |

<details>
<summary><b>🔒 Evidence 07 · Account Lockout Policy</b></summary>

<br>

![Configuración del bloqueo de cuentas](evidencias/A20_07-configuracion-bloqueo-cuentas.png)

**Actividad:** configuración de la política de bloqueo de cuentas mediante Default Domain Policy.

| Security Setting | Value |
|:---|:---:|
| Account lockout threshold | 5 attempts |
| Account lockout duration | 10 minutes |
| Reset account lockout counter | 10 minutes |
| Administrator account lockout | Enabled |

**Objetivo:** limitar los intentos repetidos de autenticación.

**Security concept:** Brute Force Protection.

</details>

---

### 🛡️ 6.3 · Authentication & Account Lockout

| Evidence | Technical Activity |
|:---:|:---|
| 10 | Verificación del rechazo de contraseña insegura |
| 13 | Verificación del bloqueo de la cuenta de Pablo |
| 14 | Verificación del estado de desbloqueo |

### Authentication Test Results

| Attempt | System Result |
|:---:|:---|
| 01 | Error 86 — Incorrect password |
| 02 | Error 86 — Incorrect password |
| 03 | Error 86 — Incorrect password |
| 04 | Error 86 — Incorrect password |
| 05 | Error 86 — Incorrect password |
| 06 | Error 1909 — Account locked |

| Active Directory Property | Observed Value |
|:---|:---:|
| LockedOut | True |
| badPwdCount | 5 |

**Security result:** verificación del funcionamiento de la política de bloqueo de cuentas.

---

### 📂 6.4 · NTFS Access Control

![Status](https://img.shields.io/badge/STATUS-PENDING_EVIDENCE-FF7139?style=flat-square)

Las evidencias correspondientes a la auditoría, configuración y verificación de permisos NTFS se incorporarán conforme avance el laboratorio.

---

### 📁 Evidence Repository

<div align="center">

[![Evidence Directory](https://img.shields.io/badge/EXPLORE-LAB_EVIDENCE-8B5CF6?style=for-the-badge&logo=github&logoColor=white)](./evidencias/)

</div>

> Todas las evidencias pertenecen a un entorno virtualizado y controlado con datos ficticios. No se publican credenciales válidas ni información personal real.

---


## 💻 07 · Commands & Technical Notes

<div align="center">

![PowerShell](https://img.shields.io/badge/COMMAND_LINE-POWERSHELL-8B5CF6?style=for-the-badge)

</div>

<details>
<summary><b>📁 Organizational Units</b></summary>

<br>

```powershell
New-ADOrganizationalUnit -Name Recepcion -Path "DC=fisios,DC=internal"
```

Creación de una unidad organizativa dentro del dominio.

```powershell
Get-ADOrganizationalUnit -Filter * |
Select-Object Name, DistinguishedName
```

Consulta de las unidades organizativas existentes.

</details>

<details>
<summary><b>👥 Security Groups & Membership</b></summary>

<br>

```powershell
New-ADGroup -Name g-recepcion -GroupScope Global -Path "OU=Recepcion,DC=fisios,DC=internal"
```

```powershell
Add-ADGroupMember g-recepcion -Members lucia,pablo
```

```powershell
Get-ADGroupMember g-recepcion | Select-Object Name
```

```powershell
Get-ADGroupMember g-fisioterapia | Select-Object Name
```

Creación, asignación y verificación de grupos de seguridad.

</details>

<details>
<summary><b>🔑 Domain Password Policy</b></summary>

<br>

```powershell
Get-ADDefaultDomainPasswordPolicy
```

Consulta de la política de contraseñas del dominio.

```powershell
gpupdate /force
```

Actualización de las políticas de grupo.

</details>

<details>
<summary><b>🔒 Account Lockout Verification</b></summary>

<br>

```powershell
Get-ADUser pablo -Properties LockedOut,badPwdCount |
Select-Object Name,LockedOut,badPwdCount
```

| Property | Description |
|:---|:---|
| LockedOut | Estado de bloqueo de la cuenta |
| badPwdCount | Contador de contraseñas incorrectas |

</details>

<details>
<summary><b>🔓 Account Recovery</b></summary>

<br>

```powershell
Unlock-ADAccount -Identity pablo
```

Permite desbloquear una cuenta mediante una operación administrativa autorizada.

</details>

<details>
<summary><b>🌐 SMB Authentication</b></summary>

<br>

```powershell
net use T: \\localhost\Todo /user:FISIOS\pablo *
```

El asterisco permite introducir la contraseña de forma interactiva sin incluirla en el comando.

```powershell
dir T:\
```

```powershell
net use T: /delete /y
```

Cierre de la conexión de red utilizada en la prueba.

</details>

<details>
<summary><b>📂 NTFS Permissions — Planned Implementation</b></summary>

<br>

```powershell
icacls C:\Clinica
```

Consulta de los permisos actuales.

```powershell
icacls C:\Clinica\Recepcion
```

Consulta de los permisos de un departamento.

| Parameter | Function |
|:---|:---|
| /grant | Conceder permisos |
| /remove | Eliminar permisos de una identidad |
| /inheritance:r | Desactivar y eliminar permisos heredados |
| /inheritance:d | Desactivar y conservar permisos heredados como explícitos |

Estos comandos forman parte del siguiente bloque de trabajo.

</details>

---

## 🔐 08 · Security Impact

### Confidentiality · Integrity · Availability

<div align="center">

![Confidentiality](https://img.shields.io/badge/C-CONFIDENTIALITY-FF7139?style=for-the-badge)
![Integrity](https://img.shields.io/badge/I-INTEGRITY-FF408D?style=for-the-badge)
![Availability](https://img.shields.io/badge/D-AVAILABILITY-00B8FF?style=for-the-badge)

</div>

| Dimension | Security Objective |
|:---|:---|
| Confidentiality | Evitar accesos no autorizados |
| Integrity | Evitar modificaciones indebidas |
| Availability | Mantener y recuperar el acceso legítimo |

### Risk Management

| Risk Element | Practical Application |
|:---|:---|
| Asset | Cuentas e información de la clínica |
| Threat | Fuerza bruta y accesos indebidos |
| Vulnerability | Contraseñas débiles y permisos excesivos |
| Risk | Acceso no autorizado |
| Safeguard | GPO, bloqueo de cuentas y permisos NTFS |
| Treatment | Risk mitigation |

### Preventive · Detective · Corrective Controls

| Security Control | Type |
|:---|:---:|
| Password policy | Preventive |
| Account lockout | Preventive |
| Security groups | Preventive |
| NTFS permissions | Preventive |
| Account status verification | Detective |
| Permission auditing | Detective |
| Authorized account recovery | Corrective |

### ISO/IEC 27002:2022

| Control | Description |
|:---:|:---|
| 5.12 | Classification of information |
| 5.15 | Access control |
| 5.16 | Identity management |
| 5.17 | Authentication information |
| 5.18 | Access rights |
| 8.3 | Information access restriction |
| 8.5 | Secure authentication |

### Esquema Nacional de Seguridad — ENS

| Measure | Description |
|:---:|:---|
| op.acc.1 | Identificación |
| op.acc.2 | Requisitos de acceso |
| op.acc.4 | Proceso de gestión de derechos de acceso |
| op.acc.6 | Mecanismo de autenticación de usuarios de la organización |

La relación con estos controles tiene una finalidad formativa y no constituye una certificación de cumplimiento normativo.

---

## 📝 09 · Conclusions

Durante esta práctica he trabajado con la administración centralizada de identidades mediante Active Directory, creando unidades organizativas, grupos de seguridad y asignando usuarios según sus responsabilidades.

He configurado políticas de contraseñas y comprobado su funcionamiento mediante pruebas controladas de autenticación, verificando el rechazo de contraseñas inseguras y el bloqueo de cuentas tras varios intentos fallidos.

También he analizado la clasificación de la información de la clínica y los riesgos derivados de la herencia de permisos, relacionándolos con el principio de mínimo privilegio y la necesidad de conocer.

La práctica me permite ampliar los conocimientos adquiridos en Linux durante A19 y trasladarlos a la administración y securización de entornos Windows Server.

### 🚧 Current Status

El laboratorio continúa en desarrollo. Las conclusiones definitivas se incorporarán después de completar las actividades restantes y verificar las medidas de seguridad aplicadas.

---

<div align="center">

![Learning](https://img.shields.io/badge/CONTINUOUS-LEARNING-FF7139?style=for-the-badge)
![Cybersecurity](https://img.shields.io/badge/DEFENSIVE-SECURITY-FF408D?style=for-the-badge)
![IAM](https://img.shields.io/badge/IDENTITY-ACCESS_MANAGEMENT-8B5CF6?style=for-the-badge)

**Sandra De Tena Gómez**

*Cybersecurity · Active Directory · Windows Security*

*Learning by doing. Securing by understanding.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF7139,33:FF408D,66:8B5CF6,100:00B8FF&height=100&section=footer" width="100%"/>

</div>
