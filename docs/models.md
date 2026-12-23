# Standard zasobów 3D (1.0)

Zasób służy do wizualizacji, renderowania oraz wcześniej opracowanych animacji. Jeden metr odpowiada jednej jednostce Unity; Y to góra, +Z to przód obiektu. Korzeń prefabu ma skalę 1, pozycję 0 i obrót 0. Nie zmieniaj bez weryfikacji skali geometrii źródłowej.

| Klasa | Minimalna zawartość |
| --- | --- |
| S – Static | Geometria, materiały i poprawny punkt osadzenia. |
| A – Articulated | Oddzielne dostępne elementy ruchome do artystycznie przygotowanych animacji. |
| M – Animated | Geometria i przygotowane klipy animacji. |
| V – Variant | Dowolna z poprzednich klas z odrębnymi wariantami wyglądu. |

A i V deklaruje autor po kontroli; obecność wielu siatek nie dowodzi zgodności. Nie każdy obiekt potrzebuje animatora, wariantów ani efektów.

## Kontrakt

- Źródło: format obsługiwany przez Unity ModelImporter (np. FBX lub OBJ) i oryginalne tekstury. Zachowaj źródło i licencję. Materiały PBR Metallic/Smoothness w URP Lit; kontroluj mapy normalne, przestrzeń barw i brakujące tekstury. Nie konwertuj nieznanych shaderów automatycznie.
- Prefab: własny neutralny korzeń z zagnieżdżonym modelem; zachowaj hierarchię i nazwy ścieżek wiązań animacji. Nie przemianowuj istniejących węzłów.
- Opcjonalne LODGroup oraz warianty szczegółowości, bez zmiany wymiarów i położenia. Brak LOD nie dyskwalifikuje pojedynczej sceny; oceń koszt w docelowym środowisku.
- Ruch w filmie pochodzi z klipów i ręcznie przygotowanej animacji. Zasoby wizualne nie są walidacją zachowania fizycznego.

## Automatyczna adaptacja

Wprowadź posiadane modele i tekstury do Assets/ModelInbox albo wybierz pliki/foldery Project. Tools > Assets > Prepare Inbox lub Prepare Selection.

1. Identyfikuje importowane modele bez edycji źródłowego importera.
2. Liczy renderery, unikalne siatki, indeksy trójkątów, klipy, grupy LOD i brakujące referencje materiałów. Raportuje bounds (w stanie importu) i współczynnik skali, nie zgaduje jednostek.
3. Tworzy prefab z zachowanym modelem w Assets/PreparedModels/GUID/hash/ i intake.json (schema 1). STATIC_CANDIDATE i ANIMATED to sugestie, nie certyfikat zgodności. Model bez rendererów jest odrzucany.
4. Pomija istniejącą zgodną parę prefab/raport, weryfikując hash zależności prefabu. Zmienione źródło otrzymuje nowy katalog; zmodyfikowany albo częściowy wynik nie jest nadpisywany.

Tryb nieinteraktywny: Unity Editor -batchmode -quit -projectPath <projekt> -executeMethod MatPom.Assets.Editor.ModelIntake.PrepareInbox. Brak rzeczywistego odbioru Unity oznacza NOT_RUN. Nie dodawaj cudzych modeli lub tekstur do publicznego repo bez praw.
