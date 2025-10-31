# Sysmon Modular

Sysmon Modular – tai bendruomenės palaikomas projektas (repozitorija), kuriame Sysmon konfigūracija suskaidyta į mažus, modulius sudarančius XML failus pagal Sysmon įvykių tipus ir paskirtį (include/exclude).
 
## Pagrindinės savybės

• Paruošti kelių tipų config’ai (balanced, exclude-only, research, MDE augmentation).  
• PowerShell modulis leidžia automatiškai sujungti pasirinktus modulius į vieną Sysmon config XML failą.  
• /0_custom_configuration/ katalogas skirtas organizacijos specifinėms taisyklėms, išlaikant suderinamumą su „upstream“.  
• Daugelyje modulių yra MITRE ATT&CK technikų anotacijos, padedančios susieti logus su galimomis atakų taktikomis.

## Kodėl tai naudinga

• Konfigūracija tampa segmentuota ir valdoma.  
• Galima turėti skirtingus rinkinius pagal rolę (serveriai, darbo vietos, kūrėjų stotys).  
• Lengviau testuoti, peržiūrėti, derinti bei prižiūrėti.

---

### Tipas | Konfigūracija | Aprašymas
default | sysmonconfig.xml | Tai subalansuota (balanced) konfigūracija – dažniausiai naudojama. Daugiau informacijos pateikiama čia.  
default+ | sysmonconfig-with-filedelete.xml | Tai subalansuota konfigūracija, papildomai įtraukianti FileDelete įvykių registravimą (failų ištrynimo įrašus).  
verbose | sysmonconfig-excludes-only.xml | Labai išsami (verbose) konfigūracija – visi įvykiai yra įtraukti, taikomi tik atmetimo (exclusion) moduliai. Nerekomenduojama naudoti gamybinėje (production) aplinkoje be išankstinio patikrinimo, nes sugeneruos didelį duomenų kiekį ir gali paveikti našumą. Daugiau informacijos pateikiama čia.  
super verbose | sysmonconfig-research.xml | Ypač išsami (super verbose) konfigūracija, skirta tyrimams. Sugeneruojamas įvykių kiekis yra labai didelis — GRIEŽTAI NENAUDOTI GAMYBOJE! Ši konfigūracija naudoja žymiai daugiau procesoriaus ir atminties išteklių. Rekomenduojama įjungti tik prieš vykdant konkrečią tyrimo techniką, o pasibaigus — grįžti prie lengvesnės konfigūracijos.  
MDE augment | sysmonconfig-mde-augmentation.xml | Konfigūracija, skirta papildyti Defender for Endpoint (MDE) duomenis, siekiant išvengti perteklinio informacijos dubliavimosi. Sukurta remiantis default/balanced konfigūracija ir nerenka visų Sysmon įvykių. Konfigūracijoje pateikti komentarai. Incidentų tyrimo (IR) naudai rekomenduojama naudoti excludes-only konfigūraciją ir įtraukti tik praturtinančius įvykius. (Tinklaraščio įrašas su išsamesniu paaiškinimu – netrukus)

---

## Sysmon Modular parsisiuntimas naudojant git/zip

**Naudojant GIT:**

    $> git clone https://github.com/olafhartong/sysmon-modular.git
    $> cd sysmon modular

**Naudojant ZIP:**

• Atsisiųskite ZIP iš oficialaus GitHub (Release ar main šakos snapshot).  
• Išskleiskite, pvz., į C:\Tools\sysmon-modular\.

---

## Include or exclude. Ką turėčiau pasirinkti

Kad duomenų kiekis būtų valdomas, Sysmon konfigūracijoje nurodoma, ką registruoti ir ką praleisti – naudojant onmatch atributą.

### Pagrindinė logika

**onmatch="exclude"**  
• Sysmon registruoja viską, išskyrus tai, kas atitinka exclude filtrus.  
• Naudojama norint išlaikyti pilną matomumą ir vėliau pašalinti žinomą triukšmą.

**onmatch="include"**  
• Sysmon registruoja tik tai, kas atitinka include filtrus.  
• Naudojama tiksliniam detektavimui, kai domina konkretus elgesys.

---

### Pavyzdžiai

**onmatch="exclude" – Bazinis matomumas**

    <ProcessCreate onmatch="exclude">
      <Image condition="is">C:\Windows\System32\svchost.exe</Image>
      <Image condition="is">C:\Program Files\Defender\MsMpEng.exe</Image>
    </ProcessCreate>

- Fiksuoja visus procesus  
- Išskiria dažnus, saugius sisteminius  
- Naudinga baziniam Sysmon diegimui SOC aplinkoje.

**onmatch="include" – Tikslinis detektavimas**

    <ProcessCreate onmatch="include">
      <CommandLine condition="contains">powershell.exe -EncodedCommand</CommandLine>
    </ProcessCreate>

- Fiksuoja tik PowerShell su įtartinais parametrais  
- Visi kiti įvykiai praleidžiami  
- Naudinga MITRE technikai T1059.001 (PowerShell Execution).

---

## Praktinis dizainas

Dauguma organizacijų naudoja mišrų modelį:

1. Bazinis konfigas (onmatch="exclude") – suteikia bendrą matomumą  
2. Technikų moduliai (onmatch="include") – nukreipti į MITRE ATT&CK detekcijas

Toks dizainas užtikrina:  
• Platų duomenų surinkimą SOC analizei  
• Tikslinius log’us su MITRE žymėjimu detekcijoms ir SIEM koreliacijai.

---

## MITRE ATT&CK integracija

MITRE ATT&CK – tai pasaulinis TTP katalogas. Naudojant include, galima sukurti Sysmon modulius, skirtus konkrečioms atakų technikoms identifikuoti.

**Pavyzdys – T1218.004 TTP**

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

Taip registruojamame įvykyje automatiškai įrašoma MITRE technikos ID – naudinga analitikams ir SIEM sistemoms.

---

## Rekomenduojamas darbo modelis

Žingsnis | Veiksmas | Tikslas  
1 | Naudoti exclude baziniame konfige | Surinkti plačią telemetriją  
2 | Derinti (tuning) | Pašalinti perteklinius log’us  
3 | Naudoti include modulius | Kurti MITRE technikų detekcijas  
4 | Žymėti taisykles MITRE ID | Lengvas susiejimas su ATT&CK matrica  
5 | Sujungti į vieną config’ą | Tinkama bazės + detekcijų pusiausvyra

---

## Kaip tai taiko Saugumo Operacijų Centrai (SOC)

SOC komandos dažniausiai naudoja dviejų sluoksnių Sysmon strategiją:

1. **Bazinis telemetrijos surinkimas (onmatch="exclude")**  
   • Užtikrina, kad būtų fiksuojami visi svarbūs sistemos įvykiai: procesų kūrimas, tinklo jungtys, registry keitimai.  
   • Leidžia SOC analitikams atlikti:  
     o Incidentų tyrimą (IR)  
     o Elgesio analizę (behavioral baselining)  
     o Anomalijų aptikimą

2. **Tiksliniai MITRE moduliai (onmatch="include")**  
   • Naudojami kaip detekcijos taisyklės, orientuotos į konkrečius atakos veiksmus.  
   • Kiekvienas modulis susietas su MITRE ATT&CK technika, pvz.:  
     o T1059 – Command & Scripting Interpreter  
     o T1047 – WMI Execution  
     o T1055 – Process Injection

---

## Konfigūracijos generavimas naudojant Sysmon Modular

Sysmon Modular projektas leidžia lanksčiai generuoti „Sysmon“ konfigūracijas, jungiant atskirus konfigūracijų modulius pagal įvykių tipus.  
Repozitorijoje katalogų struktūra sudaryta pagal įvykių tipus – nuo 0 iki 29. Kiekviename kataloge pateikiamos atskiros XML konfigūracijos dalys, kurios kartu apima visus Sysmon stebimus įvykius.  
Svarbus komponentas yra PowerShell modulis Merge-SysmonXml.ps1, skirtas visų šių konfigūracijų apjungimui į vieną pilną Sysmon konfigūracijos failą.

---

### Custom konfigūracijos kūrimas

Norint sukurti ar pritaikyti savo konfigūraciją, naudojamas katalogas 0_custom_configuration.  
Šiame kataloge galima pridėti arba modifikuoti XML failus pagal poreikį (pvz., pritaikyti konkrečiam SOC ar aplinkos kontekstui).  
Pastaba: katalogų nuo 1 iki 29 keisti nerekomenduojama – juose saugomos bazinės konfigūracijos dalys, kurios yra palaikomos bendruomenės ir nuolat gali būti naujinamos.

---

### Konfigūracijos generavimo veiksmai

1. Atsidarykite PowerShell konsolę ir pereikite į Sysmon Modular katalogą:

        cd C:\Tools\sysmon-modular

2. Užkraukite PowerShell modulį:

        . .\Merge-SysmonXml.ps1

   Dėmesio: prieš modulio pavadinimą turi būti du taškai (.) – jie būtini, kad modulis būtų įkeltas į einamąją sesiją.

3. Sugeneruokite vieną bendrą konfigūracijos failą:

        merge-AllSysmonXml -AsString -BasePath .\ | Out-File sysmon-test.xml

Ši komanda sujungia visus XML failus (įskaitant jūsų custom konfigūraciją) į vieną pilną Sysmon konfigūracijos failą sysmon-test.xml, kurį vėliau galima taikyti Sysmon diegimui arba atnaujinimui.

---

### Konfigūracijos tinkinimas – modulio pridėjimas

Sysmon Modular leidžia lengvai praplėsti arba apriboti konfigūraciją, pridedant savo papildomus modulius („custom modules“). Tokiu būdu galima kurti tiek inclusion, tiek exclusion taisykles, pritaikytas konkrečiai organizacijos aplinkai.

1. Nustatykite įvykių kategoriją  
   Pirmiausia reikia identifikuoti, kuriai Sysmon įvykių kategorijai priklauso jūsų norima taisyklė.  
   Pvz., Process Creation atitinka Event ID 1.

2. Sukurkite naują konfigūracijos modulį  
   Pagal esamą šabloną (template) sukurkite naują XML konfigūracijos failą ir patalpinkite jį kataloge  
   0_custom_configuration.

   Pavyzdys:  
   Jei norite iš konfigūracijos pašalinti procesus, susijusius su Mozilla Firefox, sukurkite failą:

        01_exclude_mozilla_firefox.xml

   Šis failas turėtų būti saugomas kataloge:

        C:\Tools\sysmon-modular\0_custom_configuration\

3. Sugeneruokite naują konfigūraciją

        merge-AllSysmonXml -AsString -BasePath .\ | Out-File sysmon-test1.xml

4. Patikrinkite rezultatą  
   Palyginus naujai sugeneruotą failą su ankstesniu (sysmon-test.xml), matysite, kad atsirado naujų eilučių, atitinkančių jūsų pridėtą custom konfigūraciją.  
   Tai patvirtina, kad modulis sėkmingai įtrauktas į bendrą Sysmon konfigūraciją.

5. Rezultatas  
   Tai paprastas ir efektyvus būdas pridėti papildomas inclusion arba exclusion taisykles, užtikrinant, kad Sysmon konfigūracija būtų pritaikyta konkretiems SOC poreikiams ir aplinkos kontekstui.

---

### Konfigūracijos tinkinimas – esamų modulių pašalinimas (pagal nutylėjimą)

Sysmon Modular konfigūracijų kataloguose pagal nutylėjimą nurodyta, kurie moduliai (XML failai) turi būti įtraukiami arba filtruojami generuojant galutinę Sysmon konfigūraciją.  
Kai kurie iš jų sukurti siekiant sumažinti „triukšmą“ iš įprastų, bet gausiai įvykius generuojančių programų.

**Pavyzdys: Splunk išimtys**  
Kataloge ProcessCreate yra daugybė exclude modulių, pavyzdžiui, skirtų Splunk.  
Ši programa, ypač jos atnaujinimo procesai, kuria daug subprocess’ų, todėl ji dažnai filtruojama siekiant sumažinti įvykių srautą.  
Tačiau, jeigu jūsų aplinkoje Splunk nėra naudojamas, tokia išimtis praranda prasmę:  
• Nėra triukšmo – nėra ką filtruoti.  
• Netikėtas Splunk procesas sistemoje galėtų būti vertingas indikatorius, kurį verta fiksuoti.  
Todėl verta pašalinti nereikalingas išimtis, kad Sysmon fiksuotų ir tokius netikėtus procesus.

---

1. Sukurkite išimčių pašalinimo sąrašą

        rrf_exclusion.txt

2. Užpildykite failą  
   Failą galima sudaryti nukopijuojant atitinkamus įrašus iš exclude-modules.txt ar kitų modulių sąrašų.  
   Pastebėsite, kad exclude įrašai egzistuoja įvairiose kategorijose, pvz.:  
   • ProcessCreate  
   • PipeEvent  
   • ProcessAccess

3. Sugeneruokite konfigūraciją be tam tikrų modulių

        merge-AllSysmonXml -AsString -BasePath C:\Tools\sysmon-modular\ `
        -ExcludeList C:\Tools\sysmon-modular\0_custom_configuration\rrf_exclusion.txt `
        | Out-File rrf-sysmon.xml

Po generavimo galima palyginti konfigūracijų failus su ir be „Splunk“ objektų, kad įsitikintumėte, jog pakeitimai pritaikyti.

4. Pastabos ir rekomendacijos  
   Visada patikrinkite, ar pašalinamos išimtys atitinka jūsų aplinkos realijas.  
   Normaliu atveju, jei aplikacija nėra naudojama jūsų tinkle, ją verta pašalinti iš „exclude“ sąrašo.  
   Tokiu būdu, jei tokios aplikacijos procesas netikėtai atsirastų darbo vietoje, Sysmon jį užfiksuotų – suteikdamas vertingą informaciją SOC analitikams.
