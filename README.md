# MatPom Assets

Samodzielna biblioteka UPM 0.2.0 do nieinwazyjnego przygotowania i ewidencji importowanych zasobów 3D w Unity 6.7. Autor: Mateusz Pomianek.

Tools > Assets > Prepare Selection / Prepare Inbox. Narzędzie wykrywa ModelImporter, zachowuje źródło, generuje wrapper prefab oraz raport geometrii, materiałów, skali, LOD i klipów. Wyniki w Assets/PreparedModels są wersjonowane hashami zależności; brak nadpisywania zmodyfikowanych lub częściowych rezultatów. Nie konwertuje automatycznie geometrii, tekstur ani shaderów.

[Standard zasobów](docs/models.md) · [Instalacja](docs/installation.md) · [Obsługa](docs/runbook.md) · [API](docs/contracts.md) · [Roadmapa](ROADMAP.md).

Walidacja repozytorium: `python scripts/validate_repository.py --phase scaffold` i `python -m unittest discover -s tests -v`. Pakiet: `Packages/com.matpom.assets`. Bazowy test konsumenta: 6/6 EditMode PASS na Unity 6000.7.1f1 (Linux/llvmpipe). Docelowy Windows/GPU i odbiór wydania: NOT_RUN. [Dowód](https://github.com/MatPomGit/unity-studio/actions/runs/51492852111). Brak wydania i publikacji.

**Gotowy przykład:** Tools > Assets > Prepare Demo generuje własny neutralny model OBJ i prefab podglądu; można przypisać dowolny materiał URP Lit. Powtórzenie nie nadpisuje źródeł. Szczegóły: [obsługa](docs/runbook.md).
