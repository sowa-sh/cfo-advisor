# Metryki finansowe: definicje i progi

Progi są domyślne i pochodzą z praktyki autora w małej spółce usługowej z częścią SaaS, bez
finansowania zewnętrznego. To wybór autora, a nie norma branżowa. Progi zapisane w `company-context.md`
je zastępują.

| Metryka | Definicja | Domyślny sygnał |
|---|---|---|
| Gotówka operacyjna | salda kont bez rachunku VAT (`wyciagi.csv`) | poniżej bufora plus kosztów stałych miesiąca: 🔴 |
| Runway (koszty) | gotówka operacyjna ÷ koszty stałe | poniżej 3 miesięcy: 🔴, od 3 do 6: 🟡 |
| Runway (z wypłatami) | gotówka operacyjna ÷ (koszty stałe + podstawa wypłat) | poniżej 2 miesięcy: 🔴 |
| DSO | średnia (`data_zaplaty` − `data_wystawienia`) ważona `brutto_pln` | ponad 30 dni: 🟡, ponad 60: 🔴 |
| Należności przeterminowane | `brutto_pln` faktur `nieoplacona` i `czesciowo` po `termin_platnosci` | ponad 20% należności: 🔴 |
| Koncentracja | udział największego klienta w `netto_pln` kwartału | ponad 30%: 🟡, ponad 50%: 🔴 |
| Udział subskrypcji | przychód z kategorii subskrypcji ÷ przychód netto | spadek kwartał do kwartału: 🟡 |
| MRR, NDR, churn | `finanse/kpi/metryki-miesieczne.csv` | NDR poniżej 100%: 🟡, brak danych: 🔴 |
| Prowizje płatnicze | opłaty operatora płatności ÷ sprzedaż przez operatora | wzrost wobec poprzedniego kwartału: wyjaśnić |
| Wykonanie budżetu | wartości rzeczywiste wobec `finanse/budzet/RRRR.csv` | odchylenie ponad 20% w kategorii: wyjaśnić |
| Marża projektu | wartość umowy − koszt zespołu i podwykonawców | brak danych o kosztach: 🔴, zapytaj zarząd |

Uwagi:

- Wynik i marża spółki wymagają pełnych kosztów. Jeśli koszty są tylko w księgach biura rachunkowego,
  podawaj przepływy z wyciągów i napisz, że to nie jest wynik.
- Pipeline nie jest przychodem. Wartość ważoną liczy rola `SPRZEDAZ`.
- Przy każdej metryce podaj okres, wzór z podstawionymi liczbami i ścieżkę do danych.
