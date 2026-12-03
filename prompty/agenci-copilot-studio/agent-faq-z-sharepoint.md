# Agent FAQ na bazie SharePoint

> Przygotuj witrynę SharePoint tak, żeby agent odpowiadał z niej trafnie – struktura, nazwy plików, metadane.

**Aplikacje:** Agenci i Copilot Studio, Teams · **Poziom:** Średniozaawansowany · **Wymaga:** Microsoft 365 Copilot

Większość problemów z agentami FAQ to nie wina AI, tylko bałagan w dokumentach. Ten prompt pomaga przygotować źródło wiedzy, zanim podłączysz je do agenta.

## Prompt

```text
Chcę zbudować agenta, który odpowiada na pytania pracowników na podstawie witryny SharePoint: [adres lub nazwa].

1. Przejrzyj dokumenty na tej witrynie i wskaż:
   - pliki prawdopodobnie nieaktualne (stare daty, „wersja robocza”, „kopia”),
   - dokumenty o podobnej treści, które mogą sobie przeczyć,
   - tematy, o które pracownicy pytają w mailach i czatach, a których brakuje w dokumentach.
2. Zaproponuj strukturę folderów i zasady nazywania plików.
3. Przygotuj wzór strony FAQ (pytanie – krótka odpowiedź – link do źródła – właściciel – data aktualizacji) i wypełnij go 10 najczęstszymi pytaniami.
4. Zaproponuj, kto i jak często powinien przeglądać treści.
```

## Jak użyć

1. Otwórz Copilot Chat (Praca) i wskaż witrynę lub folder.
2. Wklej prompt.
3. Zrealizuj porządki, a następnie podłącz witrynę jako wiedzę agenta (Agent Builder lub Copilot Studio).

## Co dostajesz

Plan porządków w bibliotece SharePoint, wzór strony FAQ i listę dokumentów do aktualizacji lub archiwizacji.

## W czym pomaga

- poprawić trafność odpowiedzi agenta
- usunąć sprzeczne i nieaktualne wersje dokumentów
- ustalić, kto odpowiada za aktualność wiedzy

## Dla kogo

- HR, IT, administracji – działów, do których spływają powtarzalne pytania
- właścicieli intranetu

> [!TIP]
> Krótkie strony SharePoint z pytaniem w tytule działają jako wiedza agenta lepiej niż jeden wielki PDF z regulaminem.

---

[← Wszystkie prompty](../../README.md) · [Ten prompt na stronie](https://makeflowsolutions.pl/copilot/prompty/agent-faq-z-sharepoint.html) · Autor: [Bartosz Wawrzyniak](https://www.linkedin.com/in/b-wawrzyniak/) · [CC BY 4.0](../../LICENSE.md)
