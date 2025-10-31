# Sysmon agento diegimas naudojant MS GPO

Vienas iš paprasčiausių būdų centralizuotai diegti Sysmon agentą domeno aplinkoje yra pasinaudoti Microsoft Group Policy (GPO) mechanizmu.  
Šis metodas leidžia administratoriui automatizuoti agento diegimą ir konfigūracijų atnaujinimą visuose pasirinktuose domeno kompiuteriuose.

---

## 1. Diegimo valdymo paruošimas

Norint valdyti, kuriuose kompiuteriuose bus diegiamas Sysmon agentas, Domeno kontroleryje (Domain Controller, DC) sukuriama saugumo grupė:  
**SG_Sysmon**

Į šią grupę įtraukiami tik tie kompiuteriai, kuriuose planuojama įdiegti arba testuoti Sysmon agentą.  
Tokiu būdu Sysmon diegimas bus taikomas tik nurodytiems įrenginiams.

<img width="975" height="784" alt="image" src="https://github.com/user-attachments/assets/40f315ab-e28b-494f-b3ed-dcfaf20e4632" />


---

## 2. Centralizuoto katalogo sukūrimas

Toliau reikia sukurti katalogą, iš kurio bus vykdomas Sysmon diegimas.  
Katalogas turi būti pasiekiamas visiems domeno nariams per SYSVOL struktūrą:  

**Katalogo vieta:**  
`C:\Windows\SYSVOL\sysvol\lab.local\`

Šiame kataloge:

- Pašalinkite numatytą grupę **Authenticated Users**.  
- Pridėkite grupę **SG_Sysmon** su atitinkamomis skaitymo ir vykdymo teisėmis (**Read & Execute**).

Tai užtikrins, kad tik SG_Sysmon grupės nariai galės vykdyti Sysmon diegimo procesą.

<img width="801" height="831" alt="image" src="https://github.com/user-attachments/assets/36fde0b2-9750-4081-b1a2-d4868775cc38" />


---

## 3. Failų paruošimas

Sukurtame kataloge patalpinami šie failai:

- Sysmon vykdomasis failas – **sysmon64.exe**  
- **Sigcheck** įrankis – (naudojamas pasirašymui ir tikrinimui)  
- Sysmon konfigūracinis failas – sugeneruotas naudojant Sysmon Modular (pvz., **sysmon-config.xml**)  
- Diegimo skriptas – PowerShell ar CMD skriptas, automatizuojantis agento diegimą ir atnaujinimą

<img width="975" height="443" alt="image" src="https://github.com/user-attachments/assets/59e8c588-ee4f-4614-b84b-2554e498e72e" />

---

## 4. Diegimo skripto veikimo principas

Diegimo skripto logika paremta dviem pagrindiniais veiksmais:

1. Jei Sysmon dar neįdiegtas – įdiegti agentą.  
2. Jei Sysmon jau įdiegtas – atnaujinti konfigūraciją.  

Šis procesas automatizuojamas **Scheduled Task** mechanizmu, t. y. kompiuteryje sukuriamas suplanuotas darbas, kuris periodiškai vykdo skriptą ir užtikrina, kad Sysmon konfigūracija visada būtų naujausia.


# SysmonDeployment.ps1 – centralizuoto diegimo skripto detalizavimas

Skriptas **SysmonDeployment.ps1** skirtas automatiniam Sysmon agento diegimui ir palaikymui iš centrinio **SYSVOL** katalogo.  
Jis leidžia SOC ar IT administratoriui centralizuotai:

- įdiegti Sysmon, jei jis dar nėra įdiegtas;
- automatiškai atnaujinti Sysmon versiją, jei pasikeičia dvejetainis failas;
- atnaujinti Sysmon konfigūraciją, kai pakeičiamas sysmon.xml.

Skriptas skirtas vykdyti su **administratoriaus teisėmis (elevated privileges)** ir gali būti vykdomas per **PowerShell** (paleidžiant lokaliai) arba **Scheduled Task** mechanizmą.

---

    # Requires: Elevated/Administrator privileges to run.
    # Context: This script ensures Sysmon is installed, running, and updated (both binary and config)
    # from a central SYSVOL share, addressing the challenge of restarting modern Sysmon versions (v15+)
    # which run as a protected process.

    # Get domain FQDN (e.g., corp.example.com)
    $fqdn = (Get-WmiObject Win32_ComputerSystem).Domain

    # Local working directory and filenames
    $SYSMONDIR = "C:\windows\sysmon"
    $SYSMONBIN = "Sysmon64.exe"
    $SYSMONCONF = "sysmon.xml"
    $SIGCHECK = "sigcheck64.exe"

    # Network sources on SYSVOL (domain-wide centrally managed files)
    $GLBSYSMONBIN = "\\$fqdn\sysvol\$fqdn\Sysmon\$SYSMONBIN"
    $GLBSYSMONCONFIG = "\\$fqdn\sysvol\$fqdn\Sysmon\$SYSMONCONF"
    $GLBSIGCHECK = "\\$fqdn\sysvol\$fqdn\Sysmon\$SIGCHECK"

    # --- Logging Setup ---
    $LOGFILE = "$SYSMONDIR\Sysmon_Deployment.log"

    # Function to write timestamped output to the console and a log file
    function Write-Log {
        param(
            [Parameter(Mandatory=$true)]
            [string]$Message
        )
        $Timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
        $LogEntry = "[$Timestamp] $Message"
        # Write to console (for interactive testing)
        Write-Output $LogEntry 
        # Write to log file (for GPO deployment)
        $LogEntry | Out-File -FilePath $LOGFILE -Append -Encoding UTF8
    }

    # Ensure local Sysmon directory exists for files and logging
    if (!(Test-Path -Path $SYSMONDIR)) {
        New-Item -ItemType Directory -Path $SYSMONDIR | Out-Null
    }

    Write-Log "--- Sysmon Deployment Script Started at $(Get-Date) ---"
    $continue = $true

    while ($continue) {

        # 1) Ensure Sysmon service exists and is running
        $sysmonStatus = Get-Service -Name "Sysmon64" -ErrorAction SilentlyContinue
        
        if ($sysmonStatus -eq $null) {
            # Sysmon is not installed ($null)
            Write-Log "Sysmon service not found. Installing..."
            
            # Not installed yet: create folder and copy required files
            Copy-Item -Path $GLBSYSMONBIN -Destination $SYSMONDIR -Force
            Copy-Item -Path $GLBSYSMONCONFIG -Destination $SYSMONDIR -Force
            Copy-Item -Path $GLBSIGCHECK -Destination $SYSMONDIR -Force

            Set-Location -Path $SYSMONDIR

            # Install Sysmon with config (accept EULA silently)
            $sysmonInstallOutput = & .\$SYSMONBIN -i $SYSMONCONF -accepteula 
            
            if ($LASTEXITCODE -eq 0) {
                Write-Log "Sysmon installed successfully (Exit Code 0)."
            } else {
                Write-Log "CRITICAL ERROR: Sysmon installation failed with Exit Code $LASTEXITCODE."
                Write-Log "Captured Sysmon Output/Error:"
                $sysmonInstallOutput | ForEach-Object { Write-Log " > $_" }
                Write-Log "Config file may be incompatible with the current binary."
                Write-Log "--- Sysmon Deployment FAILED ---"
                exit 1
            }

        } elseif ($sysmonStatus.Status -ne 'Running') {
            # Sysmon is installed but not running
            Write-Log "Sysmon service found but not running. Attempting to start service (Current Status: $($sysmonStatus.Status))."
            Start-Service -Name "Sysmon64"

            $sysmonStatusAfterStart = Get-Service -Name "Sysmon64" -ErrorAction SilentlyContinue
            if ($sysmonStatusAfterStart.Status -eq 'Running') {
                Write-Log "Successfully started Sysmon service."
            } else {
                Write-Log "WARNING: Failed to start Sysmon service. Current status: $($sysmonStatusAfterStart.Status)"
            }
        } else {
            # Sysmon is installed AND running
            Write-Log "Sysmon service is running."
        }

        # 2) Prepare environment and version tools
        Set-Location -Path $SYSMONDIR
        Remove-Item -Path "$SYSMONDIR\*.txt" -Force -ErrorAction SilentlyContinue | Out-Null
        if (!(Test-Path -Path $SIGCHECK)) {
            Copy-Item -Path $GLBSIGCHECK -Destination $SYSMONDIR -Force
            Write-Log "Sigcheck copied from SYSVOL."
        }

        # 3) Compare Sysmon binary version (running vs SYSVOL)
        Write-Log "Checking Sysmon binary versions..."
        & .\$SIGCHECK -n -nobanner /accepteula $SYSMONBIN     > "$SYSMONDIR\runningver.txt"
        & .\$SIGCHECK -n -nobanner /accepteula $GLBSYSMONBIN > "$SYSMONDIR\latestver.txt"

        $runningver = Get-Content "$SYSMONDIR\runningver.txt"
        $latestver  = Get-Content "$SYSMONDIR\latestver.txt"

        Write-Log "Currently running sysmon: $runningver"
        Write-Log "Latest sysmon is: $latestver from $GLBSYSMONBIN"
        
        if ($runningver -ne $latestver) {
            Write-Log "Binary version difference detected ($runningver vs $latestver). Upgrading Sysmon..."
            
            Set-Location -Path $SYSMONDIR
            $sysmonUninstallOutput = & .\$SYSMONBIN -u
            
            if ($LASTEXITCODE -ne 0) {
                 Write-Log "WARNING: Sysmon uninstall failed with Exit Code $LASTEXITCODE. Continuing with reinstallation attempt."
                 $sysmonUninstallOutput | ForEach-Object { Write-Log " > $_" }
            } else {
                 Write-Log "Old Sysmon successfully uninstalled (Exit Code 0)."
            }
            
            Copy-Item -Path $GLBSYSMONBIN   -Destination $SYSMONDIR -Force
            Copy-Item -Path $GLBSYSMONCONFIG -Destination $SYSMONDIR -Force
            Copy-Item -Path $GLBSIGCHECK    -Destination $SYSMONDIR -Force
            Write-Log "New binary and config files copied to local directory."

            Set-Location -Path $SYSMONDIR
            $sysmonUpgradeOutput = & .\$SYSMONBIN -i $SYSMONCONF -accepteula
            
            if ($LASTEXITCODE -eq 0) {
                Write-Log "Sysmon binary successfully upgraded and service started via reinstallation (Exit Code 0)."
            } else {
                Write-Log "CRITICAL ERROR: Sysmon re-installation failed with Exit Code $LASTEXITCODE."
                Write-Log "Captured Sysmon Output/Error:"
                $sysmonUpgradeOutput | ForEach-Object { Write-Log " > $_" }
                Write-Log "The binary is likely not running."
                exit 1
            }

        } else {
            Write-Log "Sysmon binary versions match. Checking configuration..."
            
            Remove-Item -Path "runningconfver.txt","latestconfver.txt" -Force -ErrorAction SilentlyContinue | Out-Null
            if (!(Test-Path -Path $SIGCHECK)) {
                Copy-Item -Path $GLBSIGCHECK -Destination $SYSMONDIR -Force
            }

            & .\$SIGCHECK -h -c -nobanner /accepteula $SYSMONCONF     > "$SYSMONDIR\runningconfver.txt"
            & .\$SIGCHECK -h -c -nobanner /accepteula $GLBSYSMONCONFIG > "$SYSMONDIR\latestconfver.txt"

            $runningconfver = (Get-Content "$SYSMONDIR\runningconfver.txt" | Select-Object -Skip 1 | Select-Object -First 1).Split(",")[10]
            $latestconfver  = (Get-Content "$SYSMONDIR\latestconfver.txt"  | Select-Object -Skip 1 | Select-Object -First 1).Split(",")[10]
            
            if ($runningconfver -ne $latestconfver) {
                Write-Log "Configuration difference detected. Applying new configuration..."
                
                Copy-Item -Path $GLBSYSMONCONFIG -Destination $SYSMONCONF -Force
                Write-Log "New configuration file copied locally."
                
                $sysmonConfigOutput = & .\$SYSMONBIN -c $SYSMONCONF
                
                if ($LASTEXITCODE -eq 0) {
                    Write-Log "New configuration applied using Sysmon -c successfully (Exit Code 0)."
                } else {
                    Write-Log "CRITICAL ERROR: Configuration update failed with Exit Code $LASTEXITCODE."
                    Write-Log "Captured Sysmon Output/Error:"
                    $sysmonConfigOutput | ForEach-Object { Write-Log " > $_" }
                    Write-Log "The installed Sysmon binary version may be too old to parse the new configuration file."
                    exit 1
                }
            } else {
                Write-Log "Configuration already up-to-date."
            }
        }
        
        # Exit after one pass
        $continue = $false
    }

    Write-Log "--- Sysmon Deployment Script Finished ---"

# Veikimo logika (santrauka)

| Veiksmas | Aprašymas |
|-----------|------------|
| **1. Sysmon aptikimas** | Patikrina, ar tarnyba „Sysmon64“ egzistuoja ir ar ji veikia. |
| **2. Diegimas (jei nėra)** | Įdiegia Sysmon iš centrinio SYSVOL šaltinio ir paleidžia tarnybą. |
| **3. Versijos palyginimas** | Naudojant „sigcheck“, tikrinama vietinio ir centrinio Sysmon64.exe versijų atitiktis. |
| **4. Atnaujinimas (jei reikia)** | Jei versijos skiriasi – sena versija pašalinama, nauja įdiegiama. |
| **5. Konfigūracijos palyginimas** | Naudojant hash palyginimą tikrinamas sysmon.xml failas. |
| **6. Konfigūracijos atnaujinimas** | Jei konfigūracija pasikeitė – ji perkeliama ir pritaikoma komanda `sysmon64.exe -c sysmon.xml`. |
| **7. Log failas** | Kiekvienas žingsnis registruojamas į log failą. |

---

## Naudojami pagrindiniai kintamieji ir keliai

    $fqdn = (Get-WmiObject Win32_ComputerSystem).Domain

    $SYSMONDIR   = "C:\Windows\Sysmon"
    $SYSMONBIN   = "Sysmon64.exe"
    $SYSMONCONF  = "sysmon.xml"
    $SIGCHECK    = "sigcheck64.exe"

    $GLBSYSMONBIN    = "\\$fqdn\sysvol\$fqdn\Sysmon\$SYSMONBIN"
    $GLBSYSMONCONFIG = "\\$fqdn\sysvol\$fqdn\Sysmon\$SYSMONCONF"
    $GLBSIGCHECK     = "\\$fqdn\sysvol\$fqdn\Sysmon\$SIGCHECK"

### Paaiškinimai

- **$fqdn** – nustato domeno pavadinimą (pvz., *corp.example.com*).  
- **$SYSMONDIR** – vietinis Sysmon darbinis katalogas (lokalus diske).  
- **$GLBSYSMONBIN**, **$GLBSYSMONCONFIG**, **$GLBSIGCHECK** – keliai į centrinį SYSVOL katalogą, iš kur paimami reikalingi failai.

---

## Įvykių registravimas (logging)

Visi veiksmai registruojami log faile:

    $LOGFILE = "$SYSMONDIR\Sysmon_Deployment.log"

### Rašymui naudojama funkcija

    function Write-Log {
        param([string]$Message)
        $Timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
        $LogEntry = "[$Timestamp] $Message"
        Write-Output $LogEntry
        $LogEntry | Out-File -FilePath $LOGFILE -Append -Encoding UTF8
    }

**Rezultatas:**  
Visi skripto veiksmai, klaidos ir statusai išsaugomi faile:  
`C:\Windows\Sysmon\Sysmon_Deployment.log`

---

## Pavyzdiniai scenarijai

### 1. Sysmon nėra įdiegtas

Jei tarnyba „Sysmon64“ nerasta:

- Skriptas kopijuoja **Sysmon64.exe**, **sysmon.xml** ir **sigcheck64.exe** iš SYSVOL;
- Įdiegia Sysmon su komanda:

        .\Sysmon64.exe -i sysmon.xml -accepteula

- Užregistruoja įvykį log faile:

        [2025-10-31 09:00:00] Sysmon installed successfully (Exit Code 0).

---

### 2. Sysmon įdiegtas, bet konfigūracija pasikeitė

Jei **sysmon.xml** hash reikšmė neatitinka originalios:

- Naujas failas nukopijuojamas lokaliai;
- Atnaujinimas vykdomas:

        .\Sysmon64.exe -c sysmon.xml

- Log faile užfiksuojama:

        [2025-10-31 09:10:00] Configuration difference detected. Applying new configuration...
        [2025-10-31 09:10:01] New configuration applied successfully.

---

### 3. Sysmon versija pasikeitusi

Jei skiriasi vietinė ir nauja **Sysmon64.exe** versijos:

- Atliekamas senos versijos pašalinimas:

        .\Sysmon64.exe -u

- Naujas failas įdiegiamas iš SYSVOL:

        .\Sysmon64.exe -i sysmon.xml -accepteula

- Log faile įrašoma:

        [2025-10-31 09:15:00] Binary version difference detected (v15.0 vs v15.1). Upgrading Sysmon...
        [2025-10-31 09:15:10] Sysmon binary successfully upgraded.

---

## Klaidos ir saugumo tikrinimai

Skriptas užfiksuoja ir atvaizduoja klaidas, pvz.:

- **Nepavyko įdiegti Sysmon:**

        CRITICAL ERROR: Sysmon installation failed with Exit Code 1.

- **Nesuderinama konfigūracija:**

        The installed Sysmon binary version may be too old to parse the new configuration file.

Tokie įrašai leidžia SOC komandai greitai identifikuoti, ar problema susijusi su netinkamu failu, versija ar teisių stoka.

---

## Praktikoje fiksuota informacija

**Pvz.** Jei sistemoje Sysmon aplikacijos nėra:

<img width="975" height="227" alt="image" src="https://github.com/user-attachments/assets/18200343-49ec-4619-b762-c2cc8cbd68cc" />

**Pvz.** Jei Sysmon aplikacija jau buvo įdiegta (atnaujinamas tik konfigūracinis failas, jei jis buvo keistas):

<img width="975" height="205" alt="image" src="https://github.com/user-attachments/assets/a81ed585-6783-4c4c-8346-f56b3f9a1204" />

---

# Sysmon diegimo GPO kūrimas

Naudojant **Microsoft Group Policy (GPO)** galima centralizuotai sukurti ir valdyti **Scheduled Task**, kuris automatiškai:

- įdiegia Sysmon agentą, jei jis dar nėra įdiegtas;
- atnaujina Sysmon dvejetainį failą (**Sysmon64.exe**);
- atnaujina Sysmon konfigūraciją (**sysmon.xml**).

---

## 1. GPO sukūrimas

1. Domeno valdymo konsolėje (**Group Policy Management Console**, `gpmc.msc`) sukurkite naują politiką, pvz.:
   **GPO Sysmon Deployment**
2. Priskirkite ją tam **Organizaciniam vienetui (OU)**, kuriame yra kompiuteriai, kuriems norite taikyti Sysmon diegimą.

---

## 2. Saugumo filtravimas (Security Filtering)

Norint, kad GPO būtų taikoma tik tam tikriems įrenginiams:

- Pašalinkite grupę **Authenticated Users**;
- Pridėkite saugumo grupę: **SG_Sysmon**

Tik šiai grupei priklausantys kompiuteriai vykdys politiką ir įdiegs Sysmon agentą.

<img width="975" height="787" alt="image" src="https://github.com/user-attachments/assets/dad54384-d962-49dd-a70a-8c722a1006a5" />


---

## 3. GPO veiksmas – Scheduled Task kūrimas

Naudojant GPO nustatymus sukuriama **Scheduled Task**, kuri vykdo **SysmonDeployment.ps1** skriptą iš centrinio SYSVOL katalogo.

### Scheduled Task parametrai

| Parametras | Reikšmė |
|-------------|----------|
| **Task Name** | Sysmon Deployment |
| **Action** | Start a program |
| **Program/script** | powershell.exe |
| **Arguments** | `-ExecutionPolicy Bypass -NoProfile -File "\\lab.local\SYSVOL\lab.local\Sysmon\SysmonDeployment.ps1" -Verbose` |
| **Run with highest privileges** | ✓ (įjungta) |
| **Run whether user is logged on or not** | ✓ (įjungta) |
| **Trigger** | Daily at 09:00:00 AM |
| **User account** | SYSTEM |

<img width="975" height="698" alt="image" src="https://github.com/user-attachments/assets/ea1e524d-2bf7-4a14-9460-6cc2d9ff95c1" />

<img width="975" height="759" alt="image" src="https://github.com/user-attachments/assets/81d6081c-7517-4abd-85af-6a270741c28e" />

---

## 4. GPO nustatymų suvestinė

<img width="975" height="671" alt="image" src="https://github.com/user-attachments/assets/b0a84988-8933-48d7-bf99-78b6d21b13d9" />

---

## 5. Politikos atnaujinimas ir testavimas

Po GPO sukūrimo ir priskyrimo:

1. Atnaujinkite politiką darbo vietoje:

        gpupdate /force

2. Perkraukite kompiuterį:

        shutdown /r /t 10

---

## 6. Rankinis „Sysmon Deployment“ paleidimas (jei reikia)

Norint iškart priverstinai paleisti užduotį:

1. Atidarykite **Task Scheduler** (`taskschd.msc`);
2. Suraskite užduotį **Sysmon Deployment**;
3. Paspauskite **Run**.

Tai inicijuos Sysmon diegimo arba atnaujinimo procesą iš centrinio **SYSVOL** katalogo.

<img width="975" height="650" alt="image" src="https://github.com/user-attachments/assets/b9200b2d-a1f8-471a-863f-e579ba0ec9a3" />

---

## 7. Rezultatų patikra

### a) Patikrinkite, ar tarnyba įdiegta

    Get-Service Sysmon64

Tarnybos būsena turi būti **Running**.

<img width="648" height="214" alt="image" src="https://github.com/user-attachments/assets/1e0a9f6c-566a-4008-aa4c-db6842e0e2f8" />

---

### b) Patikrinkite įvykius žurnale

Atidarykite:

    eventvwr.msc

Eikite į:

    Applications and Services Logs → Microsoft → Windows → Sysmon → Operational

Ten turėtų būti generuojami Sysmon įvykiai (**Event ID 1, 3, 11** ir kt.), priklausomai nuo jūsų konfigūracijos.

<img width="975" height="743" alt="image" src="https://github.com/user-attachments/assets/4670ec28-66a0-48ff-88b5-893f14a8d2fa" />

---
