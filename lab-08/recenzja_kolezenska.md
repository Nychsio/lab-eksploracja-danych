# Recenzja koleżeńska – SRS, Laboratorium 8

**Recenzentka:** Magda Szypulska · **Autor:** Piotr Niemiec · **Data:** 2026-12-07
**Co czytałam:** `lab-08/srs.md` w wersji 1.0 (commit `1ee97d7`, przed poprawkami), `lab-08/sprawozdanie.md`, a liczby sprawdzałam w `lab-07/lab07_mlops.ipynb`

## Ogólnie

Czyta się to dobrze. Wymagania mają numery i priorytety, kryteria akceptacji są w formie „Zakładając / gdy / wtedy”, a w macierzy od razu widać, w którym pliku czego szukać. Podoba mi się, że uczciwie porównujesz model z klasą większościową i że sam pokazujesz lukę przy WF-10, zamiast ją ukryć. Przeliczyłam liczby w notatniku (2991 → 2749 wierszy, 550 w teście, accuracy 0,5673) i wszystko się zgadza.

Mam za to wrażenie, że część wymagań jest napisana „pod wynik”, który już masz, a części nie da się sprawdzić nigdzie poza Twoim komputerem. Szczegóły niżej.

**Moja rekomendacja:** przyjąć po poprawkach.

## Najważniejsze uwagi

**1. WNF-07 w praktyce nigdy nie odpali retreningu.**
Policzyłam kolumny w raporcie Evidently: z 14 aż 7 to dni tygodnia, a one z definicji nie dryfują. Czyli maksymalnie wyjdzie 6/14 = 42,9%, a próg to 50%. Dokładnie tak było w Lab 7: wszystkie kolumny cenowe miały drift (Wasserstein 15–45 przy progu 0,1), a raport i tak powiedział „brak driftu”. Do tego „raport co 7 dni” gryzie się z sekcją 2, gdzie piszesz, że system w ogóle nie pobiera nowych danych. Ja liczyłabym próg tylko na kolumnach liczbowych.

**2. WNF-05 wygląda na dopasowane do wyniku.**
Próg 0,5673 to po prostu Twoje obecne accuracy. Margines 1 pkt proc. jest mniejszy niż sam szum: przy 550 wierszach to około ±2 pkt proc., a w Lab 6 zwykła zmiana `random_state` dawała 2 pkt proc. różnicy. Na dodatek model był wybierany na zbiorze testowym. Brakuje mi też tego, co sam zauważyłeś w Lab 7: drzewo-3 w 92% przypadków mówi „wzrost” i łapie tylko 25 z 246 spadków. Może lepiej balanced accuracy albo minimalny recall dla klasy „spadek”?

**3. WF-04 wpisuje do wymagań błąd metodyczny.**
Losowy podział danych dziennych to w praktyce uczenie się na przyszłości. Skaler też jest dopasowany przed podziałem, a przecież w Lab 6 (Zadanie 3) sam pokazałeś, jak to zrobić dobrze. Proponuję podział chronologiczny i skaler razem z modelem w `Pipeline`. Przy okazji ułatwi Ci to WF-10, bo skaler będzie zapisany razem z modelem.

**4. WNF-03 („Run all” w Colabie) na razie nie przejdzie.**
W notatniku nie ma `pip install mlflow`, więc w czystym Colabie wywali się już na imporcie. `run_id` w `register_model` jest wpisany na sztywno, a `models:/.../1` zależy od lokalnego `mlflow.db`, którego nie ma w repo. Przez to dowodów dla WF-06 i WF-07 też nie da się sprawdzić z samego repozytorium.

**5. Statusy w macierzy są trochę zbyt optymistyczne.**
- WF-06: w wyniku `search_runs` wiersze 7 i 8 to runy bez parametrów, z accuracy NaN. Czyli nie każdy run ma to, co obiecuje wymaganie.
- WF-09: retrenowana była regresja logistyczna, a nie model z rejestru. Retrening zrobiłeś, chociaż drift nie został wykryty, a oba modele wyszły w okolicach 0,47. Ja dałabym tu „częściowo”.

## Drobiazgi

- Cel w sekcji 1 („przewiduje kierunek na jutro”) nie pasuje do niskiego priorytetu WF-10. Raczej zmieniłabym cel niż priorytet.
- WNF-01 i WNF-04 nigdzie nie są zmierzone. I jeszcze sprzęt: WNF-04 mówi o 8 GB RAM, a sekcja 5 o 4 GB.
- W kryterium WF-05 bezpieczniej napisać „312 z 550” niż porównywać zaokrąglone 0,5673. W kryterium WF-02 nie ma sprawdzenia, czy wypisano liczbę usuniętych wierszy, choć samo wymaganie tego chce.
- WF-03 nic nie mówi o usunięciu ostatniego wiersza (nie ma dla niego „jutra”), więc do modelu trafia 2748 wierszy, a nie 2749.
- `.gitignore`: wzorce `_pycache_/` i `.ipynb_checkpoints/.` niczego nie łapią (pewnie chodziło o `__pycache__/` i `.ipynb_checkpoints/`). `mlflow.db` i `mlruns/` też nie są ignorowane.
- Przydałaby się tabelka z historią wersji SRS.

Ogólnie dobra robota, większość poprawek to kwestia kilku zdań.

Magda Szypulska
