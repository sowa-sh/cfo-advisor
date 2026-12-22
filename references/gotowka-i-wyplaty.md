# Gotówka operacyjna i kwota do wypłaty

Wartości parametrów (bufor, koszty stałe, podstawa wypłat, budżety) bierz zawsze z `company-context.md`
i z zatwierdzonych decyzji. Liczby w przykładzie na końcu są zmyślone i pokazują tylko układ tabeli.

## Algorytm

1. **Salda kont.** Ostatnie `saldo_zamkniecia` z `wyciagi.csv` dla każdego konta
   z `spolka/konta-bankowe.csv`. Nowsze saldo podane przez użytkownika z aplikacji banku ma tag 🟡.
2. **Przeliczenie na PLN.** Salda walutowe przelicz po średnim kursie NBP (tabela A) z ostatniego dnia
   roboczego przed dniem wyliczenia. Podaj numer tabeli i datę. To wycena zarządcza, a nie podatkowa.
3. **Gotówka operacyjna.** Suma kont bieżących i oszczędnościowych w PLN. Bez rachunku VAT i bez
   środków o ograniczonej dyspozycji.
4. **Pewne wpływy.** Tylko faktury wystawione, niesporne, z terminem w danym miesiącu, od klienta, który
   dotąd płacił w terminie. Nie wliczaj pipeline, ofert, należności spornych ani faktur ponad 30 dni po
   terminie.
5. **Minus koszty stałe miesiąca** oraz znane płatności jednorazowe: podatki, składki, faktury zakupu
   z terminem w miesiącu.
6. **Minus zatwierdzone budżety jednorazowe**, na przykład kampania. Odejmij je w miesiącu
   zatwierdzenia.
7. **Minus bufor nienaruszalny.**
8. **Kwota do wypłaty** to wynik. Jeśli jest ujemny, kwota wynosi 0, a odpowiedź ma tag 🔴. Podział na
   wspólników według ustaleń z `company-context.md`.
9. **Reguły korygujące** stosuj tylko wtedy, gdy zarząd je zapisał. Przykład takiej reguły: brak nowego
   wpływu do 15. dnia miesiąca zmniejsza podstawę wypłat o połowę.

Forma wypłaty (wynagrodzenie członka zarządu, umowa, dywidenda, zaliczka na dywidendę) ma skutki
podatkowe i korporacyjne. Gdy pytanie dotyczy formy, dodaj `[KONSULTACJA → PODATKI]`
i `[KONSULTACJA → PRAWNIK]` oraz zaleć potwierdzenie w biurze rachunkowym.

## Przykład układu tabeli

Dane zmyślone: spółka z kontem w PLN, kontem w USD i rachunkiem VAT, bufor 10 000 zł.

| Pozycja | Kwota | Tag i źródło |
|---|---|---|
| Konto PLN | 18 000,00 zł | 🟢 `wyciagi.csv`, wiersz z 2026-09 |
| Konto USD 5 000,00 × kurs NBP | 18 250,00 zł | 🟡 kurs 3,6500, tabela A z dnia przed wyliczeniem |
| **Gotówka operacyjna** | **36 250,00 zł** | 🟡 |
| Rachunek VAT 4 000,00 zł | pominięty | |
| + pewne wpływy | 0,00 zł | brak faktur spełniających warunki |
| − koszty stałe miesiąca | −12 000,00 zł | 🟡 `company-context.md` |
| − budżet kampanii (jednorazowo) | −3 000,00 zł | 🟢 `decyzje/2026-10-01_kampania.md` |
| − bufor | −10 000,00 zł | 🟢 `company-context.md` |
| **Do wypłaty** | **11 250,00 zł** | 🟡 |

Wynik ma najsłabszy tag spośród składników: jeden składnik 🟡 daje wynik 🟡.
