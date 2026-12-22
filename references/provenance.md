# Provenance

Rejestr dla osoby, która edytuje ten skill. Skill powstał z prywatnego skilla, którego autor używał
w 2026 r. w repozytorium zarządczym jednej małej polskiej spółki z o.o. Dnia 2026-12-22 został uogólniony:
usunięto nazwę spółki, osoby, klientów, banki, numery rachunków i kwoty, a wartości zastąpiono
odwołaniami do `company-context.md`. Wersja uogólniona nie była jeszcze używana w innej spółce. Rejestr
ma 8 wpisów.

## Kept deliberately

Zasady przeniesione z wersji prywatnej bez zmiany sensu.

1. **Gotówka operacyjna bez rachunku VAT.** Praktyka autora: środki z rachunku VAT nie pokrywają
   kosztów ani wypłat.
2. **Pipeline i należności sporne poza pewnymi wpływami.** Praktyka autora.
3. **Wariant pesymistyczny pierwszy, bez zaokrągleń na korzyść wypłaty.** Wybór autora.
4. **Zastrzeżenie o niepełnych kosztach.** W spółce autora koszty księgowało biuro rachunkowe poza
   repozytorium, więc wynik z rejestrów nie był wynikiem spółki.
5. **Progi metryk i sygnałów.** Wybór autora dla jednej spółki. Nie mają źródła zewnętrznego i skill
   tak je opisuje.

## Added

Dodane przy uogólnieniu 2026-12-22 i jeszcze niesprawdzone w użyciu.

6. **Parametry tylko z `company-context.md`.** Wersja prywatna miała wpisane kwoty bufora i kosztów
   stałych. Wersja publiczna każe o nie zapytać, gdy pliku nie ma.
7. **Narzędzia repozytorium jako opcja.** Wersja prywatna wywoływała skrypty spółki. Wersja publiczna
   używa skryptu walidacji, jeśli repozytorium go ma, a bez niego czyta pliki bezpośrednio.
8. **Sekcje `When to use`, `When NOT to use`, `Hard rules`, `Sources` i opis tego, co skill czyta
   i zapisuje.** Wymóg standardu sowa.sh. Reguły przepisano do postaci pogrubionego zdania z powodem.

## Fixed

Nic. Przykład liczbowy z wersji prywatnej zastąpiono zmyślonym, bo zawierał dane spółki.
