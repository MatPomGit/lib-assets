# ROADMAP

Plan pierwszego stabilnego wydania, 2026-12-24. Stan źródła: UPM 0.2.0, Unity 6000.7.1f1. Właściciel adaptacji i inwentarza neutralnych modeli 3D; wrapper prefab i raport bez modyfikacji oryginału. Materiały tworzy lib-materials, Avatar kwalifikuje lib-characters.

Potwierdzono 6/6 testów EditMode w konsumenckim CI Studio na Linux/llvmpipe; wskazany pin 4cab93e jest równy main. Odbiór Windows/GPU nie jest potwierdzony. Nie oznacza to wydania.

Kryteria realizuj w kolejności; zadania w Issues, wydania w Milestones. Oznacz [x] wyłącznie po potwierdzeniu i podaj dowód. Postęp: `python scripts/roadmap_progress.py` mierzy udział spełnionych kryteriów, nie nakład ani jakość. [Wspólny plan Studio](https://github.com/MatPomGit/unity-studio/blob/main/ROADMAP.md). Bez duplikowania API ani zbędnych zależności.

## M0 Koncepcja

- [x] M0.1 Cel, odbiorca i granice pakietu opisane w README i architekturze. | evidence: https://github.com/MatPomGit/lib-assets/commit/4cab93ee2dfab9cf1e88a395de0d956f2dff4625
- [ ] M0.2 Zatwierdź kryteria MVP: legalne OBJ/FBX, powtarzalne wrappery prefabów neutralnych rekwizytów, orientacyjny raport i ochrona źródła.

## M1 Architektura

- [x] M1.1 Bramki statyczne scaffold, budżety dokumentacji i regresje Pythona ukończone na bazowym SHA. | evidence: https://github.com/MatPomGit/lib-assets/actions/runs/51223421076
- [ ] M1.2 Utrzymaj ModelIntake, jeden raport schema 1 i klasyfikację orientacyjną; zaakceptuj jawne jednostki, osie i źródłowy GUID.

## M2 MVP

- [ ] M2.1 Na Windows przygotuj neutralny OBJ oraz legalny FBX z kilkoma rendererami. Porównaj skale, bounds, materiały i hashe źródeł.
- [ ] M2.2 Powtórzenie nie nadpisuje danych. Częściowy/niespójny wynik: IOException. Model bez rendererów: InvalidDataException przed utworzeniem prefabu/raportu. Brak materiału: warning i licznik. Każdy przypadek osobno regresyjnie.

## M3 Implementacja

- [x] M3.1 Bazowy zestaw 6 testów Unity EditMode przechodzi w konsumenckim CI na Linux/llvmpipe. | evidence: https://github.com/MatPomGit/unity-studio/actions/runs/51492852111
- [ ] M3.2 Rozwiń kontrolowany profil oceny skali, pivotu, osi, nazw, LOD i brakujących materiałów; propozycje tylko w kopii/wrapperze. Zdefiniuj jawne przypadki REVIEW, np. niejednoznaczna skala lub prawa; obecny model bez rendererów jest odrzucany.
- [ ] M3.3 Najpierw istniejący przegląd PrepareInbox/Selection. `triangleIndices / 3` oznacza trójkąty unikalnych siatek, nie liczbę renderowanych trójkątów. W razie potrzeby dodaj proste miniatury i opt-in w panelu Studio.

## M4 Walidacja

- [ ] M4.1 Zweryfikuj ≥5 legalnych/własnych assetów w Studio. Porównaj źródło i wrapper, źródłowe bytes/.meta lub dependency hash przed/po, jawne jednostki, bounds oraz referencje.
- [ ] M4.2 Ustal integralność `intake.json`: raport generowany, nie ręcznie edytowany; reuse ma wykrywać zmianę istotnych pól raportu, nie tylko schema/GUID/hash/prefab. Sprawdź nieprawidłową skalę, LOD, duplikaty oraz licencje.
- [ ] M4.3 Sprawdź zależności przechodnie, licencje, prawa do dystrybucji i pochodzenie zasobów; lokalne prawo użycia przed importem. Zachowaj dane prywatne lokalnie.

## M5 Użyteczność

- [ ] M5.1 Użyj istniejącego PrepareInbox/Selection i prefab w neutralnej scenie bez edycji kodu. Dopiero po odbiorze MVP dodaj prostą akceptację propozycji, jeśli naprawdę potrzebna.
- [ ] M5.2 Udokumentuj odrzucone źródła i zaplanowane przypadki REVIEW wraz z ręczną korektą; nie przedstawiaj REVIEW jako istniejącego zapisywanego stanu dla modelu bez rendererów. Brak automatycznej publikacji assetów.

## M6 Stabilizacja

- [ ] M6.1 Czysta instalacja kandydata na dokładnym pinie w Studio; pełne adekwatne regresje, publiczne API, SemVer, migracja i kompatybilność od aktualnego pinu. Bez zmian historycznych snapshotów.
- [ ] M6.2 Zamknij rzeczywiste regresje, przeprowadź niezależny review exact HEAD, audyt przechodnich zależności/licencji i przygotuj hash identyfikowalnego artefaktu przed wydaniem.

## M7 Wydanie stabilne

- [ ] M7.1 Po osobnej autoryzacji stabilny artefakt jest faktycznie dostępny z identyfikatorem i zweryfikowaną sumą kontrolną.
- [ ] M7.2 Czysta instalacja pakietu i odbiór docelowej sceny Studio po przypięciu nowej wersji przechodzą.

## Kierunek po MVP

Po pomiarze wydajności rozważ prostą kontrolę rozmiaru tekstur i budżetów siatki oraz ręcznie zgłoszone warianty LOD. Bez automatycznej destrukcyjnej konwersji i bez logiki zachowań.

Publikacja tylko po odbiorze M6, prawach do dystrybucji i zgodzie właściciela.
