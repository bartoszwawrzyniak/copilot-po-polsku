# Porządki w danych przed raportem

> Duplikaty, literówki w nazwach, puste pola i złe formaty dat – znalezione i poprawione.

**Aplikacje:** Excel · **Poziom:** Średniozaawansowany · **Wymaga:** Microsoft 365 Copilot

„Kraków”, „krakow” i „KRAKÓW ” to dla Excela trzy różne miasta. Zanim zrobisz raport, poproś Copilota o przegląd jakości danych.

## Prompt

```text
Sprawdź jakość danych w tej tabeli, zanim zrobię z nich raport.

Znajdź i policz:
1. Duplikaty wierszy (pełne i częściowe – ten sam klient i data).
2. Puste komórki w kluczowych kolumnach.
3. Niespójne zapisy tej samej wartości (wielkość liter, spacje, polskie znaki, literówki).
4. Daty i liczby zapisane jako tekst.
5. Wartości poza rozsądnym zakresem.

Dla każdego problemu podaj: kolumna | liczba przypadków | przykład | proponowana poprawka.
Nie zmieniaj danych, dopóki nie potwierdzę.
```

## Jak użyć

1. Zrób kopię arkusza (na wszelki wypadek).
2. Otwórz Copilot w Excelu i wklej prompt.
3. Zatwierdzaj poprawki pojedynczo i sprawdzaj wyniki.

## Co dostajesz

Raport problemów w danych z liczbą wystąpień i propozycją poprawki dla każdego z nich.

## W czym pomaga

- uniknąć wstydu przy prezentacji złych liczb
- ujednolicić nazwy klientów, miast, produktów
- przygotować dane do Power BI lub tabeli przestawnej

## Dla kogo

- analityków
- osób łączących dane z kilku systemów
- działów finansowych

> [!TIP]
> Jeśli dane przychodzą co miesiąc w tym samym formacie, poproś o kroki w Power Query – posprzątasz je jednym kliknięciem „Odśwież”.

---

[← Wszystkie prompty](../../README.md) · [Ten prompt na stronie](https://makeflowsolutions.pl/copilot/prompty/porzadki-w-danych.html) · Autor: [Bartosz Wawrzyniak](https://www.linkedin.com/in/b-wawrzyniak/) · [CC BY 4.0](../../LICENSE.md)
