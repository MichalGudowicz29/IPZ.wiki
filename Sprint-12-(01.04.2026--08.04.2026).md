# Sprint-12-(01.04.2026--08.04.2026)

## Backend AI i system prompt

##### Co mamy 
Frontend posiada dane demo oraz gotowe miejsca na wynik analizy.

##### Cel 
Uruchomienie backendu, który przyjmuje kod i zwraca dane potrzebne do flowchartu oraz pseudokodu.

## Zakres prac
1. Zaimplementować serwer Python z Flask i CORS.
2. Dodać integrację z Gemini API.
3. Przygotować system prompt wymuszający poprawny JSON.
4. Opisać zasady abstrakcyjnego pseudokodu: symbole matematyczne, polskie słowa kluczowe, pomijanie składni implementacyjnej.
5. Dodać endpoint /health do sprawdzania działania serwera.

## Pytania
1. Jak mocno ograniczyć model, żeby nie zwracał markdown ani komentarzy?
2. Czy lepiej używać jednego modelu, czy listy fallbacków?

--- 

### Co udało się zrobić (Raport grupowy) 

1. Powstał backend Python obsługujący analizę kodu.
2. Dodano system prompt z zasadami generowania JSON, nodes, edges, latex i pseudo.
3. Backend zwraca dane w formacie oczekiwanym przez frontend.
4. Dodano endpoint zdrowia serwera.
