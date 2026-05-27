# Sprint-4-(04.02.2026--11.02.2026)

## Architektura systemu i kontrakt danych

##### Co mamy 
Mamy doprecyzowany cel aplikacji oraz podział na główne części systemu.

##### Cel 
Zaprojektowanie przepływu danych pomiędzy frontendem, backendem i modelem AI.

## Zakres prac
1. Rozpisać architekturę systemu: frontend, backend, warstwa AI, renderowanie wyników.
2. Ustalić strukturę odpowiedzi JSON: name, nodes, edges, latex, pseudo.
3. Określić typy węzłów flowchartu: start, end, proc, dec.
4. Przygotować zasady etykietowania strzałek, szczególnie dla warunków Tak/Nie.
5. Zaprojektować endpoint analizy kodu.

## Pytania
1. Jak walidować odpowiedź modelu, żeby flowchart nie rozsypał się przy błędnym JSON?
2. Czy edges powinny być generowane zawsze przez model, czy częściowo wyliczane po stronie frontendu?

--- 

### Co udało się zrobić (Raport grupowy) 

1. Przygotowano kontrakt danych dla backendu i frontendu.
2. Ustalono format nodes[], edges[], latex oraz pseudo[].
3. Rozpisano zasady poprawnego flowchartu, w tym pętle i węzły decyzyjne.
4. Zdefiniowano endpoint /analyze jako centralny punkt komunikacji.
