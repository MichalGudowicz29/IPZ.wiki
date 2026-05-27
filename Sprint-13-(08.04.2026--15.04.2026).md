# Sprint-13-(08.04.2026--15.04.2026)

## Integracja frontendu z backendem

##### Co mamy 
Backend potrafi wygenerować strukturę odpowiedzi, a frontend potrafi renderować dane demo.

##### Cel 
Połączenie przycisku Analizuj z backendem i obsługa kodu wpisanego przez użytkownika.

## Zakres prac
1. Wysłać zawartość edytora kodu do endpointu /analyze.
2. Obsłużyć odpowiedź JSON i przepisać ją do currentAlgoData.
3. Po otrzymaniu odpowiedzi renderować flowchart i pseudokod tak samo jak dla przykładów.
4. Dodać loader podczas generowania.
5. Dodać komunikaty błędów przy braku połączenia z serwerem lub błędzie API.

## Pytania
1. Jak długo użytkownik powinien czekać na wynik przed komunikatem timeout?
2. Czy po analizie własnego kodu chipy przykładów powinny się odznaczać?

--- 

### Co udało się zrobić (Raport grupowy) 

1. Przycisk Analizuj został połączony z backendem.
2. Aplikacja potrafi wygenerować flowchart i pseudokod dla kodu użytkownika.
3. Dodano loader oraz obsługę błędów sieciowych.
4. Wyniki AI renderują się w tych samych komponentach co przykłady.
