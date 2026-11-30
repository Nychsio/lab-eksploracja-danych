> **Uwaga:** korzystałem z AI jako pomocy przy kodzie, interpretacji wyników i redakcji tego pliku.

# Sprawozdanie – Laboratorium 7

**Zbiór:** Bitcoin (`coin_Bitcoin.csv`), przygotowany jak w Lab 6. Zbioru nie dołączam do repozytorium.
**Zadanie:** śledzenie eksperymentów w MLflow i monitorowanie modelu. Cel klasyfikacji bez zmian: czy cena `Close` następnego dnia będzie wyższa niż dzisiejsza (`Up` = 1/0).
**Pliki:** `lab07_mlops.ipynb`, `drift_report.html`, `drift_report_symulacja.html`, zrzuty w `screenshots/`.

## Eksperymenty w MLflow

Eksperyment `lab07-eksperyment`. Podział i skalowanie jak w Lab 6 (test 20%, `random_state=42`, 550 wierszy testowych).

| run | model | hiperparametry | accuracy |
|---|---|---|---|
| drzewo-3 | DecisionTreeClassifier | `max_depth=3`, `random_state=42` | **0,5673** |
| drzewo-6 | DecisionTreeClassifier | `max_depth=6`, `random_state=42` | 0,5600 |
| regresja | LogisticRegression | `max_iter=1000` | 0,5364 |

W tabeli runów w MLflow jest więcej wierszy, bo część komórek uruchamiałem kilka razy. Powyżej podaję po jednym runie na wariant.

**Najlepszy run: `drzewo-3`**, bo ma najwyższe accuracy na tym samym zbiorze testowym. Przewaga jest jednak mała. Klasa większościowa w teście to 55,3%, więc model jest tylko ok. 1,5 pkt proc. lepszy od ciągłego przewidywania wzrostu. Nie uznaję go za przydatny do przewidywania cen. Dodatkowo skaler z Lab 6 był dopasowany na całym zbiorze przed podziałem (wersja z instrukcji).

## Rejestracja modelu

| | |
|---|---|
| Nazwa | `NajlepszyModelLab07` |
| Wersja | 1 |
| `run_id` | `0365697272f148dea243b2abac3fb926` |

Po wczytaniu modelu z rejestru (`models:/NajlepszyModelLab07/1`) accuracy na `X_test` wyniosło **0,5673**, czyli tyle samo co w runie.

## Raport driftu (Evidently)

Dane referencyjne to pierwsza połowa `df` (przed skalowaniem), a aktualne to druga połowa.

- **Kolumny z driftem: 6 z 14 (42,9%):** `High`, `Low`, `Open`, `Close`, `Volume`, `Marketcap`.
- **Drift całego zbioru: nie wykryto**, bo próg to 50% kolumn.
- **Testy:** dla kolumn liczbowych Wasserstein distance (normed), a dla `Up` i dni tygodnia Jensen-Shannon distance. Próg w obu przypadkach to 0,1. W prezentacji są wymienione testy K-S i chi-kwadrat, ale Evidently dobrał tu inne.

Ceny, wolumen i kapitalizacja mają w drugiej połowie danych inne rozkłady niż w pierwszej. Rozkład dni tygodnia i zmiennej `Up` prawie się nie zmienił.

## Retrening

Regresja logistyczna (`max_iter=1000`) na nieskalowanym `df`. Oba modele oceniłem na tym samym zbiorze `cur_test` (687 wierszy).

| model | dane treningowe | accuracy na `cur_test` |
|---|---|---|
| stary (przed retreningiem) | `reference` | 0,4702 |
| nowy (po retreningu) | `reference` + `cur_train` | 0,4716 |

Retrening praktycznie nic nie zmienił (różnica to 1 obserwacja). Oba wyniki są słabe, poniżej 50%, więc żaden z tych modeli nie nadaje się do użycia. Sam retrening nie rozwiązał problemu.

## Harmonogram monitorowania

| Co monitorujemy | Jak często | Kto odpowiada |
|---|---|---|
| Drift danych | co tydzień | analityk danych |
| Metryki modelu | co miesiąc | inżynier ML |
| Jakość danych | codziennie | inżynier danych |

## Zadania samodzielne

**Zadanie 1 – symulacja driftu**

Kolumnę `Volume` w danych aktualnych pomnożyłem przez 1,5. Cel `Up` zostawiłem bez zmian.

| | `current` | `current_drift` |
|---|---|---|
| Wynik testu dla `Volume` (Wasserstein distance normed) | 45,46 | 68,41 |
| Kolumny z driftem | 6 z 14 | 6 z 14 |
| Accuracy starego modelu | 0,4862 | 0,4905 |

`Volume` ma drift, wykryty testem Wasserstein distance (normed). Miał go już przed zmianą, więc symulacja tylko zwiększyła wynik testu, a liczba kolumn z driftem się nie zmieniła. Accuracy prawie się nie zmieniło, choć model przewidywał wzrost rzadziej (30,4% zamiast 44,1% przypadków). Samo accuracy może więc nie pokazać zmiany zachowania modelu. Wyniki na całym `current` różnią się od tych z retreningu, bo tam oceniałem tylko `cur_test`.

**Zadanie 2 – F1 jako druga metryka**

Osobny eksperyment `lab07-f1`, F1 z `average='weighted'`.

| run | accuracy | F1 (weighted) |
|---|---|---|
| drzewo-6 | 0,5600 | **0,5332** |
| drzewo-3 | **0,5673** | 0,4684 |
| regresja | 0,5364 | 0,4269 |

Według F1 najlepsze jest **drzewo-6**, a według accuracy **drzewo-3**. Drzewo-3 prawie zawsze przewiduje wzrost (92,4% przypadków) i z 246 spadków wykrywa tylko 25, a drzewo-6 wykrywa ich 73. W rejestrze zostawiłem `drzewo-3`, bo w Kroku 3 wybierałem model według accuracy.

**Kiedy F1 jest lepsze niż accuracy:** gdy klasy są niezrównoważone albo gdy ważne są zarówno fałszywe alarmy, jak i przeoczenia. Przykład: przy 1% oszustw model, który zawsze mówi „brak oszustwa”, ma 99% accuracy i nie wykrywa niczego. Trzeba wtedy patrzeć na F1 klasy „oszustwo” albo F1 macro, bo F1 weighted też będzie wysokie przez dużą wagę klasy większościowej.

## Zrzuty ekranu

**Tabela runów (Krok 3)**

![Tabela runów](screenshots/tabela_runow.png)

**Raport driftu ze zmienioną kolumną `Volume` (Zadanie 1)**

![Drift Volume](screenshots/drift_volume.png)

**Tabela accuracy i F1 (Zadanie 2)**

![Accuracy i F1](screenshots/accuracy_f1.png)
