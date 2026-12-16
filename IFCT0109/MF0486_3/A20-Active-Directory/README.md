<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF7139,33:FF408D,66:8B5CF6,100:00B8FF&height=230&section=header&text=Active%20Directory%20Security&fontSize=35&fontColor=F1F5F9&animation=fadeIn&fontAlignY=35&desc=A20%20%7C%20Identity%20%26%20Access%20Management&descAlignY=58" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&pause=1200&color=00B8FF&center=true&vCenter=true&width=650&lines=Active+Directory+%7C+Windows+Server;Identity+%26+Access+Management;Group+Policy+%7C+Password+Security;NTFS+Permissions+%7C+Least+Privilege;Privileged+Access+Management+%7C+PAM"/>

<br>

![IFCT0109](https://img.shields.io/badge/IFCT0109-Seguridad_Informática-FF7139?style=for-the-badge)
![MF0486](https://img.shields.io/badge/MODULE-MF0486__3-FF408D?style=for-the-badge)
![A20](https://img.shields.io/badge/LAB-A20-8B5CF6?style=for-the-badge)

![Status](https://img.shields.io/badge/STATUS-COMPLETED-2EA043?style=flat-square)
![Scope](https://img.shields.io/badge/CLASS_SCOPE-01--04-8B5CF6?style=flat-square)
![Evidence](https://img.shields.io/badge/TECHNICAL_EVIDENCE-47-00B8FF?style=flat-square)
![Environment](https://img.shields.io/badge/ENVIRONMENT-CONTROLLED_LAB-FF7139?style=flat-square)

**Sandra De Tena Gómez**

*Cybersecurity Portfolio · Hands-on Learning*

[![Portfolio](https://img.shields.io/badge/CYBERSECURITY_PORTFOLIO-0B1120?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SandraDeTena/cybersecurity-portfolio)
[![Evidence Repository](https://img.shields.io/badge/EXPLORE_ALL_EVIDENCE-8B5CF6?style=for-the-badge&logo=github&logoColor=white)](./evidencias/)

</div>

---

## 🎯 01 · Lab Overview

> **From excessive access to controlled identities.**
>
> De los accesos excesivos a una gestión segura de identidades.

Laboratorio práctico de administración, auditoría y securización de identidades mediante Active Directory en Windows Server, desarrollado dentro del certificado profesional IFCT0109 de Seguridad Informática.

El escenario reproduce la infraestructura informática de Fisios, una clínica ficticia de fisioterapia que presenta diferentes problemas de seguridad relacionados con sus usuarios, contraseñas y permisos de acceso.

El objetivo consiste en reducir los riesgos mediante la aplicación de políticas de seguridad, la administración centralizada de identidades y la comprobación de los permisos efectivos.

Esta documentación comprende los apartados 1 al 4 realizados durante las sesiones de clase.

<div align="center">

| 👥 Identity | 🔑 Authentication | 🔒 Authorization | 🛡️ Privileged Access |
|:---:|:---:|:---:|:---:|
| Usuarios | Contraseñas | Permisos | Administración |
| IAM | GPO | RBAC & ACL | PAM |

</div>

---

## 🖥️ 02 · Technologies & Lab Environment

<div align="center">

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/windows11/windows11-original.svg" width="65" height="65" alt="Windows"/>&nbsp;&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/powershell/powershell-original.svg" width="65" height="65" alt="PowerShell"/>&nbsp;&nbsp;&nbsp;
<img src="https://cdn.simpleicons.org/virtualbox/8B5CF6" width="65" height="65" alt="VirtualBox"/>

<br><br>

![Windows Server](https://img.shields.io/badge/Windows_Server-00B8FF?style=for-the-badge)
![Active Directory](https://img.shields.io/badge/Active_Directory-FF408D?style=for-the-badge)
![PowerShell](https://img.shields.io/badge/PowerShell-8B5CF6?style=for-the-badge)
![VirtualBox](https://img.shields.io/badge/VirtualBox-FF7139?style=for-the-badge&logo=virtualbox&logoColor=white)

![NTFS](https://img.shields.io/badge/File_System-NTFS-00B8FF?style=flat-square)
![SMB](https://img.shields.io/badge/File_Sharing-SMB-FF7139?style=flat-square)
![GPO](https://img.shields.io/badge/Group_Policy-GPO-FF408D?style=flat-square)
![ACL](https://img.shields.io/badge/Access_Control-ACL-8B5CF6?style=flat-square)

| Component | Configuration |
|:---:|:---:|
| Virtual Machine | V3 |
| Operating System | Windows Server |
| Server | dc-fisios |
| DNS Domain | fisios.internal |
| NetBIOS Domain | FISIOS |
| Directory Service | Active Directory Domain Services |
| File System | NTFS |
| Network Sharing | SMB |
| Administration | PowerShell |
| Virtualization | Oracle VirtualBox |
| Environment | Controlled Security Lab |

</div>

### Infrastructure Architecture

```text
                       ORACLE VIRTUALBOX
                               │
                               ▼
                  ┌────────────────────────┐
                  │   V3 · WINDOWS SERVER  │
                  │       DC-FISIOS         │
                  │    fisios.internal     │
                  └───────────┬────────────┘
                              │
           ┌──────────────────┼──────────────────┐
           ▼                  ▼                  ▼
      ACTIVE DIRECTORY    GROUP POLICY        SMB / NTFS
           │                  │                  │
       Usuarios          Contraseñas          Carpetas
       Grupos            Bloqueos             Permisos
       OU                Políticas            ACL
           │                  │                  │
           └──────────────────┼──────────────────┘
                              ▼
                   POWERSHELL VERIFICATION
```

Las pruebas se realizaron en V3 utilizando diferentes identidades del dominio mediante conexiones SMB locales, verificando el comportamiento de los controles de acceso.

---

## 🛡️ 03 · Security Fundamentals

<div align="center">

![IAM](https://img.shields.io/badge/IAM-Identity_%26_Access_Management-FF7139?style=for-the-badge)

![RBAC](https://img.shields.io/badge/RBAC-Role_Based_Access_Control-FF408D?style=for-the-badge)

![PAM](https://img.shields.io/badge/PAM-Privileged_Access_Management-8B5CF6?style=for-the-badge)

![ACL](https://img.shields.io/badge/ACL-Access_Control_List-00B8FF?style=for-the-badge)

</div>

| Concepto | Aplicación |
|:---|:---|
| Active Directory | Administración centralizada de usuarios, equipos y grupos. |
| OU | Unidad organizativa que permite estructurar el directorio. |
| GPO | Aplicación centralizada de políticas de configuración y seguridad. |
| IAM | Gestión del ciclo de vida de las identidades y sus accesos. |
| RBAC | Asignación de permisos mediante roles y responsabilidades. |
| PAM | Gestión y protección de identidades privilegiadas. |
| ACL | Lista de permisos asociados a un recurso. |
| NTFS | Sistema de archivos con mecanismos de control de acceso. |
| SMB | Protocolo de acceso a recursos compartidos por red. |
| Least Privilege | Conceder únicamente los privilegios necesarios. |
| Need to Know | Acceder exclusivamente a la información requerida. |

### Authentication vs. Authorization

<div align="center">

| 🔑 Authentication | 🔒 Authorization |
|:---:|:---:|
| ¿Quién eres? | ¿Qué puedes hacer? |
| Identidad | Permisos |
| Credenciales | Grupos y ACL |
| Verificación del usuario | Verificación de derechos |

</div>

Una autenticación correcta no significa que el usuario esté autorizado para acceder a todos los recursos del sistema.

---

## ⚙️ 04 · Lab Implementation

<div align="center">

| Phase | Activity | Status |
|:---:|:---|:---:|
| 01 | Active Directory Organization | ![OK](https://img.shields.io/badge/COMPLETED-2EA043?style=flat-square) |
| 02 | Password Policy & Lockout | ![OK](https://img.shields.io/badge/VERIFIED-2EA043?style=flat-square) |
| 03 | NTFS Access Control | ![OK](https://img.shields.io/badge/VERIFIED-2EA043?style=flat-square) |
| 04 | Identity Lifecycle & PAM | ![OK](https://img.shields.io/badge/COMPLETED-2EA043?style=flat-square) |

</div>

### 🟠 4.1 · Organizational Units & Security Groups

Creación de seis unidades organizativas y cuatro grupos globales de seguridad.

La organización permite administrar las identidades de acuerdo con las funciones de cada departamento.

```text
fisios.internal
│
├── Direccion
│   └── g-direccion
│
├── Recepcion
│   └── g-recepcion
│
├── Fisioterapia
│   └── g-fisioterapia
│
├── Administracion
│   └── g-administracion
│
├── Sistemas
│   ├── tecnico
│   └── adm-tecnico
│
└── Bajas
    ├── Carmen
    └── Recepcion (cuenta compartida)
```

#### Final Organizational Structure

<div align="center">

| OU | Security Group | Miembros |
|:---:|:---:|:---|
| Direccion | g-direccion | Marta |
| Recepcion | g-recepcion | Pablo |
| Fisioterapia | g-fisioterapia | Jorge, Sara, Andrés, Nuria, Iván, Raquel, Tomás, Laura |
| Administracion | g-administracion | Elena, Lucía |
| Sistemas | Domain Users / Domain Admins | tecnico / adm-tecnico |
| Bajas | Cuentas deshabilitadas | Carmen, recepcion |

<br>

<img src="./evidencias/A20_04-verificacion-pertenencia-grupos.png" width="850"/>

*Evidence 04 · Active Directory Group Membership*

</div>

> Una OU permite organizar objetos del directorio. Los grupos de seguridad permiten administrar los derechos de acceso asociados a los recursos.

<details>
<summary><b>💻 PowerShell · Organizational Units & Security Groups</b></summary>

```powershell
New-ADOrganizationalUnit -Name Recepcion -Path "DC=fisios,DC=internal"

New-ADGroup -Name g-recepcion -GroupScope Global -Path "OU=Recepcion,DC=fisios,DC=internal"

Add-ADGroupMember g-recepcion -Members lucia,pablo

Get-ADGroupMember g-recepcion | Select-Object Name

Get-ADGroupMember g-fisioterapia | Select-Object Name
```

</details>

---

### 🩷 4.2 · Password Policy & Account Lockout

Configuración de la Default Domain Policy con el objetivo de reducir los riesgos asociados a contraseñas débiles e intentos repetidos de autenticación.

<div align="center">

| Security Setting | Configured Value |
|:---|:---:|
| Minimum password length | **14 caracteres** |
| Maximum password age | **0 días** |
| Account lockout threshold | **5 intentos** |
| Account lockout duration | **10 minutos** |
| Reset account lockout counter | **10 minutos** |
| Administrator account lockout | **Enabled** |
| Password history | 24 |
| Password complexity | Enabled |

<br>

<img src="./evidencias/A20_07-configuracion-bloqueo-cuentas.png" width="850"/>

*Evidence 07 · Account Lockout Configuration*

</div>

La ausencia de caducidad periódica no elimina la necesidad de cambiar las credenciales cuando existe una sospecha de compromiso.

#### Authentication Security Flow

```text
                  AUTHENTICATION REQUEST
                            │
                            ▼
                  PASSWORD VALIDATION
                            │
              ┌─────────────┴─────────────┐
              ▼                           ▼
       VALID PASSWORD              INVALID PASSWORD
              │                           │
       Comprobar estado            Failed Attempts
       de la cuenta                       │
              │                           ▼
       Acceso según                 5 Failed Attempts
       autorización                       │
                                          ▼
                                    ACCOUNT LOCKOUT
```

#### Account Lockout Verification

<div align="center">

| Attempt | System Result | Status |
|:---:|:---:|:---:|
| 01 | Error 86 | 🔴 Incorrect password |
| 02 | Error 86 | 🔴 Incorrect password |
| 03 | Error 86 | 🔴 Incorrect password |
| 04 | Error 86 | 🔴 Incorrect password |
| 05 | Error 86 | 🔴 Incorrect password |
| 06 | Error 1909 | 🔒 Account locked |

| Property | Result |
|:---:|:---:|
| LockedOut | True |
| badPwdCount | 5 |
| Estado posterior | LockedOut = False |

</div>

Se verificó el rechazo de contraseñas inseguras y el bloqueo de la identidad después de alcanzar el umbral establecido.

Se observó posteriormente la cuenta desbloqueada, aunque no se acredita de forma independiente el procedimiento de recuperación manual.

<details>
<summary><b>💻 PowerShell · Domain Password Policy</b></summary>

```powershell
Get-ADDefaultDomainPasswordPolicy

gpupdate /force

Get-ADUser pablo -Properties LockedOut,badPwdCount |
Select-Object Name,LockedOut,badPwdCount
```

Comando de referencia para un desbloqueo administrativo autorizado:

```powershell
Unlock-ADAccount pablo
```

</details>

---

### 🟣 4.3 · Information Classification & NTFS Permissions

Clasificación de los activos de información, configuración de permisos departamentales y comprobación de los accesos efectivos.

#### Information Classification

<div align="center">

![Public](https://img.shields.io/badge/PUBLIC-2EA043?style=for-the-badge)
![Internal](https://img.shields.io/badge/INTERNAL-00B8FF?style=for-the-badge)
![Confidential](https://img.shields.io/badge/CONFIDENTIAL-FF408D?style=for-the-badge)

| Información | Clasificación | Datos personales |
|:---|:---:|:---:|
| Horario y servicios publicados | 🟢 Pública | No |
| Protocolo de tratamiento | 🔵 Interna | No |
| Citas de pacientes | 🔴 Confidencial | Sí |
| Facturas de pacientes | 🔴 Confidencial | Sí |
| Nóminas | 🔴 Confidencial | Sí |
| Plan de inversiones | 🔴 Confidencial | No |
| Historias clínicas | 🔴 Confidencial | Sí |
| Consentimientos firmados | 🔴 Confidencial | Sí |

</div>

No toda la información confidencial contiene datos personales. Su clasificación depende del impacto que tendría una divulgación no autorizada.

#### NTFS Directory Structure

```text
C:\Clinica
│
├── Direccion
│
├── Recepcion
│
├── Fisioterapia
│
└── Administracion
    │
    └── Nominas
```

Se eliminó el acceso general de Everyone a la carpeta raíz, se retiraron los permisos heredados de C:\ y se mantuvo el control total de Administrators y SYSTEM.

El grupo Users conserva lectura y ejecución únicamente sobre la carpeta raíz.

#### Access Control Matrix

<div align="center">

| Folder | Dirección | Recepción | Fisioterapia | Administración |
|:---|:---:|:---:|:---:|:---:|
| Direccion | 🟣 M | — | — | — |
| Recepcion | 🔵 RX | 🟣 M | 🔵 RX | — |
| Fisioterapia | 🔵 RX | — | 🟣 M | — |
| Administracion | 🔵 RX | — | — | 🟣 M |
| Nominas | 🔵 RX | — | — | 🟣 M |

![Modify](https://img.shields.io/badge/M-MODIFY-8B5CF6?style=flat-square)
![Read](https://img.shields.io/badge/RX-READ_%26_EXECUTE-00B8FF?style=flat-square)
![Full](https://img.shields.io/badge/F-FULL_CONTROL-FF7139?style=flat-square)

</div>

Los permisos administrativos de Administrators y SYSTEM no aparecen en esta matriz departamental.

#### NTFS Permission Reference

| Permission | Description |
|:---:|:---|
| F | Full Control — Control total |
| M | Modify — Modificar |
| RX | Read & Execute — Leer y ejecutar |
| R | Read — Leer |
| W | Write — Escribir |
| OI | Object Inherit — Herencia en archivos |
| CI | Container Inherit — Herencia en carpetas |
| I | Inherited — Permiso heredado |

#### Access Verification Results

<div align="center">

| Usuario | Operación | Resultado |
|:---:|:---|:---:|
| Pablo | Listar carpeta raíz | ✅ Allowed |
| Pablo | Leer Recepcion | ✅ Allowed |
| Pablo | Acceder a Administracion | 🔒 Denied |
| Jorge | Leer Recepcion | ✅ Allowed |
| Jorge | Escribir en Recepcion | 🔒 Denied |
| Jorge | Escribir en Fisioterapia | ✅ Allowed |
| Marta | Leer Nominas | ⚠️ Inherited Access |
| Marta | Escribir en Administracion | 🔒 Denied |
| Lucía | Acceder a Administracion tras su traslado | ✅ Allowed |
| Lucía | Leer Nominas | ⚠️ Inherited Access |
| Lucía | Acceder a Recepcion tras su traslado | 🔒 Denied |

<br>

<img src="./evidencias/A20_24-verificacion-accesos-ntfs-jorge.png" width="850"/>

*Evidence 24 · NTFS Access Verification*

</div>

<details>
<summary><b>📸 Evidence 25 · Verificación de accesos de Marta</b></summary>

<div align="center">

<img src="./evidencias/A20_25-verificacion-accesos-ntfs-marta.png" width="850"/>

</div>

</details>

<details>
<summary><b>📸 Evidence 26 · Limpieza del fichero de prueba</b></summary>

<div align="center">

<img src="./evidencias/A20_26-limpieza-fichero-prueba.png" width="850"/>

</div>

</details>

#### Security Finding · Permission Inheritance

![Finding](https://img.shields.io/badge/SECURITY_FINDING-EXCESSIVE_PERMISSIONS-FF7139?style=for-the-badge)

Los permisos heredados de Administración permiten acceder a Nóminas a identidades que podrían no necesitar dicha información.

```text
Administracion
│
├── g-administracion → Modify
├── g-direccion      → Read & Execute
│
└── Nominas
    ├── g-administracion → Modify (inherited)
    └── g-direccion      → RX (inherited)
```

El traslado de Lucía a Administración demuestra cómo un cambio de grupo puede conceder acceso adicional a información confidencial.

**Medida propuesta:** configurar una ACL específica para Nóminas que limite el acceso al personal expresamente autorizado.

**Estado:** riesgo residual identificado. La corrección específica no se ejecutó dentro del alcance realizado en clase.

<details>
<summary><b>💻 PowerShell · NTFS Configuration</b></summary>

```powershell
icacls C:\Clinica /grant "Administrators:(OI)(CI)F" /grant "SYSTEM:(OI)(CI)F" /grant "Users:(RX)" /remove Everyone /inheritance:r

icacls C:\Clinica\Direccion /grant "g-direccion:(OI)(CI)M"

icacls C:\Clinica\Recepcion /grant "g-recepcion:(OI)(CI)M" /grant "g-fisioterapia:(OI)(CI)RX" /grant "g-direccion:(OI)(CI)RX"

icacls C:\Clinica\Fisioterapia /grant "g-fisioterapia:(OI)(CI)M" /grant "g-direccion:(OI)(CI)RX"

icacls C:\Clinica\Administracion /grant "g-administracion:(OI)(CI)M" /grant "g-direccion:(OI)(CI)RX"
```

</details>

<details>
<summary><b>💻 PowerShell · Access Control Verification</b></summary>

```powershell
net use T: \\localhost\Todo /user:FISIOS\jorge *

dir T:\Recepcion

echo hola > T:\Recepcion\prueba.txt

echo hola > T:\Fisioterapia\prueba.txt

net use * /delete /y

del C:\Clinica\Fisioterapia\prueba.txt
```

El asterisco solicita la contraseña de manera interactiva sin mostrarla dentro del comando.

</details>

---

### 🔵 4.4 · Identity Lifecycle Management & PAM

Gestión del ciclo de vida de una identidad desde su incorporación hasta su baja, aplicando los cambios de acceso correspondientes a cada puesto de trabajo.

<div align="center">

![Joiner](https://img.shields.io/badge/JOINER-ALTA-FF7139?style=for-the-badge)
![Mover](https://img.shields.io/badge/MOVER-CAMBIO-FF408D?style=for-the-badge)
![Leaver](https://img.shields.io/badge/LEAVER-BAJA-8B5CF6?style=for-the-badge)

</div>

```text
      JOINER                  MOVER                  LEAVER
        │                       │                       │
        ▼                       ▼                       ▼
      LAURA                   LUCÍA                   CARMEN
        │                       │                       │
   Crear cuenta           Retirar permisos        Deshabilitar
   Asignar grupo          del puesto anterior     identidad
   Contraseña inicial     Asignar nuevo grupo     Mover a Bajas
   Cambio obligatorio     Verificar accesos       Conservar datos
        │                       │                       │
        └───────────────────────┼───────────────────────┘
                                ▼
                   IDENTITY & ACCESS MANAGEMENT
```

#### 4.4.1 · Account Offboarding — Carmen

![Offboarding](https://img.shields.io/badge/ACCOUNT-DISABLED-FF408D?style=for-the-badge)

Deshabilitación de una antigua trabajadora que mantenía una cuenta activa dentro del dominio.

- Deshabilitación de la identidad.
- Traslado a la OU Bajas.
- Verificación de la denegación de acceso.
- Conservación de la cuenta para su posterior gestión autorizada.

**Resultado: System error 1331.**

<details>
<summary><b>📸 Evidencias 27, 28 y 29 · Account Offboarding</b></summary>

<div align="center">

<img src="./evidencias/A20_27-auditoria-cuenta-activa-carmen.png" width="850"/>

*Auditoría de la cuenta activa*

<img src="./evidencias/A20_28-deshabilitacion-traslado-carmen.png" width="850"/>

*Deshabilitación y traslado*

<img src="./evidencias/A20_29-verificacion-acceso-denegado-carmen.png" width="850"/>

*Verificación del acceso denegado*

</div>

</details>

---

#### 4.4.2 · Account Onboarding — Laura

![Onboarding](https://img.shields.io/badge/ACCOUNT-CREATED-2EA043?style=for-the-badge)

Creación de una nueva identidad para Laura, incorporada al departamento de fisioterapia.

- Rechazo de una contraseña que no cumple los requisitos.
- Creación de la cuenta.
- Incorporación al grupo g-fisioterapia.
- Cambio obligatorio de contraseña en el primer inicio de sesión.

**Resultado: System error 1907.**

<details>
<summary><b>📸 Evidencias 31, 32, 33 y 34 · Account Onboarding</b></summary>

<div align="center">

<img src="./evidencias/A20_31-rechazo-contrasena-insegura-laura.png" width="850"/>

*Password Policy Enforcement*

<img src="./evidencias/A20_32-creacion-usuario-laura.png" width="850"/>

*New Identity*

<img src="./evidencias/A20_33-alta-laura-asignacion-grupo-fisioterapia.png" width="850"/>

*Security Group Assignment*

<img src="./evidencias/A20_34-verificacion-cambio-obligatorio-contrasena-laura.png" width="850"/>

*Mandatory Password Change*

</div>

</details>

---

#### 4.4.3 · Department Transfer — Lucía

![Department Transfer](https://img.shields.io/badge/IDENTITY-UPDATED-00B8FF?style=for-the-badge)

Traslado de Lucía desde Recepción al departamento de Administración.

```text
      ESTADO INICIAL                    ESTADO FINAL

      g-recepcion                     g-administracion
           │                                  ▲
           └─────── REMOVE ─── ADD ────────────┘

        Revocación                    Nueva autorización
```

Se retiraron los permisos del puesto anterior y se asignaron los correspondientes al nuevo departamento.

<details>
<summary><b>💻 PowerShell · Department Transfer</b></summary>

```powershell
Remove-ADGroupMember g-recepcion -Members lucia

Add-ADGroupMember g-administracion -Members lucia

Get-ADPrincipalGroupMembership lucia |
Select-Object Name
```

</details>

<details>
<summary><b>📸 Evidencias 35 y 36 · Access Rights Update</b></summary>

<div align="center">

<img src="./evidencias/A20_35-cambio-departamento-grupos-lucia.png" width="850"/>

*Group Membership Modification*

<img src="./evidencias/A20_36-verificacion-nuevos-accesos-ntfs-lucia.png" width="850"/>

*New Access Verification*

</div>

</details>

---

#### 4.4.4 · Shared Account Disablement

![Shared Account](https://img.shields.io/badge/SHARED_ACCOUNT-DISABLED-2EA043?style=for-the-badge)

Deshabilitación de la cuenta compartida de Recepción y traslado a la OU Bajas.

```text
        ANTES                             DESPUÉS

  Cuenta compartida                  Identidades individuales
       recepcion                       ┌──────────────┐
           │                           │    Pablo     │
       ┌───┴───┐                       └──────────────┘
       ▼       ▼                       ┌──────────────┐
     Pablo    Lucía                    │    Lucía     │
                                       └──────────────┘
  Identidad ambigua                   Mejor trazabilidad
```

La utilización de cuentas individuales facilita identificar a qué identidad se atribuyen las acciones registradas.

**Resultado: System error 1331.**

<details>
<summary><b>📸 Evidencias 37, 38, 38a y 39 · Shared Account Security</b></summary>

<div align="center">

<img src="./evidencias/A20_37-auditoria-cuenta-compartida-recepcion.png" width="850"/>

*Shared Account Audit*

<img src="./evidencias/A20_38-deshabilitacion-traslado-cuenta-recepcion.png" width="850"/>

*Account Disablement*

<img src="./evidencias/A20_38a-verificacion-ou-bajas.png" width="850"/>

*Offboarding Organizational Unit*

<img src="./evidencias/A20_39-verificacion-acceso-denegado-cuenta-recepcion.png" width="850"/>

*Access Denied Verification*

</div>

</details>

---

#### 4.4.5 · Privileged Access Management — PAM

<div align="center">

![PAM](https://img.shields.io/badge/PAM-PRIVILEGED_ACCESS_MANAGEMENT-8B5CF6?style=for-the-badge)

</div>

Separación de la cuenta utilizada para las tareas ordinarias y la cuenta destinada exclusivamente a labores administrativas.

```text
                       PERSONAL TÉCNICO
                               │
                  ┌────────────┴────────────┐
                  ▼                         ▼
           ┌─────────────┐          ┌───────────────┐
           │   tecnico   │          │  adm-tecnico  │
           │Domain Users │          │ Domain Admins │
           └──────┬──────┘          └───────┬───────┘
                  │                         │
          Trabajo ordinario          Administración
                  │                         │
                  ▼                         ▼
            C$ · DENIED               C$ · ALLOWED
```

<div align="center">

| Standard Account | Privileged Account |
|:---:|:---:|
| ![User](https://img.shields.io/badge/tecnico-00B8FF?style=for-the-badge) | ![Admin](https://img.shields.io/badge/adm--tecnico-8B5CF6?style=for-the-badge) |
| Domain Users | Domain Admins |
| Sin privilegios administrativos | Privilegios administrativos |
| 🔒 Error 5 | ✅ Acceso permitido |

<br>

<img src="./evidencias/A20_41-asignacion-verificacion-privilegios-administrativos.png" width="850"/>

*Evidence 41 · Privileged Account Verification*

</div>

<details>
<summary><b>📸 Evidence 40 · Creación de cuentas técnicas</b></summary>

<div align="center">

<img src="./evidencias/A20_40-creacion-cuentas-tecnico-adm-tecnico.png" width="850"/>

</div>

</details>

<details>
<summary><b>📸 Evidence 42a & 42b · Access Control Comparison</b></summary>

<div align="center">

### Standard Account

<img src="./evidencias/A20_42a-acceso-administrativo-denegado-tecnico.png" width="850"/>

![Denied](https://img.shields.io/badge/ACCESS-DENIED-FF408D?style=for-the-badge)

### Privileged Account

<img src="./evidencias/A20_42b-acceso-administrativo-permitido-adm-tecnico.png" width="850"/>

![Allowed](https://img.shields.io/badge/ACCESS-ALLOWED-2EA043?style=for-the-badge)

</div>

</details>

#### PAM Security Controls

| Control | Estado |
|:---|:---:|
| Separación de cuentas | ✅ Implementado |
| Uso privilegiado solo cuando sea necesario | 🟠 Recomendado |
| Registro y revisión de actividad | 🟠 No acreditado |
| Gestor seguro de contraseñas | 🟠 No implantado |
| Revisión periódica de privilegios | 🟠 No implantado |

La separación de cuentas es una medida inicial de PAM. La pertenencia a Domain Admins concede privilegios amplios que deben limitarse y revisarse.

<details>
<summary><b>💻 PowerShell · Privileged Access Management</b></summary>

```powershell
New-ADUser -Name tecnico -SamAccountName tecnico -Path "OU=Sistemas,DC=fisios,DC=internal" -AccountPassword (Read-Host -AsSecureString "Contraseña de tecnico") -Enabled $true

New-ADUser -Name adm-tecnico -SamAccountName adm-tecnico -Path "OU=Sistemas,DC=fisios,DC=internal" -AccountPassword (Read-Host -AsSecureString "Contraseña de adm-tecnico") -Enabled $true

Add-ADGroupMember "Domain Admins" -Members adm-tecnico
```

```powershell
net use \\localhost\C$ /user:FISIOS\tecnico *

net use * /delete /y

net use \\localhost\C$ /user:FISIOS\adm-tecnico *

net use * /delete /y
```

</details>

---

#### 4.4.6 · Mandatory Password Change

![Password Change](https://img.shields.io/badge/PASSWORD_CHANGE-ENFORCED-2EA043?style=for-the-badge)

Configuración del cambio obligatorio de contraseña para las cuentas del personal de la clínica.

Se verificó mediante la cuenta de Jorge que era necesario realizar el cambio antes de continuar con el acceso normal.

**Resultado: System error 1907.**

<div align="center">

<img src="./evidencias/A20_43-configuracion-cambio-obligatorio-contrasenas.png" width="850"/>

*Evidence 43 · Password Change Enforcement*

</div>

<details>
<summary><b>📸 Evidence 44 · Password Change Verification</b></summary>

<div align="center">

<img src="./evidencias/A20_44-verificacion-cambio-obligatorio-contrasena-jorge.png" width="850"/>

</div>

</details>

<details>
<summary><b>💻 PowerShell · Mandatory Password Change</b></summary>

```powershell
Get-ADUser -Filter * -SearchBase "OU=Direccion,DC=fisios,DC=internal" |
Set-ADUser -PasswordNeverExpires $false -ChangePasswordAtLogon $true

Get-ADUser -Filter * -SearchBase "OU=Recepcion,DC=fisios,DC=internal" |
Set-ADUser -PasswordNeverExpires $false -ChangePasswordAtLogon $true

Get-ADUser -Filter * -SearchBase "OU=Fisioterapia,DC=fisios,DC=internal" |
Set-ADUser -PasswordNeverExpires $false -ChangePasswordAtLogon $true

Get-ADUser -Filter * -SearchBase "OU=Administracion,DC=fisios,DC=internal" |
Set-ADUser -PasswordNeverExpires $false -ChangePasswordAtLogon $true
```

</details>

La configuración exige el cambio de contraseña en el siguiente inicio de sesión. No implica que todos los usuarios hayan realizado ya dicho cambio.

---

## 📸 05 · Technical Evidence Repository

<div align="center">

![Evidence](https://img.shields.io/badge/TECHNICAL_EVIDENCE-47-8B5CF6?style=for-the-badge)
![Verification](https://img.shields.io/badge/SECURITY_CONTROLS-VERIFIED-00B8FF?style=for-the-badge)

</div>

El laboratorio dispone de una colección de evidencias que documentan la configuración, administración y comprobación de los controles de seguridad.

Las capturas más representativas aparecen integradas en los apartados correspondientes. El conjunto completo se encuentra en el directorio de evidencias.

<div align="center">

| Evidence | Security Area | Status |
|:---:|:---|:---:|
| 01–04 | Active Directory & Security Groups | ✅ |
| 05–16 | Password Policy & Account Lockout | ✅ |
| 17–26 | NTFS Access Control | ✅ |
| 27–29 | Account Offboarding | ✅ |
| 30–34 | Account Onboarding | ✅ |
| 35–36 | Department Transfer | ✅ |
| 37–39 | Shared Account Disablement | ✅ |
| 40–42b | Privileged Access Management | ✅ |
| 43–44 | Mandatory Password Change | ✅ |

<br>

[![Evidence Repository](https://img.shields.io/badge/VIEW_ALL_47_EVIDENCES-8B5CF6?style=for-the-badge&logo=github&logoColor=white)](./evidencias/)

</div>

> Todas las actividades pertenecen a un entorno docente y virtualizado. Las identidades del caso son ficticias. Las credenciales y los datos personales reales deben mantenerse fuera del repositorio público.

---

## 💻 06 · Technical Reference

<div align="center">

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/powershell/powershell-original.svg" width="65" height="65"/>

<br><br>

![PowerShell](https://img.shields.io/badge/COMMAND_LINE-POWERSHELL-8B5CF6?style=for-the-badge)

</div>

| Command | Function |
|:---|:---|
| New-ADOrganizationalUnit | Crear unidades organizativas |
| New-ADGroup | Crear grupos de seguridad |
| New-ADUser | Crear usuarios del dominio |
| Get-ADUser | Consultar propiedades de usuarios |
| Add-ADGroupMember | Añadir miembros |
| Remove-ADGroupMember | Retirar miembros |
| Get-ADGroupMember | Consultar miembros |
| Get-ADPrincipalGroupMembership | Consultar pertenencia a grupos |
| Get-ADDefaultDomainPasswordPolicy | Consultar política de contraseñas |
| Set-ADUser | Modificar propiedades de usuarios |
| Unlock-ADAccount | Desbloquear cuentas |
| gpupdate /force | Actualizar políticas de grupo |
| icacls | Consultar y modificar ACL |
| net use | Gestionar conexiones de red |
| dir | Listar directorios |
| del | Eliminar archivos |

### Windows System Error Codes

<div align="center">

| Error | Description | Interpretation |
|:---:|:---|:---|
| 5 | Access is denied | Acceso denegado |
| 86 | Incorrect network password | Contraseña incorrecta |
| 1326 | Logon failure | Credenciales incorrectas |
| 1331 | Account disabled | Cuenta deshabilitada |
| 1907 | Password must be changed | Cambio obligatorio |
| 1909 | Account locked out | Cuenta bloqueada |

</div>

---

## 🔐 07 · Security Impact & Risk Management

<div align="center">

![Confidentiality](https://img.shields.io/badge/C-CONFIDENTIALITY-FF7139?style=for-the-badge)
![Integrity](https://img.shields.io/badge/I-INTEGRITY-FF408D?style=for-the-badge)
![Availability](https://img.shields.io/badge/D-AVAILABILITY-00B8FF?style=for-the-badge)

</div>

```text
                    CONFIDENTIALITY
                           ▲
                          / \
                         /   \
                        / CIA \
                       /       \
                      /_________\
               INTEGRITY     AVAILABILITY
```

| Dimensión | Aplicación |
|:---:|:---|
| Confidencialidad | Protección de información frente a accesos no autorizados. |
| Integridad | Prevención de modificaciones indebidas. |
| Disponibilidad | Acceso legítimo a los recursos y recuperación autorizada de cuentas. |

### Security Risk Treatment

<div align="center">

| Risk | Safeguard | Result |
|:---|:---|:---:|
| Weak Passwords | Password Policy | 🟢 Mitigado |
| Brute Force | Account Lockout | 🟢 Mitigado |
| Excessive Permissions | NTFS ACL | 🔵 Reducido |
| Former Employees | Account Offboarding | 🟢 Mitigado |
| Shared Accounts | Individual Accounts | 🔵 Reducido |
| Excessive Privileges | Account Separation | 🔵 Reducido |
| Payroll Permission Inheritance | Security Analysis | 🟠 Riesgo residual |

</div>

### Preventive · Detective · Corrective

| Tipo de control | Aplicación práctica |
|:---|:---|
| Preventivo | GPO, ACL, bloqueo de cuentas, mínimo privilegio. |
| Detectivo | Auditoría de accesos y comprobación de permisos. |
| Correctivo | Recuperación de cuentas y revocación de accesos indebidos. |

### Security Framework Alignment

La práctica está relacionada con los ámbitos de clasificación de información, gestión de identidades, control de acceso, derechos de acceso y autenticación segura de ISO/IEC 27002 y del Esquema Nacional de Seguridad.

Esta relación es formativa y no constituye una certificación de cumplimiento normativo.

---

## 🔄 08 · Linux vs. Windows Security

<div align="center">

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg" width="60" height="60"/>

&nbsp;&nbsp;&nbsp;

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/windows11/windows11-original.svg" width="60" height="60"/>

<br><br>

![Linux](https://img.shields.io/badge/A19-LINUX_SECURITY-FF7139?style=for-the-badge&logo=linux&logoColor=white)
![Windows](https://img.shields.io/badge/A20-WINDOWS_SECURITY-00B8FF?style=for-the-badge)

| Linux — A19 | Windows — A20 |
|:---:|:---:|
| Usuarios locales | Usuarios del dominio |
| Linux Groups | AD Security Groups |
| chmod | icacls |
| getfacl | icacls |
| setfacl | icacls /grant |
| ls | dir |
| rm | del |
| ext4 | NTFS |
| sudo | Cuentas privilegiadas |
| Gestión local | Gestión centralizada |

</div>

Ambos entornos permiten aplicar los principios de mínimo privilegio, gestión de identidades y control de acceso mediante mecanismos diferentes.

Estas herramientas tienen funciones relacionadas, aunque no constituyen equivalencias exactas.

---

## 📝 09 · Conclusions & Professional Skills

Durante esta práctica he trabajado con la administración y securización de identidades mediante Active Directory.

He configurado unidades organizativas, grupos de seguridad, políticas de contraseñas y permisos NTFS, verificando el funcionamiento de los controles mediante diferentes identidades del dominio.

He comprendido la importancia de comprobar los permisos efectivos, especialmente cuando existen permisos heredados que pueden proporcionar acceso innecesario a información confidencial.

La gestión del ciclo de vida de las identidades, las cuentas individuales y la separación de cuentas privilegiadas permiten reducir riesgos y mejorar la trazabilidad de las operaciones.

### Acquired Skills

<div align="center">

![IAM](https://img.shields.io/badge/Identity_Management-FF7139?style=for-the-badge)
![RBAC](https://img.shields.io/badge/Role_Based_Access-FF408D?style=for-the-badge)
![PAM](https://img.shields.io/badge/Privileged_Access-8B5CF6?style=for-the-badge)

![AD](https://img.shields.io/badge/Active_Directory-00B8FF?style=for-the-badge)
![Hardening](https://img.shields.io/badge/Windows_Hardening-FF7139?style=for-the-badge)
![PowerShell](https://img.shields.io/badge/PowerShell-8B5CF6?style=for-the-badge)

![Risk](https://img.shields.io/badge/Risk_Management-FF408D?style=for-the-badge)
![Audit](https://img.shields.io/badge/Security_Auditing-00B8FF?style=for-the-badge)
![Defense](https://img.shields.io/badge/Defensive_Security-8B5CF6?style=for-the-badge)

</div>

### Final Lab Status

<div align="center">

| Deliverable | Status |
|:---|:---:|
| Active Directory Organization | ✅ Completed |
| Password Policy | ✅ Completed |
| Account Lockout | ✅ Verified |
| Information Classification | ✅ Completed |
| NTFS Access Control | ✅ Verified |
| Identity Lifecycle | ✅ Completed |
| Privileged Account Separation | ✅ Verified |
| Mandatory Password Change | ✅ Configured |
| Technical Evidence | ✅ Uploaded |
| Security Findings | ✅ Documented |
| Alcance académico 1–4 | ✅ Completed |

<br>

![Progress](https://img.shields.io/badge/CLASS_SCOPE-100%25-2EA043?style=for-the-badge)
![Evidence](https://img.shields.io/badge/EVIDENCE-47-8B5CF6?style=for-the-badge)
![Risk](https://img.shields.io/badge/RESIDUAL_RISK-DOCUMENTED-FF7139?style=for-the-badge)

</div>

La práctica queda finalizada dentro del alcance realizado en clase, correspondiente a los apartados 1 a 4.

Se documentan los resultados obtenidos y los riesgos residuales identificados, sin presentar como realizadas actividades que quedaron fuera del alcance.

---

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=18&pause=1800&color=FF408D&center=true&vCenter=true&width=650&lines=Learning+by+doing.;Securing+by+understanding.;Building+my+path+in+Cybersecurity."/>

**Sandra De Tena Gómez**

*Cybersecurity · Identity & Access Management · Windows Security*

[![GitHub](https://img.shields.io/badge/GitHub-SandraDeTena-0B1120?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SandraDeTena)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF7139,33:FF408D,66:8B5CF6,100:00B8FF&height=100&section=footer" width="100%"/>

</div>
