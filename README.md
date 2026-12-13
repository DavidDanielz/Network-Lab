<#
.SYNOPSIS
    Collects basic network diagnostic information and saves it to a text report.

.DESCRIPTION
    Follows the same order as my troubleshooting ladder:
    adapter -> IP configuration -> routes -> loopback -> gateway -> internet by IP -> DNS -> HTTPS.
    This script is diagnostic only. It does not change any network settings.

.NOTES
    Run in Windows PowerShell. The report is saved to the Desktop.
#>

$reportPath = Join-Path ([Environment]::GetFolderPath("Desktop")) "Network-Diagnostics-Report.txt"

function Save-Line {
    param([string]$Text)
    $Text | Out-File -FilePath $reportPath -Append -Encoding utf8
}

function Write-Section {
    param(
        [string]$Title,
        [scriptblock]$Commands
    )

    $ErrorActionPreference = "Stop"
    Save-Line ""
    Save-Line "===== $Title ====="

    try {
        $output = & $Commands | Out-String
        Save-Line $output
    }
    catch {
        Save-Line "FAILED: $($_.Exception.Message)"
    }
}

# Start a new report
"Network Diagnostics Report" | Out-File -FilePath $reportPath -Encoding utf8
Save-Line "Computer: $env:COMPUTERNAME"
Save-Line "User:     $env:USERNAME"
Save-Line "Date:     $(Get-Date)"

# Find the default gateway (if there is one)
$gateway = (Get-NetIPConfiguration | Where-Object { $_.IPv4DefaultGateway } | Select-Object -First 1).IPv4DefaultGateway.NextHop

Write-Section "1. Network adapters" {
    Get-NetAdapter | Select-Object Name, Status, LinkSpeed, MacAddress
}

Write-Section "2. IP configuration" {
    Get-NetIPConfiguration
}

Write-Section "3. IPv4 routing table" {
    Get-NetRoute -AddressFamily IPv4 | Select-Object DestinationPrefix, NextHop, RouteMetric | Sort-Object RouteMetric
}

Write-Section "4. Test this computer (127.0.0.1)" {
    Test-Connection 127.0.0.1 -Count 2
}

Write-Section "5. Test default gateway" {
    if ($gateway) {
        Test-Connection $gateway -Count 2
    }
    else {
        "No default gateway found."
    }
}

Write-Section "6. Test internet by IP address (8.8.8.8)" {
    Test-Connection 8.8.8.8 -Count 2
}

Write-Section "7. Test DNS name resolution (microsoft.com)" {
    Resolve-DnsName microsoft.com -Type A
}

Write-Section "8. Test HTTPS connection (port 443)" {
    Test-NetConnection microsoft.com -Port 443
}

Write-Host "Done. Report saved to: $reportPath"
