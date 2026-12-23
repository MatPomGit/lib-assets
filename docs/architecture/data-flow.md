# Dane

Wejście: aktywa już zaimportowane przez ModelImporter, znajdujące się w Assets. Brak automatycznej zmiany importera i przekształcenia geometrii. Wrapper w scenie podglądowej zapisuje referencję do modelu, a nie niezależną kopię źródła. Wynik: Model.prefab oraz intake.json pod Assets/PreparedModels/GUID/hash. Po zmianie źródła powstaje nowy wariant; hash zależności prefabu pozwala wykryć jego modyfikację. Nie jest to kryptograficzny podpis ani niezależna weryfikacja modelu. Pliki nie są wysyłane, udostępniane lub publikowane przez bibliotekę.
