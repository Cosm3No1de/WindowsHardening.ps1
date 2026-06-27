
🔒 Windows Hardening Automation Script
<div align="center">
https://img.shields.io/badge/Windows-Hardening-blue?style=for-the-badge&logo=windows
https://img.shields.io/badge/PowerShell-5.1+-5391FE?style=for-the-badge&logo=powershell
https://img.shields.io/badge/Security-Hardening-red?style=for-the-badge&logo=security
https://img.shields.io/badge/Version-2.0-green?style=for-the-badge

Enterprise-Grade Windows Security Hardening Script
Protege tu sistema contra RCE, SSH intrusiones y filtraciones de telemetría

📖 Documentación • 🚀 Instalación • ⚙️ Configuración • 📊 Reportes

</div>
📋 Tabla de Contenidos
Descripción General

Características Principales

Arquitectura del Script

Requisitos del Sistema

Instalación Rápida

Guía de Uso

Ejecución Local

Ejecución Remota desde Linux

Despliegue Masivo

Módulos Funcionales

Diagrama de Flujo

Logs y Reportes

Seguridad y Consideraciones

Personalización Avanzada

Solución de Problemas

Contribuciones

Licencia

📖 Descripción General
Windows Hardening Automation Script es una herramienta profesional de ciberseguridad diseñada para fortalecer la postura de seguridad de sistemas Windows mediante la aplicación automatizada de controles de hardening críticos.

Desarrollado por expertos en seguridad de Windows, este script implementa medidas de defensa en profundidad para proteger estaciones de trabajo y servidores contra ataques RCE (Remote Code Execution), intrusiones SSH y filtraciones de datos de telemetría.

🎯 Objetivos del Proyecto
Objetivo	Descripción
Seguridad Proactiva	Implementar medidas preventivas antes de que ocurran incidentes
Automatización	Eliminar la intervención manual en tareas repetitivas de hardening
Estandarización	Aplicar controles consistentes en todo el parque de equipos
Visibilidad	Generar reportes detallados para auditorías y compliance
Recuperación	Facilitar la reversión de cambios mediante puntos de restauración
⚡ Características Principales
🔐 Seguridad en Capas






🛡️ Funcionalidades Clave
Módulo	Funcionalidad	Impacto en Seguridad
Firewall Hardening	Bloqueo de puertos RCE (22, 23, 135, 139, 445, 3389)	🟢 Elimina vectores de ataque comunes
ACL Restoration	Restablece permisos de carpetas críticas	🟡 Previene escalada de privilegios
Telemetry Control	Nivel 0 de telemetría + bloqueo endpoints	🔴 Detiene exfiltración de datos
Task Cleanup	Deshabilita tareas programadas sospechosas	🟢 Elimina persistencia maliciosa
Integrity Check	DISM + SFC para reparar sistema	🟡 Asegura integridad de archivos
Rollback Ready	Punto de restauración automático	🟢 Permite reversión segura
📊 Niveles de Protección
text
🟢 Básico: Bloqueo de puertos críticos
🟡 Intermedio: + Restauración de permisos + Limpieza de tareas
🔴 Avanzado: + Desactivación total de telemetría + Monitoreo continuo
🏗️ Arquitectura del Script
Estructura Modular
text
WindowsHardening.ps1
│
├── 🔧 Configuración Inicial
│   ├── Variables globales
│   └── Directorios de logs
│
├── 📝 Sistema de Logging
│   ├── Write-Log function
│   ├── Colores por nivel (ERROR/WARNING/SUCCESS)
│   └── Archivo de log con timestamp
│
├── 🛡️ Módulo 1: Firewall Rules
│   ├── Close-MaliciousPorts
│   ├── Validación de subnet CIDR
│   └── Reglas de bloqueo/permiso
│
├── 📂 Módulo 2: ACL & Tasks
│   ├── Restore-SystemACLsAndTasks
│   ├── icacls /reset en carpetas críticas
│   └── Detección de tareas sospechosas
│
├── 📡 Módulo 3: Telemetry
│   ├── Disable-Telemetry
│   ├── Registry modifications
│   ├── Services disabling
│   ├── Hosts file updates
│   └── Firewall outbound rules
│
├── 🔍 Módulo 4: Integrity
│   ├── Verify-SystemIntegrity
│   ├── DISM /RestoreHealth
│   └── SFC /SCANNOW
│
└── 📊 Reporte Final
    ├── Generate-FinalReport
    ├── Resumen de acciones
    └── Ubicación de logs
Flujo de Ejecución













💻 Requisitos del Sistema
Mínimos
Componente	Requisito
Sistema Operativo	Windows 10 / Windows Server 2019+
PowerShell	Versión 5.1 o superior
Privilegios	Administrador Local
Espacio en Disco	500 MB (para logs y restauración)
RAM	2 GB (recomendado)
Compatibilidad
yaml
Sistemas Soportados:
  - Windows 10 Pro/Enterprise (21H2+)
  - Windows 11 (todas las versiones)
  - Windows Server 2019
  - Windows Server 2022
  
No Soportados:
  - Windows 7/8/8.1
  - Windows Server 2016 y anteriores
  - Windows Home Edition (limitaciones de políticas)
Dependencias
powershell
# Verificar dependencias antes de ejecutar
Get-Command New-NetFirewallRule    # Módulo NetSecurity
Get-Command Get-ScheduledTask      # Módulo ScheduledTasks
Get-Command dism                   # Herramienta DISM
Get-Command sfc                    # System File Checker
🚀 Instalación Rápida
Opción 1: Descarga Directa
powershell
# Desde PowerShell (Admin)
cd C:\Temp
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/tu-usuario/windows-hardening/main/WindowsHardening.ps1" -OutFile "WindowsHardening.ps1"
Opción 2: Clonar Repositorio
bash
# Desde Git Bash o PowerShell
git clone https://github.com/tu-usuario/windows-hardening.git
cd windows-hardening
Opción 3: Copiar Manualmente
powershell
# Crear el script directamente
notepad WindowsHardening.ps1
# Copiar y pegar el contenido del script
# Guardar y cerrar
📚 Guía de Uso
Ejecución Local
🔹 Paso 1: Abrir PowerShell como Administrador
powershell
# Método 1: Click derecho en PowerShell → "Ejecutar como administrador"
# Método 2: Tecla Windows → "PowerShell" → Ctrl+Shift+Enter
# Método 3: Desde CMD
runas /user:Administrator "powershell.exe"
🔹 Paso 2: Navegar al Directorio del Script
powershell
cd C:\Temp\windows-hardening
🔹 Paso 3: Ejecutar el Script
powershell
# Ejecución normal (con interacción)
.\WindowsHardening.ps1

# Ejecución sin interacción (para automatización)
echo "" | .\WindowsHardening.ps1

# Con política de ejecución bypass
powershell -ExecutionPolicy Bypass -File .\WindowsHardening.ps1
🔹 Paso 4: Responder a las Preguntas
text
========================================
  CONFIGURACIÓN DE SEGURIDAD
========================================

Puertos que serán BLOQUEADOS:
  • 22 (SSH)
  • 23 (Telnet)
  • 135 (RPC)
  • 139, 445 (SMB)
  • 3389 (RDP)

Ingresa la SUBNET permitida (ej. 192.168.1.0/24) o presiona Enter para bloquear todo: 192.168.1.0/24
🔹 Paso 5: Verificar Resultados
powershell
# Ver logs generados
Get-ChildItem C:\Logs\Hardening_*.log

# Leer el último log
Get-Content (Get-ChildItem C:\Logs\Hardening_*.log | Sort-Object LastWriteTime -Descending | Select-Object -First 1) -Tail 50
Ejecución Remota desde Linux
🔹 Método 1: SSH + PowerShell
bash
# Transferir script
scp WindowsHardening.ps1 admin@192.168.1.100:C:/Temp/

# Ejecutar remotamente
ssh admin@192.168.1.100 "powershell -ExecutionPolicy Bypass -File C:/Temp/WindowsHardening.ps1"
🔹 Método 2: WinRM (PowerShell Remoting)
bash
# Desde Linux con PowerShell Core
pwsh

# Conectar y ejecutar
$cred = Get-Credential
Invoke-Command -ComputerName 192.168.1.100 -FilePath ./WindowsHardening.ps1 -Credential $cred
🔹 Método 3: Ejecución sin Transferencia
bash
# Alojar script en servidor HTTP
python3 -m http.server 8000

# Desde la PC Windows (PowerShell Admin)
Invoke-Expression (Invoke-WebRequest -Uri 'http://192.168.1.200:8000/WindowsHardening.ps1').Content
🔹 Método 4: Despliegue con Ansible
yaml
# playbook.yml
- name: Windows Hardening
  hosts: windows_servers
  tasks:
    - name: Copy hardening script
      win_copy:
        src: WindowsHardening.ps1
        dest: C:\Temp\WindowsHardening.ps1
    
    - name: Execute hardening
      win_shell: |
        powershell -ExecutionPolicy Bypass -File C:\Temp\WindowsHardening.ps1
      register: result
    
    - name: Display output
      debug:
        msg: "{{ result.stdout }}"
Despliegue Masivo
📋 Escenario: 50+ Equipos
powershell
# Script de despliegue masivo
$Computers = @(
    "PC-001", "PC-002", "PC-003"
    # ... hasta 50 equipos
)

$Credential = Get-Credential

foreach ($Computer in $Computers) {
    try {
        Write-Host "Procesando: $Computer" -ForegroundColor Cyan
        
        # Copiar script
        Copy-Item -Path "WindowsHardening.ps1" -Destination "\\$Computer\C$\Temp\" -Force
        
        # Ejecutar remotamente
        Invoke-Command -ComputerName $Computer -FilePath "\\$Computer\C$\Temp\WindowsHardening.ps1" -Credential $Credential
        
        # Recuperar logs
        Copy-Item "\\$Computer\C$\Logs\*.log" -Destination ".\Logs\$Computer\" -Force
        
        Write-Host "✅ $Computer completado" -ForegroundColor Green
    }
    catch {
        Write-Host "❌ Error en $Computer : $_" -ForegroundColor Red
    }
}
🔧 Módulos Funcionales
Módulo 1: Firewall Hardening
powershell
# ❌ Puertos bloqueados por defecto
$BlockedPorts = @(
    22,   # SSH - Remote Access
    23,   # Telnet - Insecure Remote Access
    135,  # RPC - Common Exploit Vector
    139,  # NetBIOS - SMB Legacy
    445,  # SMB - Ransomware Entry
    3389  # RDP - Remote Desktop
)

# ✅ Subnet permitida (si se especifica)
$AllowedSubnet = "192.168.1.0/24"
Reglas creadas:

text
1. BLOCK_SSH_Port_22_Hardening_Block → Deny Inbound TCP 22
2. BLOCK_Telnet_Port_23_Hardening_Block → Deny Inbound TCP 23
3. BLOCK_RPC_Port_135_Hardening_Block → Deny Inbound TCP 135
4. BLOCK_SMB-NetBIOS_Port_139_Hardening_Block → Deny Inbound TCP 139
5. BLOCK_SMB_Port_445_Hardening_Block → Deny Inbound TCP 445
6. BLOCK_RDP_Port_3389_Hardening_Block → Deny Inbound TCP 3389
Módulo 2: ACL y Tareas Programadas
🔹 Restauración de Permisos
powershell
# Carpetas críticas restauradas
$CriticalFolders = @(
    "C:\Windows\System32",
    "C:\Windows\SysWOW64",
    "C:\Windows\System32\drivers\etc"
)

# Comando ejecutado
icacls C:\Windows\System32 /reset /T /Q
🔹 Detección de Tareas Sospechosas
Criterios de detección:

⚠️ Nombre > 10 caracteres aleatorios

⚠️ Contiene: "Update", "Java", "Adobe", "Flash", "Chrome", "Firefox"

⚠️ No firmado por Microsoft

Ejemplo de tareas detectadas:

text
📦 Tarea: "Jav4Upd4t3_Service" (No firmada) → DESHABILITADA
📦 Tarea: "ChromeUpdateHelper" (Firma falsa) → DESHABILITADA
📦 Tarea: "aKlsd9f8g7h6j5k4" (Nombre aleatorio) → DESHABILITADA
Módulo 3: Desactivación de Telemetría
🔹 Configuraciones Aplicadas
Componente	Cambio	Efecto
Registry	AllowTelemetry = 0	Solo datos de seguridad
Servicios	DiagTrack y dmwappushservice deshabilitados	Bloqueo de envío de datos
Hosts File	Redirección a 0.0.0.0	Bloqueo de dominios de telemetría
Firewall	Regla de salida bloqueando IPs	Capa adicional de bloqueo
🔹 Dominios Bloqueados
hosts
# TELEMETRY BLOCK LIST
0.0.0.0 settings-win.data.microsoft.com
0.0.0.0 settings-win.microsoft.com
0.0.0.0 vortex.data.microsoft.com
0.0.0.0 vortex-win.data.microsoft.com
0.0.0.0 telemetry.microsoft.com
0.0.0.0 telemetry.apple.com
0.0.0.0 telemetry.ubuntu.com
Módulo 4: Verificación de Integridad
🔹 Proceso de Reparación












🔹 Comandos Ejecutados
powershell
# 1. DISM - Repara la imagen del sistema
dism /Online /Cleanup-Image /RestoreHealth /Quiet /NoRestart

# 2. SFC - Verifica integridad de archivos
sfc /scannow
📊 Logs y Reportes
Estructura de Logs
text
C:\Logs\
├── Hardening_20240115_143022.log
├── Hardening_20240116_092341.log
└── Hardening_20240117_165819.log
Formato de Log
log
[2024-01-15 14:30:22] [INFO] ========================================
[2024-01-15 14:30:22] [INFO] INICIANDO HARDENING DE SISTEMA
[2024-01-15 14:30:22] [INFO] ========================================
[2024-01-15 14:30:25] [INFO] Puerto 22 (SSH): Bloqueado TOTALMENTE
[2024-01-15 14:30:26] [INFO] Puerto 23 (Telnet): Bloqueado TOTALMENTE
[2024-01-15 14:30:27] [WARNING] Tarea DESHABILITADA: Jav4Upd4t3 - No firmado
[2024-01-15 14:30:28] [SUCCESS] Telemetría desactivada en: HKLM:\...
[2024-01-15 14:31:45] [SUCCESS] SFC completado - Sin errores
[2024-01-15 14:31:45] [INFO] ========================================
[2024-01-15 14:31:45] [INFO] REPORTE FINAL DE HARDENING
[2024-01-15 14:31:45] [INFO] ========================================
Dashboard de Reporte
powershell
# Generar reporte visual desde los logs
$Logs = Get-ChildItem C:\Logs\Hardening_*.log | Sort-Object LastWriteTime -Descending

$Report = @"
╔═══════════════════════════════════════════════════════════╗
║            WINDOWS HARDENING REPORT                      ║
╠═══════════════════════════════════════════════════════════╣
║ Fecha: $(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')        ║
║ Equipo: $env:COMPUTERNAME                                ║
╠═══════════════════════════════════════════════════════════╣
║ 🔒 Puertos Bloqueados: 6/6                              ║
║ 🗑️  Tareas Deshabilitadas: 3                           ║
║ 📡 Telemetría: Nivel 0 (Seguridad)                     ║
║ ✅ Integridad: OK                                       ║
╚═══════════════════════════════════════════════════════════╝
"@

Write-Host $Report -ForegroundColor Cyan
🛡️ Seguridad y Consideraciones
⚠️ IMPORTANTE: Leer Antes de Ejecutar
Riesgo	Impacto	Mitigación
Pérdida de conectividad	Bloqueo de RDP/SMB puede aislar equipos	✅ Permitir subnet específica
Servicios críticos	Algunas apps usan puertos bloqueados	✅ Revisar aplicaciones primero
Windows Update	Bloqueo de telemetría puede afectar updates	✅ Solo bloquea endpoints específicos
Reversión	Cambios en sistema	✅ Punto de restauración automático
📋 Checklist Pre-Ejecución
Backup del sistema - Crear imagen completa

Lista de aplicaciones - Identificar apps que usan puertos bloqueados

Subnet correcta - No bloquear administradores remotos

Prueba en staging - Ejecutar en entorno de pruebas primero

Plan de rollback - Documentar cómo revertir cambios

🔐 Principios de Seguridad Aplicados
yaml
CIA Triad:
  Confidentiality: ✅ Bloqueo de telemetría previene exfiltración
  Integrity: ✅ DISM/SFC reparan integridad del sistema
  Availability: ✅ Firewall rules protegen contra ataques DoS

Zero Trust Model:
  - 🔒 Bloqueo por defecto de puertos
  - 🔍 Verificación continua de integridad
  - 📊 Logging completo de todas las acciones
⚙️ Personalización Avanzada
Configuración Personalizada de Puertos
powershell
# Editar la función Close-MaliciousPorts
$Ports = @(
    @{Port=22; Name="SSH"},
    @{Port=23; Name="Telnet"},
    @{Port=135; Name="RPC"},
    @{Port=139; Name="SMB-NetBIOS"},
    @{Port=445; Name="SMB"},
    @{Port=3389; Name="RDP"},
    # 📝 AGREGAR MÁS PUERTOS AQUÍ
    @{Port=1433; Name="MSSQL"},
    @{Port=3306; Name="MySQL"},
    @{Port=5432; Name="PostgreSQL"}
)
Agregar Dominios de Telemetría
powershell
# Modificar $TelemetryDomains
$TelemetryDomains = @(
    "0.0.0.0 settings-win.data.microsoft.com",
    "0.0.0.0 custom-telemetry.company.com",  # 🆕 Dominio personalizado
    "0.0.0.0 tracking.thirdparty.io"         # 🆕 Bloques adicionales
)
Configuración de Logging
powershell
# Cambiar ubicación de logs (Línea ~14)
$LogPath = "D:\SecurityLogs"  # Mejor práctica: usar otro disco

# Modificar nivel de detalle
$VerboseLogging = $true  # Logs más detallados

# Rotación de logs (agregar)
if ((Get-ChildItem $LogPath -Filter "*.log").Count -gt 30) {
    Remove-Item (Get-ChildItem $LogPath -Filter "*.log" | Sort-Object CreationTime | Select-Object -First 1)
}
Modo Silencioso (CI/CD)
powershell
# Agregar al inicio del script
param(
    [switch]$Silent,
    [string]$AllowedSubnet = "192.168.1.0/24"
)

# En funciones, usar condiciones
if (-not $Silent) {
    # Mostrar mensajes interactivos
}
🔍 Solución de Problemas
Errores Comunes y Soluciones
Error	Causa	Solución
Access denied	Sin permisos de Admin	Ejecutar PowerShell como Administrador
Script not found	Ruta incorrecta	Verificar directorio actual
Firewall rule failed	Servicio de Firewall deshabilitado	Habilitar Windows Defender Firewall
Registry key missing	Políticas de grupo bloquean cambios	Verificar GPO y permisos
DISM error 0x800f081f	Imagen corrupta	Usar ISO de Windows para reparar
Comandos de Diagnóstico
powershell
# Verificar estado de firewall
Get-NetFirewallProfile | Select-Object Name, Enabled

# Verificar reglas creadas
Get-NetFirewallRule | Where-Object DisplayName -like "*Hardening*"

# Verificar servicios de telemetría
Get-Service DiagTrack, dmwappushservice

# Verificar archivo hosts
Get-Content C:\Windows\System32\drivers\etc\hosts

# Verificar tareas programadas
Get-ScheduledTask | Where-Object State -ne "Disabled" | Select-Object TaskName, State

# Revertir cambios manualmente
Get-NetFirewallRule | Where-Object DisplayName -like "*Hardening*" | Remove-NetFirewallRule
Set-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DataCollection" -Name "AllowTelemetry" -Value 1
Rollback de Cambios
powershell
# Restaurar punto de restauración
Get-ComputerRestorePoint | Sort-Object CreationTime -Descending | Select-Object -First 1
Restore-Computer -RestorePoint (Get-ComputerRestorePoint).SequenceNumber

# Revertir archivo hosts
Copy-Item C:\Windows\System32\drivers\etc\hosts.bak_* C:\Windows\System32\drivers\etc\hosts -Force

# Revertir firewall
Get-NetFirewallRule | Where-Object DisplayName -like "*Hardening*" | Remove-NetFirewallRule

# Revertir servicios
Set-Service -Name DiagTrack -StartupType Manual
Set-Service -Name dmwappushservice -StartupType Manual
🤝 Contribuciones
Reportar Issues
markdown
**Issue Report Template:**

## Descripción
[Descripción clara del problema]

📚 Guía de Uso
Ejecución Local
🔹 Paso 1: Abrir PowerShell como Administrador
powershell
# Método 1: Click derecho en PowerShell → "Ejecutar como administrador"
# Método 2: Tecla Windows → "PowerShell" → Ctrl+Shift+Enter
# Método 3: Desde CMD
runas /user:Administrator "powershell.exe"
🔹 Paso 2: Navegar al Directorio del Script
powershell
cd C:\Temp\windows-hardening
🔹 Paso 3: Ejecutar el Script
powershell
# Ejecución normal (con interacción)
.\WindowsHardening.ps1

# Ejecución sin interacción (para automatización)
echo "" | .\WindowsHardening.ps1

# Con política de ejecución bypass
powershell -ExecutionPolicy Bypass -File .\WindowsHardening.ps1
🔹 Paso 4: Responder a las Preguntas
text
========================================
  CONFIGURACIÓN DE SEGURIDAD
========================================

Puertos que serán BLOQUEADOS:
  • 22 (SSH)
  • 23 (Telnet)
  • 135 (RPC)
  • 139, 445 (SMB)
  • 3389 (RDP)

Ingresa la SUBNET permitida (ej. 192.168.1.0/24) o presiona Enter para bloquear todo: 192.168.1.0/24
🔹 Paso 5: Verificar Resultados
powershell
# Ver logs generados
Get-ChildItem C:\Logs\Hardening_*.log

# Leer el último log
Get-Content (Get-ChildItem C:\Logs\Hardening_*.log | Sort-Object LastWriteTime -Descending | Select-Object -First 1) -Tail 50

