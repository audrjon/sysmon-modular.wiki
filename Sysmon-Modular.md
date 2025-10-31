# Sysmon Modular

**Sysmon Modular** – tai bendruomenės palaikomas projektas (repozitorija), kuriame Sysmon konfigūracija suskaidyta į mažus, modulius sudarančius XML failus pagal Sysmon įvykių tipus ir paskirtį (include/exclude).

---

## Pagrindinės savybės

- Paruošti kelių tipų config’ai (balanced, exclude-only, research, MDE augmentation).  
- PowerShell modulis leidžia automatiškai sujungti pasirinktus modulius į vieną Sysmon config XML failą.  
- `/0_custom_configuration/` katalogas skirtas organizacijos specifinėms taisyklėms, išlaikant suderinamumą su „upstream“.  
- Daugelyje modulių yra MITRE ATT&CK technikų anotacijos, padedančios susieti logus su galimomis atakų taktikomis.

---

## Kodėl tai naudinga

- Konfigūracija tampa segmentuota ir valdoma.  
- Galima turėti skirtingus rinkinius pagal rolę (serveriai, darbo vietos, kūrėjų stotys).  
- Lengviau testuoti, peržiūrėti, derinti bei prižiūrėti.

---

## Konfigūracijų tipai

| Tipas | Konfigūracija | Aprašymas |
|-------|----------------|------------|
| default | `sysmonconfig.xml` | Tai subalansuota (balanced) konfigūracija – dažniausiai naudojama. |
| default+ | `sysmonconfig-with-filedelete.xml` | Tai subalansuota konfigūracija, papildomai įtraukianti FileDelete įvykių registravimą. |
| verbose | `sysmonconfig-excludes-only.xml` | Labai išsami (verbose) konfigūracija – visi įvykiai įtraukti, taikomi tik exclusion moduliai. Nerekomenduojama gamyboje be patikrinimo. |
| super verbose | `sysmonconfig-research.xml` | Ypač išsami (super verbose) konfigūracija, skirta tyrimams. GRIEŽTAI NENAUDOTI GAMYBOJE! |
| MDE augment | `sysmonconfig-mde-augmentation.xml` | Konfigūracija, skirta papildyti Defender for Endpoint (MDE) duomenis, vengiant dubliavimosi. |

---

## Sysmon Modular parsisiuntimas

**Naudojant GIT:**

    git clone https://github.com/olafhartong/sysmon-modular.git
    cd sysmon-modular

**Naudojant ZIP:**

- Atsisiųskite ZIP iš oficialaus GitHub.  
- Išskleiskite, pvz., į `C:\Tools\sysmon-modular\`.

---

## Include or exclude – ką pasirinkti

Sysmon konfigūracijoje nurodoma, ką registruoti ir ką praleisti – naudojant `onmatch` atributą.

### Pagrindinė logika

**onmatch="exclude"**
- Sysmon registruoja viską, išskyrus tai, kas atitinka exclude filtrus.  
- Naudojama baziniam matomumui ir triukšmo mažinimui.

**onmatch="include"**
- Sysmon registruoja tik tai, kas atitinka include filtrus.  
- Naudojama tikslinei detekcijai.

---

### Pavyzdžiai

**onmatch="exclude" – Bazinis matomumas**

    <ProcessCreate onmatch="exclude">
        <Image condition="is">C:\Windows\System32\svchost.exe</Image>
        <Image condition="is">C:\Program Files\Defender\MsMpEng.exe</Image>
    </ProcessCreate>

- Fiksuoja visus procesus  
- Išskiria dažnus, saugius sisteminius  
- Naudinga SOC baziniam matomumui  

**onmatch="include" – Tikslinis detektavimas**

    <ProcessCreate onmatch="include">
        <CommandLine condition="contains">powershell.exe -EncodedCommand</CommandLine>
    </ProcessCreate>

- Fiksuoja tik PowerShell su įtartinais parametrais  
- Visi kiti įvykiai praleidžiami  
- Naudinga MITRE T1059.001 (PowerShell Execution)  

---

## Praktinis dizainas

Dauguma organizacijų naudoja mišrų modelį:

1. Bazinis konfigas (`onmatch="exclude"`) – bendram matomumui.  
2. Technikų moduliai (`onmatch="include"`) – MITRE ATT&CK detekcijoms.

Tai suteikia:
- Platų duomenų surinkimą SOC analizei.  
- Tikslinius log’us su MITRE žymėjimu.  

---

## MITRE ATT&CK integracija

MITRE ATT&CK – pasaulinis TTP katalogas. Naudojant `include`, galima sukurti Sysmon modulius konkrečioms atakų technikoms.

**Pavyzdys – T1218.004 (InstallUtil):**

    <Sysmon schemaversion="4.30">
        <EventFiltering>
            <RuleGroup name="" groupRelation="or">
                <ProcessCreate onmatch="include">
                    <Rule name="InstallUtil" groupRelation="and">
                        <OriginalFileName name="technique_id=T1218.004,technique_name=InstallUtil" condition="is">InstallUtil.exe</OriginalFileName>
                        <CommandLine name="technique_id=T1218.004,technique_name=InstallUtil" condition="contains all">/logfile=;/LogToConsole=false;/U</CommandLine>
                    </Rule>
                </ProcessCreate>
            </RuleGroup>
        </EventFiltering>
    </Sysmon>

Tokiu būdu įvykyje automatiškai įrašoma MITRE technikos ID – naudinga analitikams ir SIEM.

---

## Rekomenduojamas darbo modelis

| Žingsnis | Veiksmas | Tikslas |
|-----------|-----------|----------|
| 1 | Naudoti `exclude` baziniame konfige | Surinkti plačią telemetriją |
| 2 | Derinti (tuning) | Pašalinti perteklinius log’us |
| 3 | Naudoti `include` modulius | Kurti MITRE detekcijas |
| 4 | Žymėti MITRE ID | Lengvas susiejimas su ATT&CK |
| 5 | Sujungti į vieną config’ą | Pusiausvyra tarp bazės ir detekcijų |

---

## SOC taikymas

SOC komandos taiko dviejų sluoksnių strategiją:

1. **Bazinis surinkimas (`onmatch="exclude"`)**
   - Fiksuoja procesus, tinklo jungtis, registry pakeitimus.  
   - Leidžia atlikti incidentų tyrimus, elgesio analizę, anomalijų aptikimą.

2. **Tiksliniai MITRE moduliai (`onmatch="include"`)**
   - Naudojami kaip detekcijos taisyklės konkretiems veiksmams.  
   - Kiekvienas susietas su MITRE technika, pvz.:  
     - T1059 – Command & Scripting Interpreter  
     - T1047 – WMI Execution  
     - T1055 – Process Injection  

---

## Konfigūracijos generavimas naudojant Sysmon Modular

Sysmon Modular leidžia generuoti Sysmon konfigūracijas jungiant atskirus modulius pagal įvykių tipus (0–29).  
Svarbus komponentas – **Merge-SysmonXml.ps1**, skirtas visų konfigūracijų apjungimui.

---

### Custom konfigūracija

- Naudojamas katalogas `0_custom_configuration`.  
- Jame galima pridėti ar keisti XML failus.  
- Katalogų `1–29` keisti nerekomenduojama – jie palaikomi bendruomenės.

---

### Konfigūracijos generavimo veiksmai

1. **Atsidarykite PowerShell:**

        cd C:\Tools\sysmon-modular

2. **Užkraukite modulį:**

        . .\Merge-SysmonXml.ps1

3. **Sugeneruokite konfigūraciją:**

        merge-AllSysmonXml -AsString -BasePath .\ | Out-File sysmon-test.xml

---

### Custom modulio pridėjimas

1. **Nustatykite įvykių kategoriją**  
   Pvz., `ProcessCreate` → Event ID 1.

2. **Sukurkite XML failą:**

        01_exclude_mozilla_firefox.xml

   Įdėkite į:  
   `C:\Tools\sysmon-modular\0_custom_configuration\`

3. **Sugeneruokite naują config’ą:**

        merge-AllSysmonXml -AsString -BasePath .\ | Out-File sysmon-test1.xml

4. **Palyginkite rezultatus.**

---

### Esamų modulių pašalinimas

Kartais verta pašalinti nereikalingus `exclude` modulius (pvz. Splunk).

1. **Sukurkite sąrašą:**

        rrf_exclusion.txt

2. **Įtraukite norimus modulius.**

3. **Sugeneruokite be jų:**

        merge-AllSysmonXml -AsString -BasePath C:\Tools\sysmon-modular\ `
        -ExcludeList C:\Tools\sysmon-modular\0_custom_configuration\rrf_exclusion.txt `
        | Out-File rrf-sysmon.xml

---

### Rekomendacijos

- Patikrinkite, ar pašalinamos išimtys atitinka aplinką.  
- Jei aplikacija nenaudojama, ją verta pašalinti iš exclude sąrašo.  
- Netikėtas procesas (pvz., Splunk) gali būti vertingas indikatorius SOC analitikams.

---
