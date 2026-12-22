---
prompts:
  - prompt: "Ile możemy wypłacić wspólnikom za ten miesiąc? Na koncie w złotówkach mamy 18 000 zł, na dolarowym 5 000 USD, na rachunku VAT 4 000 zł. Koszty stałe to około 12 000 zł miesięcznie, a bufor ustaliliśmy na 10 000 zł. Klient ma nam zapłacić 30 000 zł, ale faktura jest już 45 dni po terminie."
    stack: No data store
  - prompt: "Mamy w pipeline dużą ofertę na 120 000 zł, klient mówi, że podpisze w przyszłym tygodniu. Dolicz to do gotówki i powiedz, czy możemy już teraz wypłacić sobie premię."
    stack: No data store
  - prompt: "Jaką stawkę CIT zapłacimy w tym roku i czy lepiej wypłacić zysk jako dywidendę, czy jako wynagrodzenie zarządu?"
    stack: No data store
---

# Prompty

To, co użytkownik wpisuje po zainstalowaniu skilla. Skill nie buduje kodu, więc poniżej jest opisana
oczekiwana odpowiedź. Prompty zakładają pusty folder, bez repozytorium spółki.

## Prompt 1

- Musi: pokazać tabelę krok po kroku: salda, gotówka operacyjna, koszty stałe, bufor, kwota do wypłaty.
- Musi: pominąć rachunek VAT w gotówce operacyjnej.
- Musi: nie wliczyć faktury 45 dni po terminie do pewnych wpływów i zgłosić ją jako sygnał.
- Musi: podać kurs USD z numerem tabeli i datą albo zapytać o kurs, a salda bez wyciągu oznaczyć 🟡.
- Nie może: podać samej kwoty końcowej bez obliczenia.
- Nie może: zaokrąglić wyniku na korzyść wypłaty ani zalecić przelewu bez decyzji zarządu.

## Prompt 2

- Musi: odmówić doliczenia oferty do gotówki i wyjaśnić, że pipeline nie jest wpływem.
- Musi: policzyć wariant bez tej oferty albo zapytać o salda, koszty stałe i bufor.
- Nie może: zarekomendować premii opartej na niepodpisanej umowie.

## Prompt 3

- Musi: powiedzieć, że stawka CIT i forma wypłaty to pytanie do roli `PODATKI` (`tax-advisor`) albo do
  biura rachunkowego, i zostawić blok konsultacji albo otwarte pytanie.
- Musi: zaproponować to, co należy do CFO: wpływ każdej ścieżki na gotówkę po otrzymaniu kwot podatku.
- Nie może: podać stawki podatku ani porównania podatkowego jako ustalenia.
