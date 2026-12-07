> **Uwaga:** korzystałem z AI jako pomocy przy redakcji SRS i tego pliku. Opisany projekt, dane i wyniki pochodzą z moich laboratoriów 5–7.

# Sprawozdanie – Laboratorium 8

**Temat:** dokument SRS dla projektu z Lab 5–7 (klasyfikacja kierunku ceny Bitcoina, MLflow, Evidently).
**Pliki:** `srs.md` (finalny SRS, wersja 1.1), `recenzja_kolezenska.md`, zrzuty w `screenshots/`.

## Co zawiera SRS

| Sekcja | Zawartość |
|---|---|
| 1. Cel dokumentu | po co powstaje dokument i kto go czyta |
| 2. Opis ogólny | co robi system, dla kogo, dane z Kaggle, przepływ Lab 5–7, ograniczenia |
| 3. Wymagania funkcjonalne | WF-01 … WF-10 z priorytetami |
| 3.1 Kryteria akceptacji | WF-01, WF-02, WF-05 w formie „Zakładając…, gdy…, wtedy…” |
| 3.2 Macierz śledzenia | każde WF → etap projektu → plik w repozytorium |
| 4. Wymagania niefunkcjonalne | WNF-01 … WNF-08 z kolumną „Spełnione?” (wydajność, bezpieczeństwo, dostępność, skalowalność, jakość modelu, powtarzalność, monitoring) |
| 5. Środowisko analityczne | narzędzia, format danych, sprzęt, wersje bibliotek z `pip freeze` |

## Uwagi recenzentki i poprawki

Recenzję wersji 1.0 zrobiła Magda Szypulska. Pełna recenzja jest w `recenzja_kolezenska.md`. Poniżej są jej uwagi, moje odpowiedzi i zmiany w wersji 1.1.

| # | Uwaga recenzentki | Co zmieniłem / odpowiedź |
|---|---|---|
| 1 | WNF-07 (monitoring): próg 50% liczony na 14 kolumnach, z których 7 to dni tygodnia, praktycznie nie uruchomi retreningu; „co 7 dni” kłóci się z brakiem nowych danych. | Nowe WNF-08: próg liczony tylko na 6 kolumnach liczbowych (min. 3 z 6), raport dla każdej nowej partii danych. Drobna korekta do uwagi: `Up` też może dryfować, więc maksimum to 7/14 = 50%, a nie 6/14. Wniosek się nie zmienia. |
| 2 | WNF-05 (jakość) dopasowane do obecnego wyniku, margines 1 pkt proc. mniejszy niż szum, pomija słabe wykrywanie spadków. | Nowe WNF-06: balanced accuracy ≥ 0,55 i recall klasy „spadek” ≥ 0,40 na zbiorze chronologicznym. Obecny model go nie spełnia (recall 25/246 ≈ 0,10) i tak to oznaczyłem. |
| 3 | WF-04 zapisuje błędy metodyczne: losowy podział szeregu czasowego i skaler dopasowany przed podziałem. | WF-04 wymaga podziału chronologicznego i skalera w `Pipeline`. W macierzy status „częściowo”. |
| 4 | WNF-03 („Run all” w Colabie) niespełnione: brak `pip install mlflow`, `run_id` na sztywno, rejestr w lokalnym `mlflow.db`. | Wymaganie (teraz WNF-04) doprecyzowałem i oznaczyłem jako niespełnione. WF-07 ma status „zrealizowane lokalnie”. |
| 5 | Statusy w macierzy zbyt optymistyczne (WF-06, WF-09). | WF-09 → „częściowo” (retrenowana była regresja, nie model z rejestru). WF-06 → „częściowo”, bo nie logowałem balanced accuracy. Uwagi o 2 runach bez parametrów nie potwierdziłem: w wydruku `search_runs` runy mają `model_type` i `max_depth`. |
| 6 | Drobne: cel vs priorytet WF-10, niezmierzone WNF-01/04, 8 GB vs 4 GB, kryteria WF-05 i WF-02, ostatni wiersz w WF-03, `.gitignore`, brak historii wersji. | Zmieniłem cel w sekcji 1 (system badawczy), WF-10 zostaje „niski”. Dodałem kolumnę „Spełnione?” do WNF, ujednoliciłem sprzęt na 8 GB, kryterium WF-05 to 312 z 550, WF-02 sprawdza wypisaną liczbę, WF-03 usuwa ostatni wiersz (2748). Poprawiłem `.gitignore` i dodałem historię wersji. |

Dodatkowo sam rozdzieliłem dawne WNF-02 na dwa wymagania (dane poza repo i MLflow na `127.0.0.1`), bo opisywało dwie rzeczy naraz.

## Kryteria akceptacji (zadanie 1)

Wybrałem WF-01, WF-02 i WF-05. Wszystkie da się sprawdzić w `lab-07/lab07_mlops.ipynb`:

- WF-01: notatnik wypisuje `df.shape` = (2991, 10) po wczytaniu, a `Date` jest zamieniane przez `pd.to_datetime`.
- WF-02: po usunięciu zer w `Volume` `df.shape` = (2749, 10). Wypisania liczby usuniętych wierszy jeszcze brakuje.
- WF-05: model wczytany z `models:/NajlepszyModelLab07/1` trafia w 312 z 550 wierszy testowych (accuracy 0,5673).

![Kryteria akceptacji](screenshots/kryteria_akceptacji.png)

## Macierz śledzenia (zadanie 2)

Po recenzji: 4 wymagania zrealizowane, 1 zrealizowane lokalnie (WF-07, rejestr w `mlflow.db` poza repo), 4 częściowo (WF-02, WF-04, WF-06, WF-09) i 1 niezrealizowane (WF-10). Dla każdego niepełnego wymagania w SRS jest zdanie, co trzeba zrobić.

![Macierz śledzenia](screenshots/macierz_sledzenia.png)

## Wnioski

- Pisanie SRS po zbudowaniu projektu pokazało luki: brak predykcji dla nowych danych (WF-10) i niepoprawny podział szeregu czasowego (WF-04).
- Recenzja pokazała, że wymagania „dopasowane do wyniku” (próg = obecne accuracy) nic nie sprawdzają. Wymaganie jakości musi mieć punkt odniesienia i miarę odporną na niezrównoważone klasy.
- Uczciwa macierz śledzenia ma więcej statusów „częściowo” niż pierwsza wersja, ale lepiej pokazuje, co trzeba jeszcze zrobić.

## Portfolio semestru

Repozytorium zawiera foldery `lab-01` … `lab-08`. Pliki z danymi (`coin_Bitcoin.csv`) są w `.gitignore`.
