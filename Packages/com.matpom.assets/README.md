# MatPom Assets

Samodzielny pakiet edytora Unity 6.7. Tools > Assets > Prepare Selection / Prepare Inbox. Wprowadź modele do Assets/ModelInbox lub wybierz pliki i foldery. Narzędzie zlicza siatki, renderery, klipy, grupy LOD i brakujące materiały. Tworzy wrapper prefab oraz intake.json w Assets/PreparedModels/GUID/hash; zachowuje geometrię, hierarchię i ustawienia importu źródła. Zmienione źródło otrzymuje nowy katalog, istniejące zmodyfikowane lub częściowe wyniki nie są nadpisywane. Nie konwertuje shaderów ani nie generuje ułożenia części i animacji. Wymaga kontroli autora: skala, osie, materiał, licencja; raport nie jest certyfikatem zgodności. Bazowy test konsumenta: 6/6 EditMode PASS na Unity 6000.7.1f1 (Linux/llvmpipe). Docelowy Windows/GPU i odbiór wydania: NOT_RUN.

Tools > Assets > Prepare Demo tworzy neutralny przykład OBJ oraz prefab bez zewnętrznych zasobów. Można uruchomić batch przez MatPom.Assets.Editor.ModelIntake.PrepareDemo.
