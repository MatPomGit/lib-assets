# Testy

GitHub CI: Python unittest, walidacja metadanych, dokumentacji i izolowanych Pages. Unity EditMode: konsument importuje pakiet i dodaje `"testables":["com.matpom.assets"]` do Packages/manifest.json. Test Runner obejmuje klasyfikację, utworzenie neutralnego prefabu OBJ, powtórzenie bez modyfikacji źródła, odmowę przy niewłaściwym hashu i odrzucanie niepoprawnych ścieżek. Unity Editor 6.7 i rzeczywisty import pozostają NOT_RUN. Potwierdź dokładny SHA, log i wersję Unity przed wydaniem.

Test EditMode demonstracji sprawdza realny import OBJ, prefab, idempotencję i ochronę zmienionego źródła. NOT_RUN bez Unity.
