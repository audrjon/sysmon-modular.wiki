# Įvykių surinkimas naudojant Elastic Agent Security Onion platformoje

**Elastic Agent** – tai vieningas agentas, naudojamas **Elastic Stack** ekosistemoje (Elasticsearch, Kibana, Logstash/Beats), skirtas:

- sisteminių logų ir metrikų surinkimui;  
- duomenų siuntimui į Elastic SIEM (pvz., **Security Onion**, **Elasticsearch**);  
- papildomai – apsaugai, kai naudojamas su **Elastic Defend** integracija (reikalauja mokamos prenumeratos).

Jis pakeičia senesnius „beats“ agentus – **Winlogbeat**, **Filebeat**, **Metricbeat** ir kt., sujungdamas juos į vieną tvarkomą komponentą.

---

## Fleet (valdymo modulio) paskirtis

Pagrindinis **Elastic Agent** valdymas vyksta per **Fleet** (Kibana modulį), kuris leidžia:

- centralizuotai konfigūruoti agentus;
- stebėti jų būklę;
- nustatyti, kokius įvykius rinkti;
- priskirti politiką (*policy*) pagal paskirtį.

---

## Elastic Agent Security Onion (SO) kontekste

**Security Onion (SO)** sistemoje **Elastic Agent** gali būti parsisiųstas iš **SO konsolės → Downloads** skilties.  
Šiame lange pateiktas agentas jau yra **iš anksto sukonfigūruotas** siųsti įvykius į jūsų SO infrastruktūrą.

### Svarbu:

- Tinkle esančiose ugniasienėse būtina numatyti reikalingas išimtis agento ir Fleet komunikacijai.  
- „Download“ skiltyje pateikti agento diegimo failai **nėra pasirašyti**, nes jie adaptuoti būtent jūsų SO diegimui.  
- Diegimo metu **Windows** informuos, kad failas gaunamas iš nežinomo tiekėjo – tai normalu.

---

## Fleet paskirtis SO aplinkoje

**Fleet** suteikia SOC / IT saugumo komandai galimybę:

- diegti ir valdyti **Elastic Agent** daugelio sistemų mastu;  
- priskirti **politiką (policy)** – nurodyti, kokius duomenis rinkti (pvz., Windows logai, Sysmon, tinklo įvykiai);  
- automatiškai atnaujinti konfigūracijas be rankinio redagavimo;  
- stebėti agentų būklę – aktyvūs, offline, su klaidomis;  
- integruoti naujus duomenų šaltinius (integrations) kelių paspaudimų principu.

> SO atveju sistema turi numatytą politiką agentams, kuri dažniausiai tinka tipinėms aplinkoms.  
> Tačiau mūsų scenarijuje, kai įvykiai siunčiami į **Windows Event Collector (WEC)**, šią politiką reikia **modifikuoti**.

---

## Darbas su Fleet konsolės politika

**Fleet konsolę** galima pasiekti SO konsolėje, pasirinkus *Fleet* meniu punktą.  
SO jus nukreips į **Kibana UI → Fleet** posistemę.

Pagal nutylėjimą agentams priskiriama politika:

- `endpoints-initial` (1)

Kadangi mūsų scenarijus skiriasi, susikuriame savo politiką klonuodami ją:

- `endpoints-initial-log-subscription` (2)

Klonavimas atliekamas per **Action → Clone**, po to pritaikomi reikiami pakeitimai.

### Politikoje paliekamos dvi integracijos:

- **System-endpoints-lab**  
- **Windows-endpoints-labs**

---

## System-endpoints-lab

Leidžia agentui rinkti šiuos **Windows įvykių žurnalus**:

- Application  
- Security  
- System  

---

## Windows-endpoints-labs

Leidžia pasirinkti, kuriuos **Windows kanalus** skaityti ir taikyti filtrus.

Mūsų atveju būtina pažymėti:

- **Forwarded (1)** – kad agentas rinktų įvykius iš *ForwardedEvents* žurnalo,  
  kuriame **WEC** kaupia visų įrenginių logus.

---

## SO ugniasienės nustatymai

Kad **Security Onion** galėtų priimti **Elastic Agent** siunčiamus įvykius iš WEC serverio:

1. Atsidarykite SO ugniasienės nustatymus.  
2. Įtraukite leidžiamą ryšį (*allow rule*) iš WEC serverio IP adreso.  
3. Jei reikia – galite nurodyti visą įmonės IP bloką (CIDR formatu).

### Pavyzdys:

Leidžiamas srautas iš `10.0.40.203/32` (WEC IP) į SO prievadus, naudojamus Fleet / Agent komunikacijai.  
Priklausomai nuo poreikio, galima nurodyti ir visą įmonės IP adresų bloką.

---

## Elastic Agent diegimas

1. Atsisiųskite agentą iš **SO → Downloads** srities.  
   Rekomenduojama rinktis **.exe** versiją Windows sistemoms.

2. Paleiskite diegimą su administratoriaus teisėmis.  
   Windows pateiks įspėjimą apie „Unknown Publisher“ – spauskite **Yes** ir tęskite.

3. Po diegimo šalia diegimo failo bus sugeneruotas **log failas**, kuriame rasite:
   - komunikacijos informaciją su **SO Master (Fleet Server)**;  
   - naudojamus prievadus ir vardus.

### Būtina patikrinti:

- ar prievadai yra pasiekiami (ugniasienė leidžia);  
- ar DNS vardai tinkamai išrišami;  
- ar SO infrastruktūra dokumentuota pagal **SO techninę dokumentaciją**.

> Jei diegimas nepavyko – peržiūrėkite log failą, ištaisykite nurodytas klaidas ir paleiskite iš naujo.

---

## Patikrinimas Kibana (SO SIEM) aplinkoje

Po sėkmingo diegimo:

- patikrinkite, ar įvykiai matosi **Security Onion SIEM / Kibana UI**;  
- prisiminkite, kad įvykiai surenkami **tik iš Forwarded Events** žurnalo (t. y. iš WEC);  
- todėl **vizualizacijas reikės adaptuoti**, kad rodytų teisingus laukus.

---

## Naudingi Kibana laukai

| Laukas | Reikšmė |
|--------|----------|
| **host.name** | Įvykių siuntėjas (originalus Windows įrenginys) |
| **event.provider** | Windows kanalas, iš kurio gautas įvykis |
| **event.dataset** | Parodo, iš kurio WEC žurnalo gauta informacija |

---
