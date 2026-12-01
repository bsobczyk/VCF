# 2V0-17.25 VCP-VCF 9.0 Administrator — Exam Simulator

Interaktywna aplikacja webowa symulująca egzamin certyfikacyjny **VMware Certified Professional – VMware Cloud Foundation 9.0 Administrator (2V0-17.25)** z domyślnym testem **50 pytań** oraz pełną bazą **200 pytań** (EN + wyjaśnienia PL).

## Funkcje

- **Domyślny egzamin próbny: 50 pytań** losowanych proporcjonalnie ze wszystkich 9 testowanych obszarów oficjalnego blueprintu Broadcom 2V0-17.25 (Section 2 oraz Section 4).
- Możliwość wyboru liczby pytań: `20`, `50` (domyślny), `60` (pełny format egzaminu) lub `200` (cała baza) oraz filtrowania po wybranych działach.
- **Tryb Egzaminacyjny** (odliczający stoper + wyniki po zakończeniu) oraz **Tryb Nauki** (natychmiastowe sprawdzanie odpowiedzi i wyjaśnienie po polsku).
- Tasowanie kolejności odpowiedzi A–E, flagowanie pytań do powtórki (`F`), nawigator pytań, skróty klawiszowe (`A–E` / `1–5`, `←`/`→`), autozapis w `localStorage` i historia prób.
- Raport po egzaminie z wynikiem skalowanym **100–500** (próg 300), rozkładem wyników na 9 obszarów blueprintu oraz trybem **„Powtórz tylko błędne pytania”**.
- **Import CSV** z Google Sheets (`Baza_Pytan`), dzięki czemu można łatwo rozbudowywać bazę pytań.

## Uruchomienie

- **Lokalnie:** otwórz `index.html` w dowolnej przeglądarce.
- **Online (GitHub Pages):** w ustawieniach repozytorium (`Settings -> Pages`) wybierz `Deploy from a branch`, gałąź `main` i katalog `/ (root)`.
