# SRS – System prognozy kierunku ceny Bitcoina

**Wersja:** 1.1 (po recenzji) · **Data:** 2026-12-07 · **Autor:** Piotr Niemiec
**Projekt źródłowy:** Lab 5–7 (`lab-05/lab05_eda.ipynb`, `lab-06/lab06_model.ipynb`, `lab-07/lab07_mlops.ipynb`)

## 1. Cel dokumentu

Dokument opisuje wymagania wobec systemu, który na podstawie dziennych notowań Bitcoina przewiduje, czy cena zamknięcia następnego dnia będzie wyższa niż dzisiejsza. Powstaje po to, żeby w jednym miejscu spisać, co system ma robić, jak dobrze ma działać i w jakim środowisku można odtworzyć wyniki. Czytelnikami są prowadzący zajęcia, recenzent z grupy oraz osoba, która chciałaby rozwijać projekt z Lab 5–7. Dokument służy też jako podstawa odbioru: każde wymaganie ma numer, który można sprawdzić w notatnikach.

## 2. Opis ogólny systemu

**Co robi system.** System wczytuje historyczne notowania Bitcoina, przygotowuje dane, trenuje model klasyfikacyjny i zwraca prognozę `Up` (1 – cena `Close` jutro wyższa niż dziś, 0 – nie). Eksperymenty są śledzone w MLflow, najlepszy model trafia do rejestru modeli, a zmiany w danych są monitorowane raportem driftu w Evidently. Przy wykrytym drifcie model jest trenowany ponownie.

**Dla kogo.** Dla analityka danych lub osoby uczącej się MLOps, która chce sprawdzić, czy proste modele potrafią przewidzieć kierunek ceny. System nie jest narzędziem do podejmowania decyzji inwestycyjnych.

**Jakie dane przetwarza.** Zbiór `coin_Bitcoin.csv` z Kaggle („Cryptocurrency Historical Prices”), 2991 dziennych notowań z lat 2013–2021. Kolumny: `SNo`, `Name`, `Symbol`, `Date`, `High`, `Low`, `Open`, `Close`, `Volume`, `Marketcap`. Po usunięciu wierszy z zerowym wolumenem zostaje 2749 wierszy.

**Przepływ danych.**

| Etap | Co się dzieje | Lab |
|---|---|---|
| Dane | wczytanie CSV, EDA, kontrola braków | Lab 5 |
| Przygotowanie | usunięcie zer w `Volume`, cecha `dzien_tygodnia` (One-Hot), zmienna `Up`, `StandardScaler`, podział 80/20 | Lab 6 |
| Model | drzewo decyzyjne i regresja logistyczna, śledzenie w MLflow, rejestr modeli | Lab 6–7 |
| Monitoring | raport driftu Evidently, retrening | Lab 7 |

**Ograniczenia i założenia.**

- Dane pochodzą z Kaggle; przed udostępnieniem wyników trzeba sprawdzić licencję zbioru na stronie Kaggle. Pliku z danymi nie umieszczamy w repozytorium.
- Zbiór nie zawiera danych osobowych (tylko notowania rynkowe), więc RODO nie ma tu zastosowania.
- Dane kończą się 2021-07-06; system nie pobiera notowań na bieżąco.
- System działa wsadowo (notatnik Jupyter/Colab), nie jako usługa sieciowa.
- Model z Lab 7 osiąga accuracy 0,5673 przy 55,3% klasy większościowej, więc jego wyniki mają wartość dydaktyczną, a nie prognostyczną.

## 3. Wymagania funkcjonalne

| ID | Wymaganie | Etap | Priorytet |
|----|-----------|------|-----------|
| WF-01 | System powinien wczytać plik `coin_Bitcoin.csv` (UTF-8, nagłówki w pierwszym wierszu) do tabeli z 10 kolumnami. | dane | wysoki |
| WF-02 | System powinien usunąć wiersze, w których `Volume` = 0, i wypisać liczbę usuniętych wierszy. | przygotowanie | wysoki |
| WF-03 | System powinien utworzyć zmienną docelową `Up` = 1, gdy `Close` następnego dnia > `Close` bieżącego dnia, w przeciwnym razie 0. | przygotowanie | wysoki |
| WF-04 | System powinien podzielić dane na zbiór treningowy (80%) i testowy (20%) z `random_state=42`. | przygotowanie | wysoki |
| WF-05 | System powinien zwrócić predykcję `Up` (0/1) dla każdego wiersza zbioru testowego. | model | wysoki |
| WF-06 | System powinien zapisać w MLflow dla każdego runu nazwę modelu, hiperparametry i accuracy. | model | średni |
| WF-07 | System powinien zarejestrować najlepszy model w rejestrze MLflow pod nazwą `NajlepszyModelLab07` z numerem wersji. | model | średni |
| WF-08 | System powinien wygenerować raport driftu w formacie HTML, porównujący dane referencyjne z aktualnymi. | monitoring | średni |
| WF-09 | System powinien wytrenować model ponownie na danych referencyjnych i nowych oraz porównać accuracy starego i nowego modelu na tym samym zbiorze testowym. | monitoring | niski |
| WF-10 | System powinien zwrócić predykcję dla nowego dnia notowań podanego przez użytkownika (jeden wiersz CSV). | model | niski |

### 3.1 Kryteria akceptacji

| ID | Kryterium akceptacji |
|----|----------------------|
| WF-01 | **Zakładając** plik `coin_Bitcoin.csv` z 2991 wierszami danych, **gdy** system go wczyta, **wtedy** tabela ma 2991 wierszy i 10 kolumn, a kolumna `Date` jest typu daty. |
| WF-02 | **Zakładając** wczytany zbiór z 242 wierszami, w których `Volume` = 0, **gdy** system wykona czyszczenie danych, **wtedy** w tabeli zostanie 2749 wierszy i żaden nie będzie miał `Volume` = 0. |
| WF-05 | **Zakładając** zbiór testowy z 550 wierszami i model zarejestrowany jako `models:/NajlepszyModelLab07/1`, **gdy** system wczyta model z rejestru i wykona predykcję, **wtedy** zwróci 550 wartości 0/1, a accuracy wyniesie 0,5673. |

Wszystkie trzy kryteria można sprawdzić w `lab-07/lab07_mlops.ipynb` (liczba wierszy po `read_csv` i po czyszczeniu oraz wynik `accuracy_score` po wczytaniu modelu z rejestru).

### 3.2 Macierz śledzenia wymagań

| ID | Etap projektu | Gdzie zrealizowano | Status |
|----|---------------|--------------------|--------|
| WF-01 | dane | `lab-05/lab05_eda.ipynb`, `lab-07/lab07_mlops.ipynb` | zrealizowane |
| WF-02 | przygotowanie | `lab-06/lab06_model.ipynb`, `lab-07/lab07_mlops.ipynb` | zrealizowane |
| WF-03 | przygotowanie | `lab-06/lab06_model.ipynb`, `lab-07/lab07_mlops.ipynb` | zrealizowane |
| WF-04 | przygotowanie | `lab-06/lab06_model.ipynb`, `lab-07/lab07_mlops.ipynb` | zrealizowane |
| WF-05 | model | `lab-06/lab06_model.ipynb`, `lab-07/lab07_mlops.ipynb` | zrealizowane |
| WF-06 | model | `lab-07/lab07_mlops.ipynb` (eksperyment `lab07-eksperyment`) | zrealizowane |
| WF-07 | model | `lab-07/lab07_mlops.ipynb` (`NajlepszyModelLab07`, wersja 1) | zrealizowane |
| WF-08 | monitoring | `lab-07/lab07_mlops.ipynb`, `lab-07/drift_report.html` | zrealizowane |
| WF-09 | monitoring | `lab-07/lab07_mlops.ipynb` (sekcja retreningu) | zrealizowane |
| WF-10 | model | – | **niezrealizowane** |

**WF-10 – co trzeba zrobić:** dopisać funkcję, która przyjmuje jeden wiersz notowań, wykonuje to samo przygotowanie (dzień tygodnia, skaler zapisany razem z modelem) i wywołuje model z rejestru MLflow.

## 4. Wymagania niefunkcjonalne

| ID | Wymaganie | Obszar | Priorytet |
|----|-----------|--------|-----------|
| WNF-01 | System powinien zwrócić predykcje dla całego zbioru testowego (550 wierszy) w czasie poniżej 2 s na sprzęcie z sekcji 5. | wydajność | średni |
| WNF-02 | Repozytorium nie powinno zawierać pliku z danymi (`coin_Bitcoin.csv` w `.gitignore`), a serwer MLflow UI powinien nasłuchiwać tylko na `127.0.0.1`. | bezpieczeństwo | wysoki |
| WNF-03 | Notatnik powinien dać się uruchomić od początku do końca („Run all”) w Google Colab bez błędów w czasie poniżej 10 min, z danymi wgranymi do sesji. | dostępność | wysoki |
| WNF-04 | System powinien przetworzyć (przygotowanie + predykcja) zbiór do 100 000 wierszy w czasie poniżej 60 s przy 8 GB RAM. | skalowalność | niski |
| WNF-05 | Model wybrany do rejestru powinien mieć accuracy na zbiorze testowym nie niższe niż 0,5673 (wynik z Lab 7) i co najmniej o 1 pkt proc. wyższe od udziału klasy większościowej (55,3%). | jakość modelu | wysoki |
| WNF-06 | Wyniki powinny być powtarzalne: ponowne uruchomienie z `random_state=42` daje to samo accuracy z dokładnością do 0,001. | powtarzalność | średni |
| WNF-07 | Raport driftu powinien być generowany co 7 dni; retrening jest wymagany, gdy drift wykryto w co najmniej 50% kolumn. | monitoring | średni |

## 5. Wymagania środowiska analitycznego

| Obszar | Wymaganie | Szczegóły |
|--------|-----------|-----------|
| Narzędzia | Jupyter Notebook lub Google Colab, Git + GitHub | Python 3.10 (projekt uruchamiany na 3.10.22) |
| Biblioteki | pandas, scikit-learn, joblib | wersje poniżej |
| MLOps | MLflow (śledzenie i rejestr modeli), Evidently (drift) | MLflow z lokalną bazą `mlflow.db` (SQLite) |
| Dane wejściowe | plik CSV, kodowanie UTF-8, separator `,`, nagłówki w pierwszym wierszu | `coin_Bitcoin.csv` z Kaggle, ok. 380 KB |
| Sprzęt | min. 4 GB RAM, 1 GB wolnego miejsca na dysku | darmowa sesja Colab wystarcza |

Wynik `pip freeze | grep -iE "pandas|scikit-learn|mlflow|evidently"` w środowisku projektu:

```
evidently==0.7.23
mlflow==3.18.0
pandas==2.3.3
scikit-learn==1.7.2
```

Dodatkowo: `joblib==1.6.0` (zapis `model.pkl`).
