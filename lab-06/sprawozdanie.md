> **Uwaga:** użyłem AI do formatowania tego pliku (czytelność, tabele, spójność tekstu). Wybór zbioru, celu i decyzje dotyczące preprocessingu, opisy oraz wnioski są moje.

# Sprawozdanie – Laboratorium 6

**Zbiór:** Bitcoin (`coin_Bitcoin.csv`, 2991 wierszy, 2013–2021). Zbioru nie dołączam do repozytorium.
**Zadanie:** klasyfikacja – czy cena `Close` następnego dnia będzie wyższa niż dzisiejsza (`Up` = 1/0).
**Pliki:** `lab06_model.ipynb`, `model.pkl`, zrzuty w `screenshots/`.

## Preprocessing

| Etap | Co zrobiłem | Dlaczego |
|---|---|---|
| Braki | Brak NaN. Kolumna `Volume` ma 242 zera z 2013 r., traktuję je jako braki i usuwam te wiersze (zostaje 2749). | Źródło nie miało wolumenu z tych lat. Średnia z dzisiejszych miliardów zaburzyłaby wczesne lata. |
| Zmienna docelowa | `Up` = `Close` następnego dnia > `Close` dziś. Ostatni wiersz usunięty (brak następnego dnia). Klasa 1: 53,6%. | Zbiór nie ma gotowej etykiety. |
| Kodowanie | Z daty zrobiłem cechę `dzien_tygodnia` i zakodowałem ją One-Hot (`get_dummies`). `Name`, `Symbol`, `SNo`, `Date` usunięte. | Zbiór nie ma innych przydatnych kolumn kategorycznych. One-Hot nie wprowadza fałszywej kolejności dni. Zmiennej `Up` nie kodowałem. |
| Skalowanie | `StandardScaler` na cechach liczbowych (High, Low, Open, Close, Volume, Marketcap). | Cechy mają bardzo różne skale (Volume rzędu 10¹⁰, ceny rzędu 10³). |
| Podział | `train_test_split`, test 20%, `random_state=42` → 2198 wierszy treningowych i 550 testowych. | Zgodnie z instrukcją. |

## Wybór modelu i wynik

Wybrałem **regresję logistyczną**: jest prosta, wymaga skalowania (które zrobiłem) i okazała się lepsza od drzewa (Zadanie 1).

**Accuracy na zbiorze testowym: 0,5364 (53,6%).** Klasa większościowa w teście stanowi ok. 55,3%, więc model **nie jest lepszy od prostego zgadywania** (zawsze „1” dałby ok. 55%). To pułapka accuracy z wykładu. Kierunek ceny na jutro jest trudny do przewidzenia z cen z tego samego dnia, a podział jest losowy, nie chronologiczny.

## Zadania samodzielne

**Zadanie 1 – drugi model**

| model | accuracy |
|---|---|
| LogisticRegression | 0,5364 |
| DecisionTreeClassifier | 0,5127 |

Lepsza jest regresja logistyczna. Drzewo bez ograniczenia głębokości przeucza się na szumie. Obie wartości są bliskie zgadywania, więc różnica jest mała.

**Zadanie 2 – wpływ `random_state`**

| random_state | accuracy |
|---|---|
| 1 | 0,5255 |
| 7 | 0,5164 |
| 42 | 0,5364 |

Różnica max−min: **0,02**. Wyniki różnią się, bo każdy `random_state` losuje inny zbiór testowy (ok. 550 wierszy). Stały `random_state` daje powtarzalność i uczciwe porównanie modeli.

**Zadanie 3 – skalowanie bez wycieku**

Podział, potem `scaler.fit` tylko na treningu, `transform` na obu zbiorach. Accuracy: **0,5382** wobec 0,5364 w Kroku 3. Praktycznie bez zmian, bo cech jest mało i statystyki treningu i całości są podobne. Poprawna kolejność jest jednak jedyną metodologicznie bezpieczną.

## Zrzuty ekranu

W folderze `screenshots/`: tabela z Zadania 1, tabela z Zadania 2, kod skalowania z Zadania 3 z wynikiem.
