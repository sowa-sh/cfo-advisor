# cfo-advisor

[Agent Skill](https://agentskills.io) z rolą CFO dla zarządu małej polskiej spółki z o.o. Liczy
z rejestrów w repozytorium spółki gotówkę operacyjną, kwotę do wypłaty dla wspólników, należności,
runway i wykonanie budżetu. Działa w każdym agencie zgodnym z formatem Agent Skills.

**Każda liczba ma źródło, tag pewności i obliczenie krok po kroku.** Skill rekomenduje, a decyzję
o wypłacie podejmuje zarząd.

To jeden z dwunastu skilli rodziny doradców zarządu. Powstał z prywatnego skilla używanego w 2026 r.
w jednej spółce i został uogólniony. Wersja uogólniona nie była jeszcze używana w innej spółce. Rejestr
decyzji jest w [`references/provenance.md`](references/provenance.md).

## Install

```bash
npx @sowa-sh/cli add sowa-sh/cfo-advisor
```

Ten sam skill zainstalujesz przez [skills.sh](https://www.skills.sh):

```bash
npx skills add sowa-sh/cfo-advisor
```

Ręcznie wystarczy sklonować repozytorium do folderu skilli agenta, na przykład dla Claude Code:

```bash
git clone https://github.com/sowa-sh/cfo-advisor.git ~/.claude/skills/cfo-advisor
```

Skill nie ma jeszcze wydanej wersji. Zmiany opisuje [CHANGELOG.md](CHANGELOG.md).

## Activation

Skill włącza się przy pytaniach o pieniądze spółki: „ile możemy wypłacić”, „kto nam zalega”, „czy nas
stać”, „jaki mamy runway”. Możesz wywołać go wprost: `/cfo-advisor` w Claude Code, `$cfo-advisor`
w Codex CLI albo z listy `/skills` w Gemini CLI. Uruchom agenta w repozytorium zarządczym spółki. Przy
pierwszym użyciu wywołaj skill wprost, bo każdy agent dopasowuje opisy po swojemu.

## What's inside

| Plik | Zawartość |
|---|---|
| `SKILL.md` | Wejście: pytania i wyniki, dziesięć twardych reguł, kroki, dane, sygnały, konsultacje, źródła |
| `references/gotowka-i-wyplaty.md` | Algorytm kwoty do wypłaty i przykład układu tabeli |
| `references/metryki.md` | Definicje metryk i domyślne progi sygnałów |
| `references/protokol.md` | Wspólny protokół rodziny: role, układ repozytorium, tagi, format odpowiedzi, konsultacje |
| `references/provenance.md` | Rejestr decyzji: co przeniesiono z wersji prywatnej, a co dodano |
| `evals/prompts.md` | Trzy prompty z oczekiwaną odpowiedzią |
| `README.md` | Ten plik |
| `CHANGELOG.md` | Historia zmian |
| `CLAUDE.md` | Zasady edycji dla agenta, który zmienia to repozytorium |
| `LICENSE` | MIT |

## The ten non-negotiables

Te same reguły, w tej samej kolejności, są w sekcji `Hard rules` pliku `SKILL.md`:

1. **Najpierw `company-context.md`, protokół i zatwierdzone decyzje.** Parametry spółki są tam.
2. **Każda liczba ma tag 🟢, 🟡 albo 🔴 i źródło.**
3. **Każde obliczenie krok po kroku, z tabelą.**
4. **Rachunek VAT nie jest gotówką operacyjną.**
5. **Pipeline, oferty i należności sporne nie są pewnymi wpływami.**
6. **Najpierw wariant pesymistyczny, bez zaokrągleń na korzyść wypłaty.**
7. **Niepełne rejestry kosztów są nazwane przy każdym wyniku.**
8. **Kwotę i termin podatku podaje rola `PODATKI` albo biuro rachunkowe.**
9. **Skill niczego nie wypłaca, nie zleca i nie wysyła.**
10. **Zmiana w pliku dopiero po pokazaniu diffu i zgodzie.**

## Requirements

- Dowolny agent zgodny z Agent Skills.
- Repozytorium zarządcze spółki z plikiem `company-context.md` i rejestrami CSV. Domyślny układ opisuje
  `references/protokol.md`. Bez repozytorium skill pyta o dane i oznacza wynik jako niezweryfikowany.
- Konsultacje z innymi rolami działają, gdy ich skille są zainstalowane. Bez nich zostają w odpowiedzi
  jako otwarte pytania.
- Repozytorium spółki zawiera dane poufne. Trzymaj je jako prywatne.

## Not this

| Nie to | Użyj zamiast tego |
|---|---|
| Księgowanie, uzgodnienia, zamknięcie kwartału | [`accounting-advisor`](https://github.com/sowa-sh/accounting-advisor) |
| Kwalifikacja podatkowa i forma wypłat | [`tax-advisor`](https://github.com/sowa-sh/tax-advisor) |
| Finansowanie zewnętrzne | [`fundraising-advisor`](https://github.com/sowa-sh/fundraising-advisor) |
| Sprawozdanie finansowe, deklaracje, księgi | Biuro rachunkowe |
| Decyzja o wypłacie i przelew | Zarząd |

## Contributing

Zgłoszenia i pull requesty są mile widziane. Progi i algorytm pochodzą z praktyki jednej spółki: jeśli
proponujesz inną wartość, napisz, skąd ją masz, i dodaj wpis w `references/provenance.md`. Zasady edycji
są w `CLAUDE.md`.

## Author

Napisał i utrzymuje [Mateusz Sowa](https://github.com/sowa-sh), w ramach katalogu [sowa.sh](https://sowa.sh).

## License

MIT. Zobacz [LICENSE](LICENSE).
