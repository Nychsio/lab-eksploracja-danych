# SRS – System prognozy kierunku ceny Bitcoina

**Wersja:** 1.1 (po recenzji) · **Data:** 2026-12-07 · **Autor:** Piotr Niemiec · **Recenzja:** Magda Szypulska (`recenzja_kolezenska.md`)
**Projekt źródłowy:** Lab 5–7 (`lab-05/lab05_eda.ipynb`, `lab-06/lab06_model.ipynb`, `lab-07/lab07_mlops.ipynb`)

### Historia wersji

| Wersja | Data | Zmiany |
|---|---|---|
| 1.0 | 2026-12-07 | pierwsza wersja dokumentu |
| 1.1 | 2026-12-07 | poprawki po recenzji koleżeńskiej (opis w `sprawozdanie.md`) |

## 1. Cel dokumentu

Dokument opisuje wymagania wobec systemu, który na podstawie dziennych notowań Bitcoina sprawdza, czy proste modele klasyfikacyjne potrafią przewidzieć kierunek ceny zamknięcia na następny dzień. Jest to system badawczy (dydaktyczny), a nie narzędzie do bieżących prognoz. Dokument powstaje po to, żeby w jednym miejscu spisać, co system ma robić, jak dobrze ma działać i w jakim środowisku można odtworzyć wyniki. Czytelnikami są prowadzący zajęcia, recenzent z grupy oraz osoba, która chciałaby rozwijać projekt z Lab 5–7.

## 2. Opis ogólny systemu

**Co robi system.** System wczytuje historyczne notowania Bitcoina, przygotowuje dane, trenuje model klasyfikacyjny i ocenia jego prognozę `Up` (1 – cena `Close` następnego dnia wyższa niż dziś, 0 – nie). Eksperymenty są śledzone w MLflow, najlepszy model trafia do rejestru modeli, a zmiany w danych są sprawdzane raportem driftu w Evidently. Przy wykrytym drifcie model jest trenowany ponownie.

**Dla kogo.** Dla analityka danych lub osoby uczącej się MLOps. System nie jest narzędziem do podejmowania decyzji inwestycyjnych.

**Jakie dane przetwarza.** Zbiór `coin_Bitcoin.csv` z Kaggle („Cryptocurrency Historical Prices”), 2991 dziennych notowań z lat 2013–2021. Kolumny: `SNo`, `Name`, `Symbol`, `Date`, `High`, `Low`, `Open`, `Close`, `Volume`, `Marketcap`. Po usunięciu wierszy z zerowym wolumenem zostaje 2749 wierszy, a po usunięciu ostatniego dnia (brak etykiety) 2748.

**Przepływ danych.**

| Etap | Co się dzieje | Lab |
|---|---|---|
| Dane | wczytanie CSV, EDA, kontrola braków | Lab 5 |
| Przygotowanie | usunięcie zer w `Volume`, zmienna `Up`, cecha `dzien_tygodnia` (One-Hot), podział, skalowanie | Lab 6 |
| Model | drzewo decyzyjne i regresja logistyczna, śledzenie w MLflow, rejestr modeli | Lab 6–7 |
| Monitoring | raport driftu Evidently, retrening | Lab 7 |

**Ograniczenia i założenia.**

- Dane pochodzą z Kaggle; przed udostępnieniem wyników trzeba sprawdzić licencję zbioru na stronie Kaggle. Pliku z danymi nie umieszczamy w repozytorium.
- Zbiór nie zawiera danych osobowych (tylko notowania rynkowe), więc RODO nie ma tu zastosowania.
- Dane kończą się 2021-07-06; system nie pobiera notowań na bieżąco. Nowe dane trafiają do systemu jako kolejny plik CSV (partia danych).
- System działa wsadowo (notatnik Jupyter/Colab), nie jako usługa sieciowa.
- Obecny model (drzewo-3, accuracy 0,5673) prawie zawsze przewiduje wzrost (92,4% przypadków) i wykrywa 25 z 246 spadków, więc jego wyniki mają wartość dydaktyczną, a nie prognostyczną.
- W Lab 6–7 dane podzielono losowo, a skaler dopasowano przed podziałem. Wymaganie WF-04 opisuje docelowy, poprawny sposób (bez wycieku danych).

## 3. Wymagania funkcjonalne

| ID | Wymaganie | Etap | Priorytet |
|----|-----------|------|-----------|
| WF-01 | System powinien wczytać plik `coin_Bitcoin.csv` (UTF-8, nagłówki w pierwszym wierszu) do tabeli z 10 kolumnami i zamienić kolumnę `Date` na typ daty. | dane | wysoki |
| WF-02 | System powinien usunąć wiersze, w których `Volume` = 0, i wypisać liczbę usuniętych wierszy. | przygotowanie | wysoki |
| WF-03 | System powinien utworzyć zmienną docelową `Up` = 1, gdy `Close` następnego dnia > `Close` bieżącego dnia, w przeciwnym razie 0, i usunąć ostatni wiersz, dla którego nie ma następnego dnia. | przygotowanie | wysoki |
| WF-04 | System powinien podzielić dane chronologicznie: najstarsze 80% wierszy to zbiór treningowy, najnowsze 20% to testowy, a skaler dopasować tylko na zbiorze treningowym (razem z modelem w `Pipeline`). | przygotowanie | wysoki |
| WF-05 | System powinien zwrócić predykcję `Up` (0/1) dla każdego wiersza zbioru testowego. | model | wysoki |
| WF-06 | System powinien zapisać w MLflow dla każdego runu nazwę modelu, hiperparametry, accuracy i balanced accuracy. | model | średni |
| WF-07 | System powinien zarejestrować najlepszy model w rejestrze MLflow pod nazwą `NajlepszyModelLab07` z numerem wersji. | model | średni |
| WF-08 | System powinien wygenerować raport driftu w formacie HTML, porównujący dane referencyjne z nową partią danych. | monitoring | średni |
| WF-09 | System powinien wytrenować ponownie model z rejestru na danych referencyjnych i nowych oraz porównać jakość starego i nowego modelu na tym samym zbiorze testowym. | monitoring | niski |
| WF-10 | System powinien zwrócić predykcję dla nowego dnia notowań podanego przez użytkownika (jeden wiersz CSV). | model | niski |

### 3.1 Kryteria akceptacji

| ID | Kryterium akceptacji |
|----|----------------------|
| WF-01 | **Zakładając** plik `coin_Bitcoin.csv` z 2991 wierszami danych, **gdy** system go wczyta, **wtedy** tabela ma 2991 wierszy i 10 kolumn, a kolumna `Date` ma typ `datetime64`. |
| WF-02 | **Zakładając** wczytany zbiór z 242 wierszami, w których `Volume` = 0, **gdy** system wykona czyszczenie danych, **wtedy** wypisze liczbę 242, w tabeli zostanie 2749 wierszy i żaden nie będzie miał `Volume` = 0. |
| WF-05 | **Zakładając** zbiór testowy z 550 wierszami i model zarejestrowany jako `models:/NajlepszyModelLab07/1`, **gdy** system wczyta model z rejestru i wykona predykcję, **wtedy** zwróci 550 wartości 0/1, z których 312 będzie zgodnych z `y_test`. |

Wszystkie trzy kryteria można sprawdzić w `lab-07/lab07_mlops.ipynb` (`df.shape` po wczytaniu i po czyszczeniu, wynik predykcji modelu z rejestru). W WF-02 brakuje jeszcze wypisania liczby usuniętych wierszy – do dopisania w notatniku.

### 3.2 Macierz śledzenia wymagań

| ID | Etap projektu | Gdzie zrealizowano | Status |
|----|---------------|--------------------|--------|
| WF-01 | dane | `lab-05/lab05_eda.ipynb`, `lab-07/lab07_mlops.ipynb` | zrealizowane |
| WF-02 | przygotowanie | `lab-06/lab06_model.ipynb`, `lab-07/lab07_mlops.ipynb` | częściowo |
| WF-03 | przygotowanie | `lab-06/lab06_model.ipynb`, `lab-07/lab07_mlops.ipynb` | zrealizowane |
| WF-04 | przygotowanie | `lab-06/lab06_model.ipynb` (Zadanie 3: skaler bez wycieku) | **częściowo** |
| WF-05 | model | `lab-06/lab06_model.ipynb`, `lab-07/lab07_mlops.ipynb` | zrealizowane |
| WF-06 | model | `lab-07/lab07_mlops.ipynb` (eksperyment `lab07-eksperyment`) | częściowo |
| WF-07 | model | `lab-07/lab07_mlops.ipynb` (`NajlepszyModelLab07`, wersja 1) | zrealizowane lokalnie |
| WF-08 | monitoring | `lab-07/lab07_mlops.ipynb`, `lab-07/drift_report.html` | zrealizowane |
| WF-09 | monitoring | `lab-07/lab07_mlops.ipynb` (sekcja retreningu) | **częściowo** |
| WF-10 | model | – | **niezrealizowane** |

Co trzeba zrobić:

- **WF-02:** dopisać `print` z liczbą usuniętych wierszy.
- **WF-04:** zastąpić `train_test_split` podziałem po dacie (`shuffle=False`) i połączyć `StandardScaler` z modelem w `Pipeline`.
- **WF-06:** dwa runy w `lab07-eksperyment` nie mają parametrów ani accuracy (wiersze 7 i 8 w `search_runs`) – usunąć je lub uzupełnić; dopisać logowanie balanced accuracy (`balanced_accuracy_score`).
- **WF-07:** rejestr jest w lokalnej bazie `mlflow.db`, której nie ma w repozytorium; `run_id` trzeba brać z wyniku runu, a nie wpisywać na sztywno.
- **WF-09:** retrenowana była regresja logistyczna, a nie model z rejestru (drzewo-3) – powtórzyć retrening na modelu z rejestru.
- **WF-10:** dopisać funkcję, która przyjmuje jeden wiersz notowań, wykonuje to samo przygotowanie (`Pipeline` z WF-04) i wywołuje model z rejestru MLflow.

## 4. Wymagania niefunkcjonalne

| ID | Wymaganie | Obszar | Priorytet | Spełnione? |
|----|-----------|--------|-----------|------------|
| WNF-01 | System powinien zwrócić predykcje dla całego zbioru testowego (550 wierszy) w czasie poniżej 2 s na sprzęcie z sekcji 5. | wydajność | średni | niezmierzone |
| WNF-02 | Repozytorium nie powinno zawierać plików z danymi ani lokalnych artefaktów MLflow (`coin_Bitcoin.csv`, `mlflow.db`, `mlruns/` w `.gitignore`). | bezpieczeństwo | wysoki | tak |
| WNF-03 | Serwer MLflow UI powinien nasłuchiwać tylko na adresie `127.0.0.1`. | bezpieczeństwo | średni | tak (domyślnie) |
| WNF-04 | Notatnik powinien dać się uruchomić od początku do końca („Run all”) w Google Colab bez błędów w czasie poniżej 10 min, z danymi wgranymi do sesji: instaluje wszystkie biblioteki (`pip install mlflow evidently`) i nie zawiera identyfikatorów runów wpisanych na sztywno. | dostępność | wysoki | nie |
| WNF-05 | System powinien przetworzyć (przygotowanie + predykcja) zbiór do 100 000 wierszy w czasie poniżej 60 s na sprzęcie z sekcji 5. | skalowalność | niski | niezmierzone |
| WNF-06 | Model wybrany do rejestru powinien mieć na chronologicznym zbiorze testowym (WF-04) balanced accuracy co najmniej 0,55 i recall klasy „spadek” (`Up` = 0) co najmniej 0,40. | jakość modelu | wysoki | nie (drzewo-3: recall spadku 25/246 ≈ 0,10) |
| WNF-07 | Wyniki powinny być powtarzalne: ponowne uruchomienie z `random_state=42` daje to samo accuracy z dokładnością do 0,001. | powtarzalność | średni | tak |
| WNF-08 | Raport driftu powinien być generowany dla każdej nowej partii danych. Retrening jest wymagany, gdy drift wykryto w co najmniej 3 z 6 kolumn liczbowych (`High`, `Low`, `Open`, `Close`, `Volume`, `Marketcap`); kolumny dni tygodnia i `Up` nie liczą się do progu. | monitoring | średni | częściowo (w Lab 7 drift w 6 z 6 kolumn liczbowych) |

## 5. Wymagania środowiska analitycznego

| Obszar | Wymaganie | Szczegóły |
|--------|-----------|-----------|
| Narzędzia | Jupyter Notebook lub Google Colab, Git + GitHub | Python 3.10 (projekt uruchamiany na 3.10.22) |
| Biblioteki | pandas, scikit-learn, joblib | wersje poniżej |
| MLOps | MLflow (śledzenie i rejestr modeli), Evidently (drift) | MLflow z lokalną bazą `mlflow.db` (SQLite), poza repozytorium |
| Dane wejściowe | plik CSV, kodowanie UTF-8, separator `,`, nagłówki w pierwszym wierszu | `coin_Bitcoin.csv` z Kaggle, ok. 380 KB |
| Sprzęt | 8 GB RAM, 1 GB wolnego miejsca na dysku | darmowa sesja Colab spełnia te warunki |

Wynik `pip freeze | grep -iE "pandas|scikit-learn|mlflow|evidently"` w lokalnym środowisku projektu (wersji w Colab nie sprawdzałem):

```
evidently==0.7.23
mlflow==3.18.0
pandas==2.3.3
scikit-learn==1.7.2
```

Dodatkowo: `joblib==1.6.0` (zapis `model.pkl`).
