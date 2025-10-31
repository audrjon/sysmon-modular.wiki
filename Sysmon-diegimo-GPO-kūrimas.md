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
