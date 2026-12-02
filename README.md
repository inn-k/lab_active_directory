# LAB: Active Directory
![Windows Server](https://img.shields.io/badge/Windows_Server-0078D4?style=for-the-badge)
![Active Directory](https://img.shields.io/badge/Active_Directory-19B5FE?style=for-the-badge)
![PowerShell](https://img.shields.io/badge/PowerShell-0A84FF?style=for-the-badge)
![Windows 10](https://img.shields.io/badge/Windows_10-3366CC?style=for-the-badge)

---

## Descripción

Instalación y configuración básica de **Active Directory Domain Services (AD DS)** en un entorno aislado con **Windows Server**.

El lab cubre la creación del dominio, la organización en unidades organizativas, la administración de usuarios y grupos, las políticas de contraseñas y los permisos sobre recursos compartidos. Refuerza habilidades base para roles de **Blue Team, SOC y administración de sistemas**.

---

## Objetivos

- Implementar un dominio **AD DS** (`lab.local`) en Windows Server.
- Crear y organizar **Unidades Organizativas (OUs)**.
- Administrar **usuarios, grupos y roles**.
- Configurar **políticas de contraseñas** mediante Group Policy.
- Gestionar **altas, bajas y modificaciones** de cuentas.
- Asignar **permisos NTFS y de red** basados en grupos.

---

## Entorno

| Componente | Detalle |
|---|---|
| Servidor | Windows Server (controlador de dominio) |
| Cliente | Windows 10 unido al dominio |
| Dominio | `lab.local` |
| Red | Aislada, sin acceso a producción |
| Herramientas | Active Directory Users and Computers, Group Policy Management, PowerShell |

---

## Estructura del dominio

```mermaid
graph TD
    A["lab.local"] --> B["OU: Usuarios"]
    B --> C["OU: Empleados"]
    B --> D["OU: Personal"]
    A --> E["OU: Grupos"]
    A --> F["OU: Computadoras"]
    A --> G["OU: Cuentas_Deshabilitadas"]
```
---

## Contacto

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge)](https://github.com/inn-k)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/ingrid-k/)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge)](mailto:ingridkaufmannok@gmail.com)
