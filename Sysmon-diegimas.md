# Sysmon diegimas

## Rankinis Sysmon diegimas

Rankinis diegimas tinkamas testinei ar mažos apimties aplinkai.  
Procesas vykdomas **administratoriaus teisėmis**, naudojant **Command Prompt** arba **PowerShell**.

---

## Atsisiuntimas

1. Apsilankykite **Microsoft Sysinternals Sysmon** puslapyje:  
   [https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon)
2. Atsisiųskite ZIP archyvą (pvz., `Sysmon.zip`).
3. Išskleiskite failus — paprastai gausite:
   - `Sysmon64.exe` (64-bit)
   - `Eula.txt`
   - `Sysmon64a.exe` (ARM versija)

---

## Minimalus diegimas

```bash
Sysmon64.exe -accepteula -i
```

### Parametrai

- `-accepteula` – automatiškai sutinka su licencijos sąlygomis.  
- `-i` – inicijuoja tarnybos diegimą.

Šis diegimas paleidžia Sysmon su **numatytąja konfigūracija**, kuri registruoja pagrindinius įvykius.

---

## Diegimas naudojant konfigūraciją

Siekiant valdyti, kokie įvykiai fiksuojami, Sysmon diegiamas naudojant **konfigūracinį failą**, dažnu atveju `sysmonconfig.xml` ar pan.

### Diegimo pavyzdys

```bash
Sysmon64.exe -accepteula -i sysmonconfig.xml
```
Sysmon įdiegiama kaip tarnyba ir iš karto įkelia nurodytą konfigūraciją.

## Tarnybos veikimo patikrinimas

### Patikrinti tarnybos būklę

    Get-Service Sysmon64

**Rezultatas:**

    Status   Name               DisplayName
    ------   ----               -----------
    Running  Sysmon64           System Monitor service

---

### Patikrinti įvykių registravimą

Atidarykite:

    Event Viewer → Applications and Services Logs → Microsoft → Windows → Sysmon → Operational

Jei Sysmon veikia tinkamai – čia bus matomi įvykiai (pvz., ID 1, 3, 11 ir kt.).

---

### Patikrinti aktyvią konfigūraciją

    Sysmon64.exe -s

Rodoma informacija apie tarnybos būseną ir aktyvų konfigūracinį failą.

---

## Sysmon pašalinimas

Kartais reikia pašalinti Sysmon (pvz., testuojant naują versiją, keičiant konfigūracijų valdymo politiką ar ruošiantis masinei diegimo migracijai).

### Pašalinimo komanda

    Sysmon64.exe -u

- Ši komanda išregistruoja tarnybą (service) ir sustabdo Sysmon.  
- Įvykiai iš „Event Viewer“ išlieka, todėl istorinių logų analizė galima ir po pašalinimo.

---

### Patikrinimas po pašalinimo

    Get-Service Sysmon64

Jeigu tarnyba pašalinta sėkmingai, gausite klaidos pranešimą, kad tokios tarnybos nėra.

<img width="975" height="154" alt="image" src="https://github.com/user-attachments/assets/7eef8532-0829-4d84-bffc-966d5b8dceb3" />

