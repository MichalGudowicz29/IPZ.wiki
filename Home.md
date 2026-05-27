# Backlog

## Cel główny projektu
- [x] Zbudować **CodeVis** - aplikację webową, która zamienia kod źródłowy na **pseudokod LaTeX** oraz **interaktywny flowchart** gotowy do użycia w artykułach naukowych i prezentacjach technicznych. [Sprint T21](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-21-(03.06.2026--10.06.2026))

## Research i kierunek projektu
- [x] Uruchomić model i sprawdzić jego możliwości, ograniczenia oraz elastyczność odpowiedzi. [Sprint T1](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-1-(14.01.2026-%E2%80%90-21.01.2026))
- [x] Poznać sposób działania modelu na poziomie pozwalającym określić dalszy rozwój projektu. [Sprint T1](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-1-(14.01.2026-%E2%80%90-21.01.2026))
- [x] Zastanowić się nad use case i wybrać sensowny kierunek produktu. [Sprint T2](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-2-(21.01.2026-%E2%80%90-28.01.2026))
- [x] Zrobić dekompozycję pierwotnego pomysłu i zrezygnować z LLaVA na rzecz bardziej dopasowanego rozwiązania. [Sprint T2](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-2-(21.01.2026-%E2%80%90-28.01.2026))
- [x] Doprecyzować finalny zakres projektu jako narzędzie do translacji kodu na artefakty akademickie. [Sprint T3](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-3-(28.01.2026--04.02.2026))

## Demo i MVP
- [x] Stworzyć proof of concept, czyli małe, zwięzłe demo pokazujące główną wartość projektu. [Sprint T2](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-2-(21.01.2026-%E2%80%90-28.01.2026))
- [x] Rozwinąć demo do aplikacji z trzema głównymi panelami: edytor kodu, flowchart, pseudokod. [Sprint T6](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-6-(18.02.2026--25.02.2026))
- [x] Dodać przykładowe algorytmy demonstracyjne, które działają bez wywołania API. [Sprint T7](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-7-(25.02.2026--04.03.2026))
- [x] Umożliwić analizę własnego kodu użytkownika przez przycisk „Analizuj”. [Sprint T13](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-13-(08.04.2026--15.04.2026))
- [x] Przygotować finalny scenariusz demonstracyjny do prezentacji projektu. [Sprint T20](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-20-(27.05.2026--03.06.2026))

## Architektura i przepływ danych
- [x] Ustalić endpointy aplikacji. [Sprint L3](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-L3-(28.01.2026))
- [x] Zrobić flowchart systemu: co wchodzi, co wychodzi i jaki jest przebieg danych. [Sprint T4](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-4-(04.02.2026--11.02.2026))
- [x] Ustalić format danych między frontendem, backendem i modelem AI. [Sprint T4](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-4-(04.02.2026--11.02.2026))
- [x] Przygotować kontrakt JSON dla flowchartu, pseudokodu i kodu LaTeX. [Sprint T12](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-12-(01.04.2026--08.04.2026))
- [x] Dodać walidację odpowiedzi modelu i obsługę błędów po stronie backendu. [Sprint T14](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-14-(15.04.2026--22.04.2026))

## Frontend i UI/UX
- [x] Zaprojektować landing page opisujący ideę CodeVis. [Sprint T5](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-5-(11.02.2026--18.02.2026))
- [x] Zbudować główny workspace aplikacji z edytorem kodu, flowchartem i podglądem pseudokodu. [Sprint T6](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-6-(18.02.2026--25.02.2026))
- [x] Dodać syntax highlighting i wygodniejsze wklejanie kodu. [Sprint T6](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-6-(18.02.2026--25.02.2026))
- [x] Dodać motywy, palety kolorów i dopracować wygląd aplikacji. [Sprint T15](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-15-(22.04.2026--29.04.2026))
- [x] Przygotować guided tour dla nowych użytkowników. [Sprint T16](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-16-(29.04.2026--06.05.2026))

## Flowchart
- [x] Zaimplementować renderer flowchartu jako SVG. [Sprint T8](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-8-(04.03.2026--11.03.2026))
- [x] Dodać typy węzłów: start, koniec, proces i decyzja. [Sprint T8](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-8-(04.03.2026--11.03.2026))
- [x] Dodać krawędzie z etykietami „Tak” i „Nie” dla warunków. [Sprint T8](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-8-(04.03.2026--11.03.2026))
- [x] Dodać interakcję z diagramem: przesuwanie, skalowanie, orientację pionową i poziomą. [Sprint T9](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-9-(11.03.2026--18.03.2026))
- [x] Dodać eksport flowchartu do SVG. [Sprint T17](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-17-(06.05.2026--13.05.2026))

## Pseudokod i LaTeX
- [x] Generować pseudokod w czytelnej, akademickiej formie. [Sprint T10](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-10-(18.03.2026--25.03.2026))
- [x] Generować kod LaTeX gotowy do wklejenia w Overleaf. [Sprint T10](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-10-(18.03.2026--25.03.2026))
- [x] Dodać podgląd pseudokodu w aplikacji. [Sprint T10](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-10-(18.03.2026--25.03.2026))
- [x] Dodać kopiowanie wygenerowanego LaTeX-a. [Sprint T17](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-17-(06.05.2026--13.05.2026))
- [x] Przetestować pseudokod na różnych typach algorytmów. [Sprint T18](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-18-(13.05.2026--20.05.2026))

## AI i backend
- [x] Przygotować backend przyjmujący kod źródłowy i zwracający wynik analizy. [Sprint T12](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-12-(01.04.2026--08.04.2026))
- [x] Przygotować prompt systemowy wymuszający poprawny JSON. [Sprint T12](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-12-(01.04.2026--08.04.2026))
- [x] Zintegrować frontend z backendem. [Sprint T13](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-13-(08.04.2026--15.04.2026))
- [x] Dodać fallback modeli i obsługę przeciążeń API. [Sprint T14](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-14-(15.04.2026--22.04.2026))
- [x] Poprawić stabilność odpowiedzi modelu i czyszczenie JSON-a. [Sprint T14](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-14-(15.04.2026--22.04.2026))

## Dokumentacja, prezentacja i oddanie projektu
- [x] Przygotować README z opisem instalacji, uruchamiania i działania aplikacji. [Sprint T17](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-17-(06.05.2026--13.05.2026))
- [x] Przygotować prezentację techniczną projektu. [Sprint T19](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-19-(20.05.2026--27.05.2026))
- [x] Przygotować plakat projektowy. [Sprint T20](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-20-(27.05.2026--03.06.2026))
- [x] Opisać finalny rezultat, ograniczenia i możliwe dalsze kierunki rozwoju. [Sprint T21](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-21-(03.06.2026--10.06.2026))
- [x] Zamknąć projekt i przygotować materiały do oceny. [Sprint T21](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-21-(03.06.2026--10.06.2026))

## Future works
- [ ] Fine-tuning własnego modelu na parach kod -> pseudokod.
- [ ] Rozszerzenie obsługi języków programowania o Rust, Go i kolejne warianty C++/Java.
- [ ] Integracja z Overleaf, aby jednym kliknięciem wysyłać pseudokod do projektu LaTeX.
- [ ] Rozszerzenie CodeVis do formy wtyczki VS Code.
- [ ] Dodanie współpracy real-time nad flowchartem.
- [ ] Dodanie panelu analitycznego: złożoność cyklomatyczna, Big-O, graf zależności funkcji.


# Sprinty tygodniowe

[Sprint T1 - (14.01.2026 - 21.01.2026)](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-1-(14.01.2026-%E2%80%90-21.01.2026))

[Sprint T2 - (21.01.2026 - 28.01.2026)](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-2-(21.01.2026-%E2%80%90-28.01.2026))

[Sprint T3 - (28.01.2026 - 04.02.2026)](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-3-(28.01.2026--04.02.2026))

[Sprint T4 - (04.02.2026 - 11.02.2026)](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-4-(04.02.2026--11.02.2026))

[Sprint T5 - (11.02.2026 - 18.02.2026)](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-5-(11.02.2026--18.02.2026))

[Sprint T6 - (18.02.2026 - 25.02.2026)](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-6-(18.02.2026--25.02.2026))

[Sprint T7 - (25.02.2026 - 04.03.2026)](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-7-(25.02.2026--04.03.2026))

[Sprint T8 - (04.03.2026 - 11.03.2026)](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-8-(04.03.2026--11.03.2026))

[Sprint T9 - (11.03.2026 - 18.03.2026)](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-9-(11.03.2026--18.03.2026))

[Sprint T10 - (18.03.2026 - 25.03.2026)](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-10-(18.03.2026--25.03.2026))

[Sprint T11 - (25.03.2026 - 01.04.2026)](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-11-(25.03.2026--01.04.2026))

[Sprint T12 - (01.04.2026 - 08.04.2026)](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-12-(01.04.2026--08.04.2026))

[Sprint T13 - (08.04.2026 - 15.04.2026)](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-13-(08.04.2026--15.04.2026))

[Sprint T14 - (15.04.2026 - 22.04.2026)](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-14-(15.04.2026--22.04.2026))

[Sprint T15 - (22.04.2026 - 29.04.2026)](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-15-(22.04.2026--29.04.2026))

[Sprint T16 - (29.04.2026 - 06.05.2026)](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-16-(29.04.2026--06.05.2026))

[Sprint T17 - (06.05.2026 - 13.05.2026)](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-17-(06.05.2026--13.05.2026))

[Sprint T18 - (13.05.2026 - 20.05.2026)](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-18-(13.05.2026--20.05.2026))

[Sprint T19 - (20.05.2026 - 27.05.2026)](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-19-(20.05.2026--27.05.2026))

[Sprint T20 - (27.05.2026 - 03.06.2026)](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-20-(27.05.2026--03.06.2026))

[Sprint T21 - (03.06.2026 - 10.06.2026)](https://github.com/MichalGudowicz29/IPZ/wiki/Sprint-21-(03.06.2026--10.06.2026))

