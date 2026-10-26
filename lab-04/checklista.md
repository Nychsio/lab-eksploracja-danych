> **Uwaga:** do formatowania tego dokumentu (czytelność i tabele) użyłem AI.

### na starcie zaznaczam że użyłem AI do sformatowania tego pliku żeby porprawić i odpowiednio ułożyć tabele poprawić czytelność czy spójność tekstu 
wkład w prace był własne dane zbiory, biblioteki opisy anonimizacja czy pseudonimizacja nie były robione automatycznie

**Zbiór:** ADMEDVOICE – Polish medical speech corpus
**Źródło:** https://www.kaggle.com/datasets/karmarci/polish-medical-multi-source-corpus
**Autor:** karmarci i 4 współpracowników
**Zawartość:** nagrania mowy po polsku (frazy medyczne: radiologia, kardiologia, onkologia, SOR, skierowania) + plik `corpus_summary_all.csv` z transkrypcjami i metadanymi (m.in. `speaker_id`, `rec_place`, `grade`)
**Zebrano:** czerwiec 2023 – grudzień 2024

## Krok 2 – notatki

- **Licencja:** Attribution 4.0 International (CC BY 4.0)
- **Anonimizacja wg autora ("About Dataset"):** nagrania są czytane z scenariusza (losowe zdania), a część pochodzi od ludzi, ale według autora nie zawierają danych osobowych, wrażliwych ani identyfikujących mówców ani inne osoby.

## Krok 3 – tabela Pytanie / Odpowiedź

| Pytanie | Odpowiedź |
|---|---|
| Czy dane są zanonimizowane lub spseudonimizowane? | **Częściowo, pseudonimizacja.** Mówcy mają kody w kolumnie `speaker_id` (np. `AMV010`, `ANI506`), a nie imiona i nazwiska. Treść fraz jest według autora zmyślona/scriptowana. Autor nie opisuje jednak metody anonimizacji ani zgód mówców. Sam głos jest cechą identyfikującą (dane pośrednio osobowe, potencjalnie biometryczne), więc nagrania nie są zanonimizowane. |
| Jaka jest licencja zbioru? | CC BY 4.0 (Attribution 4.0 International). |
| Czy licencja pozwala na użycie komercyjne? | **Tak.** CC BY nie ma klauzuli NC. Warunek: wskazanie autora (BY). Brak SA, więc wyniki nie muszą być na tej samej licencji. |
| Czy zbiór zawiera dane wrażliwe (zdrowie, religia, orientacja)? | **Tematycznie tak, faktycznie prawdopodobnie nie.** Frazy dotyczą zdrowia (opisy badań USG tarczycy, onkologia, kardiologia, wyniki TK), ale mają to być zdania czytane z scenariusza, a nie dokumentacja prawdziwych pacjentów. W transkrypcjach są jednak realistyczne szczegóły (wymiary zmian, daty badań), więc brak pewności bez weryfikacji. Dodatkowo nagrania głosu mówców mogą być danymi biometrycznymi. |
| Czy znam źródło danych i mogę je opisać w dokumentacji? | **Tak.** Autor, tytuł, link, licencja i okres zbierania (06.2023–12.2024) są podane. Brakuje informacji o zgodach mówców i o tym, jak sprawdzono brak danych osobowych w nagraniach. |
| **Ocena bezpieczeństwa użycia w projekcie komercyjnym (1–5)** | **3 / 5** |

## Uzasadnienie oceny (3/5)

**Za (plusy):**
- Licencja CC BY 4.0 pozwala na użycie komercyjne.
- Mówcy są oznaczeni kodami, a nie nazwiskami.
- Autor deklaruje brak danych osobowych i wrażliwych w treści nagrań.
- Źródło jest jasno opisane, więc projekt można udokumentować.

**Przeciw (minusy):**
- Głos to dane pośrednio osobowe (potencjalnie biometryczne). Część mówców jest identyfikowalna, a pseudonimizacja (`speaker_id`) nie jest anonimizacją, więc RODO nadal się stosuje.
- Brak informacji o zgodach mówców na komercyjne wykorzystanie nagrań.
- Dziedzina medyczna zwiększa ryzyko, że w nagraniach znalazły się prawdziwe fragmenty dokumentacji.
- To deklaracja autora, której nie zweryfikowano niezależnie.

## Wnioski do sprawozdania

1. Zbiór można używać komercyjnie pod warunkiem wskazania autorstwa (CC BY 4.0), ale to nie wystarcza, żeby uznać go za w pełni bezpieczny.
2. Licencja dotyczy praw autorskich do zbioru. Nie zwalnia z RODO, bo nagrania głosu mogą być danymi osobowymi.
3. `speaker_id` to pseudonimizacja, a nie anonimizacja: RODO nadal obowiązuje i ryzyko jest tylko zmniejszone.
4. Przed użyciem w projekcie komercyjnym należy skontaktować się z autorami w sprawie zgód mówców oraz zastosować minimalizację danych (np. nie używać `speaker_id` ani metadanych, które nie są potrzebne modelowi).
5. W dokumentacji projektu trzeba opisać źródło (autor, link, licencja, okres zbierania) i przeprowadzone sprawdzenie.
