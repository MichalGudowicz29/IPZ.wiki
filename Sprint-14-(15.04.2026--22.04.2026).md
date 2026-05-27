# Sprint-14-(15.04.2026--22.04.2026)

## Stabilizacja JSON i fallback modeli

##### Co mamy 
Integracja działa, ale odpowiedzi AI mogą być niestabilne lub niepoprawnie sformatowane.

##### Cel 
Zwiększenie odporności backendu na błędne odpowiedzi modelu i problemy z dostępnością API.

## Zakres prac
1. Dodać czyszczenie odpowiedzi modelu z bloków markdown.
2. Próbować naprawiać najczęstsze błędy JSON.
3. Zweryfikować obecność wymaganych kluczy: name, nodes, latex, pseudo.
4. Dodać fallback między modelami Gemini.
5. Obsłużyć błędy 429, 503 i przeciążenia modelu.

## Pytania
1. Które błędy da się automatycznie naprawić, a które powinny kończyć się komunikatem dla użytkownika?
2. Czy edges powinny być wymagane równie mocno jak nodes i latex?

--- 

### Co udało się zrobić (Raport grupowy) 

1. Dodano mechanizm czyszczenia i parsowania JSON.
2. Backend próbuje kolejnych modeli w przypadku przeciążenia lub błędu.
3. Zaimplementowano walidację minimalnej struktury odpowiedzi.
4. Zmniejszono ryzyko awarii demo podczas prezentacji.
