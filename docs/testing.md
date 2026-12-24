# Testy

GitHub CI: Python unittest, walidacja metadanych, dokumentacji i izolowanych Pages. Unity EditMode: konsument importuje pakiet i dodaje `"testables":["com.matpom.assets"]` do Packages/manifest.json. Test Runner obejmuje klasyfikację, utworzenie neutralnego prefabu OBJ, powtórzenie bez modyfikacji źródła, odmowę przy niewłaściwym hashu i odrzucanie niepoprawnych ścieżek. Import neutralnego OBJ i C# EditMode potwierdzono w Linux; Windows, FBX i odbiór konsumenta pozostają NOT_RUN. Potwierdź dokładny SHA, log i wersję Unity przed wydaniem.

Test EditMode demonstracji sprawdza realny import OBJ, prefab, idempotencję i ochronę zmienionego źródła. Potwierdzono w Linux/llvmpipe; odbiór Windows osobno.

Bazowy test konsumenta: 6/6 EditMode PASS na Unity 6000.7.1f1 (Linux/llvmpipe). Docelowy Windows/GPU i odbiór wydania: NOT_RUN. [Log CI Studio](https://github.com/MatPomGit/unity-studio/actions/runs/51492852111).
