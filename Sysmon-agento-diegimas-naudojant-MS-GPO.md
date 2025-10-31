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
