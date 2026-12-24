# Obsługa

1. Zaimportuj lokalny model do Unity. Umieść własne modele oraz tekstury w Assets/ModelInbox albo wybierz pliki i foldery Project.
2. Tools > Assets > Prepare Inbox lub Prepare Selection.
3. W Assets/PreparedModels/GUID/hash/ sprawdź Model.prefab oraz intake.json. Model.prefab zawiera neutralny korzeń z niezmienionym wizualnym modelem. Przeczytaj ostrzeżenia i wykonaj kontrolę z [standardu](models.md). Nie edytuj kanonicznego wyniku jako własnego źródła; dla ręcznej pracy stwórz wariant poza katalogiem.
4. Ponów polecenie: zgodna para jest pomijana. Po zmianie źródła otrzymasz nowy katalog. Wynik uszkodzony lub niekompletny jest blokowany do sprawdzenia; brak automatycznego usuwania.

Windows (PowerShell, dostosuj ścieżki):
```powershell
& $UnityExe -batchmode -quit -projectPath $ProjectPath -executeMethod MatPom.Assets.Editor.ModelIntake.PrepareInbox -logFile $LogPath
if ($LASTEXITCODE -ne 0) { throw "Model intake failed" }
```

Odbiór: czysty import pakietu, EditMode, neutralny model OBJ, dwa wywołania (pierwsze tworzy, drugie pomija), weryfikacja niezmienionego źródła; niespójność sprawdzanych identyfikatorów i hashy raportu blokuje nadpisanie; szerszą integralność pól rozlicza ROADMAP. Odbiór docelowej sceny konsumenta osobno. Odbiór Windows/GPU: NOT_RUN (bazowe testy Linux: PASS, docs/testing.md).

Wycofanie: przypnij wcześniejszy SHA w manifest projektu, nie kasując zasobów automatycznie. Wydanie wymaga oddzielnej zgody.

## Przykład bez pobierania modeli

Tools > Assets > Prepare Demo albo `-executeMethod MatPom.Assets.Editor.ModelIntake.PrepareDemo` tworzy plintę w Assets/ModelInbox/MatPomDemo/Plinth.obj, a standardowy importer przygotowuje prefab i raport. Ścieżka prefabu jest w logu; przeciągnij go do sceny i przypisz własny materiał. Ponowienie używa zgodnego źródła i wyniku, rozbieżności blokują nadpisanie.
