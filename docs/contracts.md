# Kontrakty

`MatPom.Assets.Editor.ModelIntake` (Editor-only):

- `FindModels(paths)`: alfabetyczna lista unikalnych ścieżek z ModelImporter pod Assets. Foldery przeszukiwane rekurencyjnie; pozostałe ścieżki pomijane.
- `Prepare(sourcePath)`: generuje prefab/raport i zwraca true. Zwraca false wyłącznie dla zgodnej istniejącej pary. Nieprawidłowe źródło lub Play Mode: ArgumentException. Częściowy albo niespójny wynik: IOException. Model bez rendererów: InvalidDataException. Nie zmienia źródła.
- `PrepareInbox()`, `PrepareSelection()`: wywołania edytora i trybu batch. Błędy pojedynczej ścieżki logowane, kolejne źródła nadal sprawdzane; tryb batch kończy się błędem, jeśli którekolwiek zawiedzie.
- `Inbox` = Assets/ModelInbox, `Output` = Assets/PreparedModels.
- `SuggestCategory(renderers, clips)`: REVIEW (brak rendererów), ANIMATED (klipy), STATIC_CANDIDATE. Klasyfikacja orientacyjna.

Raport schema 1: sourcePath, sourceGuid, dependencyHash, suggestedCategory, prefabPath, prefabDependencyHash; liczniki renderers, meshes, clips, lodGroups, missingMaterials; triangleIndices (suma indeksów topologii Triangles unikalnych siatek), configuredScale, usesFileScale, boundsCenter/boundsSize, clipNames, warnings. Bounds w jednostkach Unity, nie niezależny dowód skali. [Standard zasobów](models.md). 

`PrepareDemo()` tworzy przykład lokalny i loguje prefab. `PrepareDemoAsset(demoFolder)` zwraca ścieżkę gotowego prefabu; domyślnie źródło jest w Assets/ModelInbox/MatPomDemo. Inne podfoldery Inbox dozwolone. Niezgodne źródło pozostaje nietknięte. Demo korzysta z istniejącego Prepare, bez nowego importera.
