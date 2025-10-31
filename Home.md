# Kas yra Sysmon

**Sysmon (System Monitor)** – tai „Microsoft Sysinternals“ įrankis, skirtas **Windows operacinės sistemos veiklos stebėjimui** ir **įvykių registravimui**.  
Jis veikia kaip **Windows paslauga** ir **kernel-level driver**, fiksuojantis detalią informaciją apie procesų kūrimą, tinklo sujungimus, failų modifikacijas, registrų pakeitimus ir kt.

Jis renka informaciją apie:
- procesų kūrimą ir uždarymą,
- tinklo jungtis,
- įkeltus modulius (*image loads*),
- failų kūrimą / pakeitimus,
- vardinius „pipes“ (*named pipes*),
- „driver“ įkėlimus, ir kt.

Sysmon generuoja įvykius (*events*) ir įrašo juos į **Windows Event Log** įvykių registravimo žurnalą, konkrečiai į:  
`Applications and Services Logs → Microsoft → Windows → Sysmon/Operational`

Šie įvykiai vėliau gali būti **renkami ir analizuojami** saugumo sprendimuose – pvz.:  
**SIEM** (Security Information and Event Management), **EDR** (Endpoint Detection and Response) ar logų analizės platformose (pvz., **Elastic**, **Splunk**, **Sentinel** ir pan.).

---

## Sysmon paskirtis ir nauda SOC veikloje

**SOC (Security Operations Center)** kasdien analizuoja įvairius įvykius, kad aptiktų ir ištirtų galimus kibernetinius incidentus.  
Sysmon suteikia žymiai detalesnį kontekstą apie sistemos veiklą nei standartiniai Windows logai, todėl yra vertingas įrankis:

- **Incidentų aptikimui** – leidžia identifikuoti įtartinus procesus, tinklo jungtis, ar sisteminius pakeitimus.  
- **Incidentų tyrimui (forensics)** – suteikia išsamų įvykių chronologinį vaizdą, leidžiantį atsekti, kaip įsilaužėlis pateko į sistemą ir ką vykdė.  
- **Grėsmių medžioklei (threat hunting)** – SOC analitikai gali proaktyviai ieškoti **MITRE ATT&CK** taktikoms būdingų elgsenų Sysmon įvykiuose.  
- **Aplinkos „visibility“ didinimui** – Sysmon leidžia stebėti net smulkias veiklas, kurios įprastai nebūtų matomos per standartinius įvykius.

---

## Kokius duomenis renka Sysmon

Sysmon generuoja įvairių tipų įvykius, priklausomai nuo konfigūracijos.  
**Pagrindiniai duomenų tipai:**

| Įvykio tipas | Aprašymas | Pavyzdys |
|---------------|------------|-----------|
| **Process Create (Event ID 1)** | Procesų paleidimas, tėvinio proceso informacija, komandinės eilutės parametrai, hash’ai | `cmd.exe` paleidžia `powershell.exe` |
| **File Creation Time Changed (Event ID 2)** | Failų laiko žymų keitimai (naudinga „timestomping“ aptikimui) | Įtartinas failo laiko atnaujinimas |
| **Network Connection (Event ID 3)** | TCP/UDP jungtys, šaltinio ir paskirties IP/prievadai | Išeinanti jungtis į neįprastą IP |
| **Image Load (Event ID 7)** | DLL ar kitų modulių įkėlimas į procesą | Įtartinas DLL „inject“ |
| **Registry Event (Event ID 12–14)** | Registrų raktų kūrimas, modifikacija ar ištrynimas | „Persistence“ bandymai |
| **File Creation (Event ID 11)** | Naujų failų kūrimas | Įtartinų skriptų ar įrankių atsiradimas |
| **WMI Event (Event ID 19–21)** | WMI užklausos ir prenumeratos | WMI „persistence“ aptikimas |

---

## Palyginimas su standartiniais Windows logais

| Kriterijus | Windows logai | Sysmon |
|-------------|----------------|--------|
| **Detalumas** | Ribotas – fiksuoja tik bazinius įvykius | Išsamus – įtraukia hash, command-line, parent/child procesus |
| **Saugumo vertė** | Dažnai nepakankami incidentų analizei | Teikia visą kontekstą ir ryšius tarp įvykių |
| **Tinklo jungtys** | Retai fiksuojamos | Fiksuojamos automatiškai (Event ID 3) |
| **Konfigūracija** | Mažai valdoma | Lanksti – galima filtruoti, įtraukti arba išskirti įvykius |
| **Naudojimas SOC aplinkoje** | Paprastai papildomas šaltinis | Pagrindinis endpoint stebėjimo šaltinis |

---

## Kodėl Sysmon yra naudingas

Sysmon suteikia **detalią ir patikimą telemetriją** apie tai, kas vyksta kompiuteryje — tai duomenys, kurių įprastas Windows log’as dažnai nefiksuoja.

**Pagrindiniai privalumai:**
- Matomas procesų kontekstas (parent procesas, komandinė eilutė, hash’ai, keliai).  
- Aptinkami atakų metodai: *code execution*, *persistence*, *lateral movement*, *process injection* ir kt.  
- Struktūruoti įrašai (lengvai apdorojami SIEM / EDR sistemose).  
- Visiškai konfigūruojamas – galima subalansuoti tarp triukšmo ir matomumo.  
- Naudingas kompiuterinei ekspertizei (*forensic*) – padeda atkurti įvykių seką incidento metu.

---

## Naudojimo sritys

Detection engineering, threat hunting, incident response, red/purple team testavimai.
