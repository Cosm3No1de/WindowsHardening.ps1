# 🔒 Windows Hardening Automation Script

<div align="center">

![Windows](https://img.shields.io/badge/Windows-Hardening-blue?style=for-the-badge&logo=windows&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1+-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Security](https://img.shields.io/badge/Security-Hardening-red?style=for-the-badge&logo=esotericsoftware&logoColor=white)
![Version](https://img.shields.io/badge/Version-2.0-green?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

Script profesional de PowerShell diseñado para auditar, asegurar y endurecer la superficie de ataque en sistemas operativos Windows.

[📖 Funcionalidad](#-funcionalidad) • [🚀 Instalación](#-instalación-rápida) • [⚙️ Guía de Uso](#️-guía-de-uso) • [📊 Logs y Reportes](#-logs-y-reportes) • [🔧 Solución de Problemas](#-solución-de-problemas)

</div>

---

## 📖 Funcionalidad

Este script automatiza la aplicación de directivas de seguridad corporativas y mejores prácticas de *hardening* (endurecimiento) para mitigar vectores de ataque comunes, movimientos laterales y exfiltración de datos.

### 🔐 Módulos y Acciones Principales

| Módulo | Acción Realizada | Beneficio de Seguridad |
| :--- | :--- | :--- |
| **🛡️ Firewall** | Bloquea puertos críticos e inseguros (`22`, `23`, `135`, `139`, `445`, `3389`). | Previene exploits de Ejecución Remota de Código (RCE) y escaneos de red. |
| **📂 Permisos** | Restaura y audita las ACLs en directorios del sistema (`System32`, etc.). | Mitiga técnicas de escalada de privilegios local (LPE). |
| **🗑️ Tareas** | Deshabilita tareas programadas sospechosas, obsoletas o no firmadas. | Desarticula mecanismos comunes de persistencia de malware. |
| **📡 Telemetría** | Aplica Nivel 0 (Seguridad) y restringe endpoints de diagnóstico en `hosts`. | Maximiza la privacidad y detiene la fuga de metadatos hacia terceros. |
| **🔍 Integridad** | Ejecuta rutinas de reparación automatizada mediante `DISM` y `SFC`. | Garantiza que las librerías base del sistema no estén corruptas o alteradas. |
| **💾 Rollback** | Genera un Punto de Restauración del sistema previo a la ejecución. | Facilita la reversión segura del entorno en caso de colisión operativa. |

---

## 🚀 Instalación Rápida

> [!IMPORTANT]
> Se requieren privilegios de Administrador local elevados en PowerShell para descargar y ejecutar las herramientas.

### Método 1: Descarga directa por consola (Recomendado)
```powershell
# Abrir PowerShell como Administrador
Set-Location -Path "C:\Temp"
Invoke-WebRequest -Uri "[https://raw.githubusercontent.com/tu-usuario/windows-hardening/main/WindowsHardening.ps1](https://raw.githubusercontent.com/tu-usuario/windows-hardening/main/WindowsHardening.ps1)" -OutFile "WindowsHardening.ps1"

📊 Logs y Reportes

El script implementa un sistema estructurado de logs para auditorías posteriores.

    Directorio de salida: C:\Logs\

    Nomenclatura: Hardening_YYYYMMDD_HHMMSS.log

🔍 Inspección en Tiempo Real

Para monitorizar el comportamiento de las mitigaciones mientras el script trabaja, ejecuta en una ventana paralela de PowerShell:
PowerShell

Get-Content (Get-ChildItem C:\Logs\*.log | Sort-Object LastWriteTime -Descending | Select-Object -First 1) -Tail 50 -Wait

🔧 Solución de Problemas
❌ Error: "La ejecución de scripts está deshabilitada en este sistema"

Windows bloquea la ejecución de scripts .ps1 externos por defecto debido a la política de ejecución.

    Solución temporal (Recomendada): Pasa el argumento explícito en línea:
    PowerShell

    powershell -ExecutionPolicy Bypass -File .\WindowsHardening.ps1

❌ Error en New-NetFirewallRule: El módulo no se encuentra disponible

Este fallo ocurre cuando el servicio principal de Firewall de Windows se encuentra totalmente deshabilitado o detenido.

    Solución: Levanta el servicio nativo antes de reintentar:
    PowerShell

    Get-Service -Name MpsSvc | Start-Service

🔄 Reversión de Cambios (Rollback Plan)

Si una aplicación crítica o legacy experimenta fallos de conectividad tras el endurecimiento, puedes revertir el estado aplicando:
PowerShell

# 1. Desmantelar las reglas específicas añadidas por el script
Get-NetFirewallRule | Where-Object DisplayName -like "*Hardening*" | Remove-NetFirewallRule

# 2. Restaurar la telemetría base por defecto
Set-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DataCollection" -Name "AllowTelemetry" -Value 1

🛠️ Personalización Avanzada

Puedes adaptar el comportamiento del script modificando directamente las variables estructuradas en el código fuente:

    Puertos adicionales: Localiza la matriz $Ports dentro de la función Close-MaliciousPorts y añade nuevos objetos clave-valor:
    PowerShell

    @{Port=1433; Name="MSSQL Server"},
    @{Port=3306; Name="MySQL Server"}

    Ruta de Auditoría: Modifica la variable global al inicio del script:
    PowerShell

    $LogPath = "D:\SecurityLogs"

📄 Licencia

Este proyecto está bajo la Licencia MIT. Eres libre de usarlo, modificarlo y distribuirlo tanto en entornos personales como comerciales. Consulta el archivo LICENSE para más detalles.

🔐 Mantén tus endpoints seguros. Automatiza, audita y protege.
Si este script te fue de utilidad, considera dejar una ⭐ en este repositorio para apoyar el desarrollo continuo.
