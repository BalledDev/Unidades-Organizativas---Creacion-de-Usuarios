# 🗂️ Unidades Organizativas · Creación masiva de usuarios

Script de **PowerShell** para crear de forma automática una estructura de
**unidades organizativas (OU)**, grupos y usuarios en **Active Directory**,
pensado para laboratorios y entornos de prácticas.

![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-0078D4?style=flat-square&logo=windows&logoColor=white)

## ✨ Qué hace

- Crea la OU principal (`elgaleon`) y sus departamentos:
  - Equipo directivo
  - Personal administrativo
  - Personal laboral (limpieza y cafetería)
  - Profesorado
  - Alumnado (ESO, Bachillerato y FP)
- Genera las clases y grupos de cada curso.
- Crea cientos de usuarios de alumnado automáticamente.
- Crea usuarios de personal y profesorado.

## ⚙️ Requisitos

- Windows Server con **Active Directory Domain Services**.
- PowerShell con el módulo `ActiveDirectory` (RSAT en clientes).
- Permisos de administrador del dominio.
- Ejecutar en una máquina unida al dominio.

## 🚀 Uso

1. Abre `organizaciones.ps1`.
2. Ajusta el dominio a tu entorno: todas las rutas usan `DC=ayose,DC=local`;
   cámbialo por tu dominio real (por ejemplo `DC=empresa,DC=com`).
3. Revisa las variables de configuración (contraseñas, número de clases,
   letras, cantidad de alumnos).
4. Ejecuta en PowerShell **como administrador**:

   ```powershell
   Set-ExecutionPolicy -Scope Process Bypass
   .\organizaciones.ps1
   ```

> ⚠️ El script está pensado para un laboratorio. En producción revisa las
> contraseñas, la política de complejidad y ejecútalo primero en un entorno de
> pruebas.

## 📁 Estructura

```
Unidades-Organizativas---Creacion-de-Usuarios/
├── organizaciones.ps1   # Script principal
└── README.md
```

## 📄 Licencia

Uso educativo y personal.
