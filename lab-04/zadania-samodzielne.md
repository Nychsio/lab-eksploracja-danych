> **Uwaga:** do formatowania tego dokumentu (czytelność i tabele) użyłem AI.

# Zadania samodzielne – Laboratorium 4

## Zadanie 1: Porównanie licencji

Do porównania wybrałem dwa zbiory z Kaggle o podobnej tematyce, czyli nagrania mowy z medycznymi frazami i ich transkrypcjami. Pierwszy to polski korpus ADMEDVOICE, który opisałem w checkliście (`checklista.md`). Drugi to „Medical Speech, Transcription, and Intent” (nagrania opisujące objawy, np. „knee pain” albo „headache”, razem z tekstem).

| Zbiór | Licencja | Użycie komercyjne | Wymagania |
|---|---|---|---|
| ADMEDVOICE – Polish medical speech corpus ([link](https://www.kaggle.com/datasets/karmarci/polish-medical-multi-source-corpus)) | CC BY 4.0 | Tak | Wskazanie autora (BY). Brak SA, więc wyniki nie muszą być na tej samej licencji. |
| Medical Speech, Transcription, and Intent ([link](https://www.kaggle.com/datasets/paultimothymooney/medical-speech-transcription-and-intent)) | „Other (specified in description)”, a w opisie nie ma żadnych warunków | Nie wiadomo | Brak informacji. Opis wskazuje tylko, że zbiór stworzył Figure Eight i że to oryginalne źródło danych. |

**Użycie komercyjne.** CC BY 4.0 nie zawiera klauzuli NC, więc użycie komercyjne jest dozwolone. W drugim zbiorze licencja nie jest nazwana, a pole „Other” odsyła do opisu, w którym nie ma żadnych warunków. Nie da się więc potwierdzić, że komercyjne użycie jest dozwolone.

**Wskazanie autora i ta sama licencja.** CC BY 4.0 wymaga wskazania autora, ale nie wymaga udostępniania opracowań na tej samej licencji. Dla drugiego zbioru nie da się tego sprawdzić, bo nie ma tekstu licencji. Trzeba by szukać go u źródła (Figure Eight) albo zapytać autora.

**Decyzja.** Bezpieczniej w projekcie komercyjnym użyć zbioru ADMEDVOICE. Ma jasną licencję CC BY 4.0, która dopuszcza użycie komercyjne i wymaga tylko wskazania autora. W drugim zbiorze „Other” traktuję jako brak zgody, tak jak na wykładzie, dopóki nie znajdę warunków u oryginalnego źródła. Dodatkowo zbiór ma 8 lat i wg autora część etykiet jest błędna, a część nagrań ma słabą jakość.

## Zadanie 2: Pseudonimizacja

Wszystkie dane poniżej są wymyślone. Nie użyłem prawdziwych osób.

### Dane oryginalne

| Imię i nazwisko | Data urodzenia | Kod pocztowy | Płeć | Diagnoza |
|---|---|---|---|---|
| Anna Wiśniewska | 1991-07-04 | 20-950 | K | astma |
| Marek Zieliński | 1978-11-23 | 20-001 | M | cukrzyca |
| Ewa Kamińska | 2003-02-17 | 22-400 | K | niedoczynność tarczycy |

### Rodzaje kolumn

- **Bezpośrednio identyfikuje:** imię i nazwisko.
- **Razem mogą pozwolić zidentyfikować:** data urodzenia, kod pocztowy i płeć. Taka kombinacja jest rzadka, więc może wskazać konkretną osobę, nawet bez nazwiska.
- **Dane wrażliwe:** diagnoza (dane o zdrowiu).

### Wersja spseudonimizowana

Imię i nazwisko zamieniłem na kod. Pozostałe kolumny zostały bez zmian.

| Kod | Data urodzenia | Kod pocztowy | Płeć | Diagnoza |
|---|---|---|---|---|
| P-0101 | 1991-07-04 | 20-950 | K | astma |
| P-0102 | 1978-11-23 | 20-001 | M | cukrzyca |
| P-0103 | 2003-02-17 | 22-400 | K | niedoczynność tarczycy |

Klucz zapisuję w osobnej tabeli, przechowywanej w innym, chronionym miejscu:

| Kod | Imię i nazwisko |
|---|---|
| P-0101 | Anna Wiśniewska |
| P-0102 | Marek Zieliński |
| P-0103 | Ewa Kamińska |

Osoba z dostępem do klucza może odwrócić proces, więc to jest pseudonimizacja. Dane nadal są danymi osobowymi i RODO nadal się stosuje, choć ryzyko jest mniejsze.

### Wersja zanonimizowana

Usunąłem identyfikatory (imię, nazwisko, kod). Datę urodzenia zamieniłem na dekadę, a kod pocztowy na województwo.

| Dekada urodzenia | Województwo | Płeć | Diagnoza |
|---|---|---|---|
| lata 1990–1999 | lubelskie | K | astma |
| lata 1970–1979 | lubelskie | M | cukrzyca |
| lata 2000–2009 | lubelskie | K | niedoczynność tarczycy |

### Czy ryzyko nadal istnieje?

Jest dużo mniejsze, ale nie znika całkowicie. W tak małym zbiorze (3 osoby) każda kombinacja dekady, płci i diagnozy jest unikatowa. Ktoś, kto wie, że znajoma z Lubelszczyzny urodzona w latach 90. ma astmę, rozpozna jej wiersz. Przy rzadkiej diagnozie jest to jeszcze łatwiejsze. Tak samo wyglądał przykład Netflixa z wykładu: nawet bez nazwisk rzadka kombinacja cech działa jak identyfikator. Żeby naprawdę zanonimizować dane, każda kombinacja cech musiałaby powtarzać się u wielu osób, np. przez jeszcze większe uogólnienie (przedziały 20-letnie, usunięcie rzadkich diagnoz) albo przez większy zbiór.

## Zadanie 3: Licencje bibliotek

Licencje sprawdziłem w pliku LICENSE w repozytoriach bibliotek na GitHubie. Oprócz scikit-learn i pandas wybrałem trzecią bibliotekę, Ultralytics (YOLO).

| Biblioteka | Licencja | Typ | Użycie w projekcie komercyjnym |
|---|---|---|---|
| scikit-learn | BSD 3-Clause | permisywna | Tak, trzeba zachować informację o prawach autorskich i tekst licencji |
| pandas | BSD 3-Clause | permisywna | Tak, trzeba zachować informację o prawach autorskich i tekst licencji |
| Ultralytics (YOLO) | AGPL-3.0 | copyleft | Tak, ale pod warunkiem udostępnienia kodu całej aplikacji na AGPL (albo wykupienia osobnej licencji komercyjnej) |

### Czy któraś licencja wymaga udostępnienia kodu mojej aplikacji?

Tak, AGPL-3.0 w bibliotece Ultralytics. Jeśli aplikacja korzysta z tej biblioteki i jest rozpowszechniana, cały jej kod źródłowy trzeba udostępnić na tej samej licencji. AGPL jest przy tym ostrzejsza od zwykłej GPL: obowiązek obejmuje także aplikacje udostępniane przez sieć (np. API lub usługa online), nawet gdy program nie jest nikomu przekazywany. Licencje scikit-learn i pandas (BSD 3-Clause) takiego obowiązku nie mają.

### Co by się zmieniło, gdyby biblioteka była na GPL, a ja rozpowszechniam aplikację?

Tak jak na wykładzie: musiałbym udostępnić aplikację na GPL razem z kodem źródłowym. Przy BSD wystarczy zachować notę licencyjną i kod może zostać zamknięty. W projekcie komercyjnym oznaczałoby to konieczność otwarcia kodu produktu albo zamianę biblioteki na taką z licencją permisywną (MIT, Apache 2.0, BSD).
