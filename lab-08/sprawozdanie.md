> **Uwaga:** korzystałem z AI jako pomocy przy redakcji SRS i tego pliku. Opisany projekt, dane i wyniki pochodzą z moich laboratoriów 5–7.

# Sprawozdanie – Laboratorium 8

**Temat:** dokument SRS dla projektu z Lab 5–7 (klasyfikacja kierunku ceny Bitcoina, MLflow, Evidently).
**Pliki:** `srs.md` (finalny SRS), zrzuty w `screenshots/`.

## Co zawiera SRS

| Sekcja | Zawartość |
|---|---|
| 1. Cel dokumentu | po co powstaje dokument i kto go czyta |
| 2. Opis ogólny | co robi system, dla kogo, dane z Kaggle, przepływ Lab 5–7, ograniczenia |
| 3. Wymagania funkcjonalne | WF-01 … WF-10 z priorytetami |
| 3.1 Kryteria akceptacji | WF-01, WF-02, WF-05 w formie „Zakładając…, gdy…, wtedy…” |
| 3.2 Macierz śledzenia | każde WF → etap projektu → plik w repozytorium |
| 4. Wymagania niefunkcjonalne | WNF-01 … WNF-07 (wydajność, bezpieczeństwo, dostępność, skalowalność, jakość modelu, powtarzalność, monitoring) |
| 5. Środowisko analityczne | narzędzia, format danych, sprzęt, wersje bibliotek z `pip freeze` |

## Uwagi recenzenta i poprawki

Recenzja wersji 1.0 dokumentu.

| # | Uwaga recenzenta | Co zmieniłem | Dlaczego |
|---|---|---|---|
| 1 | WNF-01: „System powinien szybko zwracać predykcje” – brak liczby i jednostki. | Przeformułowałem na: predykcje dla 550 wierszy testowych w czasie poniżej 2 s na sprzęcie z sekcji 5. | Wymaganie bez liczby nie da się sprawdzić. |
| 2 | WF-02: w jednym wymaganiu było czyszczenie `Volume` i tworzenie zmiennej `Up`. | Rozdzieliłem na WF-02 (czyszczenie) i WF-03 (zmienna `Up`), numeracja dalszych WF przesunęła się o 1. | Jedno wymaganie = jedna funkcja; łatwiej je przetestować osobno. |
| 3 | WNF-05: „model powinien mieć dobre accuracy” – nie wiadomo, co znaczy „dobre”. | Podałem próg 0,5673 (wynik z Lab 7) i warunek, że model musi być co najmniej 1 pkt proc. lepszy od klasy większościowej (55,3%). | Samo accuracy bez punktu odniesienia jest mylące – w Lab 7 model był tylko o ok. 1,5 pkt proc. lepszy od przewidywania zawsze „wzrostu”. |
| 4 | Sekcja 2 nie mówiła nic o licencji i danych osobowych. | Dopisałem ograniczenia: licencja do sprawdzenia na Kaggle, brak danych osobowych, dane kończą się 2021-07-06. | Lab 4 – ochrona danych i licencje są częścią SRS projektu danych. |

Bez zmian zostawiłem priorytet „niski” dla WF-10 (predykcja dla nowego dnia), mimo sugestii podniesienia go do „wysoki”. Projekt ma charakter dydaktyczny, a obecny model nie nadaje się do prognoz (accuracy blisko klasy większościowej), więc ta funkcja nie jest teraz potrzebna.

## Kryteria akceptacji (zadanie 1)

Wybrałem WF-01, WF-02 i WF-05. Wszystkie da się sprawdzić w `lab-07/lab07_mlops.ipynb`:

- WF-01: notatnik wypisuje `df.shape` = (2991, 10) po wczytaniu, a `Date` jest zamieniane przez `pd.to_datetime`.
- WF-02: po usunięciu zer w `Volume` `df.shape` = (2749, 10).
- WF-05: model wczytany z `models:/NajlepszyModelLab07/1` daje accuracy 0,5673 na 550 wierszach testowych.

![Kryteria akceptacji](screenshots/kryteria_akceptacji.png)

## Macierz śledzenia (zadanie 2)

9 z 10 wymagań funkcjonalnych jest zrealizowanych w notatnikach z Lab 5–7. Niezrealizowane jest WF-10 (predykcja dla pojedynczego nowego dnia). Aby je zrealizować, trzeba zapisać skaler razem z modelem i dopisać funkcję, która przygotowuje jeden wiersz tak samo jak dane treningowe i wywołuje model z rejestru MLflow.

![Macierz śledzenia](screenshots/macierz_sledzenia.png)

## Wnioski

- Pisanie SRS po zbudowaniu projektu pokazało lukę (WF-10): projekt umie ocenić model, ale nie ma funkcji predykcji dla nowych danych.
- Najwięcej poprawek dotyczyło wymagań niefunkcjonalnych – pierwsza wersja miała słowa nieostre („szybko”, „dobre”) zamiast liczb.
- Wymaganie jakości modelu musi mieć punkt odniesienia (klasa większościowa), inaczej accuracy 0,57 wygląda lepiej, niż jest.

## Portfolio semestru

Repozytorium zawiera foldery `lab-01` … `lab-08`. Pliki z danymi (`coin_Bitcoin.csv`) są w `.gitignore`.
