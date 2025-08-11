  Export Windows Update for Business (WUfB) compliance from Intune:
  - Feature update status (per-device)
  - Quality update status from Update Rings (per-device)
  - Expedited quality update status & errors (per-device)
  - Failure reasons & error codes (where available)
  Produces a unified CSV/JSON.

.REQUIREMENTS
  PowerShell 7+ recommended (works on Windows PowerShell 5.1 as well)
  Module: Microsoft.Graph (v2+)  -> Install-Module Microsoft.Graph -Scope CurrentUser
  Intune RBAC: Read permissions to Windows updates reports (Intune Reader or higher)

.USAGE
  # Interactive login:
  .\Get-WUfBCompliance.ps1 -OutFolder .\out

  # Target specific policies by display name (wildcards ok):
  .\Get-WUfBCompliance.ps1 -OutFolder .\out `
    -FeatureProfile "*Win11 24H2*" `
    -UpdateRing "*Pilot Ring*" `
    -ExpediteProfile "*July 2025 KB*"

  # Also emit JSON:
  .\Get-WUfBCompliance.ps1 -OutFolder .\out -EmitJson# Get-WUfBCompliance
Export Windows Update for Business (WUfB) compliance from Intune
