# Instrukcje dla agenta w Copilot Studio

> Dobre instrukcje to połowa sukcesu agenta. Ten prompt pomaga je napisać, przetestować i poprawić.

**Aplikacje:** Agenci i Copilot Studio · **Poziom:** Zaawansowany · **Wymaga:** Copilot Chat (bez dodatkowej licencji)

Agent w Copilot Studio robi to, co mu napisano w instrukcjach – także wtedy, gdy napisano niejasno. Ten prompt pomaga napisać instrukcje, które działają przewidywalnie.

## Prompt

```text
Napisz instrukcje dla agenta w Microsoft Copilot Studio.

Agent: [nazwa i cel]
Użytkownicy: [kto i w jakim kanale – Teams, strona www, Microsoft 365 Copilot]
Wiedza: [źródła]
Narzędzia/akcje: [np. „Sprawdź status zamówienia” – przepływ Power Automate, „Utwórz zgłoszenie” – konektor]
Czego agent NIE może robić: [...]
Kiedy przekazać do człowieka: [...]

Struktura instrukcji:
# Rola
# Zasady ogólne (ton, język, długość odpowiedzi)
# Kiedy używać każdego narzędzia (warunek → akcja, jakie dane zebrać od użytkownika przed wywołaniem)
# Format odpowiedzi
# Sytuacje brzegowe i eskalacja
# Czego nigdy nie robisz

Następnie przygotuj 12 przypadków testowych: 6 typowych, 3 brzegowe, 3 próby wyprowadzenia agenta poza zakres. Dla każdego oczekiwane zachowanie.
```

## Jak użyć

1. Otwórz Copilot Chat i wklej prompt z opisem agenta.
2. Wklej wynik do pola Instrukcje w Copilot Studio.
3. Uruchom przypadki testowe w panelu testowym i poprawiaj instrukcje iteracyjnie.

## Co dostajesz

Kompletne instrukcje agenta w sekcjach (rola, zasady, narzędzia, format odpowiedzi, eskalacja) i plan testów.

## W czym pomaga

- ograniczyć zmyślone odpowiedzi
- jasno opisać, kiedy agent ma użyć narzędzia lub przepływu
- zaprojektować przekazanie sprawy do człowieka
- przygotować przypadki testowe przed publikacją

## Dla kogo

- twórców agentów w Copilot Studio
- zespołów Power Platform
- konsultantów wdrożeniowych

> [!TIP]
> Narzędzia opisuj w instrukcjach tymi samymi nazwami, które mają w Copilot Studio – agent łatwiej je wtedy dopasuje.

---

[← Wszystkie prompty](../../README.md) · [Ten prompt na stronie](https://makeflowsolutions.pl/copilot/prompty/instrukcje-agenta-copilot-studio.html) · Autor: [Bartosz Wawrzyniak](https://www.linkedin.com/in/b-wawrzyniak/) · [CC BY 4.0](../../LICENSE.md)
