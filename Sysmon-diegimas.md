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


