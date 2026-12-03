# Zlecenie zadania dla Copilot Cowork

> Jak opisać wieloetapowe zadanie, żeby Copilot wykonał je samodzielnie od początku do końca.

**Aplikacje:** Agenci i Copilot Studio, Copilot Chat · **Poziom:** Średniozaawansowany · **Wymaga:** Microsoft 365 Copilot

Copilot Cowork potrafi samodzielnie wykonać zadanie w kilku krokach: przejrzeć pliki, zebrać dane, przygotować dokument. Kluczem jest dobre zlecenie – takie, jakie dałbyś nowemu współpracownikowi.

## Prompt

```text
ZADANIE: [np. przygotuj zestawienie ofert od dostawców na usługę sprzątania biur]

CEL: [po co – np. decyzja zarządu w przyszły wtorek]

KONTEKST: [co trzeba wiedzieć – budżet, wymagania, wcześniejsze ustalenia]

ŹRÓDŁA: [skrzynka – maile z tematem „oferta sprzątanie”; folder SharePoint „Zakupy/2026”; plik z wymaganiami]

KROKI:
1. Znajdź wszystkie oferty i wypisz je.
2. Wyciągnij z każdej: cenę, zakres, warunki, czas umowy.
3. Porównaj z wymaganiami i oznacz braki.
4. Przygotuj rekomendację.

WYNIK: dokument Word „Porównanie ofert” z tabelą i 1 stroną rekomendacji, zapisany w [folder].

PUNKTY KONTROLNE: pokaż mi listę ofert po kroku 1, zanim przejdziesz dalej. Nie wysyłaj żadnych maili bez mojej zgody.

GOTOWE, GDY: każda oferta jest w tabeli, a rekomendacja wskazuje jednego dostawcę z uzasadnieniem.
```

## Jak użyć

1. Otwórz Copilot Cowork w Microsoft 365 Copilot.
2. Wklej szablon i uzupełnij nawiasy.
3. Zaakceptuj plan, który zaproponuje Copilot, lub go popraw.
4. Sprawdź wynik i – jeśli zadanie się powtarza – zapisz zlecenie do ponownego użycia.

## Co dostajesz

Szablon zlecenia: cel, kontekst, źródła, kroki, format wyniku i kryteria „gotowe”.

## W czym pomaga

- delegować całe zadania, a nie pojedyncze polecenia
- dostać wynik w oczekiwanym formacie za pierwszym razem
- ustawić punkty kontrolne, w których Copilot pyta o akceptację

## Dla kogo

- menedżerów
- analityków
- asystentów zarządu
- każdego, kto ma dostęp do Copilot Cowork

> [!TIP]
> Sekcja „GOTOWE, GDY” to najczęściej pomijana i najważniejsza część zlecenia – bez niej Copilot sam zgaduje, kiedy przestać.

---

[← Wszystkie prompty](../../README.md) · [Ten prompt na stronie](https://makeflowsolutions.pl/copilot/prompty/zadanie-dla-copilot-cowork.html) · Autor: [Bartosz Wawrzyniak](https://www.linkedin.com/in/b-wawrzyniak/) · [CC BY 4.0](../../LICENSE.md)
