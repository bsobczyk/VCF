# 2V0-17.25 VCP-VCF 9.0 Administrator — Exam Simulator & Question Bank

Interaktywna aplikacja webowa oraz ustrukturyzowana baza **200 pytań egzaminacyjnych (`Q001`–`Q200`)** do nauki i symulacji egzaminu certyfikacyjnego **VMware Certified Professional – VMware Cloud Foundation 9.0 Administrator (2V0-17.25)**.

## Funkcje aplikacji

- **Domyślny egzamin próbny: 50 pytań** losowanych proporcjonalnie ze wszystkich 9 testowanych obszarów oficjalnego blueprintu Broadcom 2V0-17.25 (`Section 2` oraz `Section 4`).
- Możliwość wyboru liczby pytań: `20` (szybki test), `50` (domyślny), `60` (pełny format egzaminu 2V0-17.25) lub `200` (cała baza) oraz filtrowania po wybranych działach.
- **Tryb Egzaminacyjny** (odliczający stoper + ukryty klucz do zakończenia, jak na Pearson VUE) oraz **Tryb Nauki** (natychmiastowe sprawdzanie odpowiedzi z wyjaśnieniem po polsku).
- Tasowanie kolejności opcji A–E przy każdej próbie, flagowanie pytań do powtórki (`F`), nawigator pytań z filtrami, skróty klawiszowe (`A–E` / `1–5`, `←`/`→`), autozapis sesji w `localStorage` oraz historia podejść.
- Raport końcowy z wynikiem procentowym i skalowanym **100–500** (próg zaliczenia 300), rozkładem wyników na 9 obszarów blueprintu, wydrukiem/zapisem do PDF oraz trybem **„Powtórz tylko błędne pytania”**.
- **Import CSV z Google Sheets (`Baza_Pytan`)** — pozwala łatwo dodawać lub edytować własne pytania.

## Uruchomienie

- **Lokalnie:** otwórz `index.html` bezpośrednio w dowolnej przeglądarce (Chrome / Edge / Firefox) — aplikacja nie wymaga backendu ani procesu budowania.
- **Online (GitHub Pages):** w ustawieniach repozytorium (`Settings -> Pages`) wybierz `Deploy from a branch`, gałąź `main` i katalog `/ (root)`. Aplikacja będzie dostępna pod adresem `https://bsobczyk.github.io/VCF/`.

---

## Pochodzenie pytań i metodologia opracowania

### Skąd pochodzą pytania?
Baza **200 pytań (`Q001`–`Q200`)** jest **autorskim, edukacyjnym zbiorem pytań treningowych** wygenerowanym i zweryfikowanym specjalnie pod kątem wymagań egzaminu **Broadcom 2V0-17.25 (VMware Cloud Foundation 9.0 Administrator)** na podstawie publicznie dostępnych źródeł technicznych:

1. **Oficjalny przewodnik egzaminacyjny Broadcom (2V0-17.25 Exam Guide / Blueprint)** — struktura bazy została w 100% odwzorowana na wszystkich 9 aktywnych, testowanych obszarach blueprintu:
   - *Section 2 – VMware Cloud Foundation (VCF) Fundamentals*: `2.1` Modern Private Cloud Vision, `2.2` VMware Compute Fundamentals, `2.3` VMware Storage Fundamentals, `2.4` VMware Network Fundamentals, `2.5` VMware vSphere Kubernetes Service (VKS).
   - *Section 4 – Deploy, Configure, and Operate VMware Cloud Foundation (VCF)*: `4.1` VCF: Deploy and Configure, `4.2` VCF: Manage, `4.3` VCF: Operations, `4.4` VCF: Consume and Automate.
   - *(Sekcje 1, 3 i 5 oficjalnego blueprintu Broadcom dla 2V0-17.25 nie zawierają testowanych celów egzaminacyjnych.)*
2. **Oficjalna dokumentacja techniczna Broadcom / VMware VCF 9.0 (TechDocs)** — zagadnienia i scenariusze zostały oparte o aktualną architekturę **VCF 9.0** (a nie przestarzałe nazewnictwo VCF 5.x / Aria), m.in.:
   - *VCF Installer* (zastępujący Cloud Builder), *VCF Fleet* i *VCF Operations Fleet Management*,
   - *VCF Identity Broker* (tryb *Embedded* oraz 3-węzłowy *Appliance / Instance HA*) i *VCF Single Sign-On*,
   - *VCF Offline Depot*, *VCF Download Tool*, *Broadcom Download Token* oraz *VCF 9.0 Offline Licensing*,
   - *vSAN ESA* (Adaptive RAID-5 `2+1`/`4+1`, single-tier NVMe pool, native snapshots, vSAN Max),
   - *NSX VPC* (`Public`, `Private`, `Isolated`), *Transit Gateway*, *Converged VDS*, *NSX DFW* i *NSX Traceflow*,
   - *vSphere Supervisor*, *vSphere Kubernetes Service (VKS)*, `builtin-generic` *ClusterClass*, *Local Consumption Interface (LCI)*, `kubectl vsphere` i *VCF CLI* (`vcf context`),
   - *Memory Tiering over NVMe*, *vSphere Live Patching* oraz *vSphere Configuration Profiles*,
   - *VCF Operations* (HA/CA, Cloud Proxy, Collector Groups, Troubleshooting Workbench, What-If, Compliance, Logs, Networks) oraz *VCF Automation 9.0* (*All Apps* vs *VM Apps* Organizations, Regions, Provider Gateways, IP Blocks, Governance Policies, ABX/vRO Extensibility).
3. **Publicznie dostępne materiały edukacyjne i przykładowe wzorce pytań egzaminacyjnych** — posłużyły jako wzorzec stylu (pytania scenariuszowe, format jednokrotnego i wielokrotnego wyboru `Choose two.` / `Choose three.`, pytania w języku angielskim zgodnym z oficjalnym językiem egzaminu + merytoryczne wyjaśnienia po polsku).

> **Ważna informacja (Zgodność z zasadami certyfikacji):**
> Ta baza **nie zawiera wyciekniętych pytań z rzeczywistych egzaminów (braindumps)** ani materiałów chronionych umową NDA Broadcom. Jest niezależnym zbiorem treningowym stworzonym wyłącznie do rzetelnej nauki i weryfikacji wiedzy z architektury VCF 9.0.

### Proces przygotowania i walidacji
- Każde pytanie posiada unikalne `ID` (`Q001`–`Q200`), przypisanie do sekcji i obszaru blueprintu, poziom trudności, typ (`Single Choice` / `Multi Select (2)` / `Multi Select (3)`), 4 lub 5 opcji odpowiedzi, klucz odpowiedzi oraz polskie wyjaśnienie.
- Opcje odpowiedzi `A–E` są deterministycznie tasowane skryptem budującym, aby uniknąć przewagi konkretnej litery w kluczu.
- Baza jest utrzymywana równolegle w Google Sheets (do wygodnej edycji i eksportu CSV) oraz jako statyczny plik `questions.js` w tym repozytorium.

---

## Struktura bazy 200 pytań wg blueprintu 2V0-17.25

| Sekcja | Obszar egzaminacyjny (Objective) | Liczba pytań | Udział % | Single Choice | Multi Select |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Section 2 – VCF Fundamentals | `2.1 Modern Private Cloud Vision` | 12 | 6,0% | 8 | 4 |
| Section 2 – VCF Fundamentals | `2.2 VMware Compute Fundamentals` | 20 | 10,0% | 16 | 4 |
| Section 2 – VCF Fundamentals | `2.3 VMware Storage Fundamentals` | 20 | 10,0% | 17 | 3 |
| Section 2 – VCF Fundamentals | `2.4 VMware Network Fundamentals` | 18 | 9,0% | 15 | 3 |
| Section 2 – VCF Fundamentals | `2.5 vSphere Kubernetes Service (VKS)` | 18 | 9,0% | 15 | 3 |
| Section 4 – Deploy, Configure, and Operate | `4.1 VCF: Deploy and Configure` | 30 | 15,0% | 22 | 8 |
| Section 4 – Deploy, Configure, and Operate | `4.2 VCF: Manage` | 30 | 15,0% | 25 | 5 |
| Section 4 – Deploy, Configure, and Operate | `4.3 VCF: Operations` | 26 | 13,0% | 22 | 4 |
| Section 4 – Deploy, Configure, and Operate | `4.4 VCF: Consume and Automate` | 26 | 13,0% | 21 | 5 |
| **RAZEM** | **Wszystkie 9 testowanych obszarów** | **200** | **100,0%** | **161 (80,5%)** | **39 (19,5%)** |

- **Rozkład poziomów trudności:** Podstawowy: `36` (`18,0%`) • Średni: `143` (`71,5%`) • Zaawansowany: `21` (`10,5%`).
- **Rozkład poprawnych liter (Single Choice, 161 pytań):** `A`: 42 • `B`: 33 • `C`: 51 • `D`: 35.
- **Pytania wielokrotnego wyboru (39 pytań):** `36` z 2 poprawnymi odpowiedziami + `3` z 3 poprawnymi odpowiedziami.

---

## Raport z audytu jakości bazy pytań — 2V0-17.25 (VCF 9.0 Administrator)

**Wersja audytu:** v2 (po wdrożeniu **Pakietu 1** poprawek krytycznych — commit `7b1c213`)  
**Audytowany zakres:** wszystkie `200` pytań (`Q001`–`Q200`)  
**Metoda audytu:** automatyczna walidacja strukturalna i psychometryczna (`audit_questions.py`) + weryfikacja techniczna kluczowych faktów VCF 9.0 w dokumentacji Broadcom (VCF Identity Broker, kolejność aktualizacji LCM, minimalne liczby hostów, vSAN ESA Adaptive RAID-5, Converged VDS, NSX VPC, VKS ClusterClass, Memory Tiering over NVMe, vSphere Live Patching, HA Isolation Response).

### 1. Tabela ocen (Scorecard)

| Obszar audytu | Wynik aktualny | Ocena | Status / komentarz |
| :--- | :---: | :---: | :--- |
| **Integralność strukturalna** | **200 / 200 (100%)** | Celująca | `0` błędów ID, `0` zduplikowanych opcji, `0` rozbieżności między typem, kluczem i dopiskiem `(Choose two/three.)`. |
| **Poprawność merytoryczna (VCF 9.0)** | **200 / 200 (100%)** | Celująca | `0` błędów krytycznych i `0` otwartych niejasności technicznych po wdrożeniu Pakietu 1 (`7` poprawek). |
| **Unikalność pytań (brak duplikatów)** | **200 / 200 (100%)** | Celująca | `0` duplikatów wśród `19 900` par pytań (tylko 2 pokrewne pary testujące odrębne aspekty: `Q094`/`Q197` Jaccard `0.50` oraz `Q049`/`Q156` Jaccard `0.47`). |
| **Pokrycie oficjalnego blueprintu** | **9 / 9 obszarów** | Celująca | Równomierne pokrycie Sekcji 2 (`44%`) oraz Sekcji 4 (`56%`). |
| **Wyrównanie długości opcji (Length Bias)** | **73 / 200 (36,5%)** | Do poprawy *(Pakiet 2)* | W `76` pytaniach poprawna opcja jest ≥ `2,2×` dłuższa niż dystraktory (`51` umiarkowanych `1,7–2,2×`), a `72` mają nawiasy `(...)` tylko w poprawnej opcji. |
| **Realizm dystraktorów** | **173 / 200 (86,5%)** | Dobra *(Pakiet 2)* | `27` pytań zawiera zbyt oczywiste dystraktory ułatwiające eliminację bez znajomości VCF. |

### 2. Zastosowane poprawki merytoryczne (Pakiet 1 — WDROŻONY)

Wszystkie problemy merytoryczne wykryte podczas pierwszego audytu zostały naprawione i zweryfikowane w Google Sheets, `questions.js` oraz na GitHubie:

1. **`Q156` (Błąd krytyczny — NAPRAWIONY):** Skorygowano minimalną liczbę hostów ESX dla nowego VI Workload Domain z NFS v3 lub VMFS on FC z `3 hosts` na **`2 hosts`** (zgodnie z VCF 9.0; 3 hosty obowiązują dla vSAN, a 4 dla produkcyjnego HA Management Domain) oraz wyeliminowano efekt długości opcji (`11,85×` -> `1,00×`).
2. **`Q151` (Nieaktualna zasada — NAPRAWIONA):** Zaktualizowano pytanie dot. NSX Edge VM TEP i ESX Host TEP do architektury **VCF 9.0 / Converged VDS** (na VDS mogą one współdzielić VLAN, choć osobny rutowany VLAN pozostaje częstym wzorcem projektowym dla separacji L2).
3. **`Q049` (Doprecyzowano):** Wskazano wprost **produkcyjny High Availability (HA)** Management Domain z vSAN (`4 hosts`), dodając w wyjaśnieniu informację o trybie *Simple* (3 hosty vSAN / 2 hosty NFS lub FC).
4. **`Q030` (Doprecyzowano):** Określono standardowy bezstanowy (*stateless*) tryb Active-Active Tier-0 (z wyjaśnieniem dotyczącym nowszego trybu *Stateful Active-Active*).
5. **`Q111` (Poprawiono wyjaśnienie):** Doprecyzowano scenariusz zewnętrznego storage VMFS/NFS i jednoznacznie wskazano, że dla **vSAN** zalecaną polityką HA Isolation Response jest **`Power off and restart VMs`**.
6. **`Q073` (Doprecyzowano):** Zastąpiono nieprecyzyjne „backups/snapshots” wspieranymi kopiami **file-based SFTP backups** komponentów zarządzających VCF.
7. **`Q136` (Uzupełniono):** Doprecyzowano rolę `kubectl vsphere login` (vSphere Plugin for kubectl) oraz dodano informację o zunifikowanym **VCF CLI (`vcf context login` / `vcf context use`)**.

### 3. Otwarte rekomendacje psychometryczne (Opcjonalny Pakiet 2 — podniesienie poziomu trudności)

Pod względem **merytorycznym** baza jest obecnie w pełni poprawna i gotowa do nauki. Aby jeszcze bardziej zbliżyć poziom trudności do rzeczywistego egzaminu Pearson VUE, można dodatkowo zrealizować opcjonalny **Pakiet 2**:

- **Redukcja efektu długości (*Length Bias*) w `76` pytaniach (i nawiasów w `72` pytaniach):** przeniesienie nawiasowych dopowiedzeń z opcji odpowiedzi do pola `Wyjaśnienie (PL)` oraz wyrównanie długości dystraktorów. Najbardziej widoczne przypadki: `Q028` (`7,20×`), `Q081` (`4,73×`), `Q099` (`4,61×`), `Q136` (`4,50×`), `Q098` (`4,43×`), `Q180` (`4,11×`), `Q068` (`4,00×`), `Q118` (`4,00×`), `Q178` (`3,94×`), `Q008` (`3,88×`).
- **Wzmocnienie dystraktorów w `27` pytaniach:** zastąpienie zbyt oczywistych opcji (np. *Token Ring* w `Q039`, *virtual floppy drive* w `Q170`, *browser screenshot* w `Q145`, *email inbox* w `Q152`, *building badge logs* w `Q179`, *public GitHub* w `Q066`, *RS-232 serial console* w `Q190`) wiarygodnymi, pokrewnymi mechanizmami VMware/VCF. Pełna lista ID: `Q031`, `Q039`, `Q046`, `Q051`, `Q066`, `Q067`, `Q071`, `Q074`, `Q094`, `Q101`, `Q103`, `Q104`, `Q105`, `Q106`, `Q123`, `Q124`, `Q143`, `Q145`, `Q152`, `Q153`, `Q160`, `Q169`, `Q170`, `Q179`, `Q190`, `Q193`, `Q197`.
