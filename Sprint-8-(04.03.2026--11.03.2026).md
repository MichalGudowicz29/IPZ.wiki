# Sprint-8-(04.03.2026--11.03.2026)

## Renderer flowchartu SVG

##### Co mamy 
Mamy przykładowe dane algorytmów w formacie zgodnym z planowanym backendiem.

##### Cel 
Zbudowanie renderera, który zamienia nodes[] i edges[] na czytelny diagram SVG.

## Zakres prac
1. Zaimplementować renderowanie węzłów start/end, proc i dec.
2. Dodać strzałki pomiędzy węzłami na podstawie edges[].
3. Obsłużyć etykiety Tak/Nie przy decyzjach.
4. Dodać podstawowy layout pionowy flowchartu.
5. Zadbać o czytelność krótkich etykiet i kolorowanie tokenów.

## Pytania
1. Jak rozmieścić pętle, żeby strzałki powrotne były zrozumiałe?
2. Czy layout powinien być automatyczny, czy użytkownik ma mieć możliwość ręcznego poprawienia pozycji?

--- 

### Co udało się zrobić (Raport grupowy) 

1. Powstał renderer flowchartu w SVG.
2. Obsłużono podstawowe typy węzłów i połączenia między nimi.
3. Dodano etykiety dla ścieżek decyzyjnych.
4. Diagramy z przykładów zaczęły renderować się w aplikacji.
