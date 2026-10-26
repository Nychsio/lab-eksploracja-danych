> **Uwaga:** do formatowania tego dokumentu (czytelność i tabele) użyłem AI.

# Sprawozdanie – Laboratorium 4

## Wybrany zbiór danych

- **Nazwa:** ADMEDVOICE – Polish medical speech corpus
- **Źródło:** https://www.kaggle.com/datasets/karmarci/polish-medical-multi-source-corpus
- **Licencja:** CC BY 4.0 (Attribution 4.0 International)
- **Zawartość:** polskie nagrania mowy z frazami medycznymi (radiologia, onkologia, kardiologia, SOR) oraz plik CSV z transkrypcjami i metadanymi. Dane zebrano od czerwca 2023 do grudnia 2024.

Zbioru nie dołączam do repozytorium, tylko opis i link.

## Dane osobowe i wrażliwe oraz środki ochrony

Zbiór nie zawiera imion, nazwisk ani adresów. Mówcy mają kody w kolumnie `speaker_id`, a według autora frazy są czytane z scenariusza i nie dotyczą prawdziwych pacjentów. Mimo to:

- głos może identyfikować osobę, więc nagrania mogą być danymi osobowymi (potencjalnie biometrycznymi),
- treść jest związana ze zdrowiem, a w transkrypcjach są realistyczne szczegóły (wymiary zmian, daty badań).

Przed użyciem zastosuję:

1. minimalizację danych (bez `speaker_id` i metadanych, które nie są potrzebne modelowi),
2. ograniczenie dostępu do zbioru,
3. opis źródła i licencji w dokumentacji (autor, link, CC BY 4.0),
4. w razie użycia komercyjnego kontakt z autorami w sprawie zgód mówców.

## Checklista ochrony danych

| Pytanie | Odpowiedź |
|---|---|
| Czy dane są zanonimizowane lub spseudonimizowane? | Częściowo, pseudonimizacja (`speaker_id`). Głos nadal może identyfikować osobę. |
| Jaka jest licencja zbioru? | CC BY 4.0 |
| Czy licencja pozwala na użycie komercyjne? | Tak, pod warunkiem wskazania autora |
| Czy zbiór zawiera dane wrażliwe? | Tematycznie tak (zdrowie), faktycznie prawdopodobnie nie (frazy z scenariusza). Głos może być daną biometryczną. |
| Czy znam źródło danych i mogę je opisać? | Tak. Brakuje informacji o zgodach mówców. |
| **Ocena bezpieczeństwa użycia komercyjnego (1–5)** | **3 / 5** |

**Wnioski:** licencja pozwala na użycie komercyjne, ale nie zwalnia z RODO. `speaker_id` to pseudonimizacja, a nie anonimizacja, a brak informacji o zgodach mówców obniża ocenę.

## Zadania samodzielne

### Zadanie 1: Porównanie licencji

Porównałem dwa zbiory o podobnej tematyce (medyczna mowa z transkrypcjami).

| Zbiór | Licencja | Użycie komercyjne | Wymagania |
|---|---|---|---|
| [ADMEDVOICE](https://www.kaggle.com/datasets/karmarci/polish-medical-multi-source-corpus) | CC BY 4.0 | Tak | Wskazanie autora, bez SA |
| [Medical Speech, Transcription, and Intent](https://www.kaggle.com/datasets/paultimothymooney/medical-speech-transcription-and-intent) | „Other”, w opisie brak warunków | Nie wiadomo | Brak informacji |

**Decyzja:** bezpieczniej użyć ADMEDVOICE, bo ma jasną licencję dopuszczającą użycie komercyjne. W drugim zbiorze „Other” traktuję jako brak zgody, dopóki nie znajdę warunków u źródła (Figure Eight).

### Zadanie 2: Pseudonimizacja

Dane są wymyślone.

**Oryginał** (imię i nazwisko identyfikują bezpośrednio; data urodzenia, kod pocztowy i płeć razem mogą wskazać osobę):

| Imię i nazwisko | Data urodzenia | Kod pocztowy | Płeć | Diagnoza |
|---|---|---|---|---|
| Anna Wiśniewska | 1991-07-04 | 20-950 | K | astma |
| Marek Zieliński | 1978-11-23 | 20-001 | M | cukrzyca |
| Ewa Kamińska | 2003-02-17 | 22-400 | K | niedoczynność tarczycy |

**Wersja spseudonimizowana** (imię i nazwisko zamienione na kod):

| Kod | Data urodzenia | Kod pocztowy | Płeć | Diagnoza |
|---|---|---|---|---|
| P-0101 | 1991-07-04 | 20-950 | K | astma |
| P-0102 | 1978-11-23 | 20-001 | M | cukrzyca |
| P-0103 | 2003-02-17 | 22-400 | K | niedoczynność tarczycy |

**Klucz** (osobna, chroniona tabela):

| Kod | Imię i nazwisko |
|---|---|
| P-0101 | Anna Wiśniewska |
| P-0102 | Marek Zieliński |
| P-0103 | Ewa Kamińska |

**Wersja zanonimizowana** (bez identyfikatorów, dekada zamiast daty, województwo zamiast kodu):

| Dekada urodzenia | Województwo | Płeć | Diagnoza |
|---|---|---|---|
| lata 1990–1999 | lubelskie | K | astma |
| lata 1970–1979 | lubelskie | M | cukrzyca |
| lata 2000–2009 | lubelskie | K | niedoczynność tarczycy |

**Czy ryzyko nadal istnieje?** Tak, jest mniejsze, ale w zbiorze trzech osób każda kombinacja cech jest unikatowa. Ktoś, kto zna taką osobę, rozpozna jej wiersz (jak w przykładzie Netflixa). Pełna anonimizacja wymagałaby większego uogólnienia lub większego zbioru.

### Zadanie 3: Licencje bibliotek

Licencje sprawdziłem w plikach LICENSE na GitHubie.

| Biblioteka | Licencja | Typ | Użycie komercyjne |
|---|---|---|---|
| scikit-learn | BSD 3-Clause | permisywna | Tak, wymagana nota licencyjna |
| pandas | BSD 3-Clause | permisywna | Tak, wymagana nota licencyjna |
| Ultralytics (YOLO) | AGPL-3.0 | copyleft | Tak, ale trzeba otworzyć kod aplikacji na AGPL albo wykupić licencję komercyjną |

**Czy któraś wymaga udostępnienia kodu aplikacji?** Tak, AGPL-3.0 w Ultralytics. Obowiązek obejmuje też aplikacje udostępniane przez sieć (API, usługa online).

**Co by się zmieniło przy GPL?** Rozpowszechniana aplikacja musiałaby być udostępniona na GPL razem z kodem źródłowym. Przy BSD wystarczy nota licencyjna. W projekcie komercyjnym trzeba by otworzyć kod produktu albo zmienić bibliotekę na permisywną (MIT, Apache 2.0, BSD).
