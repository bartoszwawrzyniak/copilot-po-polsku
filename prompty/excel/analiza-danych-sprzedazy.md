# Analiza danych sprzedaży bez formuł

> Trendy, najlepsze i najsłabsze pozycje oraz wnioski z tabeli – w zwykłym języku.

**Aplikacje:** Excel · **Poziom:** Początkujący · **Wymaga:** Microsoft 365 Copilot

Masz tabelę z tysiącem wierszy i jedno pytanie od szefa: „co z tego wynika?”. Copilot w Excelu przygotuje analizę, zanim dopiszesz pierwszą formułę.

## Prompt

```text
Przeanalizuj dane w tej tabeli.

1. Podaj kluczowe liczby: suma sprzedaży, liczba transakcji, średnia wartość transakcji.
2. Pokaż trend miesięczny i wskaż miesiące z największym wzrostem i spadkiem.
3. Ranking TOP 5 i BOTTOM 5 według [produkt / klient / region].
4. Wskaż wartości odstające lub podejrzane dane (puste pola, duplikaty, ujemne kwoty).
5. Napisz 3–5 wniosków biznesowych zrozumiałych dla osoby, która nie zna tych danych.
6. Zaproponuj 2 wykresy, które najlepiej pokażą te wnioski.

Kolumny: data = [nazwa], kwota = [nazwa], wymiar = [nazwa].
```

## Jak użyć

1. Upewnij się, że dane są sformatowane jako tabela (Ctrl+T) i plik jest zapisany w OneDrive lub SharePoint.
2. Kliknij Copilot na wstążce Narzędzia główne.
3. Wklej prompt i podmień nazwy kolumn na swoje.
4. Poproś o dodanie wybranych wykresów do nowego arkusza.

## Co dostajesz

Podsumowanie kluczowych liczb, trendy w czasie, ranking i 3–5 wniosków biznesowych, plus propozycje wykresów.

## W czym pomaga

- zobaczyć najważniejsze liczby w minutę
- znaleźć odstające wartości i anomalie
- przygotować wnioski do maila lub prezentacji
- nauczyć się, jakich formuł użyć następnym razem

## Dla kogo

- sprzedaży i kontrolingu
- analityków
- menedżerów raportujących wyniki

> [!TIP]
> Kiedy Copilot pokaże wynik, poproś „pokaż formułę, której użyłeś” – zostanie w arkuszu i zaktualizuje się przy nowych danych.

---

[← Wszystkie prompty](../../README.md) · [Ten prompt na stronie](https://makeflowsolutions.pl/copilot/prompty/analiza-danych-sprzedazy.html) · Autor: [Bartosz Wawrzyniak](https://www.linkedin.com/in/b-wawrzyniak/) · [CC BY 4.0](../../LICENSE.md)
